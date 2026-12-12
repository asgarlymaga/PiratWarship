# Pirat warship: Game Design Document

> **AI tool-lar üçün qeyd.** Bu sənəd oyunun tam spesifikasiyasıdır. Kodu, balansı və ya yeni feature-ları bu sənəddəki rəqəmlərə və qaydalara əsaslanaraq yaz. Bütün rəqəmlər işləyən HTML5 prototipdən götürülüb (bölmə 14). Sənəddə olmayan bir qərar lazım olsa, uydurma: sual ver və ya fərziyyəni açıq qeyd et.

---

## 1. Ümumi baxış

| | |
|---|---|
| **Janr** | Top-down 2D dəniz döyüşü (naval combat), real-time |
| **Platforma** | Mobile (Android əvvəl, sonra iOS); prototip brauzerdədir |
| **Engine (hədəf)** | Unity, C# |
| **Backend (hədəf)** | ASP.NET Core (.NET), PostgreSQL / MS SQL, Redis |
| **Multiplayer** | LAN (local) + online (global), server-authoritative |
| **Üslub** | Yelkən dövrü (Age of Sail, 17–18-ci əsr), pirat mövzusu |
| **Gələcək** | Gəmilər dövrlər üzrə müasir gəmilərə qədər inkişaf edir; Clash of Clans tipli ada bazası |

**Əsas ideya.** Oyunçu yelkənli döyüş gəmisini idarə edir. Gəmi külək və inertia ilə hərəkət edir. Toplar əsasən yanlara (broadside) atəş açır, ona görə döyüşün mahiyyəti manevrdir: düşməni öz bortunun qarşısına gətirmək. Tərsanədə (shipyard) gəmini hissə-hissə yığırsan: hansı yuvaya hansı top qoyulacaq, hansı zireh, mast, yelkən, avar, taran, ekipaj və tüfəngçi olacaq. Bütün bunlar **çəki (tonnaj) limiti** ilə məhdudlaşır.

**Hüquqi qeyd.** Gəmilər "Pirates of the Caribbean" üslubundan ilhamlanır, amma filmlərin öz dizaynları (Black Pearl, Interceptor, Davy Jones-un Flying Dutchman görünüşü) **istifadə olunmur**. Yalnız real tarixi gəmilər (Queen Anne's Revenge, 1717), folklor (Flying Dutchman əfsanəsi) və orijinal gəmilər var.

---

## 2. Core loop

1. Gəmi sinfini seç (5 sinif).
2. Tərsanədə gəmini yığ (başlanğıcda 10 000 qızıl kredit).
3. Dənizə çıx, düşmən gəmiləri ilə döyüş.
4. Batan düşməndən qızıl sandığı düşür, üstündən keçib topla.
5. Tərsanəyə qayıt (oyun pauza olur), gəmini yaxşılaşdır və təmir et.
6. Hər 3 öldürmədən sonra level artır: düşmənlər güclənir.
7. Gəmi batanda xal göstərilir, yeni gəmi seçilir.

---

## 3. İdarəetmə

| Hərəkət | Klaviatura | Mobile |
|---|---|---|
| Yelkən aç / yığ (0 → yarım → tam) | W / S (↑ / ↓) | Joystick-in mərkəzdən uzaqlığı |
| Sükan | A / D (← / →) | Joystick istiqaməti |
| Sol bort atəşi | Q | "Sol bort" düyməsi |
| Sağ bort atəşi | E | "Sağ bort" düyməsi |
| Burun topları | Z | "Burun topu" |
| Arxa topları | X | "Arxa topu" |
| Yunan odu (basıb saxla) | F | "Yunan odu" (basıb saxla) |
| Tərsanə | U | Ekranın yuxarısındakı "Tərsanə" düyməsi |
| Yenidən başla | R | — |

**Joystick (sol aşağı küncdə, radius 58 px):**
- İstiqamət gəminin üzmək istədiyi tərəfdir. Gəmi ora bir anda yox, sükanla tədricən dönür: `rudder = clamp(angleDiff(joyAngle, heading) * 2.5, -1, 1)`.
- Mərkəzdən uzaqlıq (0–1) yelkən səviyyəsidir: `sail = magnitude * 2` (0..2).
- Dead zone 0.12-dir.
- Buraxanda yelkən son səviyyədə qalır, sükan 0 olur.

---

## 4. Dünya

- Kvadrat açıq dəniz: **3200 × 3200** oyun vahidi. Kənarda görünməz divar var.
- Adalar kodda var, amma hazırda söndürülüb (`ISLAND_COUNT = 0`).
- Kamera oyunçunun gəmisini izləyir, top-down orthographic. Atəş və zərbə anında kamera titrəyir (screen shake).
- Sağ yuxarı küncdə mini xəritə var: ağ nöqtə oyunçu, qırmızı nöqtələr düşmənlərdir.

### Külək
- Qlobal istiqaməti `wind.a`-dır (radian). Zaman keçdikcə yavaş dəyişir: `wind.a += sin(t * 0.05) * dt * 0.03`.
- Sağ aşağı küncdəki kompas onu göstərir.
- Sürətə təsiri `wf` əmsalı ilə hesablanır: `wf = rig.base + rig.range * (cos(heading − wind.a) + 1) / 2`. Külək tam arxadan əsəndə `wf = base + range`, tam qabaqdan əsəndə `wf = base` olur.

---

## 5. Hərəkət fizikası

Hər frame-də aşağıdakılar hesablanır (`dt` saniyə ilə):

```
target   = (sail / 2) * maxSpd * wf  + (oars && sail > 0 ? 32 : 0)
spd     += (target − spd) * min(1, dt * 0.55)          // inertia
turnRate = rudder * 0.95 * turn
           * clamp(0.08 + spd / maxSpd * 1.1, 0, 1)    // dayanmış gəmi demək olar dönmür
           * (1 − 0.25 * min(1, spd / maxSpd))         // çox sürətlidə dönmə radiusu genişlənir
heading += turnRate * dt
position += (cos heading, sin heading) * spd * dt
```

- **Toqquşma.** İki gəmi arasındakı məsafə `(W1 + W2) / 2 + 8`-dən az olanda gəmilər bir-birindən itələnir və hər ikisinin sürəti ×0.92 olur.
- **Sürətin göstərilməsi.** UI-da knot kimi göstərilir: `kn = spd / 10`.

---

## 6. Gəmi sinifləri

| ID | Ad | L × W | Max mast | Yuvalar (bort×2 / burun / arxa) | Yük həddi (t) | HP | Baza sürət | Dönmə | Default takelaj |
|---|---|---|---|---|---|---|---|---|---|
| `sloop` | Sloop "Qaranquş" | 72 × 22 | 1 | 4×2 / 1 / 1 | 18 | 70 | 180 | 1.35 | fore |
| `brigantine` | Brigantine "Xəzər" | 90 × 28 | 2 | 6×2 / 2 / 2 | 30 | 100 | 155 | 1.05 | mixed |
| `queen_annes_revenge` | Queen Anne's Revenge | 112 × 34 | 3 | 10×2 / 2 / 2 | 48 | 150 | 128 | 0.80 | square |
| `flying_dutchman` | Flying Dutchman | 104 × 32 | 3 | 8×2 / 2 / 2 | 40 | 120 | 142 | 0.95 | square |
| `man_of_war` | Man-of-war "Dəmir Qala" | 126 × 38 | 3 | 12×2 / 2 / 4 | 72 | 210 | 106 | 0.62 | square |

**Xüsusi xassələr:**
- **Flying Dutchman:** xəyal gəmisidir. HP-ni saniyədə +3 bərpa edir. Yaşıl parıltısı, şəffaflığı və cırıq yelkənləri var.
- **Man-of-war:** gövdəsində qızılı zolaq var. Arxada 4 yuva var, çünki çoxpalubalı gəmilərdə arxa pəncərələr bir neçə palubada idi.
- **Avar** yalnız `L ≤ 95` olan gəmilərə (Sloop, Brigantine) qoyula bilər.

**Tarixi əsas.** Chase gun-lar (burun və arxa topları) adətən 2 ədəd olurdu. Burun topu gundeck-dən qaldırılıb burundakı xüsusi portlara qoyulurdu, arxa toplar isə arxa kabinlərdə dururdu. Bort topları yalnız yana atdığı üçün gəminin burnu və arxası ən zəif yerləri idi.

**Default konfiqurasiya:** bütün bort yuvalarında yüngül top, burun və arxa boş, taxta gövdə, sinfin öz takelajı, normal yelkən sahəsi, maksimum mast, standart sükan, normal ekipaj; avar, taran və tüfəngçi yoxdur.

---

## 7. Top yuvaları və silahlar

### 7.1 Yuvaların yeri (gəminin lokal koordinatlarında; burun +X, sağ bort +Y)

```
port (sol bort)    i = 0..n−1:  x = (−0.5 + (i + 0.5) / n) * L * 0.66,  y = −(W/2 − 1),  bucaq −90°
star (sağ bort)    i = 0..n−1:  eyni x,                                   y = +(W/2 − 1),  bucaq +90°
bow  (burun)       i = 0..n−1:  x =  L/2 − 3,  y = (i − (n−1)/2) * 7,  bucaq 0°
stern (arxa)       i = 0..n−1:  x = −L/2 + 3,  y = (i − (n−1)/2) * 7,  bucaq 180°
```

### 7.2 Top növləri

| ID | Ad | Zərbə | Mərmi sürəti | Ömür (s) | Məsafə ≈ | Reload (s) | Çəki (t) | Qiymət |
|---|---|---|---|---|---|---|---|---|
| `light` | Yüngül top (6 funt) | 8 | 470 | 0.70 | 330 (orta) | 1.6 | 1.0 | 60 |
| `long` | Uzun top (18 funt) | 14 | 540 | 1.05 | 567 (uzun) | 2.6 | 2.6 | 140 |
| `carr` | Karronada (32 funt) | 24 | 380 | 0.55 | 209 (qısa) | 2.2 | 1.2 | 120 |
| `greek` | Yunan odu sifonu | bölmə 9 | — | — | 175 | — | 2.0 | 900 |

- **Karronada:** tarixdə eyni gülləni atan uzun topdan təxminən 4 dəfə yüngül idi. Yaxın məsafədə çox güclü, uzaqda isə zəif idi. Oyunda da balans belədir.
- **Yunan odu:** yalnız burun yuvasına qoyulur və gəmidə yalnız bir dənə ola bilər.

### 7.3 Atəş (volley)

- Bir düymə bir qrupun (port, star, bow və ya stern) bütün toplarını atır.
- Toplar ardıcıl atılır, aralarında 0.07 s fasilə var.
- Qrupun reload-u `max(qrupdakı topların reload-u) * reloadMul` düsturu ilə hesablanır. Qrupda top yoxdursa, heç nə olmur.
- **Mərmi:**
  - Lülənin ağzından çıxır.
  - İstiqaməti `heading + slotAngle ± 0.05 rad` (təsadüfi səpələnmə) olur.
  - Sürəti `top sürəti × istiqamət + gəminin öz sürət vektoru` olur.
  - Ömrü bitəndə suya düşür (splash effekti).
- **Dəymə yoxlanışı:** mərmi gəminin ellipsinin içinə düşəndə dəymiş sayılır: `(lx / (L/2))² + (ly / (W/2 + 2))² < 1`, burada `lx, ly` gəminin lokal koordinatlarıdır.
- Dəyəndə HP `zərbə × dmgMul` qədər azalır və partlayış, taxta qırıqları effekti çıxır.

---

## 8. Tərsanə (Shipyard / gəmi redaktoru)

### 8.1 Ümumi qaydalar

- Tərsanə açıq olanda oyun **pauza** olur.
- Qiymət qaydası: **yeni hissənin qiyməti − köhnə hissənin qiymətinin yarısı**. Yəni hissəni dəyişəndə və ya çıxaranda köhnənin qiymətinin yarısı geri qayıdır.
- **Simmetrik rejim** (default açıqdır): bir bortdakı yuvanı dəyişəndə o biri bortdakı eyni yuva da dəyişir.
- **Təmir:** `ceil((maxHp − hp) * 0.6)` qızıl.
- **Sxem:** gəmi böyük göstərilir, yuvalar dairə kimi çəkilir (boş yuva qırıq xətlə). Dairəyə toxunanda həmin yuva seçilir.
- **Stat paneli:** maksimum sürət, dönmə, HP, bort zərbəsi (sol / sağ), burun / arxa zərbəsi, çəki (yaşıl / narıncı / qırmızı).

### 8.2 Hissələr

| Hissə | Seçimlər | Effekt | Çəki (t) | Qiymət |
|---|---|---|---|---|
| **Gövdə örtüyü** | Palıd taxta | baza | 0 | 0 |
| | Mis örtük | HP ×1.05, sürət ×1.08 | 1.5 × L/100 | 300 |
| | Dəmir zireh | HP ×1.70 | 9 × L/100 | 1200 |
| **Takelaj** | Kvadrat (`square`) | `base 0.28, range 0.80`, dönmə ×0.95 (arxadan küləkdə ən sürətli) | 0 | 0 |
| | Qarışıq (`mixed`) | `base 0.45, range 0.58`, dönmə ×1.03 | 0 | 150 |
| | Uzununa (`fore`) | `base 0.60, range 0.33`, dönmə ×1.15 (küləyə qarşı yaxşıdır) | 0 | 150 |
| **Mast sayı** | 1 … maxMasts | sürət × (0.55 + 0.45 × masts / maxMasts) | hər mast 2.5 | (masts − 1) × 200 |
| **Yelkən sahəsi** | Kiçik / Normal / Böyük | sürət ×0.85 / 1 / 1.14; dönmə ×1.1 / 1 / 0.92 | 1 / 2 / 3 | 0 / 0 / 150 |
| **Sükan** | Standart / Böyük | dönmə ×1 / ×1.2 | 0 / 1 | 0 / 150 |
| **Avarlar** | Yox / Var (yalnız L ≤ 95) | yelkən > 0 olanda +32 sürət (küləkdən asılı deyil) | 3 | 250 |
| **Taran** | Yox / Dəmir taran | bölmə 9 | 3 | 400 |
| **Ekipaj** | Az / Normal / Çox | reload ×1.25 / 1 / 0.8 | 0 / 1.5 / 3 | 0 / 0 / 300 |
| **Tüfəngçilər** | Yox / 6 / 12 | bölmə 9 | 0 / 1.2 / 2.4 | 0 / 180 / 340 |

### 8.3 Çəki (tonnaj) sistemi

```
load  = Σ top çəkiləri + armor.w * L/100 + masts * 2.5 + sail.w + rudder.w
        + (oars ? 3 : 0) + (ram ? 3 : 0) + crew.w + marines.w
ratio = load / cap
over  = max(0, ratio − 1)
speedPenalty = over > 0 ? max(0.35, 1 − over * 1.6) : 1
turnPenalty  = over > 0 ? max(0.45, 1 − over * 1.2) : 1
```

- `ratio > 1.3` olarsa redaktor dəyişikliyə icazə vermir (yük artırılmırsa, istisna).
- `ratio > 1` olanda xəbərdarlıq göstərilir.

### 8.4 Son statlar

```
maxHp     = tp.hp * armor.hp
maxSpd    = tp.spd * armor.spd * sail.spd * (0.55 + 0.45 * masts / maxMasts) * speedPenalty
turn      = tp.turn * sail.turn * rig.turn * rudder.turn * turnPenalty
reloadMul = crew.reload * (düşməndirsə 1.35 : 1)
```

Konfiqurasiya dəyişəndə HP fərqi cari HP-yə əlavə olunur (max HP artanda gəmi də "sağalır").

---

## 9. Xüsusi silahlar

### Yunan odu (Greek fire)
- F basılı saxlanılanda burundakı sifondan od püskürür. Yanacaq 2 saniyəyə çatır, sonra saniyədə `1/3` sürətlə dolur.
- Zərər konus şəklindədir: məsafə < 175 və bucaq ±0.45 rad. Konusa düşən gəmi saniyədə 48 zərər alır və **yanma** vəziyyətinə düşür.
- **Yanma:** 2.5 saniyə davam edir, saniyədə 7 zərər verir.

### Taran (Ram)
- Gəmi `spd > 35` ilə burnu (±0.6 rad) düşmənə çırpılanda düşmən `spd * 0.35` zərər alır. Taranın cooldown-u 1.2 s-dir.
- Zərbədən sonra öz sürətin ×0.6 olur.

### Tüfəngçilər (Marines)
- Göyərtədə, bortların kənarında dayanırlar, yarısı bir tərəfdə, yarısı o biri tərəfdə: `x = (−0.3 + (k + 0.5) / m * 0.6) * L`, `y = ±(W/2 − 5)`.
- **Avtomatik atəş açırlar**, düymə yoxdur.
- **Şərt:** ən yaxın düşmən `150 + (L_hədəf + L_öz) * 0.3` məsafədən yaxında olmalıdır.
- **Sərbəst atəş:**
  - Hər tüfəngçinin öz cooldown-u var: 2.2–3.8 s arasında təsadüfi (düşmənlərdə ×1.2).
  - Hədəf düşmən gövdəsində təsadüfi nöqtədir (uzunluq boyunca ±L/3).
  - Səpələnmə ±0.09 rad-dır.
- Tüfəngçi yalnız hədəfin olduğu tərəfdən atır. Hədəf tam qabaqda və ya arxadadırsa, hər iki tərəf atır.
- **Güllə:** sürəti 720, zərbəsi 2 (× dmgMul). Görünüşü sarımtıl tracer xəttidir. Atəş anında kiçik parıltı və tüstü çıxır.

---

## 10. Düşmənlər və AI

### Spawn
- Düşmən oyunçudan ən azı 700 vahid uzaqda yaranır.
- Dənizdəki düşmən sayı `2 + min(level, 4)` səviyyəsində saxlanılır.

### Konfiqurasiya (`randCfg(type, level)`)
- **Sinif:** təsadüfi.
- **Bort topları:** hər tərəfdə `min(side, 2 + level)` top, ortadan yerləşdirilir. Hər iki bort eynidir.
- **Top hovuzu:**
  - level < 2: yalnız `light`.
  - level < 4: `light, light, carr, long`.
  - Daha yuxarı: `light, carr, long, long, carr`.
- **Burun:** hər yuvada `0.18 × level` ehtimalla `long`.
- **Arxa:** hər yuvada `0.14 × level` ehtimalla `light`.
- **Zireh:** level ≥ 3 olanda 40% ehtimalla mis örtük, level ≥ 5 olanda 30% ehtimalla dəmir zireh.
- **Takelaj:** 30% ehtimalla təsadüfi.
- **Taran:** level ≥ 4 olanda 25% ehtimalla.
- **Tüfəngçilər:** level ≥ 2 olanda 50% ehtimalla 6. Level ≥ 4 olanda, 6 düşməyibsə, 50% ehtimalla 12.
- **Güc əmsalları:**
  - HP: `maxHp * (0.55 + level * 0.08)`.
  - Sürət: ×0.85.
  - Zərər: `dmgMul` 0.8.
  - Reload: ×1.35.
- **Görünüş:** bayraq qırmızıdır, HP bar da qırmızıdır.

### Davranış (hər frame)
- **Oyunçuya məsafə > 460:** düz oyunçuya üz, yelkən tam açıq.
- **Daha yaxında:** oyunçunu öz bortunun qarşısına gətir. İstədiyi istiqamət `angleTo(player) ∓ 90°` olur (hansı bort yaxındırsa). Yelkən: 200-dən yaxında yarım, uzaqda tam.
- **Atəş:**
  - Oyunçu bortun qarşısında (±0.22 rad) və 420-dən yaxındırsa, həmin bortdan atır.
  - Oyunçu burnun qarşısında (±0.15 rad, < 450) və ya arxanın qarşısındadırsa (±0.15 rad, < 420), chaser toplarından atır.
- **Sükan:** `rudder = clamp(angleDiff(want, heading) * 2, −1, 1)`.

---

## 11. İqtisadiyyat və irəliləyiş

- **Başlanğıc:** hər oyun 10 000 qızıl kreditlə başlayır.
- **Batan düşmən:**
  - Xal: `100 * level`.
  - Qızıl sandığı: dəyəri `round(60 + level * 25 + tp.hp * 0.3)`. Sandıq 40 s dənizdə qalır, 55 vahid radiusda toplanır.
- **Level:** hər 3 öldürmədə +1. Level oyunçunu yox, **yalnız düşmənləri** gücləndirir. Oyunçu gücü qızılla tərsanədə alır.
- **Ölüm:** gəmi 2.5 s ərzində batır (şəffaflaşır, kiçilir, fırlanır). 1.8 s sonra gəmi seçimi ekranı açılır.

---

## 12. HUD

- **Sol yuxarı panel:**
  - Gövdə HP bar-ı.
  - Sol və sağ bortun, burun və arxanın reload bar-ları. Hazır olanda sarı, dolanda narıncı olur. Top yoxdursa "yoxdur" yazılır.
  - Yunan odu yanacaq bar-ı.
  - Yelkən % və sürət (kn).
  - Level, xal, çəki %.
  - Gəminin adı, qızıl.
- **Sağ yuxarı:** mini xəritə.
- **Sağ aşağı:** külək kompası.
- **Sol aşağı:** joystick.
- **Yuxarı mərkəz:** "Tərsanə" düyməsi.
- **Hər gəminin üstündə:** HP bar (oyunçu yaşıl, düşmən qırmızı).

---

## 13. Vizual və asset-lər

Bütün qrafika flat, top-down stildədir və prosedur olaraq çəkilib. Asset paketi (**Pirat warship assets.zip**) bunu PNG layer-lər şəklində verir:
- **Ölçü:** 1 oyun vahidi = 4 px. Gəminin burnu +X tərəfə baxır.
- **Layer-lər:** bir gəminin bütün layer-ləri eyni ölçüdədir və pivot mərkəzdədir.
- **Sorting order:** shadow → oars → ram → rudder → hull → armor → crew → marines → guns → sails → flag.
- **Yelkənlər:**
  - Kvadrat yelkən gəminin eninə çəkilir və küləyə görə ±20° fırlanır.
  - Uzununa yelkən gəminin boyuna çəkilir və boom küləyin əsdiyi tərəfə (leeward) açılır.
  - Hər yelkənin 3 vəziyyəti var: furled, half, full.
- **Top görünüşü:**
  - Yüngül top: qısa və nazik.
  - Uzun top: uzun, ucunda halqa.
  - Karronada: qısa və qalın, ağzı yumru.
- **Zireh görünüşü:** mis örtük kənarda mis rəngli zolaq kimi görünür. Dəmir zireh boz lövhələr və pərçimlərdir.
- **Effektlər:** partlayış, top tüstüsü, atəş parıltısı, sıçrayış, Yunan odu, yanma, köpük izi, taxta qırıqları.
- **Rəng palitrası:**
  - Okean: `#0e3a5c` → `#1b5a84`.
  - Taxta: `#5a3a22`.
  - Kətan: `#f3ead6`.
  - Accent: `#d8452e`.
  - Qızıl: `#e0b13e`.
- **Şriftlər:** Pirata One (başlıqlar), Inter (UI).

---

## 14. Prototip

- Tək HTML faylıdır (canvas 2D, vanilla JS). Asset paketində `src/pirat_warship_prototype.html` adı ilə var.
- **Əsas funksiyalar:**
  - `defCfg`, `loadOf`, `applyCfg`: konfiqurasiya və statlar.
  - `slotPos`, `marinePos`: koordinatlar.
  - `volley`, `shoot`: atəş.
  - `moveShip`: fizika, Yunan odu, taran, tüfəngçilər, yanma.
  - `ai`: düşmən davranışı.
  - `randCfg`, `spawnEnemy`: düşmən yaratmaq.
  - `drawShip`: layer-li çəkmə.
- **Data:** bütün rəqəmlər `ship_data.json`-da da var.

---

## 15. Multiplayer arxitekturası (hədəf)

- **Server authoritative.** Client yalnız input göndərir: joystick bucağı və gücü, yelkən, atəş qrupu, Yunan odu basılıb ya yox. Bütün simulyasiyanı server aparır.
- **Tick:** 20–30 Hz.
- **Client tərəfi:**
  - Öz gəmisi üçün **client-side prediction**.
  - Başqa gəmilər üçün **interpolation**.
- **Transport:** WebSocket (SignalR) kifayətdir, çünki gəmilər yavaş və inertialdır. Lazım olsa UDP-yə (LiteNetLib) keçmək olar.
- **LAN:** bir cihaz host olur (həm server, həm client). Digər cihazlar onu UDP broadcast ilə tapır.
- **Online:** .NET dedicated server. Simulyasiya kodu client ilə server arasında paylaşılır.
- **Tərsanə:** gəmi konfiqurasiyası (`ShipConfig`) server-də JSON kimi saxlanılır. Hər dəyişikliyi server yoxlayır: qiymət, çəki, yuva tipi, Yunan odunun yalnız burunda olması, avar üçün L ≤ 95.
- **Backend:**
  - Auth: guest + Google Play Games / Game Center, sonra JWT.
  - DB: PostgreSQL və ya MS SQL (user-lər, gəmilər, match history).
  - Leaderboard: Redis sorted set; xalı yalnız server yazır.
  - Matchmaking: Redis-də növbə.

---

## 16. Unity-də struktur (tövsiyə)

- **ScriptableObject-lər:**
  - `HullDefinition`: L, W, yuvalar, cap, maxMasts, statlar.
  - `ModuleDefinition`: top, zireh, takelaj və s.
- **`ShipConfig`:** serializable class, JSON kimi saxlanılır.
- **`ShipStats`:** təmiz C# class-dır (`applyCfg` və `loadOf` məntiqi). Client və server eyni kodu işlədir.
- **Gəmi prefab-ı:** root-un altında hər layer üçün SpriteRenderer var. Toplar slot mövqelərində runtime-da yaradılır.
- **Data-driven dizayn:** yeni top və ya hissə əlavə etmək üçün kod yox, data dəyişsin.

---

## 17. Roadmap

| Mərhələ | Məzmun |
|---|---|
| **1. İndi** | Yelkən dövrü, redaktor, single player (bot-larla) |
| **2** | LAN multiplayer (2–10 oyunçu) |
| **3** | Online dedicated server, auth, DB, leaderboard |
| **4** | Ada bazası (Clash of Clans tipli): tərsanə binası (səviyyəsi gövdə siniflərini və dövrləri açır), limandakı gəmilər adanı qoruyur, digər adalara hücum. **Ada hücumları asinxron** olur (müdafiəni AI aparır), açıq dənizdə PvP isə real-time qalır |
| **5** | Dövrlər (gəmi təkamülü), aşağıdakı cədvələ bax |

**Dövrlər.** Yuvalar (hardpoint) eyni qalır, onlara qoyulan modullar dəyişir.

| Dövr | Gövdə | Hərəkət | Silah yuvaları | Müdafiə |
|---|---|---|---|---|
| Yelkən | Taxta, mis örtük | Yelkən, avar | Bort topları, chaser | Taxta |
| Buxar / ironclad | Dəmir | Buxar maşını + pərvanə | Fırlanan turret | Zireh, taran |
| Dreadnought | Polad | Turbin | Böyük turret-lər | Zirehli kəmər |
| Müasir | Polad / kompozit | Qaz turbini | VLS raketləri, CIWS | Radar, elektron müharibə (EW) |

Gələcək resurslar: **enerji / yanacaq** (buxar dövrü) və **elektrik gücü** (müasir dövr). `ModuleDefinition`-da bunlar ümumi "resource cost" kimi nəzərdə tutulsun.

---

## 18. Açıq məsələlər və ideyalar

- **"Raking" bonusu:** burundan və ya arxadan vurulan gəmiyə əlavə zərər. Tarixdə ən təhlükəli atəş bu idi.
- **Abordaj (boarding):** düşmən gəmisinə atlanıb onu ələ keçirmək. Hələ qərar verilməyib.
- **Adalar** yenidən aktivləşdirilməli. Ada bazası sistemi ilə əlaqələndirilsin.
- **Hissələrə zərər:** mast sınır, sükan zədələnir, toplar sıradan çıxır (chase gun-ların tarixi məqsədi düşmənin takelajını vurmaq idi).
- **Balans:** rəqəmlər prototip üçündür, playtest ilə tənzimlənməlidir.
- **Bazar:** oxşar oyunlar var (Plunder, Pirates.io, Pirate Code). Fərqləndirici xüsusiyyətlər: LAN rejimi, külək və takelaj taktikası, tarixi gəmilər və gəmi redaktoru, stabil networking.
