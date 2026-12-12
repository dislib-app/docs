# Integracija projekta `dislib` i paketa `scene_ratings`

Ovaj dokument detaljno opisuje kako spojiti arhitekturu glazbene knjižnice **`dislib`** (`crust-punk-recsys`) s kolektivnim algoritmom za preporučivanje **`scene_ratings`**, uz konkretne primjere podataka, mapiranja baze podataka, Python koda, FastAPI ruta i korisničkog toka u Svelte 5 / Tauri aplikaciji.

Poseban fokus stavljen je na dva ključna izazova ove integracije:
1. **Razlika u razini entiteta (bendovi vs. pjesme):** `scene_ratings` ocjenjuje i rangira **izvođače/bendove** (`artist_id`), dok je krajnji cilj `dislib` aplikacije preporučiti **konkretne pjesme** (`Song` / `Track`).
2. **Kolektivno učenje u stvarnom vremenu:** kako ocjene pojedinačnih korisnika u `dislib` klijentu odmah poboljšavaju preporuke i njima i svim ostalim korisnicima kroz graf ukusa, vektore bendova i težine rankera.

---

## 1. Pregled: Što radi `dislib`, a što `scene_ratings`?

Iz analize dokumentacije ([`Dislib.md`](Dislib.md), [`Algoritam za preporucivanje.md`](Algoritam%20za%20preporucivanje.md) i [`Baza.md`](Baza.md)) jasno se vidi da se ova dva sustava **savršeno nadopunjuju** jer ne rade isti posao:

| Područje | Što radi `dislib` (vaš projekt) | Što radi `scene_ratings` (algoritam) |
| :--- | :--- | :--- |
| **Katalog i metapodaci** | Skenira lokalne audio datoteke (`build_music_library.py`), dohvaća podatke s MusicBrainza, Discogsa i Last.fm-a (`fetch_all.py`) te ih spaja (`reconcile_metadata.py`). | **Ne gradi katalog.** Prima gotovi popis bendova (`artists`) i veze (`context_edges`) pri pokretanju. |
| **Generiranje kandidata** | Pomoću grafa scena (`Baza.md`), tagova, audio embeddinga (`essentia`/`librosa` + FAISS + `two_tower/`) i Last.fm sličnosti stvara početne liste kandidata. | **Ne pronalazi kandidate samostalno** iz sirovog audija; prima rangirane liste kandidata (`source_lists`) i preslaguje ih. |
| **Kolektivno učenje** | Pohranjuje korisnike (`User`), slušanja (`Listen`), želje (`WishlistItem`) i lokalne ocjene pjesama. | Prima ocjene (`1–5★` + `wrong_scene`) i odmah ažurira **osobni profil**, **graf ukusa**, **zajedničke vektore bendova** (LSQR) i **težine rankera**. |
| **Granularnost preporuke** | Upravlja albumima (`Album`), snimkama (`Song`), pozicijama na izdanju (`Track`) i streamanjem audio datoteka (`/audio/{filename}` ili `iroh`). | Preporučuje i boduje **isključivo izvođače** (`artist_id`). |

### Arhitektura spojenog sustava (Two-Stage Song Recommender)

Da bismo od preporuka bendova došli do preporuka **pjesama** koje korisnici ocjenjuju i time kolektivno podešavaju model, sustav spajamo u **dvoslojni cjevovod (Two-Stage Pipeline)**:

```mermaid
flowchart TD
    subgraph Offline["1. Priprema kataloga (dislib scrapers & ml-pipeline)"]
        Local["Lokalni audio + MusicBrainz + Discogs + Last.fm"] --> Reconcile["reconcile_metadata.py<br/>(kanonski tagovi, aliasi, split izdanja)"]
        LocalAudio["Essentia / Librosa<br/>(services/ml-pipeline)"] --> FAISS["FAISS indeks pjesama<br/>+ audio klasteri"]
        Reconcile --> PG[("PostgreSQL 16<br/>(Baza.md + schema.sql)")]
        FAISS --> PG
    end

    subgraph Stage1["2. Faza 1: Generiranje kandidata i kolektivni reranking (bendovi)"]
        PG -->|"Pri pokretanju: artists + context_edges"| SR["RatingService (scene_ratings)<br/>--workers 1, in-memory model"]
        CandGen["Generator kandidata za korisnika u1<br/>(graph, tags, audio->artist, lastfm)"] -->|"source_lists"| SR
        SR -->|"Top K bendova + score + predicted_stars + impression_id + reason"| Stage2
    end

    subgraph Stage2["3. Faza 2: Odabir konkretne pjesme (dislib)"]
        Stage2["Track/Song Selector<br/>(FAISS audio sličnost + nepreslušane pjesme + popularnost)"]
        FAISS --> Stage2
        PG -->|"Listen / Song / Track / lokalna dostupnost"| Stage2
        Stage2 -->|"Preporučene pjesme + artist impression_id"| UI["Svelte 5 + Tauri klijent<br/>(audio stream / iroh P2P)"]
    end

    subgraph Feedback["4. Kolektivna povratna sprega"]
        UI -->|"Ocjena 1-5★ + wrong_scene + impression_id"| Agg["Agregacija ocjena pjesama po bendu<br/>(PostgreSQL song_rating)"]
        Agg -->|"service.rate(user_id, artist_id, stars, impression_id, wrong_scene)"| SR
        UI -->|"Skip / Listen / Wishlist"| PG
    end
```

---

## 2. Temeljna pravila i ograničenja koja morate poštovati

Prije pisanja koda potrebno je ugraditi **pet čvrstih pravila** iz `scene_ratings` u dizajn `dislib` backenda:

1. **`artist_id` mora biti integer zapisan kao string:**
   Kad koristite `PgRatingStore` (PostgreSQL produkcijsko spremište), tablice iz `scene_ratings/schema.sql` referenciraju `artist.id`. Zato `ArtistMeta.artist_id` **mora** biti primarni ključ iz vaše Postgres tablice `artist` pretvoren u string (npr. `"9231"`), a ne `"dropdead"` ili MBID UUID. Isti taj string mora biti i u `context_edges` i u `source_lists`.
2. **Točno jedan proces servisa po bazi (`--workers 1`):**
   `RatingService` cijeli model (graf ukusa, vektore bendova i težine rankera) drži u radnoj memoriji. Ako pokrenete `uvicorn --workers 4`, imat ćete četiri odvojena modela koja ne dijele naučena ažuriranja.
3. **Katalog `artists` je fiksan dok `RatingService` radi:**
   Kad korisnik u `dislib` uveze novu mapu s bendom koji prije nije postojao u katalogu, `RatingService` neće prepoznati novi `artist_id` (bacit će `KeyError` pri ocjenjivanju i ignorirati ga u `source_lists`) sve dok se ne stvori nova instanca `RatingService` s ažuriranim popisom `artists` (npr. kontrolirani reload/restart). Sve ocjene u Postgresu ostaju sačuvane.
4. **Sinkroni `scene_ratings` vs. asinkroni `services/api`:**
   `services/api` koristi `SQLAlchemy` async + `asyncpg`, dok `scene_ratings` koristi sinkroni `PgRatingStore` (`psycopg 3`) i sinkrone NumPy/SciPy operacije. Sve pozive prema `RatingService` unutar FastAPI `async def` ruta treba prebaciti u threadpool (`run_in_threadpool`) uz `threading.RLock()` i postaviti `RatingConfig(refresh_inline=False)` kako periodično osvježavanje modela (svakih 50 ocjena) ne bi blokiralo HTTP zahtjeve.
5. **Zamka s `add_library()` kod preporuke pjesama:**
   `scene_ratings` **nikada ne preporučuje natrag** bendove koje ste za korisnika upisali putem `service.add_library(user_id, artist_ids)`.
   *Posljedica za music library app:* ako korisnik u lokalnoj mapi ima samo 2 pjesme benda *Discharge*, a vi stavite `"9231"` (*Discharge*) u `add_library`, `service.recommend()` mu više nikada neće preporučiti *Discharge* (ni ostalih 40 pjesama tog benda koje nije čuo!). Rješenje za to detaljno je razrađeno u **Poglavlju 5**.

---

## 3. Spajanje podataka: Kako iz `dislib` napuniti 4 ulaza za `scene_ratings`

### Ulaz 1: `artists` (`list[ArtistMeta]`)

Izvori u `dislib`:
- Tablice iz [`Baza.md`](Baza.md): `Artist`, `TagWeighted`, `Tag`, `Scene`, `Area`, `Label`, `Stats`.
- Normalizirani izlazi iz `services/ml-pipeline/src/ml_pipeline/reconcile_metadata.py` (`<band>_reconciled.json` i `<band>_tag_aliases.json`).
- Audio klasteri iz `services/ml-pipeline` (npr. *k-means* nad Essentia/Librosa embeddingima svih pjesama tog izvođača).

#### Primjer sirovih podataka u `dislib` (iz `dropdead_reconciled.json` i `Baza.md`):
Pretpostavimo da u PostgreSQL tablici `artist` imamo izvođača **Dropdead** s `id = 412`:
- `tags` iz `reconcile_metadata.py`: `[{"name": "Crust Punk", "weight": 100}, {"name": "Powerviolence", "weight": 88}, {"name": "Hardcore Punk", "weight": 50}]` (podsjetnik: Last.fm daje težinu `0–100`, a MusicBrainz i Discogs dobivaju zadanu vrijednost `50`).
- `scenes` iz `Baza.md` (`Scene`): `id = 7` ("East Coast Powerviolence / 90s HC").
- `area` / `country`: `iso_code = "US"`.
- `active` u `Baza.md`: `[(1991, null)]`.
- `labels` preko `Album.labels`: `"Armageddon Label"`, `"Crust War"`.
- `stats` (`lastfm`): `listeners = 54200`.
- Audio analiza pjesama tog benda u `ml-pipeline`: 75% pjesama upada u `cluster-04` (brzi ekstremni hardcore/powerviolence), 25% u `cluster-11`.

#### Kako to mapirati u `ArtistMeta`:

> **Važna napomena za `era` i `tags`:**
> - Polje `era` u `scene_ratings` koristi **točno podudaranje stringova**! Nikad nemojte stavljati točnu godinu osnutka (`"1991"`) jer se onda bend iz `1991` neće spojiti s bendom iz `1992`. Umjesto toga mapirajte početak/vrhunac aktivnosti u standardne epohe (npr. `"1977-84"`, `"1985-92"`, `"1993-00"`, `"2001-10"`, `"2011+"`).
> - Polje `tags` koristi jedan **kontrolirani rječnik** s pozitivnim težinama. Iskoristite rječnik aliasa koji generira `reconcile_metadata.py` (`_tag_aliases.json`) i normalizirajte težine s raspona `0–100` na `(0.0, 1.0]` dijeljenjem sa `100.0`.

```python
from scene_ratings import ArtistMeta

def map_era(active_periods: list[tuple[int | None, int | None]]) -> str | None:
    """Pretvara raspone godina iz Baza.md u diskretne epohe za točno podudaranje."""
    years = [start for start, _ in active_periods if start is not None]
    if not years:
        return None
    start_year = min(years)
    if start_year <= 1984:
        return "1977-84"
    if start_year <= 1992:
        return "1985-92"
    if start_year <= 2000:
        return "1993-00"
    if start_year <= 2010:
        return "2001-10"
    return "2011+"

def build_artist_meta(db_artist, tag_aliases: dict[str, str], audio_clusters: dict[str, float]) -> ArtistMeta:
    # 1. Tagovi iz Baza.md (0-100) -> kanonski oblik u (0, 1]
    tags: dict[str, float] = {}
    for tw in db_artist.tags:
        canonical = tag_aliases.get(tw.tag.name.casefold(), tw.tag.name.casefold())
        weight = max(tags.get(canonical, 0.0), tw.weight / 100.0)
        if weight > 0:
            tags[canonical] = round(weight, 4)

    # 2. Scene iz ručno kurirane tablice Scene u Baza.md (najjači signal!)
    scenes = [f"scene:{s.id}" for s in db_artist.scenes]

    # 3. Izdavačke kuće s albuma tog izvođača
    labels = sorted({f"label:{lbl.id}" for album in db_artist.albums for lbl in album.labels})

    # 4. Zvukovni klasteri iz services/ml-pipeline
    extra = {f"audio:{cid}": round(share, 3) for cid, share in audio_clusters.items() if share > 0}

    # 5. Popularnost s Last.fm-a
    lfm_listeners = next(
        (s.listeners for s in db_artist.stats if s.provider == "lastfm" and s.listeners),
        0,
    )

    return ArtistMeta(
        artist_id=str(db_artist.id),  # npr. "412"
        name=db_artist.name,          # "Dropdead"
        tags=tags,                    # {"crust punk": 1.0, "powerviolence": 0.88, "hardcore punk": 0.5}
        scenes=scenes,                # ["scene:7"]
        era=map_era([(p.start_year, p.end_year) for p in db_artist.active]),  # "1985-92"
        country=db_artist.country.iso_code if db_artist.country else None,    # "US"
        labels=labels,                # ["label:19", "label:84"]
        extra=extra,                  # {"audio:cluster-04": 0.75, "audio:cluster-11": 0.25}
        listeners=lfm_listeners,      # 54200
    )
```

---

### Ulaz 2: `context_edges` (`list[tuple[str, str, float]]`)

`context_edges` spaja dva benda u grafu čim dijele isti `context_key`. Upravo ovdje `Baza.md` i `reconcile_metadata.py` daju ogromnu prednost projektu `dislib` jer već modelirate članove bendova, split izdanja, producente, gradove i izdavače:

| Izvor u `dislib` (`Baza.md` / `reconcile_metadata.py`) | Primjer `context_key` | Preporučena težina | Zašto je koristan |
| :--- | :--- | :---: | :--- |
| `ArtistMembership` (zajednički članovi/osobe) | `"member:person-105"` | `1.8` | U punk/crust/metal scenama članovi sviraju u 3–5 bendova; najsnažniji stvarni link. |
| Split izdanja (`Album` s više `ArtistCredit` ili `_split_collaborators`) | `"split:album-882"` | `1.5` | Dva benda na istom split 7" ili LP-u gotovo su uvijek u izravnoj sceni. |
| Izdavačka kuća (`Album.labels` -> `Label`) | `"label:19"` | `1.5` | Mali DIY izdavači definiraju zvuk (npr. *Clay*, *Crass Records*, *Slap A Ham*). |
| Mjesto + razdoblje (`Area` grad/regija + `era`) | `"place-era:US-RI:1985-92"` | `1.0` | Lokalna gradska scena u istom razdoblju (npr. Providence, RI krajem 80-ih/početkom 90-ih). |
| Zasluge (`Credit` s `role` = `producer` / `engineer` / `artwork`) | `"credit:producer:person-33"` | `0.8` | Isti tonac/studio često daje prepoznatljiv zvuk različitim bendovima. |

#### Primjer generiranja `context_edges` iz PostgreSQL-a:

```python
def build_context_edges(artists, albums, memberships, credits) -> list[tuple[str, str, float]]:
    edges: list[tuple[str, str, float]] = []

    for a in artists:
        aid = str(a.id)
        era = map_era([(p.start_year, p.end_year) for p in a.active])
        area_code = a.area.iso_code if a.area and a.area.iso_code else None
        if area_code and era:
            edges.append((aid, f"place-era:{area_code}:{era}", 1.0))

    for alb in albums:
        album_artist_ids = {str(ac.artist_id) for ac in alb.artists}
        # Izdavačke kuće
        for lbl in alb.labels:
            for aid in album_artist_ids:
                edges.append((aid, f"label:{lbl.id}", 1.5))

        # Split izdanje ili suradnja (ako na albumu sudjeluje 2+ izvođača, a nije velika kompilacija)
        if 2 <= len(album_artist_ids) <= 4 and "compilation" not in alb.secondary_types:
            for aid in album_artist_ids:
                edges.append((aid, f"split:{alb.id}", 1.5))

    for m in memberships:
        # m.group_id je bend, m.member_id je član (osoba ili podgrupa)
        edges.append((str(m.group_id), f"member:{m.member_id}", 1.8))

    for c in credits:
        if c.role in ("producer", "engineer", "mixing") and c.person_id and c.album_id:
            for ac in c.album.artists:
                edges.append((str(ac.artist_id), f"studio:{c.person_id}", 0.8))

    return edges
```

---

### Ulaz 3: `source_lists` (`dict[str, list[str]]`) — Kandidati za korisnika

Svaki put kad korisnik zatraži preporuku, `dislib` mora složiti `source_lists`. **Dopušteni ključevi su isključivo:**
`"graph"`, `"tags"`, `"audio"`, `"lastfm"`, `"listenbrainz"`.

Svaki ključ je neobavezan (ako nemate npr. `listenbrainz`, jednostavno ga izostavite). Svaka lista sadrži `artist_id` stringove poredane **od najboljeg prema slabijem** (do ~100 po izvoru).

#### Kako `dislib` generira svaki izvor za korisnika `u1`:

1. **`"graph"` (graf scena, članova i izdavača iz `Baza.md`):**
   Uzmemo bendove koje je korisnik `u1` najviše slušao (`Listen` u zadnjih 90 dana) ili pozitivno ocijenio. Prošetamo 1–2 skoka po `ArtistRelation`, `ArtistMembership`, zajedničkim `Scene` i `Label` vezama u PostgreSQL-u te sortiramo po zbroju težina veza.
   *Primjer:* korisnik voli *Dropdead* (`"412"`) $\rightarrow$ graf vraća `["9231", "774", "5120", ...]` (*Discharge*, *Siege*, *Crossed Out*).

2. **`"tags"` (kosinusna sličnost tagova):**
   Iz korisnikovih `Listen` zapisa izračunamo njegov profil težina tagova (npr. `{"crust punk": 0.9, "d-beat": 0.7, "grindcore": 0.4}`) i napravimo kosinusnu sličnost s `Artist.tags` (normaliziranim preko `tag_aliases`).

3. **`"audio"` (FAISS + Essentia/Librosa / Two-Tower u `services/ml-pipeline`):**
   Izračunamo prosječni audio embedding (ili zadnjih 5 odslušanih pjesama) korisnika `u1` te upitamo **FAISS indeks** za top 300 najsličnijih **pjesama** u katalogu. Zatim te pjesme grupiramo po njihovom `artist_id` (uzimajući maksimalnu ili top-3 prosječnu sličnost pjesama tog benda) i tako dobijemo rangiran popis `artist_id`-eva za `"audio"`.
   *Ovdje leži magija:* `"audio"` kandidati dolaze izravno iz zvuka lokalnih datoteka (`essentia` / `librosa`), pa sustav može predložiti bend čak i ako uopće nema dobre tagove na Last.fm-u!

4. **`"lastfm"` (vanjska sličnost iz `lastfm_client.py`):**
   Iz već dohvaćenih `similar_artists` (spremljenih u `ArtistRelation` gdje je `type == "similar"` i `source == "lastfm"`) agregiramo `match` ocjene (0–1) za sve slične izvođače u odnosu na korisnikove omiljene bendove.

```python
def build_source_lists(user_id: str, db, faiss_index) -> dict[str, list[str]]:
    seed_artists = db.get_user_top_artists(user_id, limit=15)
    seed_tracks = db.get_user_recent_liked_tracks(user_id, limit=20)

    return {
        "graph":  db.query_graph_neighbors(seed_artists, limit=100),      # ["3011", "774", ...]
        "tags":   db.query_tag_cosine_artists(user_id, limit=100),        # ["774", "5120", ...]
        "audio":  faiss_index.top_artists_by_audio(seed_tracks, limit=100),
        "lastfm": db.query_lastfm_similar_artists(seed_artists, limit=100),
        # "listenbrainz" izostavljamo dok ga ne implementiramo
    }
```

---

### Ulaz 4: Početno punjenje iz `Onboarding.md`

U [`Onboarding.md`](Onboarding.md) korisnik pri prvom ulasku povezuje **Discogs kolekciju**, **Last.fm povijest**, **lokalne mape** i (planirano) **RYM / AOTY**. Evo kako to izravno inicijalizira `scene_ratings`:

1. **Eksplicitne ocjene (npr. budući RYM / AOTY uvoz ili postojeće ocjene u `dislib`):**
   ```python
   from scene_ratings import Rating

   # Pretpostavimo RYM ljestvicu 0.5-5.0 zaokruženu na 1-5 za scene_ratings
   service.import_ratings([
       Rating(user_id="42", artist_id="412", stars=5, created_at=1700000000.0),
       Rating(user_id="42", artist_id="774", stars=4, created_at=1700000500.0),
   ])
   ```
2. **Implicitni signali iz `Listen` (Last.fm povijest):**
   Nemojte svako pojedinačno slušanje pretvarati u `5★`, ali ako je korisnik nekog izvođača poslušao npr. 50+ puta (top 10% njegove povijesti), možete mu pri onboardingu uvesti početnu ocjenu `4★` ili ga tretirati kao početni seed za `source_lists`, a prave ocjene ostaviti za eksplicitnu povratnu spregu.
3. **Lokalna glazbena mapa i Discogs kolekcija (`add_library`):**
   Ovdje trebate paziti na pravilo iz `Algoritam za preporucivanje.md` (vidi sljedeće poglavlje!).

---

## 4. Od preporuke BENDA do preporuke PJESME (i natrag u kolektivno učenje)

Ovo je srž vašeg zahtjeva: **korisnik u aplikaciji želi dobivati prijedloge pjesama, slušati ih, ocjenjivati ih i time kolektivno podešavati algoritam.**

### Problem A: `scene_ratings` vraća bendove, a vi trebate pjesme

Poziv `recs = service.recommend("42", source_lists, k=20, max_per_scene=3)` vraća ovakvu strukturu:

```json
[
  {
    "artist_id": "9231",
    "name": "Discharge",
    "score": 1.842,
    "predicted_stars": 4.6,
    "impression_id": "imp_8f3a91c2",
    "reason": "Because you rated Dropdead 5★"
  },
  {
    "artist_id": "774",
    "name": "Siege",
    "score": 1.615,
    "predicted_stars": 4.3,
    "impression_id": "imp_4b120e99",
    "reason": "Shared scene: East Coast Powerviolence"
  }
]
```

Sada `dislib` u **Fazi 2 (Song Selector)** za svakog preporučenog izvođača odabire **1 do 2 konkretne pjesme** koje korisnik još nije čuo (nisu u `Listen` za tog korisnika ili nisu slušane u zadnjih 60 dana):

#### Kako `dislib` bira najbolju pjesmu za izvođača `"9231"` (*Discharge*)?
Koristite hijerarhiju signala dostupnih u `dislib`:
1. **Ako postoje audio embeddingi i FAISS indeks (`ml-pipeline`):**
   Izračunamo vektor trenutnog ukusa korisnika (npr. sredina embeddinga njegovih nedavnih 5★ pjesama ili trenutno aktivne playliste/raspoloženja). Između svih pjesama benda `"9231"` koje korisnik nije nedavno slušao, biramo pjesmu s **najvećom kosinusnom sličnošću** u FAISS-u.
   *Prednost:* korisnik ne dobije nasumičnu intro/noise snimku s albuma, nego pjesmu koja zvuči najbliže onome što voli.
2. **Ako audio embedding još nije izračunat (npr. meta-katalog bez lokalnog audija):**
   Biramo pjesmu benda prema kombinaciji:
   - poklapanja `Song.tags` s korisnikovim tagovima,
   - `Stats.playcount` / kolektivnih `Listen` zapisa i prosječne ocjene te pjesme u `dislib` zajednici (`song_rating`),
   - prednosti pjesmama koje su **dostupne za reprodukciju** (postoji datoteka u `data/audio` za `GET /audio/{filename}` ili online `iroh` P2P peer).

#### Primjer odgovora vašeg proširenog `/recommendations` endpointa za Svelte 5 klijent:

```json
{
  "user_id": "42",
  "items": [
    {
      "song_id": 18402,
      "song_title": "Hear Nothing See Nothing Say Nothing",
      "album_id": 3104,
      "album_title": "Hear Nothing See Nothing Say Nothing",
      "duration_ms": 92000,
      "stream_url": "/audio/discharge_01_hear_nothing.flac",
      "artist_id": "9231",
      "artist_name": "Discharge",
      "score": 1.842,
      "predicted_stars": 4.6,
      "impression_id": "imp_8f3a91c2",
      "reason": "Because you rated Dropdead 5★ · Zvukovno slično pjesmi 'State of Fear'"
    }
  ]
}
```

Primijetite kako je **`impression_id` (`"imp_8f3a91c2"`)** iz `scene_ratings` zalijepljen na objekt pjesme koji stiže u Svelte klijent!

---

### Problem B: Korisnik ocjenjuje PJESMU, a `scene_ratings` prima ocjenu BENDA

Što se događa kad korisnik ocijeni pjesmu `"Hear Nothing See Nothing Say Nothing"` s `5★`, a sutra drugu pjesmu istog benda (*Discharge*) s `2★`?

U `scene_ratings` vrijedi pravilo:
> *"Nova ocjena istog benda zamjenjuje staru pri bodovanju. Stara ostaje u povijesti."*

Ako biste svaku ocjenu pjesme sirovo proslijedili u `service.rate(...)`, ta druga ocjena (`2★`) potpuno bi pregazila prethodnih `5★`, što nije pošteno prema bendu.

**Rješenje — agregacijski sloj `song_rating` u PostgreSQL-u:**

1. U PostgreSQL bazi (uz tablice iz `Baza.md`) dodate tablicu `song_rating`:
   - `(user_id, song_id, artist_id, stars, wrong_scene, impression_id, created_at)`
2. Kad korisnik u aplikaciji ocijeni pjesmu (ili klikne `"Kriva scena"`):
   - Backend najprije zapiše ocjenu za konkretnu **pjesmu** u `song_rating`.
   - Zatim izračuna **agregiranu ocjenu korisnika za taj bend** iz svih njegovih ocijenjenih pjesama tog benda (npr. prosjek zaokružen na najbliži cijeli broj `1–5`, pri čemu novije ocjene mogu imati blago veću težinu; `wrong_scene=True` ako je većina ili zadnja preporučena pjesma označena kao pogrešna scena).
   - Tu agregiranu ocjenu šalje u `scene_ratings`:
     ```python
     # 1. Spremi ocjenu pjesme u PostgreSQL (song_rating)
     await save_song_rating(session, user_id, song_id, artist_id, stars, wrong_scene, impression_id)

     # 2. Izračunaj agregiranu ocjenu benda za tog korisnika
     agg_stars, agg_wrong_scene = await compute_user_artist_aggregate(session, user_id, artist_id)

     # 3. Ažuriraj kolektivni scene_ratings model (uz prosijeđeni impression_id!)
     res = await run_in_threadpool(
         recommender.rate_locked,
         user_id=str(user_id),
         artist_id=str(artist_id),
         stars=agg_stars,
         impression_id=impression_id,
         wrong_scene=agg_wrong_scene,
     )
     ```
3. **Što je s `impression_id` kod ponovne ocjene istog benda?**
   `scene_ratings` provjerava pripada li `impression_id` tom korisniku za taj bend (inače baca `ValueError`).
   - Ako je korisnik upravo dobio preporuku benda putem `recommend()` i ocjenjuje prvu preporučenu pjesmu tog benda, proslijedite `impression_id`! Time **zajednički ranker uči** iz tog prikaza.
   - Ako korisnik samostalno u knjižnici (izvan ekrana preporuka) ocijeni pjesmu benda koji nije preporučen preko `recommend()`, pošaljite `impression_id=None`. `scene_ratings` će i dalje naučiti profil ukusa i graf ukusa, samo neće dirati težine zajedničkog rankera (što je potpuno ispravno!).

---

### Problem C: Zamka s `add_library()` ("Nikad se ne preporučuju natrag")

U `Algoritam za preporucivanje.md` piše:
> *"Posjedovani bendovi računaju se kao slaba 'simpatija' (pola jačine simpatije uz pouzdanost 0,3). Nikad se ne preporučuju natrag tom slušatelju."*

Ako korisnik u svojoj lokalnoj mapi ima **1 pjesmu** nekog benda (npr. s neke kompilacije) i vi taj bend pošaljete u `add_library()`, `service.recommend()` mu **nikada više neće preporučiti taj bend**, pa mu nećete moći preporučiti ni preostale pjesme tog benda!

**Kako to pametno riješiti u `dislib`?** Razdvojite preporuku u **dva režima (taba ili miksa)** u aplikaciji:

1. **Režim "Discover / Nova glazba" (pogonjen s `service.recommend()`):**
   - U `add_library(user_id, artist_ids)` upisujte samo one bendove koje korisnik **stvarno posjeduje u većoj mjeri** (npr. ima barem 1 cijeli album ili $\ge 5$ pjesama tog benda u lokalnoj knjižnici / Discogs kolekciji).
   - Tada `service.recommend()` savršeno radi za otkrivanje novih bendova i njihovih najprikladnijih pjesama, bez ponavljanja bendova koje korisnik već dobro poznaje.
2. **Režim "Iz tvoje kolekcije / Deep Cuts" (pogonjen s `service.predicted_stars()` + FAISS):**
   - Za bendove koji jesu u korisnikovoj biblioteci (i imaju nepreslušanih pjesama), pozovete:
     ```python
     owned_scores = service.predicted_stars(user_id, owned_artist_ids)
     ```
   - `scene_ratings` vam vraća očekivanu ocjenu `1.0–5.0` za posjedovane bendove (iskorištavajući kolektivni model i graf!), a vi iz njih putem FAISS-a / `Listen` povijesti izvučete neotkrivene pjesme s albuma koje korisnik već ima na disku.

---

## 5. Kako korisnici *kolektivno* podešavaju algoritam (na više razina)

U vašem opisu naglašeno je da **"korisnici kolektivno pridonose podešavanju algoritma"**. U kombinaciji `dislib` + `scene_ratings`, to kolektivno učenje događa se na **tri razine**:

### Razina 1: Automatsko kolektivno učenje modela (svaka ocjena)
Kad Korisnik A da `5★` pjesmi benda *Discharge* (nakon što je već ocijenio *Dropdead* s `5★`), a Korisnik B zatim ocijeni *Discharge* s `5★`:
- **Graf ukusa (`scene_ratings`):** stvara se jača veza između Korisnika A, Korisnika B i benda *Discharge* te susjeda u grafu.
- **Zajednički ranker (`scene_ratings`):** ako je *Discharge* bio visoko u `"audio"` i `"graph"` izvoru, a nisko u `"lastfm"`, težine rankera automatski uče kojem od 5 izvora (`graph`, `tags`, `audio`, `lastfm`, `listenbrainz`) zajednica najviše vjeruje!
- **Zajednički vektori bendova (`refresh_shared_model()` svakih 50 ocjena):** latentni faktori bendova se osvježavaju LSQR rješavačem, pa Korisnik C (koji nikad nije čuo za *Discharge*, ali voli *Dropdead*) odmah dobiva bolji poredak.

### Razina 2: Kolektivna korekcija šuma (`wrong_scene=True` i uređivanje kataloga)
- Kad korisnik na preporučenoj pjesmi klikne **"Ne pripada ovoj sceni / Pogrešna scena"** (`wrong_scene=True`):
  1. `scene_ratings` odmah spušta vrijednost te ocjene na najviše `-0.5` i rankeru daje negativan signal za taj kontekst.
  2. Istovremeno `dislib` bilježi taj događaj u tablicu `scene_flag (user_id, artist_id, scene_id, reason)`. Kad npr. $\ge 3$ pouzdana korisnika označe da bend ne pripada toj sceni, pri sljedećem noćnom osvježavanju kataloga taj se tag/scena može ukloniti ili poslati na pregled zajednici (pazeći na `Meta.locked_fields` iz [`Baza.md`](Baza.md)).

### Razina 3: Kolektivno obogaćivanje grafa scena i pjesama
Budući da MusicBrainz, Discogs i Last.fm **nemaju pojam lokalnih/povijesnih scena** (napomena u `Baza.md` linija 327), korisnici u `dislib` mogu:
- Dodavati i uređivati `Scene` entitete (npr. *"Ex-Yu Crust / DIY 90s"*, *"Swedish D-Beat"*), spajati bendove u scene i potvrđivati nesigurna uparivanja (`MatchCandidate` iz `Onboarding.md`).
- Svaki takav kurirani podatak ulazi u `ArtistMeta.scenes` i `context_edges` pri sljedećem pokretanju/osvježavanju `RatingService`-a, čime cijela zajednica dobiva preciznije preporuke čak i za bendove s 0 ocjena.

---

## 6. Tehnička integracija u `dislib` monorepo i `compose.yaml`

Trenutno `dislib` koristi:
- `services/api` (FastAPI + async SQLAlchemy + `asyncpg`)
- `postgres` (`postgres:16-alpine`)
- `tailscale` (sidecar s `network_mode: service:tailscale`)
- Root `uv` workspace u `pyproject.toml`.

### Gdje smjestiti `scene_ratings`?

Najčišći način u `uv` workspaceu:
1. Dodajte paket `scene_ratings` u workspace (npr. kao `packages/scene_ratings` ili lokalna ovisnost u `services/api/pyproject.toml`), zajedno s `psycopg[binary]>=3.1`, `numpy`, `scipy`.
2. U `services/api/Dockerfile` i dalje radi `uv sync --frozen --no-dev --package api`, bez potrebe za povlačenjem teških ML biblioteka poput `torch` ili `essentia` u API kontejner (one ostaju u `services/ml-pipeline` koji periodično puni FAISS indeks i `data/processed/`).

> **Napomena za skaliranje (Opcija A vs Opcija B):**
> - **Opcija A (Jedan kontejner `api` s `--workers 1`):** najjednostavnije za razvoj i kućni/Tailscale server. `FastAPI` u jednom procesu drži i audio streaming (`/audio/{filename}`) i `RatingService`. Kako `FileResponse` i `asyncpg` rade asinkrono, jedan uvicorn worker bez problema opslužuje desetke istovremenih korisnika dok god se `RatingService` poziva preko `run_in_threadpool` uz `refresh_inline=False`.
> - **Opcija B (Odvojeni `recommender` servis u `compose.yaml`):** ako u budućnosti trebate više workera za API/audio streaming, `services/api` može imati `--workers 4`, a poseban kontejner `recommender` (s `--workers 1`) izlaže `scene_ratings` preko unutarnje Docker mreže.

### Potrebne izmjene u bazi podataka (PostgreSQL 16)

Isti `postgres` kontejner iz `compose.yaml` čuvat će oba skupa tablica:
1. Tablice iz `Baza.md` (`artist`, `album`, `song`, `track`, `scene`, `tag`, `label`, `area`, `user`, `listen`, `wishlist_item`, plus nova `song_rating`).
2. Tablice iz `scene_ratings` (`psql -f schema.sql` — pokreće se jednom pri inicijalizaciji baze ili kroz migraciju).

U `.env` / `services/api/src/api/config.py` imate `database_url = "postgresql+asyncpg://..."`. Za `PgRatingStore` treba vam isti DSN **bez** `+asyncpg` prefiksa:

```python
# services/api/src/api/config.py (proširenje)
@property
def sync_database_url(self) -> str:
    return self.database_url.replace("postgresql+asyncpg://", "postgresql://")
```

### Primjer implementacije modula `services/api/src/api/recommender.py`

Ovaj modul omata `RatingService` tako da bude siguran za rad unutar asinkronog FastAPI-ja (lock + threadpool + konfiguracija za `dislib`):

```python
from __future__ import annotations

import threading
from pathlib import Path
from scene_ratings import ArtistMeta, RatingConfig, RatingService
from scene_ratings.pg_store import PgRatingStore


class DislibRecommender:
    """Thread-safe omotač oko jednog in-memory RatingService procesa."""

    def __init__(
        self,
        pg_dsn: str,
        artists: list[ArtistMeta],
        context_edges: list[tuple[str, str, float]],
    ) -> None:
        self._lock = threading.RLock()
        self.store = PgRatingStore(pg_dsn)
        self.cfg = RatingConfig(
            retrain_every=50,
            refresh_inline=False,     # Nikad ne blokiraj korisnikov POST /ratings zahtjev!
            identity_share=0.25,      # Za underground scene: 0.25 daje veću snagu sceni i tagovima
            volume_cap=200,
            new_account_trust=0.5,
            trust_after_days=30,
            max_ratings_per_day=300,
            half_life_days=365,
            library_value=0.5,
            library_weight=0.3,
        )
        self.service = RatingService(artists, context_edges, self.store, cfg=self.cfg)

    def recommend(
        self,
        user_id: str,
        source_lists: dict[str, list[str]],
        k: int = 20,
        max_per_scene: int = 3,
    ) -> list[dict]:
        with self._lock:
            return self.service.recommend(
                user_id,
                source_lists,
                k=k,
                max_per_scene=max_per_scene,
            )

    def rate(
        self,
        user_id: str,
        artist_id: str,
        stars: int,
        impression_id: str | None = None,
        wrong_scene: bool = False,
    ) -> dict:
        with self._lock:
            return self.service.rate(
                user_id,
                artist_id,
                stars,
                impression_id=impression_id,
                wrong_scene=wrong_scene,
            )

    def refresh_if_due(self) -> bool:
        with self._lock:
            if self.service.refresh_due:
                self.service.refresh_shared_model()
                return True
            return False

    def nightly_rebuild(self) -> None:
        with self._lock:
            self.service.rebuild()

    def reload_catalog(
        self,
        artists: list[ArtistMeta],
        context_edges: list[tuple[str, str, float]],
    ) -> None:
        """Sigurna zamjena kataloga u memoriji nakon importa novih bendova."""
        new_service = RatingService(artists, context_edges, self.store, cfg=self.cfg)
        with self._lock:
            self.service = new_service
```

### Povezivanje s `lifespan` i pozadinskim osvježavanjem u `services/api/src/api/main.py`

U postojećem `main.py` već koristite `lifespan` za zatvaranje DB poola. Ovdje dodajete:
1. Učitavanje `artists` i `context_edges` iz PostgreSQL-a pri dizanju aplikacije.
2. Lagani `asyncio` pozadinski zadatak koji svakih nekoliko sekundi provjeri `refresh_if_due()` (jer smo postavili `refresh_inline=False`) i noćni zadatak za `nightly_rebuild()`.

```python
import asyncio
from contextlib import asynccontextmanager
from fastapi import Depends, FastAPI, HTTPException, Query
from fastapi.concurrency import run_in_threadpool
from pydantic import BaseModel, Field

# ... postojeći importi iz api/database.py i api/config.py ...

async def background_refresh_loop(recommender: DislibRecommender) -> None:
    while True:
        await asyncio.sleep(5)
        await run_in_threadpool(recommender.refresh_if_due)

@asynccontextmanager
async def lifespan(app: FastAPI):
    settings = get_settings()
    artists, context_edges = await load_catalog_from_pg(async_session_maker)
    app.state.recommender = DislibRecommender(settings.sync_database_url, artists, context_edges)
    refresh_task = asyncio.create_task(background_refresh_loop(app.state.recommender))
    try:
        yield
    finally:
        refresh_task.cancel()
        await engine.dispose()
```

### Primjer FastAPI ruta za preporuke pjesama i ocjenjivanje

> **Sigurnost:** `user_id` **uvijek** čitajte iz autentificirane sesije / tokena (npr. `Depends(get_current_user)`), nikada iz tijela JSON zahtjeva!

```python
class SongRatingIn(BaseModel):
    song_id: int
    artist_id: str
    stars: int = Field(ge=1, le=5)
    impression_id: str | None = None
    wrong_scene: bool = False


@app.get("/recommendations")
async def get_song_recommendations(
    k: int = Query(20, ge=1, le=50),
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    recommender: DislibRecommender = app.state.recommender

    # 1. Izgradnja 4 izvora kandidata iz baze i FAISS indeksa
    source_lists = await build_source_lists_async(session, user.id, app.state.faiss_index)

    # 2. Faza 1: scene_ratings rangira izvođače (u threadpoolu)
    artist_recs = await run_in_threadpool(
        recommender.recommend,
        str(user.id),
        source_lists,
        k=k,
        max_per_scene=3,
    )

    # 3. Faza 2: Odabir najboljih nepreslušanih pjesama za svaki preporučeni bend
    song_items = await select_songs_for_recommended_artists(
        session=session,
        user_id=user.id,
        artist_recs=artist_recs,
        faiss_index=app.state.faiss_index,
    )

    return {"user_id": user.id, "items": song_items}


@app.post("/ratings")
async def rate_recommended_song(
    payload: SongRatingIn,
    user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session),
):
    recommender: DislibRecommender = app.state.recommender

    # 1. Zapiši ocjenu konkretne pjesme u PostgreSQL (tablica song_rating)
    await upsert_song_rating(
        session=session,
        user_id=user.id,
        song_id=payload.song_id,
        artist_id=int(payload.artist_id),
        stars=payload.stars,
        wrong_scene=payload.wrong_scene,
        impression_id=payload.impression_id,
    )

    # 2. Ako je označena pogrešna scena, zabilježi i za kolektivnu moderaciju kataloga
    if payload.wrong_scene:
        await record_scene_flag(session, user.id, int(payload.artist_id))

    # 3. Izračunaj agregiranu ocjenu korisnika za taj bend
    agg_stars, agg_wrong_scene = await compute_user_artist_aggregate(
        session, user.id, int(payload.artist_id)
    )
    await session.commit()

    # 4. Proslijedi u scene_ratings (odmah ažurira graf ukusa, korisnika i ranker)
    try:
        result = await run_in_threadpool(
            recommender.rate,
            str(user.id),
            payload.artist_id,
            agg_stars,
            impression_id=payload.impression_id,
            wrong_scene=agg_wrong_scene,
        )
    except KeyError:
        raise HTTPException(status_code=404, detail="Artist not in active recommender catalog")
    except ValueError as exc:
        raise HTTPException(status_code=422, detail=str(exc))

    return {
        "song_id": payload.song_id,
        "artist_id": payload.artist_id,
        "aggregated_artist_stars": agg_stars,
        "scene_ratings": result,
    }
```

---

## 7. Primjer kompletnog toka (End-to-End scenarij s stvarnim podacima)

Da sve bude potpuno opipljivo, pratimo jednog korisnika **Anu (`user_id = "12"`)** i jednog novog korisnika **Marka (`user_id = "18"`)**:

### Korak 1: Ana uvozi lokalnu kolekciju (`Onboarding.md` + `scrapers`)
1. Ana u Tauri aplikaciji odabere mapu `~/Music` gdje ima albume bendova **Dropdead** (`artist_id="412"`) i **Nausea** (`artist_id="505"`).
2. `build_music_library.py` skenira datoteke $\rightarrow$ `fetch_all.py` dohvaća metapodatke s MusicBrainza, Discogsa i Last.fm-a $\rightarrow$ `reconcile_metadata.py` ujednačava tagove (`"crust-punk"` i `"Crust Punk"` postaju kanonski `"crust punk"`).
3. `ml-pipeline` vadi audio značajke pomoću `essentia` / `librosa` i sprema vektore svake pjesme u FAISS indeks.
4. Backend poziva `service.add_library("12", ["412", "505"])`.

### Korak 2: Ana traži preporuku pjesama (`GET /recommendations`)
1. `dislib` gradi `source_lists` za Anu:
   - `"graph"`: `["9231", "774", "810"]` (*Discharge*, *Siege*, *Doom* — povezani preko scene `"scene:7"` i labela)
   - `"audio"`: `["774", "6102", "9231"]` (*Siege*, *Noothgrush*, *Discharge* — najbliži u FAISS-u njezinim pjesmama benda *Dropdead*)
   - `"tags"`: `["810", "9231"]` (*Doom*, *Discharge*)
   - `"lastfm"`: `["810", "3011"]`
2. `service.recommend("12", source_lists, k=10, max_per_scene=2)` preslaguje kandidate i vraća na 1. mjestu `"774"` (*Siege*) s `impression_id: "imp_99a1"` i `reason: "In your audio & graph candidates · Scene: East Coast Powerviolence"`.
3. Faza 2 (`select_songs_for_recommended_artists`) provjerava Anin `Listen` (nikad nije slušala *Siege*) i u FAISS-u pronalazi pjesmu benda *Siege* najbližu njezinom zvuku: **"Conform"** (`song_id: 22910`).
4. Svelte 5 sučelje prikazuje karticu pjesme *"Siege — Conform"*, streama je preko `/audio/...` (ili `iroh` P2P) i prikazuje gumb za 1–5★ te **"Kriva scena"**.

### Korak 3: Ana ocjenjuje pjesmu (Kolektivni doprinos)
1. Ana sluša *"Conform"* i daje joj **`5★`**.
2. Svelte šalje `POST /ratings` s `{"song_id": 22910, "artist_id": "774", "stars": 5, "impression_id": "imp_99a1", "wrong_scene": false}`.
3. Backend zapisuje `5★` za pjesmu `22910` u `song_rating`, agregat za bend `"774"` iznosi `5`, pa poziva `recommender.rate("12", "774", 5, impression_id="imp_99a1")`.
4. **Što se odmah promijenilo?**
   - Anin profil sada ima jaku vezu s bendom *Siege* (`"774"`).
   - Ranker je vidio da je `"audio"` + `"graph"` pogodio `5★` (povećava se zajednička težina tih izvora!).
   - Nakon 50. ocjene u sustavu, pozadinski worker poziva `refresh_shared_model()`.

### Korak 4: Marko (`user_id = "18"`) dobiva bolju preporuku zahvaljujući Ani
1. Marko ima drugačiju lokalnu mapu, ali također voli *Dropdead* (`"412"`).
2. Kad Marko otvori preporuke, zajednički vektori bendova i zajedničke težine rankera (naučene iz Anine i ostalih ocjena) automatski podižu *Siege* (`"774"`) i srodne pjesme na vrh njegove liste, iako ih Marko nikad nije imao u lokalnoj kolekciji niti ih je Last.fm rangirao na prvo mjesto.
3. Ako Marko sluša pjesmu i označi je s `wrong_scene=True` (npr. zato što je neki bend greškom stavljen u krivu scenu), taj negativan signal odmah štiti i ostale korisnike od loših preporuka u toj sceni.

---

## 8. Povezivanje sa Svelte 5 + Tauri klijentom (`apps/web`)

U `apps/web/package.json` već imate `essentia.js`, `meyda`, `d3` i `plotly.js-dist-min`. Evo kako ih prirodno povezati s ovim cjevovodom:

1. **Prikaz objašnjenja i ocjenjivanja:**
   Svaka preporučena pjesma u Svelte komponenti (npr. `RecommendationCard.svelte`) čuva `impression_id` u stanju komponente i ima kontrole:
   - `1–5★` zvjezdice $\rightarrow$ `POST /ratings`
   - `Pogrešna scena` gumb $\rightarrow$ `POST /ratings` s `wrong_scene: true`
   - `+ Wishlist` $\rightarrow$ spremanje u `WishlistItem` (`Baza.md`)
   - Automatsko bilježenje slušanja (`Listen`) nakon npr. odslušanih > 50% pjesme.
2. **Interaktivna mapa scena (`d3` / `plotly.js-dist-min`):**
   Kombinacijom **UMAP** koordinata iz `services/ml-pipeline` (`umap-learn` nad FAISS embeddingima) i `predicted_stars` iz `service.predicted_stars(user_id, all_artist_ids)` možete u `apps/web` nacrtati interaktivnu 2D mapu gdje su pjesme/bendovi obojeni po tome koliko bi se korisniku svidjeli prema kolektivnom modelu.
3. **Klijentska analiza (`essentia.js` / `meyda`):**
   Kad korisnik dodaje lokalne datoteke u Tauri desktop aplikaciji (koje ne napuštaju računalo sukladno politici privatnosti u `Onboarding.md`), klijent može lokalno izvući audio deskriptore bez slanja samih MP3/FLAC datoteka na poslužitelj!

---

## 9. Kalibracija za glazbene kolekcije i provjera prije produkcije

Za sustav poput `dislib` (gdje korisnici često slušaju specifične ili nišne scene s dugim repom manje poznatih bendova), obratite pozornost na ove postavke u `RatingConfig`:

- **`identity_share` (zadano `0.3`):** Ako većina bendova u katalogu ima malo ocjena (npr. DIY crust/metal bendovi), spustite na `0.2–0.25` kako bi se novi bendovi brže oslanjali na svoju **scenu, tagove i izdavače**. Kad baza skupi tisuće ocjena po bendu, možete podići na `0.35–0.4`.
- **`new_account_trust=0.5`, `trust_after_days=30` & `volume_cap=200`:** Štiti kolektivni model od novih računa koji pokušavaju umjetno napumpati ocjene određenog benda.
- **`set_trust(user_id, 0)`:** Ako otkrijete spam račun u bazi, jednim pozivom uklanjate njegov utjecaj na kolektivni model bez brisanja podataka.
- **`max_per_scene=3`:** Koristite u `service.recommend(...)` kako jedna dominantna scena ne bi preplavila svih 20 preporučenih pjesama.

### Kontrolna lista za implementaciju u `dislib`

- [ ] U PostgreSQL-u pokrenuti `schema.sql` iz `scene_ratings` pored tablica iz `Baza.md` i nove tablice `song_rating`.
- [ ] Provjeriti ugovor spremišta pokretanjem `PG_TEST_DSN=postgresql://dislib:dislib@localhost:5432/dislib pytest tests/test_store_contract.py`.
- [ ] Osigurati da su svi `artist_id` u `ArtistMeta`, `context_edges` i `source_lists` isključivo `str(artist.id)` iz PostgreSQL-a.
- [ ] Koristiti kanonske tagove iz `reconcile_metadata.py` (`tag_aliases.json`) i stabilne ID-eve ručno kuriranih scena (`Scene`).
- [ ] Podesiti `RatingConfig(refresh_inline=False)` i pokrenuti `services/api` sa strogo **`--workers 1`** (plus noćni `rebuild()`).
- [ ] Implementirati agregaciju `song_rating` $\rightarrow$ ocjena benda i obavezno prosljeđivanje `impression_id` iz Svelte klijenta do `POST /ratings`.
- [ ] Razdvojiti `service.recommend()` (otkrivanje novih bendova + odabir pjesme) od `service.predicted_stars()` (preporuka nepreslušanih pjesama bendova koje korisnik već ima u `add_library`).
