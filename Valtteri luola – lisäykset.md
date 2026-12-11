# Valtteri luola – lisäykset

Lista kaikesta, mitä `Valtteri`-sceneen lisättiin luolaa varten 2026-12-09–11. **Mikään näistä ei ole pelissä:** peli käyttää `MAIN SCENE`n omaa luolaa (Vili 2026-12-11). Lista on tätä varten: jos jotain halutaan `MAIN SCENE`n luolaan, sijainnit ovat valmiina.

Tehnyt: Vili's Claude. Lisää taustaa: [[Claude log]].

## Koordinaatit

Molemmissa sceneissä luola on sama `CaveMap.prefab` ilman kiertoa.
- `MAIN SCENE`: `CaveMap` kohdassa (409.71, 0, 488.35)
- `Valtteri`: `CaveMap` kohdassa (0, 0, 0)
- **MAIN-sijainti = Valtteri-sijainti + (409.71, 0, 488.35)**

Alla kaikki sijainnit on annettu `MAIN SCENE`n koordinaateissa (M), suluissa Valtterin (V).

## Uudet prefabit (projektissa, toimivat missä vain)

| Prefab | Mitä tekee | Säädettävää per kappale |
| --- | --- | --- |
| `Assets/Art/Prefabs/Interaction/Closet_Hiding.prefab` | Piilokaappi: E piiloon, E ulos. Juuri on piiloutumiskohdassa lattialla. Käyttää `ClosetHide.cs` + Oton `HidingSpot`. Materiaali `M_kaappi`. | Käännä huoneeseen päin |
| `Assets/Art/Prefabs/Interaction/BarDoor_Locked.prefab` | Lukittu kalteriovi. Oikealla avaimella aukeaa (`TL_Door`-animaatio), väärällä kuuluu lukkoääni. Materiaali `M_kalteri`. | *Key* (mikä avain) ja *Inventory* (pelaajan inventaario) |
| `Assets/Art/Prefabs/Items/Pickup_Key.prefab` | Avain, jonka voi poimia E:llä (ääni `SFX_InteractionKey`). Materiaali `M_avain`. | *Item* (mikä avain) |
| `Assets/Data/Items/ITEM_Key_1/2/3.asset` | Avainesineet "Key 1–3" (testikuvake). | – |

## Piilokaapit (`Closet_Hiding`)

| Nimi | Sijainti M | (V) | Kääntö |
| --- | --- | --- | --- |
| Closet_1 | (426.17, 0.09, 480.17) | (16.46, 0.09, −8.18) | 333° |
| Closet_2 | (442.41, 0.81, 442.98) | (32.70, 0.81, −45.37) | 333° |
| Closet_3 | (480.81, 0.31, 446.43) | (71.10, 0.31, −41.92) | 333° |
| Closet_4 | (510.48, 0.07, 464.30) | (100.77, 0.07, −24.05) | 333° |
| Closet_5 | (509.80, 0.81, 482.64) | (100.09, 0.81, −5.71) | 313° |
| Closet_6 | (530.86, 0.52, 505.20) | (121.15, 0.52, 16.84) | 313° |

Huom: Oton omat 4 kaappia `MAIN SCENE`n luolassa (`CaveMap/CaveClosets`, RoomA–D) ovat eri paikoissa.

## Avainovet (`BarDoor_Locked`) – ketju 1 → 2 → 3

| Nimi | Sijainti M | (V) | Kääntö | Avain |
| --- | --- | --- | --- | --- |
| BarDoor_Key1 | (499.00, 0.08, 448.74) | (89.29, 0.08, −39.62) | 75° | `ITEM_Key_1` |
| BarDoor_Key2 | (520.23, −0.84, 447.17) | (110.52, −0.84, −41.18) | 330° | `ITEM_Key_2` |
| BarDoor_Key3 | (516.61, 0.71, 506.42) | (106.90, 0.71, 18.07) | 315° | `ITEM_Key_3` |

Tarkistettava pelissä: mahdollinen rako noin 2 m oven 1 vasemmalla puolella ja kapea rako noin 1.5 m oven 2 vasemmalla puolella.

## Avaimet (`Pickup_Key`)

| Nimi | Sijainti M | (V) | Esine | Missä |
| --- | --- | --- | --- | --- |
| Key_1 | (433.93, 1.27, 447.41) | (24.22, 1.27, −40.94) | `ITEM_Key_1` | lapun (`note`) vieressä |
| Key_2 | (507.16, 1.03, 445.35) | (97.45, 1.03, −43.00) | `ITEM_Key_2` | laatikon päällä |
| Key_3 | (541.92, 1.85, 498.09) | (132.21, 1.85, 9.74) | `ITEM_Key_3` | – |

## Tallennuspisteet (`SavePoint.prefab`)

Kaikissa *Only Forward* päällä ja trigger 6 × 3 × 6 m.

| Nimi | Sijainti M | (V) | Kääntö | Order | Päällä alussa |
| --- | --- | --- | --- | --- | --- |
| SavePoint_Start | (399.00, 0.15, 488.24) | (−10.71, 0.15, −0.11) | 90° | 0 | kyllä |
| SavePoint_1 | (433.94, −0.04, 462.12) | (24.23, −0.04, −26.23) | 134° | 1 | ei |
| SavePoint_2 | (501.08, 0.01, 449.66) | (91.37, 0.01, −38.69) | 66° | 2 | ei |
| SavePoint_3 | (522.59, −1.18, 445.21) | (112.88, −1.18, −43.15) | 130° | 3 | ei |

SavePoint_Start on Oton `EndPoint_Cave`-kohdasta 3 m syvemmällä tunnelissa (Oton tarkassa kohdassa tunneli on alle 1 m leveä).

## Taiteilijoiden objektit Valtterissa (ei Clauden tekemiä)

- `note` (lappu) – M (434.1, 1.2, 447.6)
- savuefekti `Particle System` (CampSavuVFX) – M (410.0, 0, 450.0)
- savuefekti `Particle System (1)` – M (405.9, 0, 450.0)
- `suomukala` – M (457.4, 79.0, 582.1)
- testi-`Lantern` – M (586.9, 10.6, 513.8)
- `SM_Cabin (1)` – kaukana luolan ulkopuolella
- Pois päältä: `kaveri`, `cultistruumis`, `cultist`, `cultist enemy`, FBX-ovet ja -kaapit, `luolasuu`, merkkikuutiot (piilopaikka, kalteriovi, Avain, Savepoint here)

## Valtterin scene-asetukset (MAIN SCENEssä nämä on jo)

- HUD, dialogi, taukovalikko, kuolemaruutu, `ScreenFade`, `EventSystem`, `AudioManager`
- `HUD_Tips` + `SceneStartTips` (vinkit alussa: piiloutuminen kaappiin E:llä, hiiviskely Ctrl:llä ja kivellä houkuttelu)
- `GameAudio` + `AudioZones` (luolan ja jumalkammion ambienssi)
- Kopio Oton kahdesta luolakultistista partiopolkuineen
- Pelaajan aloitustavara: lyhty
- Oton 80 `Cave`-tagia (askelääni ja ei risujen rasahtelua luolassa)

## Ulkonäkö

- `MAIN SCENE`: sumu päällä (tumman sininen, exp², tiheys 0.06) ja oma skybox
- `Valtteri`: ei sumua, Unityn oletus-skybox
