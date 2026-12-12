# Pirat warship: asset paketi

Bu paketdəki bütün qrafika prototipdəki kodla (canvas) çəkilib və bu layihə üçün orijinaldır. Unity-də və ya başqa engine-də sərbəst istifadə edə bilərsən.

## Qovluqlar

| Qovluq | Nə var |
|---|---|
| `ships/<gəmi>/` | Hər gəmi sinfi üçün tam şəkillər və ayrı-ayrı layer-lər |
| `guns/` | Top növləri: `light`, `long`, `carr` (karronada), `greek` (Yunan odu sifonu) və `greek_lit` (od püskürəndə) |
| `projectiles/` | Top mərmiləri (3 ölçü) və tüfəng güllə izi (tracer) |
| `fx/` | Effekt sprite sheet-ləri, hər kadr 64×64 px |
| `flags/` | Oyunçu (qara) və düşmən (qırmızı) bayrağı, hər biri 4 animasiya kadrı |
| `items/` | Qızıl sandığı, 4 kadr |
| `ui/` | Joystick, külək kompası |
| `tiles/` | Seamless dəniz tile-ı, 256×256 |
| `data/ship_data.json` | Bütün statlar, top yuvalarının koordinatları, mast və tüfəngçi mövqeləri |
| `src/` | Prototipin tam HTML/JS kodu |
| `preview/` | Ümumi baxış üçün kontakt şəkilləri |

Gəmilər: `sloop`, `brigantine`, `queen_annes_revenge`, `flying_dutchman`, `man_of_war`.

## Ölçü və istiqamət

- **1 oyun vahidi = 4 px.** Unity-də sprite-ların `Pixels Per Unit` dəyərini 4 qoysan, ölçülər prototipdəki kimi olar. Daha kiçik dünya istəyirsənsə, məsələn 40 qoy: hər şey proporsional kiçilər.
- **Gəminin burnu +X tərəfə (sağa) baxır.** Unity-də gəminin "irəli" istiqaməti `transform.right` olur. Burnun yuxarı baxmasını istəsən, sprite-ı child obyekt edib -90° fırlat.
- **Pivot.** Bir gəminin bütün layer PNG-ləri **eyni ölçüdədir** və pivot şəklin mərkəzindədir (0.5, 0.5). Ona görə layer-ləri sadəcə eyni mövqedə üst-üstə qoymaq kifayətdir, əlavə offset lazım deyil.

## Gəmini layer-lərdən yığmaq

Fayl adındakı rəqəm `Sorting Order`-dir (kiçikdən böyüyə):

| Order | Layer | Qeyd |
|---|---|---|
| 00 | `layer_00_shadow` | Su üzərində kölgə |
| 01 | `layer_01_oars_f0..f3` | Avarlar, 4 kadrlıq animasiya. Yalnız `sloop` və `brigantine` |
| 02 | `layer_02_ram` | Dəmir taran |
| 03 | `layer_03_rudder_big` | Böyük sükan |
| 04 | `layer_04_hull` | Gövdə + göyərtə + kabin + bushprit (taxta) |
| 05 | `layer_05_armor_copper` / `layer_05_armor_iron` | Zireh örtükləri. Hull-un üstünə qoyulur |
| 06 | `layer_06_crew_few/normal/many` | Ekipaj (3 / 5 / 8 nəfər) |
| 07 | `layer_07_marines_6` / `layer_07_marines_12` | Tüfəngçilər |
| 08 | `guns/*` | Toplar ayrıca qoyulur, aşağıdakı bölməyə bax |
| 09 | `layer_09_sails_<rig>_<N>mast_<state>` | Mastlar və yelkənlər |
| 10 | `flags/*` | Bayraq ön mastın üstündə |

Yelkən variantları:
- `rig`: `square` (kvadrat), `mixed` (qarışıq), `fore` (uzununa)
- `N`: mast sayı, 1-dən gəminin maksimumuna qədər
- `state`: `furled` (yığılı), `half` (yarım), `full` (tam)

Yelkən sahəsi (kiçik / normal / böyük) üçün ayrıca şəkil yoxdur. Sail layer-in `scale`-ini 0.85 / 1 / 1.15 et.

Bu şəkillər külək arxadan əsərkən çəkilib. Oyunda küləyə görə dəyişmə effekti istəsən, kvadrat yelkən layer-ini Z oxu ətrafında ±20° fırlat. Prototipdə də belə edilir.

`composite_default.png` və `composite_showcase.png` hazır, yığılmış nümunələrdir. Müqayisə və marketing üçün işlədə bilərsən.

## Toplar

- Top sprite-ı 104×56 px-dir, lülə +X tərəfə baxır.
- Pivot lafetin mərkəzidir: `(4/26, 0.5)`, yəni təxminən `(0.154, 0.5)`.
- Hər yuvanın mövqeyi `ship_data.json` → `ships[i].slots` içindədir:
  - `x, y`: gəminin mərkəzinə görə oyun vahidi ilə.
  - `px, py`: gəmi şəklinin sol-yuxarı küncünə görə piksel ilə.
  - `rotationDeg`: topun fırlanma bucağı. `port` (sol bort) -90°, `star` (sağ bort) +90°, `bow` (burun) 0°, `stern` (arxa) 180°.
- Diqqət: Unity-də Y oxu yuxarı baxır, canvas-da isə aşağı. Ona görə `localPosition = (x, -y) / 1`, bucaq isə `-rotationDeg` olur.

## Effektlər (`fx/`)

Fayl adı kadr sayını göstərir, məsələn `explosion_sheet_8f_64px.png` 8 kadrdır. Unity-də Sprite Mode: Multiple seçib Grid By Cell Size 64×64 ilə kəs.

| Sheet | Harada işlənir |
|---|---|
| `explosion` | Top mərmisi gəmiyə dəyəndə |
| `cannon_smoke` | Top atanda lülənin ağzında |
| `muzzle_flash` | Top və tüfəng atəşinin parıltısı |
| `splash` | Mərmi suya düşəndə |
| `greek_fire` | Yunan odu axını. Sifonun ağzından irəli, döngü ilə oynat |
| `burning` | Yanan gəminin üstündə |
| `foam_wake` | Gəminin arxasındakı köpük izi |
| `wood_debris` | Gövdədən qopan taxta qırıqları |

## `ship_data.json`

- `guns`: zərbə, mərmi sürəti, ömür (məsafə = sürət × ömür), reload, çəki, qiymət.
- `armor`, `rig`, `sailArea`, `crew`, `rudder`, `marines`, `musket`, `oars`, `ram`, `mast`: tərsanədəki bütün hissələrin effekti, çəkisi və qiyməti.
- `ships[i]`: gövdə statları (`hp`, `spd`, `turn`, `cap` = yük həddi ton ilə), yuva sayları, `slots`, `marinePositions`, `mastX`, `defaultConfig`, `imageSizePx`.

Prototipdəki formulalar `src/pirat_warship_prototype.html` içindədir. Əsas funksiyalar:
- `applyCfg`: konfiqurasiyadan statları hesablayır.
- `loadOf`: ümumi çəkini hesablayır.
- `moveShip`: hərəkət, külək, tüfəngçi atəşi.
- `volley`: bort və chaser atəşi.

Unity-də bunları C#-a köçürəndə data-nı ScriptableObject-lərə (məsələn `HullDefinition`, `ModuleDefinition`), formulaları isə ayrı bir `ShipStats` class-ına çıxar. Server də eyni class-ı işlədə bilər.
