
# Korištenje paketa scene_ratings

Kako sustavu dati podatke, kako ga pokrenuti i kako ga pozivati. Svi formati u nastavku preuzeti su iz koda u `scene_ratings/`.

## Što radi

Slušatelji ocjenjuju preporučene bendove ocjenama od 1 do 5 zvjezdica, a po želji mogu označiti "pogrešna scena". Svaka ocjena odmah mijenja preporuke tog slušatelja, ali i zajednički model iz kojeg se poslužuju svi ostali slušatelji: graf ukusa, vektore bendova i težine rankera. Ne postoji zasebno treniranje. Model se uči iz ocjena spremljenih u bazi.

Paket **ne** gradi katalog niti popise kandidata. To radi vaš glavni recommender (MusicBrainz, Last.fm, Discogs, graf scena, audio), a ovaj paket zatim preslaguje te kandidate na temelju ocjena svih korisnika.

## Instalacija i provjera

```
pip install -e .                  # treba numpy, scipy, pydantic
pip install -e ".[api]"           # dodaje fastapi i uvicorn
pip install -e ".[postgres]"      # dodaje psycopg 3
pytest && python demo.py
```

## Što mu morate dati

Četiri ulaza. Prva dva trebaju pri pokretanju servisa. Treći treba pri svakom zahtjevu za preporuke. Četvrti je neobavezan i služi samo za početno punjenje modela.

| # | Ulaz | Kada | Obavezno |
| --- | --- | --- | --- |
| 1 | `artists`: jedan `ArtistMeta` po bendu | Pri pokretanju | Da |
| 2 | `context_edges`: veze između bendova i zajedničkih stvari poput izdavačkih kuća | Pri pokretanju | Preporučeno |
| 3 | `source_lists`: rangirani popisi kandidata iz vašeg recommendera | Pri svakom pozivu `recommend()` | Preporučeno |
| 4 | Postojeće ocjene i biblioteke | Jednom, za početno punjenje | Neobavezno |

### 1. `artists`: popis objekata `ArtistMeta`

```python
from scene_ratings import ArtistMeta

ArtistMeta(
    artist_id="9231",                       # str, jedinstven, nikad se ne ponovno koristi
    name="Discharge",                       # prikazuje se u objašnjenjima; zadano je artist_id
    tags={"d-beat": 0.97, "uk82": 0.91, "hardcore punk": 0.47},
    scenes=["uk82"],                        # id-evi scena iz vaših ručno odabranih scena ili Leiden zajednica
    era="1977-84",                          # jedan string koji označava razdoblje
    country="GB",                           # jedan string, bilo koja dosljedna oznaka
    labels=["clay"],                        # id-evi ili nazivi izdavačkih kuća
    extra={"audio:cluster-17": 1.0},        # sve ostalo, kao "prefiks:vrijednost": težina
    listeners=250000,                       # popularnost, npr. broj slušatelja na Last.fm-u
)
```

| Polje | Format | Što upisati |
| --- | --- | --- |
| `artist_id` | `str` | Jedinstven. S Postgres spremištem mora biti cijeli broj zapisan kao string, npr. `"9231"`, jer tablice upućuju na `artist.id`. |
| `tags` | `dict[str, float]` | Pojmovi iz vašeg kontroliranog rječnika s pozitivnim težinama, npr. TF-IDF vrijednosti. Svugdje koristite isti pravopis. Nula i negativne težine se ignoriraju. |
| `scenes` | `list[str]` | Scene kojima bend pripada. Bend može imati više scena. Scene su najjači signal: ocjena se najbrže širi na bendove iz iste scene. |
| `era` | `str` ili `None` | Razdoblje koje sami definirate, koristi se kao točno podudaranje. |
| `country` | `str` ili `None` | Koristi se kao točno podudaranje. |
| `labels` | `list[str]` | Izdavačke kuće kod kojih je bend izdavao. |
| `extra` | `dict[str, float]` | Svaka druga zajednička osobina, npr. k-means audio klaster `"audio:cluster-17"`. |
| `listeners` | `int` | Koristi se samo kao blagi signal popularnosti. `0` ako nije poznato. |

Bendovi koji dijele scenu, oznaku, izdavačku kuću, razdoblje, državu ili klaster posuđuju snagu jedni od drugih. Bend bez ijednog od tih podataka ipak radi, ali uči samo iz vlastitih ocjena. Duplicirani `artist_id` izaziva grešku.

### 2. `context_edges`: popis oblika `(artist_id, context_key, weight)`

```python
context_edges = [
    ("9231", "label:clay", 1.5),
    ("9231", "place-era:GB:1977-84", 1.0),
    ("9231", "split:discharge-vs-x", 1.5),
]
```

Kontekstni ključ je bilo koja zajednička stvar na koju mogu upućivati dva benda: izdavačka kuća, split izdanje, kompilacija, član benda, mjesto i razdoblje. Dva benda postaju susjedi u grafu kad dijele ključ, pa se simpatije jednog slušatelja mogu prenijeti na te susjede. Koristite retke tablice `artist_context` iz vašeg grafa scena. Težine moraju biti veće od 0. Reci s id-evima izvan kataloga tiho se odbacuju.

### 3. `source_lists`: rangirani kandidati za jednog slušatelja

```python
source_lists = {
    "graph":        ["3011", "774", "9231"],   # najbolji prvi
    "tags":         ["774", "5120"],
    "audio":        ["5120", "42"],
    "lastfm":       ["3011"],
    "listenbrainz": [],
}
```

- Dopušteni ključevi su točno `graph`, `tags`, `audio`, `lastfm`, `listenbrainz`. Svaki drugi ključ izaziva `ValueError`.
- Svaki je ključ neobavezan. Izostavite izvor koji nemate. Ako proslijedite `None` ili `{}`, servis i dalje preporučuje iz vlastitog modela ukusa i grafa ukusa.
- Svaka vrijednost je popis stringova `artist_id`, **najbolji prvi**. Koristi se samo redoslijed, ne i ocjene.
- Id-evi izvan kataloga se ignoriraju. Bendovi koje je slušatelj već ocijenio ili posjeduje uklanjaju se umjesto vas.
- Dugi popisi su u redu. Oko 100 po izvoru sasvim je dovoljno.

### 4. Početni podaci (neobavezno)

Ocjene, kao objekti `Rating` s vremenskim oznakama u Unix sekundama:

```python
from scene_ratings import Rating

service.import_ratings([
    Rating(user_id="u1", artist_id="9231", stars=5, created_at=1_700_000_000.0),
    Rating(user_id="u1", artist_id="774", stars=2, created_at=1_700_000_100.0, wrong_scene=True),
])   # vraća koliko je ocjena spremljeno; ocjene bendova izvan kataloga se preskaču
```

Biblioteke, kao popisi id-eva bendova koje ste već povezali putem MBID-a ili otiska zvuka:

```python
service.add_library("u1", ["9231", "3011"])   # vraća koliko je id-eva bilo u katalogu
```

Posjedovani bendovi računaju se kao slaba "simpatija" (pola jačine simpatije uz pouzdanost 0,3). Nikad se ne preporučuju natrag tom slušatelju.

## Pokretanje servisa

```python
from scene_ratings import RatingService, RatingStore
from scene_ratings.pg_store import PgRatingStore

store = PgRatingStore("postgresql://user:pw@host/db")   # produkcija: prvo jednom pokrenite `psql -f schema.sql`
# store = RatingStore("ratings.db")                     # razvoj: jedna SQLite datoteka
service = RatingService(artists, context_edges, store)
```

Konstruktor trenira model iz svega što već postoji u spremištu, pa nema zasebnog koraka treniranja.

**Katalog je fiksan dok servis radi.** Za dodavanje ili promjenu bendova napravite novi `RatingService` s novim popisom `artists` (ponovno pokrenite proces). Spremljene ocjene ostaju, a ocjene bendova kojih više nema u katalogu se ignoriraju.

## Pozivi

### Dohvat preporuka

```python
recs = service.recommend("u1", source_lists, k=20, max_per_scene=3)
```

`max_per_scene` je neobavezan. Ograničava koliko rezultata dolazi iz jedne scene, radi raznolikosti. Svaki rezultat je rječnik:

| Ključ | Značenje |
| --- | --- |
| `artist_id` | Preporučeni bend |
| `name` | Naziv za prikaz |
| `score` | Ocjena rangiranja, veće je bolje |
| `predicted_stars` | Očekivana ocjena, od 1,0 do 5,0 |
| `impression_id` | Vratite ga zajedno s ocjenom |
| `reason` | Rečenica za sučelje, npr. "Because you rated X 5★" |

### Spremanje ocjene

```python
service.rate("u1", "774", 4, impression_id=recs[0]["impression_id"], wrong_scene=False)
```

Vraća `{"value": ..., "influence": ..., "shared_model_refreshed": ...}`.

- `stars` mora biti cijeli broj od 1 do 5. Broj 3 je neutralan. Ocjene 4 i 5 dodatno povezuju slušatelja s bendom u grafu ukusa.
- `wrong_scene=True` ograničava vrijednost ocjene na najviše -0,5, čak i uz 4 ili 5 zvjezdica, a za ranker se računa kao "ne".
- Uvijek proslijedite `impression_id` kad je bend prikazan kao preporuka. Bez njega ocjena i dalje uči model ukusa i graf, ali zajednički ranker iz nje ne uči ništa.
- Nova ocjena istog benda zamjenjuje staru pri bodovanju. Stara ostaje u povijesti.

Greške: `KeyError` za bend koji nije u katalogu, `ValueError` za neispravne zvjezdice ili `impression_id` koji ne pripada tom korisniku za taj bend, `RateLimitExceeded` nakon 300 ocjena u 24 sata.

### Ostali pozivi

| Poziv | Namjena |
| --- | --- |
| `add_library(user_id, artist_ids)` | Upis bendova koje slušatelj posjeduje |
| `predicted_stars(user_id, artist_ids)` | Očekivana ocjena od 1 do 5 po bendu, npr. za prikaz na stranici benda |
| `set_trust(user_id, 0)` | Uklanja utjecaj korisnika posvuda. `None` vraća zadano |
| `rebuild()` | Potpuno ponovno treniranje iz spremišta. Pokrećite svake noći |
| `refresh_shared_model()` | Brzo osvježavanje zajedničkog modela, za pozadinski worker |
| `stats()` | Brojevi ocjena, korisnika i veza te trenutne zajedničke težine rankera |

## HTTP API (FastAPI)

```python
from fastapi import Header
from scene_ratings.api import create_app

def current_user(x_user_id: str = Header()) -> str:   # samo za razvoj; koristite pravu sesiju
    return x_user_id

def candidates(user_id: str) -> dict[str, list[str]]:
    return {"graph": [...], "tags": [...]}            # oblik iz ulaza 3

app = create_app(service, candidates, current_user)
# pokretanje:  uvicorn myapp:app --workers 1
```

| Endpoint | Tijelo zahtjeva | Vraća |
| --- | --- | --- |
| `POST /ratings` | `{"artist_id": "774", "stars": 4, "impression_id": "…", "wrong_scene": false}` | Rezultat poziva `rate()` |
| `GET /recommendations?k=20` | nema (`k` od 1 do 100) | `{"user_id": "u1", "items": [ … ]}` |
| `POST /library` | `{"artist_ids": ["9231", "3011"]}` | `{"matched": 2}` |

Statusi: `200` u redu, `404` nepoznat bend, `422` neispravan unos, `429` dnevno ograničenje ocjena. HTTP ruta ne izlaže `max_per_scene`; ako ga želite, sami pozovite `service.recommend`. **Id korisnika uzimajte iz prijavljene sesije, nikad iz tijela zahtjeva.**

## Održavanje učenja

| Što | Koliko često | Kako |
| --- | --- | --- |
| Profil pojedinog slušatelja, graf ukusa, ranker | Pri svakoj ocjeni | Automatski |
| Zajednički vektori bendova | Svakih 50 ocjena | Automatski. Za premještanje izvan putanje zahtjeva postavite `RatingConfig(refresh_inline=False)` i neka worker poziva `refresh_shared_model()` kad je `service.refresh_due` istinit |
| Potpuna ponovna izgradnja | Svake noći | Pozovite `rebuild()` iz rasporednika zadataka |

Pokrećite **jedan** proces servisa po bazi. Model živi u memoriji tog procesa, pa bi dodatni workeri svaki učili zasebno. Radite sigurnosne kopije baze. Tablica `rating_event` je povijest koju `rebuild()` ponovno odigrava.

## Postavke

Proslijedite `RatingConfig(...)` kao `cfg=` u `RatingService`. Najvjerojatnije ćete mijenjati ove:

| Postavka | Zadano | Učinak |
| --- | --- | --- |
| `retrain_every` | 50 | Broj ocjena između osvježavanja zajedničkog modela |
| `refresh_inline` | `True` | `False` prepušta osvježavanje workeru |
| `identity_share` | 0.3 | Veća vrijednost znači da se bend više oslanja na vlastite ocjene, manja da se više oslanja na scenu i oznake |
| `volume_cap` | 200 | Nakon ovolikog broja ocjena svaka ocjena korisnika vrijedi manje |
| `new_account_trust`, `trust_after_days` | 0.5, 30 | Novi računi prvih 30 dana vrijede upola |
| `max_ratings_per_day` | 300 | Čvrsto ograničenje po korisniku |
| `half_life_days` | 365 | Težina ocjene prepolovi se u ovom roku |
| `library_value`, `library_weight` | 0.5, 0.3 | Koliko snažno posjedovani bendovi vrijede kao simpatije |
| `like_threshold` | 0.5 | Centrirana vrijednost za vezu u grafu (4 zvjezdice i više) |
| `factors`, `l2_*` | 32, 0.5 do 2.0 | Veličina modela i regularizacija |

Sve zadane vrijednosti podešene su na sintetičkim podacima. Podesite `identity_share`, postavke `l2_*` i stopu rankera na vlastitim izdvojenim ocjenama.

## Popis za provjeru prije lansiranja

- [ ] Svaki bend ima jedinstven `artist_id`, a isti id-evi pojavljuju se u `artists`, `context_edges` i `source_lists`.
- [ ] Oznake koriste jedan kontrolirani rječnik, a scene stabilne id-eve.
- [ ] `impression_id` svake prikazane preporuke stiže do poziva za ocjenu.
- [ ] `user_id` dolazi iz sesije prijave.
- [ ] Točno jedan proces servisa po bazi, uz noćni `rebuild()`.
- [ ] `tests/test_store_contract.py` prolazi na probnom Postgresu (`PG_TEST_DSN=...`).
- [ ] Postavke podešene na stvarnim ocjenama.
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE4OTY0ODgxNDVdfQ==
-->