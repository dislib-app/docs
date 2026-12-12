
# Arhitektura i način rada projekta `dislib` (`crust-punk-recsys`)

  

Ovaj dokument detaljno opisuje strukturu repozitorija, ulogu pojedinih servisa i modula, formate podataka, tokove obrade te način na koji cijeli sustav funkcionira — od skeniranja lokalne glazbene kolekcije i dohvaćanja metapodataka s vanjskih servisa, preko pomirbe (reconcilijacije) podataka i budućeg ML sloja, pa sve do FastAPI poslužitelja, Docker/Tailscale infrastrukture i Svelte/Tauri klijenta.

  

---

  

## 1. Pregled sustava i organizacija monorepa

  

Projekt je organiziran kao **monorepo** podijeljen na dva neovisna sustava za upravljanje paketima:

  

1.  **Python backend i obrada podataka (`uv` workspace)** — definirano u korijenskom [`pyproject.toml`](pyproject.toml):

-  `services/scrapers` — ekstrakcija lokalnih audio tagova, izgradnja kataloga lokalne kolekcije i dohvat metapodataka s MusicBrainza, Discogsa i Last.fm-a.

-  `services/ml-pipeline` — pomirba i normalizacija metapodataka te pripremljeno okruženje za ekstrakciju audio značajki, vektorske embeddinge, FAISS indeks sličnosti i two-tower preporučiteljski model.

-  `services/api` — asinkroni FastAPI poslužitelj za provjeru zdravlja sustava, povezivanje s PostgreSQL bazom i HTTP streaming audio datoteka.

- Sva tri servisa dijele jedan `uv.lock` i jedno virtualno okruženje (`.venv`), ali svaki servis zadržava vlastiti `pyproject.toml` i popis ovisnosti (Python `>= 3.11`).

  

2.  **Frontend i desktop aplikacija (`pnpm` workspace + Tauri v2)** — definirano u [`package.json`](package.json) i [`pnpm-workspace.yaml`](pnpm-workspace.yaml):

-  `apps/web` — Svelte 5 + Vite + TypeScript web aplikacija s uključenom Tauri v2 (`src-tauri/`) desktop ljuskom u Rustu.

  

### Dijagram toka podataka i komponenti

  

```mermaid

flowchart TD

LocalAudio["Lokalne audio datoteke<br/>(data/audio ili ~/Music)"] -->|"extract_audio_metadata.py<br/>(mutagen)"| SingleMeta["JSON metapodaci pjesme"]

LocalAudio -->|"build_music_library.py"| LibJSON["music_library.json<br/>(schema_version: 1)"]

  

LibJSON -->|"fetch_all.py --library<br/>(ThreadPoolExecutor)"| EnrichedJSON["music_library_enriched.json"]

ArtistQuery["Naziv izvođača"] -->|"fetch_all.py"| RawArtistJSON["raw_metadata/<band>.json"]

  

MB["MusicBrainz API<br/>(musicbrainzngs)"] -.->|"fetch_album_full / fetch_artist_full"| EnrichedJSON

DC["Discogs API<br/>(python3-discogs-client)"] -.->|"fetch_album_full / fetch_artist_full"| EnrichedJSON

LFM["Last.fm API<br/>(pylast)"] -.->|"fetch_album_full / fetch_artist_full"| EnrichedJSON

  

MB -.-> RawArtistJSON

DC -.-> RawArtistJSON

LFM -.-> RawArtistJSON

  

RawArtistJSON -->|"reconcile_metadata.py<br/>(fuzzy match >= 0.92 + Union-Find)"| Reconciled["<band>_reconciled.json<br/>& <band>_tag_aliases.json"]

  

Reconciled -->|"Planirano: two_tower / FAISS"| Processed["data/processed/<br/>(indeksi i embeddingi)"]

LocalAudio -->|"Mount :ro u Dockeru"| FastAPI["FastAPI (services/api)<br/>/health, /health/db, /audio/{filename}"]

PG[("PostgreSQL 16<br/>(compose.yaml)")] <-->|"SQLAlchemy async + asyncpg"| FastAPI

TS["Tailscale sidecar<br/>(network_mode: service:tailscale)"] <--> FastAPI

FastAPI <-->|"HTTP / Range stream"| WebClient["Svelte 5 + Tauri app<br/>(apps/web)"]

```

  

---

  

## 2. Struktura direktorija i ključnih datoteka

  

```text

dislib/

├── pyproject.toml # Root uv workspace (members: services/*)

├── uv.lock # Zajednički Python lockfile

├── package.json # Root pnpm konfiguracija ("dev:web")

├── pnpm-workspace.yaml # pnpm workspace definicija ("apps/*")

├── compose.yaml # Docker Compose: postgres, tailscale, api

├── .env.example # Predložak varijabli okruženja (DB, Tailscale, port)

├── .gitignore # Ignorira .venv, node_modules, .env, *.faiss, data/processed/*...

├── .dockerignore # Isključuje .git, .venv, apps, data, .env iz Docker builda

├── README.md # Upute za instalaciju, pokretanje i radni tok

│

├── data/

│ ├── audio/ # Lokalne audio datoteke (API ih poslužuje na /audio/{filename})

│ ├── processed/ # Odredište za obrađene vektore i indekse (samo .gitkeep)

│ └── raw_metadata/ # Predviđena mapa za sirove JSON-ove (samo .gitkeep)

│

├── raw_metadata/ # Primjeri generiranih i pomirenih JSON datoteka (gitignored)

│ ├── dropdead.json

│ ├── dropdead_reconciled.json

│ ├── dropdead_tag_aliases.json

│ └── tag_aliases.json

│

├── services/

│ ├── scrapers/

│ │ ├── pyproject.toml # Ovisnosti: musicbrainzngs, python3-discogs-client, pylast, mutagen, python-dotenv

│ │ ├── src/

│ │ │ ├── config.py # Definira SCRAPERS_DIR za učitavanje .env

│ │ │ └── scrapers/

│ │ │ ├── extract_audio_metadata.py # Čitanje tagova i tehničkih svojstava jedne audio datoteke

│ │ │ ├── build_music_library.py # Rekurzivno skeniranje mape u grupirani JSON katalog

│ │ │ ├── musicbrainz_client.py # Klijent za MusicBrainz API

│ │ │ ├── discogsdb_client.py # Klijent za Discogs API

│ │ │ ├── lastfm_client.py # Klijent za Last.fm API

│ │ │ └── fetch_all.py # Paralelni orkestrator za izvođače i obogaćivanje kataloga

│ │ └── tests/ # Unit testovi za ekstrakciju, skeniranje i obogaćivanje

│ │

│ ├── ml-pipeline/

│ │ ├── pyproject.toml # ML ovisnosti: essentia, librosa, madmom, torch, faiss-cpu, umap-learn...

│ │ ├── two_tower/ # Prazna mapa predviđena za two-tower model preporuka

│ │ ├── src/ml_pipeline/

│ │ │ └── reconcile_metadata.py # Pomirba metapodataka i generiranje aliasa tagova/izvođača

│ │ └── tests/

│ │ └── test_reconcile_metadata.py

│ │

│ └── api/

│ ├── Dockerfile # Multi-service uv build na python3.14-bookworm-slim

│ ├── pyproject.toml # Ovisnosti: fastapi, sqlalchemy[asyncio], uvicorn, asyncpg, pydantic-settings

│ ├── src/api/

│ │ ├── config.py # Pydantic Settings (app_name, database_url, audio_dir)

│ │ ├── database.py # Async SQLAlchemy engine, SessionLocal, get_session

│ │ └── main.py # FastAPI aplikacija i rute (/health, /health/db, /audio/{filename})

│ └── tests/

│ ├── test_health.py

│ └── test_audio.py

│

└── apps/

└── web/

├── index.html # HTML ulazna točka (<div id="root"></div>)

├── package.json # Svelte 5, essentia.js, meyda, d3, plotly.js-dist-min, Tauri CLI

├── vite.config.ts # Vite konfiguracija sa Svelte pluginom

├── tsconfig.json # TypeScript strict konfiguracija

├── src/

│ ├── main.ts # Montira App.svelte u #root

│ └── App.svelte # Početna Svelte komponenta (trenutno kostur: <h1>Dislib</h1>)

└── src-tauri/

├── Cargo.toml # Rust Tauri v2 ovisnosti (tauri, serde, tauri-plugin-log)

├── tauri.conf.json # Povezuje Tauri prozor s Vite dev serverom (:1420) ili ../dist

├── capabilities/default.json

└── src/

├── main.rs # Desktop entry point -> app_lib::run()

└── lib.rs # Tauri builder i inicijalizacija logiranja

```

  

---

  

## 3. Detaljna analiza komponenti i načina rada

  

### 3.1. `services/scrapers` — Lokalna ekstrakcija i dohvat vanjskih metapodataka

  

Ovaj servis ima dvije glavne zadaće: **analizu lokalnih audio datoteka** i **dohvat metapodataka s tri vanjska glazbena servisa** (MusicBrainz, Discogs, Last.fm).

  

#### A. Ekstrakcija metapodataka jedne audio datoteke (`extract_audio_metadata.py`)

  

Funkcija `extract_metadata(file_path: Path)` koristi biblioteku `mutagen.File(file_path, easy=True)` za čitanje standardiziranih ID3/Vorbis/MP4 tagova i svojstava audio toka:

-  **Identifikacijski tagovi**:

-  `file`: ime datoteke bez ekstenzije (`file_path.name.split(".")[0]`).

-  `title`: čita `title` ili `song`; ako nedostaje, koristi ime datoteke.

-  `artist`: čita `artist` ili `performer`.

-  `album`, `album_artist` (`albumartist` / `album artist`).

-  `track_number`, `disc_number`: iz stringova poput `"03/12"` pomoću regexa `\s*(\d+)` izdvaja prvi cijeli broj (`3`).

-  `date`: čita `date`, `originaldate` ili `year`.

-  `genres`: sve vrijednosti taga `genre` razdvaja po znaku `;` i čisti razmake (npr. `"punk; hardcore"` → `["punk", "hardcore"]`).

-  **Tehnička svojstva audija**:

-  `duration_seconds` (zaokruženo na 3 decimale), `bitrate_bps`, `sample_rate_hz`, `channels`, `bits_per_sample`.

-  **CLI sučelje**: prima putanju do audio datoteke i opcionalno `-o/--output <putanja.json>`; bez `-o` ispisuje formatirani JSON na standardni izlaz.

  

#### B. Skeniranje lokalne biblioteke (`build_music_library.py`)

  

Funkcija `scan_library(library_path: Path)` rekurzivno prolazi mapu (`sorted(library_path.rglob("*"))`) i obrađuje sve datoteke čija je ekstenzija u skupu `AUDIO_EXTENSIONS`:

- Podržani formati: `.aac`, `.aiff`, `.aif`, `.alac`, `.ape`, `.flac`, `.m4a`, `.mp4`, `.mp3`, `.ogg`, `.opus`, `.wav`, `.wma`.

-  **Grupiranje po albumima**:

- Svaka pjesma dobiva relativni put (`relative_to(library_path).as_posix()`) u polju `track["file"]`.

- Ako pjesma nema `album` tag, koristi se naziv njezine neposredne roditeljske mape (ili naziv korijenske mape knjižnice).

- Ako nema `album_artist`, koristi se `artist`, a ako ni njega nema, `"Unknown Artist"`.

- Ključ grupiranja je `(album_artist.casefold(), album_title.casefold())`, čime se izbjegava duplikacija albuma zbog razlika u velikim/malim slovima.

-  **Agregacija i sortiranje**:

- Na razini albuma spajaju se svi jedinstveni žanrovi njegovih pjesama i čuva prvi pronađeni `date`.

- Pjesme unutar albuma sortiraju se po `(disc_number or 9999, track_number or 9999, title.casefold(), file.casefold())`.

- Albumi se sortiraju abecedno po `(artist.casefold(), title.casefold())`.

-  **Otpornost na greške**: ako `extract_metadata` baci `MutagenError`, `OSError` ili `ValueError`, datoteka ne ruši skeniranje nego se bilježi u listu `errors` s relativnim putem i porukom greške.

-  **Izlazna shema (`schema_version: 1`)**:

```json

{

"schema_version": 1,

"albums": [

{

"title": "...",

"artist": "...",

"date": "...",

"genres": ["..."],

"tracks": [ ... ]

}

],

"errors": [ { "file": "...", "error": "..." } ]

}

```

  

#### C. Vanjski klijenti za metapodatke

  

Sva tri klijenta nude funkcije za **pretragu na razini izvođača** (`fetch_artist_full`), **razini albuma** (`fetch_album_full`) i (kod MusicBrainza i Last.fm-a) **razini pojedine pjesme** (`fetch_track_full`):

  

1.  **`musicbrainz_client.py`** (`musicbrainzngs`):

- Postavlja obavezni User-Agent (`dislib/0.1`, kontakt e-pošta) bez potrebe za API ključem.

- Poštuje MusicBrainz ograničenje od 1 zahtjeva u sekundi (`time.sleep(1)` između poziva).

-  `fetch_artist_full`: dohvaća prvog kandidata za izvođača, njegove tagove (`artist_tags`) i do `max_release_groups=30` albuma (`release_groups`), opcionalno obogaćenih pojedinačnim tagovima.

-  `fetch_album_full`: pretražuje release grupe i uzima samo točno podudaranje naslova nakon NFKC i alfanumeričke normalizacije (`_normalize_title`), zatim dohvaća tagove te release grupe.

-  `fetch_track_full`: pretražuje `recording` zapise filtrirane po izvođaču i albumu, te uspoređuje normalizirani naslov pjesme.

- Također sadrži pomoćnu funkciju `search_artists_by_tag(tag, limit=100)` za otkrivanje izvođača po žanru (npr. `tag:"crust"`).

  

2.  **`discogsdb_client.py`** (`python3-discogs-client`):

- Učitava `DISCOGS_TOKEN` iz okruženja ili `services/scrapers/src/.env` (preko `SCRAPERS_DIR`).

-  `fetch_artist_full`: pronalazi izvođača (sortirajući rezultate tako da točno normalizirano ime ima prednost), dohvaća do 25 izdanja s pauzom od 1 s po izdanju, te pomoću `_release_belongs_to_artist` odbacuje tuđe kompilacije ili izdanja na kojima traženi izvođač nije glavni izvođač. Agregira `genres` i `styles`.

-  `fetch_album_full`: pretražuje izdanja po nazivu albuma i izvođaču, provjerava prvih 10 kandidata preko `get_album_details` (koji vraća i `tracklist` s pozicijom, naslovom i trajanjem) te vraća prvo izdanje kod kojeg se normalizirani naziv albuma i barem jednog izvođača točno podudaraju.

  

3.  **`lastfm_client.py`** (`pylast`):

- Inicijalizira `pylast.LastFMNetwork` koristeći `LASTFM_API_KEY`, `LASTFM_API_SECRET`, `LASTFM_USERNAME` i `LASTFM_PASSWORD` (uz MD5 hash lozinke).

- Tagovi na Last.fm-u imaju težinu (`0–100`): funkcije filtriraju šum pomoću praga (`min_weight=10` za izvođače i pjesme, `min_weight=5` za albume).

-  `fetch_artist_full`: dohvaća tagove izvođača, top 20 albuma s njihovim tagovima i do 15 sličnih izvođača (`similar_artists` s `match` ocjenom).

-  `fetch_album_full` i `fetch_track_full`: dohvaćaju tagove za pojedini album ili pjesmu.

  

>  **Tehnička napomena o importima:**  `discogsdb_client.py` i `lastfm_client.py` uvoze `from config import SCRAPERS_DIR` (`services/scrapers/src/config.py`). To radi kada se skripte pokreću direktno (`python services/scrapers/src/scrapers/fetch_all.py ...`, čime Python stavlja `services/scrapers/src` na `sys.path`), dok kod uvoza paketa `scrapers` izvana (npr. testovi kad nije podešen `PYTHONPATH`) ovisi o postojanju `config` modula na putanji.

  

#### D. Orkestracija i obogaćivanje kataloga (`fetch_all.py`)

  

`fetch_all.py` ima dva načina rada preko CLI argumenata:

  

1.  **Način izvođača** (`python .../fetch_all.py "Band A" "Band B"`):

- Za svakog zadanog izvođača pokreće `ThreadPoolExecutor(max_workers=3)` i istovremeno poziva `fetch_artist_full` za MusicBrainz, Discogs i Last.fm.

- Sprema sirovi JSON objekt `{"artist_query": name, "sources": {...}}` u `./raw_metadata/<safe_name>.json`.

- Svaki pojedinačni izvor zaštićen je blokom `try/except` (`_fetch_metadata`): greška na jednom servisu ispisuje poruku i vraća `None`, bez prekidanja ostalih izvora.

  

2.  **Način obogaćivanja biblioteke** (`--library music_library.json [--verbose] [--per-track] [-o output.json]`):

- Učitava JSON nastao pomoću `build_music_library.py` i **zadržava postojeću hijerarhiju `albums` / `tracks`**.

- Za svaki album:

- Istovremeno poziva `fetch_album_full` na sva 3 servisa i rezultate upisuje u `album["sources"]`.

- Pomoću `_merge_album_genres` spaja postojeće lokalne žanrove sa svim žanrovima, stilovima i tagovima iz sva 3 izvora (bez duplikata po `casefold()`, sortirano abecedno).

- Za svaku pjesmu na albumu:

-  **Discogs**: ne radi novi HTTP zahtjev, nego lokalno pretražuje već dohvaćeni `album["sources"]["discogs"]["tracklist"]` (`_discogs_track_metadata`), usklađujući normalizirani naslov i (ako ima više podudaranja) broj pjesme na kraju pozicije (npr. `"A1"` za pjesmu 1).

-  **MusicBrainz i Last.fm**: zadano postavljeni na `None` radi brzine i rate-limita; ako se proslijedi `--per-track`, paralelno se izvršavaju `fetch_track_full` pozivi za svaku pjesmu.

- Izlaz se sprema u zasebnu datoteku `<ime>_enriched.json` (osim ako nije zadano `-o`).

  

---

  

### 3.2. `services/ml-pipeline` — Pomirba metapodataka i budući ML sloj

  

#### A. Pomirba metapodataka (`reconcile_metadata.py`)

  

Skripta prima sirovi JSON izvođača (npr. `raw_metadata/dropdead.json`) i objedinjuje heterogene podatke iz MusicBrainza, Discogsa i Last.fm-a u jedinstvenu, normaliziranu strukturu te gradi tablicu aliasa.

  

**Ključni mehanizmi:**

1.  **Normalizacija i fuzzy podudaranje (`_normalized`, `_similarity`)**:

- Tekst se pretvara u `casefold()`, razlaže Unicode `NFKD` normalizacijom i uklanjaju se dijakritici, a zatim se zadržavaju samo alfanumeričke riječi (`re.findall(r"[a-z0-9]+", value)`).

- Sličnost se računa pomoću `difflib.SequenceMatcher(...).ratio()` s pragom **`FUZZY_THRESHOLD = 0.92`**.

2.  **Grupiranje varijanti pomoću Union-Find algoritma (`_fuzzy_groups`)**:

- Sve jedinstvene vrijednosti čija je sličnost `>= 0.92` spajaju se u isti klaster (tranzitivno zatvorenje putem kompresije putova u `find()`).

- Primjer: `"crust-punk"`, `"crust punk"` i `"Crust Punk"` završe u istoj grupi.

3.  **Odabir kanonskog naziva i stvaranje aliasa (`_tag_aliases`, `_label`)**:

- Za svaku grupu tagova bira se najreprezentativniji oblik po četverokriterijskoj funkciji: broj velikih slova, učestalost pojavljivanja, zbroj težina i prvi redoslijed pojave.

-  `_label()` formatira velike riječi dulje od 2 znaka (osim kratkih akronima) i postavlja veliko početno slovo svake riječi.

- Generira se rječnik `aliases` koji mapira izvorni zapis, `casefold()`, normalizirani oblik s razmacima, crticama (`-`) i podvlakama (`_`) na isti kanonski naziv.

4.  **Težine tagova (`_as_tags`, `_merge_tags`)**:

- Last.fm tagovi donose težinu (`0–100`), dok MusicBrainz tagovi i Discogs `genres`/`styles` nemaju numeričku težinu pa dobivaju zadanu vrijednost **`50`**.

- Prilikom spajanja po kanonskom imenu zadržava se **maksimalna težina** (`max`) i lista se sortira silazno po težini pa abecedno.

5.  **Pomirba izdanja (`releases`) i suradnika (`related_artists`)**:

- Primarno ime izvođača bira se redoslijedom prioriteta: Discogs → MusicBrainz → Last.fm → `artist_query`. Različita imena iz drugih izvora (ispod praga `0.92`) spremaju se u `alternate_names`.

- Izdanja se skupljaju iz Discogs `releases`, MusicBrainz `release_groups` i Last.fm `releases` te spajaju ako im je sličnost naslova `>= 0.92`.

- Suradnici (`other_artists`) izvlače se iz Discogs popisa izvođača na izdanju, ali i heuristički iz naslova Last.fm albuma koji sadrže riječ `split` (`_split_collaborators` dijeli dio ispred `"split"` po `/`, `&`, `with`, `vs`, `+`).

- Srodni izvođači spajaju se s Last.fm `similar_artists`, dedupliraju preko praga `0.92` i čuvaju pronađene Discogs ID-jeve.

6.  **Izlazne datoteke**:

-  `<stem>_reconciled.json` — objedinjeni profil izvođača (`name`, `alternate_names`, `tags`, `sources`, `related_artists`, `releases`).

-  `<stem>_tag_aliases.json` — sortirano mapiranje svih aliasa tagova i imena izvođača na kanonske oblike.

  

#### B. Pripremljeni ML ekosustav (`pyproject.toml` i `two_tower/`)

  

U `services/ml-pipeline/pyproject.toml` već su deklarirane i zaključane u `uv.lock` biblioteke za sljedeće faze sustava preporuke:

-  **Audio ekstrakcija i analiza**: `essentia`, `librosa`, `madmom` (uz `Cython` i `numpy` kao build ovisnosti u root `pyproject.toml`).

-  **Tablična obrada i redukcija dimenzionalnosti**: `pandas`, `numpy`, `pyarrow`, `scikit-learn`, `umap-learn`.

-  **Pretraga sličnosti i duboko učenje**: `faiss-cpu`, `torch`.

  

Direktorij `services/ml-pipeline/two_tower/` i mapa `data/processed/` trenutačno su prazni kosturi predviđeni za implementaciju treninga two-tower modela i izgradnju FAISS indeksa.

  

---

  

### 3.3. `services/api` — FastAPI backend, baza podataka i streaming audija

  

API servis pruža HTTP sučelje izgrađeno na FastAPI-ju i asinkronom SQLAlchemyju 2.0.

  

#### A. Konfiguracija (`config.py`) i baza (`database.py`)

  

-  `Settings` (`pydantic-settings`) automatski čita varijable okruženja i korijensku `.env` datoteku (`extra="ignore"`):

-  `app_name`: `"Crust Punk Recommender API"`

-  `database_url`: zadano `"postgresql+asyncpg://dislib:dislib@localhost:5432/dislib"`

-  `audio_dir`: zadano `Path("data/audio")`

-  `get_settings()` je keširan s `@lru_cache` kako bi se konfiguracija učitala jednom.

-  `database.py` stvara `create_async_engine(..., pool_pre_ping=True)` i `async_sessionmaker(engine, expire_on_commit=False)`, definira `Base(DeclarativeBase)` za buduće ORM modele te isporučuje FastAPI dependency `get_session()`.

  

#### B. Rute i životni ciklus (`main.py`)

  

-  **`lifespan`**: pri gašenju aplikacije uredno zatvara pool konekcija pozivom `await engine.dispose()`.

-  **`GET /health`**: vraća `{"status": "ok"}` bez ovisnosti o bazi (korisno za liveness provjere).

-  **`GET /health/db`**: koristi `Depends(get_session)` i izvršava `SELECT 1` na PostgreSQL-u; vraća `{"status": "ok", "database": "connected"}`.

-  **`GET /audio/{filename}`**: poslužuje audio datoteke iz `audio_dir` s više slojeva sigurnosne validacije:

1.  `Path(filename).name != filename` odbacuje putanje s direktorijima (npr. `../`).

2.  `audio_file.resolve().is_relative_to(audio_dir.resolve())` sprječava izlazak izvan `audio_dir` čak i putem **symlinkova**.

3.  `mimetypes.guess_type(audio_file.name)` mora vratiti MIME tip koji počinje s `"audio/"` (inače vraća `404`).

4. Vraća Starlette/FastAPI `FileResponse(..., content_disposition_type="inline")`, što automatski podržava HTTP `Range` zahtjeve (`206 Partial Content`, `Content-Range`) za premotavanje (seeking) i streaming u pregledniku ili klijentu.

  

---

  

### 3.4. Infrastruktura: Docker, PostgreSQL i Tailscale (`compose.yaml`, `Dockerfile`)

  

Datoteka `compose.yaml` definira tri povezana servisa:

  

1.  **`postgres` (`postgres:16-alpine`)**:

- Koristi varijable `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (sve zadano `dislib`).

- Izlaže port `5432:5432`, sprema podatke u trajni Docker volumen `postgres_data` i ima `pg_isready` healthcheck svakih 5 sekundi.

  

2.  **`tailscale` (`tailscale/tailscale:stable`)**:

- Podiže VPN čvor na Tailnetu pod imenom `TAILSCALE_HOSTNAME` (zadano `dislib-api`) koristeći `TS_AUTHKEY` iz `.env`.

- Stanje čuva u volumenu `tailscale_state`, koristi `/dev/net/tun` te Linux sposobnosti `NET_ADMIN` i `SYS_MODULE` (`TS_USERSPACE="false"`).

- Mapira `127.0.0.1:${API_PORT:-8000}:8000` tako da je API dostupan i lokalno na loopback adresi hosta.

  

3.  **`api` (`services/api/Dockerfile`)**:

- Gradi se iz korijena repozitorija slikom `ghcr.io/astral-sh/uv:python3.14-bookworm-slim`.

- Kopira `pyproject.toml`, `uv.lock` i sve `services/*` pakete (jer je `uv` workspace povezan na korijenskoj razini), zatim pokreće `uv sync --frozen --no-dev --package api` — instalira isključivo ovisnosti paketa `api` bez teških ML/scraper paketa.

- Koristi **`network_mode: service:tailscale`**, što znači da `api` kontejner dijeli isti mrežni namespace s `tailscale` kontejnerom: time je izravno dostupan unutar Tailneta na `http://dislib-api:8000`, dok istovremeno lokalno sluša na `127.0.0.1:8000`.

- Montira `./data/audio:/app/data/audio:ro` (read-only pristup audio datotekama na hostu) i preko unutarnje Docker mreže povezuje se na `postgres:5432` tek nakon što `postgres` prođe healthcheck.

  

---

  

### 3.5. `apps/web` — Svelte 5 web klijent i Tauri v2 desktop aplikacija

  

Frontend dio repozitorija zamijenio je raniji React predložak (vidljivo u git povijesti) sa **Svelte 5** okruženjem i **Tauri v2** integracijom:

  

-  **Vite + Svelte 5 + TypeScript**:

-  `index.html` definira `#root`, a `src/main.ts` koristi Svelte 5 `mount(App, { target: ... })`.

-  `src/App.svelte` je trenutačno minimalni početni prikaz (`<h1>Dislib</h1>`).

- U `apps/web/package.json` već su instalirane ključne biblioteke za buduće značajke:

-  `essentia.js` i `meyda` — ekstrakcija audio značajki izravno na strani klijenta (u pregledniku).

-  `d3` i `plotly.js-dist-min` — vizualizacija sličnosti izvođača/pjesama (npr. interaktivna 2D/3D UMAP mapa).

-  **Tauri v2 (`apps/web/src-tauri/`)**:

- Omogućuje pakiranje istog Svelte sučelja u nativnu desktop (ili mobilnu) aplikaciju.

-  `tauri.conf.json` u razvojnom načinu pokreće `pnpm dev` (`http://localhost:1420`), a za produkciju gradi `pnpm build` i pakira sadržaj iz `../dist`.

- Rust backend (`src/lib.rs`) zasad inicijalizira Tauri aplikaciju i `tauri-plugin-log` u debug načinu, bez dodatnih prilagođenih Tauri naredbi.

  

---

  

## 4. Tipični radni tokovi (End-to-End Workflows)

  

### Tok 1: Prikupljanje i pomirba podataka po imenu izvođača

1. Korisnik pokreće `fetch_all.py`:

```bash

uv run --package scrapers python services/scrapers/src/scrapers/fetch_all.py "Dropdead"

```

Skripta paralelno ispituje MusicBrainz, Discogs i Last.fm te sprema rezultat u `raw_metadata/dropdead.json`.

2. Zatim pokreće pomirbu metapodataka:

```bash

uv run --package ml-pipeline python services/ml-pipeline/src/ml_pipeline/reconcile_metadata.py raw_metadata/dropdead.json

```

Nastaju `raw_metadata/dropdead_reconciled.json` i `raw_metadata/dropdead_tag_aliases.json`.

  

### Tok 2: Skeniranje lokalne glazbene kolekcije i obogaćivanje metapodacima

1. Skeniranje mape s audio datotekama u strukturirani katalog:

```bash

uv run --package scrapers python services/scrapers/src/scrapers/build_music_library.py ~/Music --output music_library.json

```

(Za pojedinačnu datoteku koristi se `extract_audio_metadata.py`.)

2. Obogaćivanje kataloga podacima s vanjskih API-ja uz očuvanje strukture albuma i pjesama:

```bash

uv run --package scrapers python services/scrapers/src/scrapers/fetch_all.py --library music_library.json --verbose

```

Po potrebi se dodaje `--per-track` za pojedinačne MusicBrainz/Last.fm upite po svakoj pjesmi. Rezultat se zapisuje u `music_library_enriched.json`.

  

### Tok 3: Pokretanje API-ja, baze i audio streaminga

1.  **Lokalni razvoj**:

```bash

cp .env.example .env

docker compose up -d postgres

uv run --package api uvicorn api.main:app --reload --app-dir services/api/src

```

2.  **Puni produkcijski/mrežni stack preko Tailscalea**:

```bash

docker compose up --build api

```

API je dostupan na `http://localhost:8000` te unutar Tailneta na `http://dislib-api:8000`, a audio datoteke iz `data/audio/` mogu se streamati putem `GET /audio/<ime_datoteke>`.

  

---

  

## 5. Testovi i verifikacija

  

Svaki Python servis ima vlastiti skup automatiziranih testova koji koriste `monkeypatch`/`mock` za izolaciju od vanjskih API-ja i stvarnog datotečnog sustava:

  

-  **Scrapers (`pytest`)**:

- [`test_extract_audio_metadata.py`](services/scrapers/tests/test_extract_audio_metadata.py) — normalizacija tagova, rukovanje nevažećim i nepostojećim datotekama.

- [`test_build_music_library.py`](services/scrapers/tests/test_build_music_library.py) — grupiranje i sortiranje po albumima, ignoriranje ne-audio datoteka, bilježenje grešaka.

- [`test_fetch_all.py`](services/scrapers/tests/test_fetch_all.py) — paralelni dohvat albuma (`Barrier(3)`), spajanje žanrova, `--per-track` opcija, validacija ulazne sheme, točno podudaranje albuma/pjesama u MusicBrainz i Discogs klijentima.

-  **ML Pipeline (`unittest`)**:

- [`test_reconcile_metadata.py`](services/ml-pipeline/tests/test_reconcile_metadata.py) — pomirba tagova i težina, kreiranje aliasa, detekcija split suradnika i srodnih izvođača, zadana težina `50`.

-  **API (`pytest`)**:

- [`test_health.py`](services/api/tests/test_health.py) — `/health` i `/health/db` s mockiranim `AsyncSession`.

- [`test_audio.py`](services/api/tests/test_audio.py) — HTTP `Range` zahtjevi (`206 Partial Content`) i sigurnosna provjera protiv symlinkova izvan `audio_dir` (`404`).

  

---

  

## 6. Trenutna zrelost sustava (Implementirano vs. u pripremi)

  

| Podsustav | Status | Detalji trenutnog stanja |

| :--- | :--- | :--- |

| Ekstrakcija lokalnog audija i katalogizacija (`scrapers`) | **Implementirano** | `extract_audio_metadata.py` i `build_music_library.py` potpuno funkcionalni i testirani. |

| Dohvat s MusicBrainz, Discogs i Last.fm (`scrapers`) | **Implementirano** | Klijenti za izvođače, albume i pjesme + paralelni `fetch_all.py` rade i testirani su. |

| Pomirba metapodataka (`ml-pipeline`) | **Implementirano** | `reconcile_metadata.py` radi fuzzy spajanje, aliase, težine, izdanja i suradnike. |

| Ekstrakcija značajki, FAISS indeks, Two-Tower (`ml-pipeline`) | **U pripremi** | Ovisnosti (`torch`, `faiss-cpu`, `essentia`, `umap-learn`) su instalirane; `two_tower/` i `data/processed/` su još prazni. |

| FastAPI server, PostgreSQL konekcija, audio stream (`api`) | **Implementirano** | `/health`, `/health/db` i `/audio/{filename}` rade i pokriveni su testovima; ORM modeli i rute za preporuke tek slijede. |

| Docker + Tailscale sidecar (`compose.yaml`) | **Implementirano** | Potpuna konfiguracija za Postgres 16, Tailscale i kontejnerizirani API. |

| Svelte 5 + Tauri klijent (`apps/web`) | **Kostur / U pripremi** | Alati i biblioteke (`essentia.js`, `meyda`, `d3`, `plotly`, Tauri v2) su podešeni; `App.svelte` je zasad početna stranica. |
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTEzNDcyMjU0MDldfQ==
-->