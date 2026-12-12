

// ============================================================
// ZAJEDNICKI TIPOVI
// ============================================================

PartialDate()
{

	year: number,
	month?: number | null,
	day?: number | null,
	// npr. samo godina "1983" -> {year: 1983, month: null, day: null}

}

ExternalId()
{

	provider: musicbrainz | discogs | lastfm,
	kind: "vrsta entiteta u izvoru, npr. release-group | release | master | recording | artist | label | area",
	external_id?: "id u izvoru" | null,	// lastfm nema vlastite id-eve: ovdje ide mbid koji lastfm vrati, ili null
	url: "url entiteta u izvoru",	// za lastfm je url glavni identifikator
	last_synced_at: "YYYY-MM-DDTHH:MM:SS",

}

Meta()
{

	created_at: "YYYY-MM-DDTHH:MM:SS",
	updated_at: "YYYY-MM-DDTHH:MM:SS",
	field_sources: {name: musicbrainz | discogs | lastfm | manual, ...},	// iz kojeg izvora dolazi vrijednost polja
	locked_fields: ["name", "album_cover"...],	// rucno uredena polja, sinkronizacija ih ne prepisuje

}

Stats()
{

	provider: lastfm | discogs,
	listeners?: number | null,	// lastfm
	playcount?: number | null,	// lastfm
	have?: number | null,	// discogs community
	want?: number | null,	// discogs community
	rating?: number | null,	// discogs prosjecna ocjena
	rating_count?: number | null,
	lowest_price?: number | null,	// discogs marketplace
	currency?: "EUR" | null,
	fetched_at: "YYYY-MM-DDTHH:MM:SS",

}

Link()
{

	type: official | bandcamp | soundcloud | youtube | instagram | facebook | wikipedia | other,
	url: "url",

}

ArtistCredit()
{

	artist: ArtistMinimal(),
	credited_as: "ime kako pise na izdanju",	// npr. "Prince" i "The Artist Formerly Known as Prince"
	join_phrase: " feat. " | " & " | " vs. " | ", " | "",	// tekst koji slijedi nakon ovog izvodaca

}

TagWeighted()
{

	tag: TagMinimal(),
	weight: number,	// 0-100, lastfm count normaliziran; discogs genre/style i musicbrainz tag dobivaju zadanu tezinu
	source: musicbrainz | discogs | lastfm | manual,

}

// ============================================================
// ALBUMI I PJESME
// ============================================================

Album() {

	artists: [ArtistCredit(), ArtistCredit()...],
	primary_type: album | single | ep | broadcast | other,
	secondary_types: [compilation | live | soundtrack | score | mixtape | remix | demo | dj-mix | interview | spokenword | audiobook...],
	status: official | promotion | bootleg | pseudo-release,
	labels: [LabelMinimal(), LabelMinimal()...],
	id: autoenumerating in database,
	sources: [ExternalId(), ExternalId()...],
	// musicbrainz: release-group id + release id izdanja s kojeg je uzet popis pjesama (ono s najvise pjesama)
	// discogs: master id
	// lastfm: url albuma (+ mbid ako ga vrati)
	country: AreaMinimal(),
	tracks: [Track(), Track()...],
	date: PartialDate(),	// datum prvog izdanja
	name: "album name",
	album_cover: "path to image",
	tags: [TagWeighted(), TagWeighted()...],
	scenes: [SceneMinimal(), SceneMinimal()...],
	credits: [Credit(), Credit()...],	// produkcija, omot, tonac... na razini albuma
	stats: [Stats(), Stats()...],
	meta: Meta(),

}

AlbumMinimal() {

	artists: [ArtistCredit(), ArtistCredit()...],
	id: autoenumerating in database,
	name: "album name",
	primary_type: album | single | ep | broadcast | other,
	year?: number | null,
	album_cover: "path to image",

}

Track() {

	// pozicija pjesme na albumu; ista pjesma (Song) moze biti na vise albuma
	id: autoenumerating in database,
	album: AlbumMinimal(),
	song: SongMinimal(),
	disc_number: number,
	position: "A1" | "B3" | "1" | "12",	// string jer vinil ima strane
	track_number: number,	// redni broj za sortiranje
	name: "naziv kako pise na albumu",	// moze se razlikovati od naziva snimke
	artists: [ArtistCredit(), ArtistCredit()...],	// izvodaci kako su navedeni na albumu
	track_length: in milliseconds,

}

Song() {

	// snimka (musicbrainz recording)
	name: "song name",
	song_length: in milliseconds,
	artists: [ArtistCredit(), ArtistCredit()...],
	id: autoenumerating in database,
	isrc: ["ISRC1", "ISRC2"...],
	sources: [ExternalId(), ExternalId()...],
	appears_on: [AlbumMinimal(), AlbumMinimal()...],
	tags: [TagWeighted(), TagWeighted()...],
	credits: [Credit(), Credit()...],	// skladatelj, tekstopisac, producent...
	stats: [Stats(), Stats()...],
	meta: Meta(),

}

SongMinimal() {

	name: "song name",
	artists: [ArtistCredit(), ArtistCredit()...],
	id: autoenumerating in database,

}

Credit()
{

	id: autoenumerating in database,
	artist?: ArtistMinimal() | null,	// jedno od ova dva je popunjeno
	person?: PersonMinimal() | null,
	credited_as: "ime kako pise u zaslugama",
	role: producer | composer | lyricist | arranger | engineer | mixing | mastering | artwork | photography | performer | other,
	instrument?: "guitar" | "vocals"... | null,	// kad je role = performer
	album?: AlbumMinimal() | null,	// zasluga se odnosi ili na album ili na pjesmu
	song?: SongMinimal() | null,

}

// ============================================================
// IZVODACI I OSOBE
// ============================================================

Artist()
{

	name: "artist name",
	disambiguation: "kratko pojasnjenje kad postoji vise izvodaca istog imena",
	aliases: ["alias1", "alias2"...],
	type: person | group | orchestra | choir | character | other,
	person?: PersonMinimal() | null,	// za type = person, veza na osobu
	members: [ArtistMembership(), ArtistMembership()...],
	active: [(PartialDate(), PartialDate()), (PartialDate(), PartialDate())...],
	country: AreaMinimal(),
	area: AreaMinimal(),	// gdje je osoba rodena ili gdje je grupa osnovana
	image: "path to image",
	bio: "biografija (lastfm wiki / discogs profile)",
	links: [Link(), Link()...],
	tags: [TagWeighted(), TagWeighted()...],
	scenes: [SceneMinimal(), SceneMinimal()...],
	related: [ArtistRelation(), ArtistRelation()...],
	id: autoenumerating in database,
	sources: [ExternalId(), ExternalId()...],
	stats: [Stats(), Stats()...],
	meta: Meta(),

}

ArtistMinimal()
{

	name: "artist name",
	disambiguation: "kratko pojasnjenje",
	id: autoenumerating in database,

}

ArtistMembership()
{

	id: autoenumerating in database,
	group: ArtistMinimal(),
	member: ArtistMinimal(),	// clan moze biti osoba ili druga grupa
	roles: ["vocals", "guitar", "founder"...],
	active: [(PartialDate(), PartialDate()), (PartialDate(), PartialDate())...],	// clanovi odlaze i vracaju se
	original_member: true | false,

}

ArtistRelation()
{

	id: autoenumerating in database,
	from: ArtistMinimal(),
	to: ArtistMinimal(),
	type: subgroup | side_project | collaboration | renamed_to | tribute | supporting | similar | other,
	weight?: number | null,	// za similar: lastfm match 0-1
	period?: (PartialDate(), PartialDate()) | null,
	source: musicbrainz | discogs | lastfm | manual,

}

Person()
{

	id: autoenumerating in database,
	sources: [ExternalId(), ExternalId()...],
	// napomena: musicbrainz i discogs osobe vode kao artist tipa person, pa je ovdje to artist id iz izvora
	name: "persons name",
	real_name: "pravo ime",
	aliases: ["alias1", "alias2"...],
	note: "short note about the person",
	active: [(PartialDate(), PartialDate()), (PartialDate(), PartialDate())...],
	sex: "male" | "female" | "other",
	date_of_birth?: PartialDate() | null,
	date_of_death?: PartialDate() | null,
	area_of_birth: AreaMinimal(),
	area_of_death?: AreaMinimal() | null,
	meta: Meta(),

}

PersonMinimal()
{

	id: autoenumerating in database,
	name: "persons name",

}

// ============================================================
// IZDAVACI
// ============================================================

Label()
{

	name: "label name",
	id: autoenumerating in database,
	sources: [ExternalId(), ExternalId()...],
	note: "quick note about the record label",
	type: original_production | imprint | distributor | holding | reissue_production | bootleg_production | other,
	area: AreaMinimal(),
	active: [(PartialDate(), PartialDate()), (PartialDate(), PartialDate())...],	// osnovan / ugasen
	parent?: LabelMinimal() | null,
	sublabels: [LabelMinimal(), LabelMinimal()...],
	links: [Link(), Link()...],
	releases: [AlbumMinimal(), AlbumMinimal()...],	// not all, but like 10 or something and then listing is paginated
	founders: [PersonMinimal(), PersonMinimal()...],
	meta: Meta(),

}

LabelMinimal()
{

	name: "label name",
	id: autoenumerating in database,

}

// ============================================================
// TAGOVI I SCENE
// ============================================================

Tag()
{

	// zamjenjuje genre: discogs genre i style, musicbrainz genre i tag, lastfm tag
	id: autoenumerating in database,
	name: "tag name",	// normalizirano: mala slova, bez razmaka na rubovima
	aliases: ["hip hop", "hip-hop", "hiphop"...],	// spajanje istih tagova iz razlicitih izvora
	kind: genre | style | mood | era | descriptor | other,
	parent?: TagMinimal() | null,	// npr. techno -> electronic
	note: "short description",
	sources: [ExternalId(), ExternalId()...],

}

TagMinimal()
{

	id: autoenumerating in database,
	name: "tag name",

}

Scene()
{

	// lokalni ili povijesni glazbeni pokret vezan uz mjesto i razdoblje
	// npr. "Novi val (Jugoslavija)", "Seattle grunge", "Madchester"
	// nijedan od tri api-ja nema scene, pa se unose rucno
	id: autoenumerating in database,
	name: "scene name",
	aliases: ["alias1", "alias2"...],
	note: "short description of the scene",
	areas: [AreaMinimal(), AreaMinimal()...],	// gradovi / regije gdje se scena odvijala
	active?: (PartialDate(), PartialDate() | null),
	tags: [TagMinimal(), TagMinimal()...],	// karakteristicni zanrovi scene
	artists: [ArtistMinimal(), ArtistMinimal()...],
	albums: [AlbumMinimal(), AlbumMinimal()...],	// kljucni albumi scene
	labels: [LabelMinimal(), LabelMinimal()...],	// izdavaci vezani uz scenu
	links: [Link(), Link()...],
	meta: Meta(),

}

SceneMinimal()
{

	id: autoenumerating in database,
	name: "scene name",

}

// ============================================================
// LOKACIJE
// ============================================================

Area()
{

	// zamjenjuje Continent, Country, County, Place i Location: jedna tablica s hijerarhijom
	id: autoenumerating in database,
	name: "area name",
	type: continent | country | subdivision | county | municipality | city | district | island | other,
	parent?: AreaMinimal() | null,	// npr. Zagreb -> Grad Zagreb -> Hrvatska -> Europa
	iso_code?: "HR" | "HR-21" | "XW" | "XE" | null,	// ISO 3166-1 / 3166-2; XW = cijeli svijet, XE = Europa (musicbrainz)
	existed?: (PartialDate() | null, PartialDate() | null),	// za povijesne drzave, npr. SFRJ 1945-1992
	successors: [AreaMinimal(), AreaMinimal()...],	// npr. SFRJ -> Hrvatska, Slovenija...
	sources: [ExternalId(), ExternalId()...],

}

AreaMinimal()
{

	id: autoenumerating in database,
	name: "area name",
	type: continent | country | subdivision | county | municipality | city | district | island | other,

}

// ============================================================
// KORISNIK, WISHLIST I SLUSANJA
// ============================================================

User()
{

	id: autoenumerating in database,
	username: "username",
	lastfm_username?: "lastfm username" | null,
	discogs_username?: "discogs username" | null,
	created_at: "YYYY-MM-DDTHH:MM:SS",

}

WishlistItem()
{

	// "za kupiti / preuzeti u buducnosti"
	id: autoenumerating in database,
	user: UserMinimal(),
	album?: AlbumMinimal() | null,	// jedno od ova dva je popunjeno
	song?: SongMinimal() | null,
	action: buy | download,
	preferred_format: vinyl | cd | cassette | digital | any,
	priority: low | medium | high,
	max_price?: number | null,
	note: "gdje kupiti, zasto, preporuka od koga...",
	added_at: "YYYY-MM-DDTHH:MM:SS",
	done: true | false,
	done_at?: "YYYY-MM-DDTHH:MM:SS" | null,

}

UserMinimal()
{

	id: autoenumerating in database,
	username: "username",

}

Listen()
{

	// scrobble s lastfm-a
	id: autoenumerating in database,
	user: UserMinimal(),
	song: SongMinimal(),
	album?: AlbumMinimal() | null,
	listened_at: "YYYY-MM-DDTHH:MM:SS",
	source: lastfm | manual,

}
<!--stackedit_data:
eyJoaXN0b3J5IjpbMTg5MTU0MDY0OV19
-->