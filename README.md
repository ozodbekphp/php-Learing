# PHP — Noldan Professional Darajagacha
## To'liq O'quv Qo'llanma (Real Loyihalar bilan)

> **Muallif:** Claude AI  
> **Daraja:** Boshlang'ich → O'rta → Ilg'or  
> **Maqsad:** PHP ni amaliy, real loyihalar orqali o'rganish

---

## MUNDARIJA

1. [PHP Nima va Nima Uchun?](#1-php-nima)
2. [O'rnatish va Muhit](#2-ornatish)
3. [Sintaksis Asoslari](#3-sintaksis)
4. [O'zgaruvchilar va Ma'lumot Turlari](#4-ozgaruvchilar)
5. [Operatorlar](#5-operatorlar)
6. [Shartli Operatorlar](#6-shartli)
7. [Tsikllar (Loops)](#7-tsikllar)
8. [Funksiyalar](#8-funksiyalar)
9. [Stringlar (Matnlar)](#9-stringlar)
10. [Arraylar (Massivlar)](#10-arraylar)
11. [Fayl bilan Ishlash](#11-fayllar)
12. [Formlar va POST/GET](#12-formlar)
13. [OOP — Ob'ektga Yo'naltirilgan Dasturlash](#13-oop)
14. [Ma'lumotlar Bazasi (MySQL + PDO)](#14-malumotlar-bazasi)
15. [Session va Cookie](#15-session-cookie)
16. [Error Handling](#16-xatoliklar)
17. [Real Loyiha: Blog Tizimi](#17-real-loyiha)

---

## 1. PHP NIMA? {#1-php-nima}

PHP — "PHP: Hypertext Preprocessor" deb ataladi. Server tomonida ishlaydigan skript tili.

### PHP qanday ishlaydi?

```
Foydalanuvchi brauzer → Server (PHP kod ishlaydi) → HTML javob qaytadi
```

### PHP nimaga ishlatiladi?

- **Veb-saytlar** — WordPress, Facebook (dastlab), Wikipedia backend
- **API** — mobil ilovalar uchun backend
- **E-commerce** — Magento, WooCommerce
- **CMS** — Drupal, Joomla
- **Admin panellar**

### Birinchi PHP fayl

```php
<?php
// Bu PHP kodi
echo "Salom, Dunyo!";
?>
```

**Real loyihada:** Har bir `.php` fayl `<?php` bilan boshlanadi. Ko'pincha yopuvchi `?>` ishlatilmaydi — bu standart amaliyot.

---

## 2. O'RNATISH VA MUHIT {#2-ornatish}

### Lokal muhit o'rnatish

**XAMPP (Windows/Mac/Linux):**
```
xampp.apachefriends.org → yuklab oling → o'rnating
Apache va MySQL ni yoqing
C:/xampp/htdocs/ papkasiga fayllaringizni qo'ying
```

**PHP versiyasini tekshirish:**
```bash
php -v
# PHP 8.2.0 (cli)
```

### Papka strukturasi (real loyiha)

```
my-project/
├── public/          ← Faqat shu papka internet orqali ko'rinadi
│   ├── index.php
│   ├── css/
│   └── js/
├── src/             ← PHP klasslar
├── config/          ← Sozlamalar
├── templates/       ← HTML shablonlar
└── vendor/          ← Composer paketlar
```

---

## 3. SINTAKSIS ASOSLARI {#3-sintaksis}

### PHP teglar

```php
<?php
// Standart PHP kod
echo "Salom";
?>

<!-- HTML ichida PHP -->
<p><?= "Bu matn" ?></p>
<!-- <?= ... ?> — echo ning qisqa yozuvi -->
```

### Izohlar (Comments)

```php
<?php
// Bir qatorli izoh

# Bash uslubidagi izoh (PHP da ham ishlaydi)

/*
  Ko'p qatorli
  izoh
*/

/**
 * DocBlock — funksiya/klass uchun hujjat
 * @param string $ism Foydalanuvchi ismi
 * @return string Salomlashish matni
 */
function salomlash(string $ism): string {
    return "Salom, $ism!";
}
```

### echo va print

```php
<?php
echo "Salom";           // Matn chiqarish
echo "Salom", " Dunyo"; // Bir nechta qiymat (vergul bilan)
print "Salom";          // echo ga o'xshash, lekin bitta argument
echo 42;                // Sonni chiqarish
echo true;              // 1 chiqaradi
echo false;             // Hech narsa chiqarmaydi
echo null;              // Hech narsa chiqarmaydi

// var_dump — debug uchun (tur va qiymatni ko'rsatadi)
var_dump("salom");      // string(5) "salom"
var_dump(42);           // int(42)
var_dump(true);         // bool(true)
var_dump([1, 2, 3]);    // array(3) { ... }

// print_r — array va objectlarni ko'rsatish
print_r([1, 2, 3]);
// Array ( [0] => 1 [1] => 2 [2] => 3 )
```

---

## 4. O'ZGARUVCHILAR VA MA'LUMOT TURLARI {#4-ozgaruvchilar}

### O'zgaruvchi e'lon qilish

```php
<?php
$ism = "Ali";
$yosh = 25;
$narx = 19.99;
$faol = true;
$hechnarsa = null;
```

**Qoidalar:**
- `$` belgisi bilan boshlanadi
- Harf yoki `_` bilan davom etadi (son bilan emas)
- Katta-kichik harfga sezgir: `$Ism` ≠ `$ism`

### Ma'lumot turlari

```php
<?php
// 1. STRING — Matn
$ism = "Ali";
$familiya = 'Valiyev';  // Yoki bitta qo'shtirnoq

// 2. INTEGER — Butun son
$yosh = 25;
$salbiy = -10;
$katta = 1_000_000;  // PHP 7.4+ dan: o'qishni osonlashtirish uchun

// 3. FLOAT — O'nli son
$narx = 19.99;
$pi = 3.14159;

// 4. BOOLEAN — Mantiqiy
$kirdi = true;
$chiqdi = false;

// 5. NULL — Qiymat yo'q
$hechnarsa = null;

// 6. ARRAY — Massiv
$ranglar = ["qizil", "yashil", "ko'k"];

// 7. OBJECT — Ob'ekt
$sana = new DateTime();

// Turni tekshirish
var_dump(gettype($ism));    // string
var_dump(gettype($yosh));   // integer
var_dump(gettype($narx));   // double (float)
var_dump(gettype($kirdi));  // boolean
var_dump(gettype(null));    // NULL
```

### Tur o'zgartirish (Type Casting)

```php
<?php
$son = "42";         // String
$haqiqiy = (int) $son;    // Integer ga o'tkazish → 42
$suzuvchi = (float) $son; // Float ga → 42.0
$matn = (string) 42;      // String ga → "42"
$mantiq = (bool) "";      // Bool ga → false
$mantiq2 = (bool) "salom"; // Bool ga → true

// Real loyihada: Form orqali kelgan qiymatlar doim string bo'ladi
$_POST['yosh'] = "25";    // Bu string!
$yosh = (int) $_POST['yosh']; // Shuning uchun int ga o'tkazish kerak

// intval, floatval, strval funksiyalari
$son = intval("42abc");   // 42 — boshidagi sonni oladi
$son2 = intval("abc");    // 0
```

### O'zgaruvchilar bilan amallar

```php
<?php
// isset — o'zgaruvchi mavjudmi va null emasmi?
$ism = "Ali";
var_dump(isset($ism));       // true
var_dump(isset($nomavjud));  // false

// empty — bo'shmi?
var_dump(empty(""));         // true
var_dump(empty(0));          // true
var_dump(empty(null));       // true
var_dump(empty("Ali"));      // false
var_dump(empty(42));         // false

// unset — o'zgaruvchini o'chirish
$x = 10;
unset($x);
var_dump(isset($x));         // false

// Real loyihada: Form maydonlarini tekshirish
if (!empty($_POST['ism'])) {
    $ism = htmlspecialchars($_POST['ism']); // XSS dan himoya
    echo "Salom, $ism!";
}
```

### Doimiylar (Constants)

```php
<?php
// define() bilan
define('SAYT_NOMI', 'Mening Saytim');
define('MAX_FAYL', 5 * 1024 * 1024); // 5MB

// const bilan (klass ichida ham ishlaydi)
const DB_HOST = 'localhost';
const DB_NOMI = 'mening_db';

echo SAYT_NOMI;  // Mening Saytim ($ belgisi yo'q!)

// PHP ning o'z doimiylari
echo PHP_EOL;    // Yangi qator
echo PHP_INT_MAX; // 9223372036854775807
echo PHP_VERSION; // 8.2.0

// Real loyihada: config faylda
// config/database.php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', 'maxfiy');
define('DB_NAME', 'blog_db');
```

---

## 5. OPERATORLAR {#5-operatorlar}

### Arifmetik operatorlar

```php
<?php
$a = 10;
$b = 3;

echo $a + $b;   // 13 — qo'shish
echo $a - $b;   // 7  — ayirish
echo $a * $b;   // 30 — ko'paytirish
echo $a / $b;   // 3.333... — bo'lish
echo $a % $b;   // 1  — qoldiq (modulo)
echo $a ** $b;  // 1000 — darajaga ko'tarish

// Qisqa yozuvlar
$x = 5;
$x += 3;   // $x = $x + 3 → 8
$x -= 2;   // $x = $x - 2 → 6
$x *= 4;   // $x = $x * 4 → 24
$x /= 6;   // $x = $x / 6 → 4
$x %= 3;   // $x = $x % 3 → 1

// Inkrement/Dekrement
$i = 0;
$i++;  // $i = 1 (bitta oshirish)
$i--;  // $i = 0 (bitta kamaytirish)
++$i;  // Oldin oshiradi, keyin ishlatadi
$i++;  // Oldin ishlatadi, keyin oshiradi

// Real loyiha: sahifa raqamini hisoblash
$jami_yozuvlar = 100;
$har_sahifada = 10;
$jami_sahifalar = ceil($jami_yozuvlar / $har_sahifada); // 10
```

### Taqqoslash operatorlari

```php
<?php
// == tenglik (faqat qiymat)
var_dump(1 == "1");   // true (tur tekshirilmaydi!)
var_dump(0 == false); // true

// === qat'iy tenglik (qiymat + tur)
var_dump(1 === "1");   // false (int va string farqli)
var_dump(1 === 1);     // true

// != teng emas
var_dump(1 != 2);    // true

// !== qat'iy teng emas
var_dump(1 !== "1"); // true

// Taqqoslash
var_dump(5 > 3);    // true
var_dump(5 < 3);    // false
var_dump(5 >= 5);   // true
var_dump(5 <= 4);   // false

// Spaceship operatori <=> (PHP 7+)
echo 1 <=> 2;  // -1 (kichik)
echo 2 <=> 2;  // 0  (teng)
echo 3 <=> 2;  // 1  (katta)
// Saralashda foydali: usort($array, fn($a,$b) => $a <=> $b)

// Real loyiha: Foydalanuvchi yoshini tekshirish
$yosh = (int) $_POST['yosh'];
if ($yosh >= 18) {
    echo "Katta yoshli";
} else {
    echo "Voyaga etmagan";
}
```

### Mantiqiy operatorlar

```php
<?php
// && va AND — ikkalasi ham true bo'lsa
var_dump(true && true);   // true
var_dump(true && false);  // false

// || va OR — biri true bo'lsa
var_dump(true || false);  // true
var_dump(false || false); // false

// ! — inkor
var_dump(!true);          // false
var_dump(!false);         // true

// Real loyiha: Login tekshirish
$login_nomi = $_POST['login'] ?? '';
$parol = $_POST['parol'] ?? '';

if (!empty($login_nomi) && !empty($parol)) {
    // Ikkisi ham to'ldirilgan
    // Ma'lumotlar bazasida tekshirish...
}

// Ko'p shart
$yosh = 20;
$a_fuqarosi = true;

if ($yosh >= 18 && $a_fuqarosi) {
    echo "Saylovda qatnasha oladi";
}
```

### String operatorlari

```php
<?php
// . — birlashtirish (concatenation)
$ism = "Ali";
$familiya = "Valiyev";
$toliiq_ism = $ism . " " . $familiya; // "Ali Valiyev"

// .= — qo'shib birlashtirish
$matn = "Salom";
$matn .= ", dunyo!"; // "Salom, dunyo!"

// String ichiga o'zgaruvchi (double quotes)
echo "Ism: $ism";           // Ism: Ali
echo "Ism: {$ism}";         // Ism: Ali (murakkab ifodalar uchun)
echo 'Ism: $ism';           // Ism: $ism (single quotes — o'zgaruvchi ishlamaydi!)

// Real loyiha: SQL query yaratish (PDO bilan)
$jadval = "users";
$shart = "id = :id";
$sql = "SELECT * FROM {$jadval} WHERE {$shart}";
```

### Null operatorlari

```php
<?php
// ?? — Null coalescing (PHP 7+)
$ism = $_GET['ism'] ?? "Mehmon"; // ism yo'q bo'lsa "Mehmon"

// ??= — Null coalescing assignment (PHP 7.4+)
$konfiguratsiya['rang'] ??= "ko'k"; // Agar yo'q bo'lsa o'rnatadi

// ?: — Ternary (qisqa if-else)
$yoshmi = ($yosh < 18) ? "Yosh" : "Katta";

// ?-> — Nullsafe (PHP 8+)
$foydalanuvchi = User::topish($id); // null bo'lishi mumkin
$manzil = $foydalanuvchi?->profil()?->manzil; // Null bo'lsa xato bermaydi
```

---

## 6. SHARTLI OPERATORLAR {#6-shartli}

### if — elseif — else

```php
<?php
$ball = 75;

if ($ball >= 90) {
    echo "A'lo";
} elseif ($ball >= 70) {
    echo "Yaxshi";
} elseif ($ball >= 50) {
    echo "Qoniqarli";
} else {
    echo "Qoniqarsiz";
}
```

### Match ifodalari (PHP 8+)

```php
<?php
$holat_kodi = 404;

$xabar = match($holat_kodi) {
    200 => "OK",
    301 => "Doimiy yo'naltirish",
    404 => "Topilmadi",
    500 => "Server xatosi",
    default => "Noma'lum holat"
};

echo $xabar; // Topilmadi

// Match qat'iy taqqoslaydi (===)
// Switch dan farqi: return qiymati bor, har bir case break shart emas
```

### Switch

```php
<?php
$kun = "Dushanba";

switch ($kun) {
    case "Shanba":
    case "Yakshanba":
        echo "Dam olish kuni";
        break;
    case "Dushanba":
        echo "Ish kuni boshlandi";
        break;
    default:
        echo "Oddiy ish kuni";
}
```

### Ternary va qisqa yozuvlar

```php
<?php
// Ternary
$ism = isset($_GET['ism']) ? $_GET['ism'] : "Mehmon";

// Qisqa (PHP 5.3+)
$ism = $_GET['ism'] ?? "Mehmon"; // Null coalescing (yangi yo'l)

// Real loyiha: Foydalanuvchi nomi ko'rsatish
function foydalanuvchi_nomi(?string $ism, ?string $email): string {
    return $ism ?? $email ?? "Noma'lum foydalanuvchi";
}

echo foydalanuvchi_nomi(null, "ali@gmail.com"); // ali@gmail.com
echo foydalanuvchi_nomi("Ali", null);           // Ali
echo foydalanuvchi_nomi(null, null);            // Noma'lum foydalanuvchi
```

### Real loyiha: Ruxsat tekshirish tizimi

```php
<?php
function ruxsat_tekshir(string $rol, string $harakat): bool {
    $ruxsatlar = [
        'admin'     => ['o\'qish', 'yozish', 'o\'chirish', 'boshqarish'],
        'muharrir'  => ['o\'qish', 'yozish'],
        'mehmon'    => ['o\'qish'],
    ];

    return in_array($harakat, $ruxsatlar[$rol] ?? []);
}

$joriy_rol = "muharrir";

if (ruxsat_tekshir($joriy_rol, 'yozish')) {
    echo "Maqola yozishingiz mumkin";
} elseif (ruxsat_tekshir($joriy_rol, 'o\'qish')) {
    echo "Faqat o'qishingiz mumkin";
} else {
    echo "Ruxsat yo'q";
}
```

---

## 7. TSIKLLAR (LOOPS) {#7-tsikllar}

### while tsikli

```php
<?php
$i = 1;
while ($i <= 5) {
    echo $i . " ";
    $i++;
}
// 1 2 3 4 5

// Real loyiha: Ma'lumotlar bazasidan sahifalab o'qish
$sahifa = 1;
$har_sahifada = 10;

while ($sahifa <= $jami_sahifalar) {
    $offset = ($sahifa - 1) * $har_sahifada;
    $natijalar = $db->query("SELECT * FROM maqolalar LIMIT 10 OFFSET $offset");
    // natijalarni qayta ishlash...
    $sahifa++;
}
```

### do-while tsikli

```php
<?php
// Kamida bir marta bajariladi
$son = 1;
do {
    echo $son . " ";
    $son++;
} while ($son <= 5);
// 1 2 3 4 5

// Real loyiha: Foydalanuvchi kirish urinishi
$urinishlar = 0;
do {
    $login = $_POST['login'] ?? '';
    $parol = $_POST['parol'] ?? '';
    $urinishlar++;
    
    if ($urinishlar >= 3) {
        echo "Ko'p urinish! Keyinroq urinib ko'ring.";
        break;
    }
} while (!tekshir_login($login, $parol));
```

### for tsikli

```php
<?php
for ($i = 0; $i < 5; $i++) {
    echo $i . " ";
}
// 0 1 2 3 4

// Orqaga sanash
for ($i = 10; $i >= 0; $i--) {
    echo $i . " ";
}

// Real loyiha: Jadval yaratish
echo "<table>";
for ($qator = 1; $qator <= 3; $qator++) {
    echo "<tr>";
    for ($ustun = 1; $ustun <= 3; $ustun++) {
        echo "<td>" . ($qator * $ustun) . "</td>";
    }
    echo "</tr>";
}
echo "</table>";

// Sahifa raqamlari
$joriy = 3;
$jami = 10;
echo "<nav>";
for ($p = 1; $p <= $jami; $p++) {
    $faol = ($p === $joriy) ? ' class="faol"' : '';
    echo "<a href='?sahifa=$p'$faol>$p</a> ";
}
echo "</nav>";
```

### foreach tsikli

```php
<?php
// Array ustida
$mevalar = ["olma", "nok", "banan"];
foreach ($mevalar as $meva) {
    echo $meva . "\n";
}

// Kalit-qiymat bilan
$odam = ["ism" => "Ali", "yosh" => 25, "shahar" => "Toshkent"];
foreach ($odam as $kalit => $qiymat) {
    echo "$kalit: $qiymat\n";
}

// Real loyiha: Mahsulotlar ro'yxati
$mahsulotlar = [
    ["nomi" => "Noutbuk", "narxi" => 8500000, "soni" => 5],
    ["nomi" => "Telefon", "narxi" => 3200000, "soni" => 12],
    ["nomi" => "Quloqchin", "narxi" => 450000, "soni" => 30],
];

$jami_qiymat = 0;
echo "<table border='1'>";
echo "<tr><th>Mahsulot</th><th>Narx</th><th>Soni</th><th>Summa</th></tr>";

foreach ($mahsulotlar as $mahsulot) {
    $summa = $mahsulot['narxi'] * $mahsulot['soni'];
    $jami_qiymat += $summa;
    
    printf(
        "<tr><td>%s</td><td>%s so'm</td><td>%d</td><td>%s so'm</td></tr>",
        htmlspecialchars($mahsulot['nomi']),
        number_format($mahsulot['narxi'], 0, '.', ' '),
        $mahsulot['soni'],
        number_format($summa, 0, '.', ' ')
    );
}
echo "<tr><td colspan='3'><b>JAMI:</b></td><td><b>" . number_format($jami_qiymat, 0, '.', ' ') . " so'm</b></td></tr>";
echo "</table>";
```

### break va continue

```php
<?php
// break — tsiklni to'xtatish
for ($i = 0; $i < 10; $i++) {
    if ($i === 5) break;
    echo $i . " ";
}
// 0 1 2 3 4

// continue — joriy iteratsiyani o'tkazib yuborish
for ($i = 0; $i < 10; $i++) {
    if ($i % 2 === 0) continue; // Juft sonlarni o'tkazib yuborish
    echo $i . " ";
}
// 1 3 5 7 9

// Real loyiha: Birinchi mos mahsulotni topish
function mahsulot_topish(array $mahsulotlar, string $qidiruv): ?array {
    foreach ($mahsulotlar as $mahsulot) {
        if (stripos($mahsulot['nomi'], $qidiruv) !== false) {
            return $mahsulot; // Topilsa qaytarish
        }
    }
    return null; // Topilmasa
}

$topilgan = mahsulot_topish($mahsulotlar, "Nout");
if ($topilgan) {
    echo "Topildi: " . $topilgan['nomi'];
}
```

---

## 8. FUNKSIYALAR {#8-funksiyalar}

### Asosiy funksiya

```php
<?php
// E'lon qilish
function salomlash(): void {
    echo "Salom, Dunyo!";
}

// Chaqirish
salomlash();

// Parametrli funksiya
function ism_bilan_salom(string $ism): string {
    return "Salom, $ism!";
}

echo ism_bilan_salom("Ali"); // Salom, Ali!
```

### Parametrlar

```php
<?php
// Standart qiymat
function narx_formatlash(float $narx, string $valyuta = "so'm"): string {
    return number_format($narx, 0, '.', ' ') . " " . $valyuta;
}

echo narx_formatlash(15000);        // 15 000 so'm
echo narx_formatlash(100, "USD");   // 100 USD

// Ko'p parametr
function manzil_yaratish(
    string $shahar,
    string $ko_cha,
    int $uy,
    ?int $kvartira = null
): string {
    $manzil = "$shahar, $ko_cha $uy-uy";
    if ($kvartira !== null) {
        $manzil .= ", $kvartira-kvartira";
    }
    return $manzil;
}

// Variadic (nechtaligini bilmaydigan) parametrlar
function yig_indi(int ...$sonlar): int {
    return array_sum($sonlar);
}

echo yig_indi(1, 2, 3);       // 6
echo yig_indi(1, 2, 3, 4, 5); // 15
```

### Return turlari

```php
<?php
// PHP 8+ return type deklaratsiya
function yosh_tekshir(int $yosh): bool {
    return $yosh >= 18;
}

function foydalanuvchi_topish(int $id): ?array { // Null yoki array
    // ...
    return null; // Topilmasa
}

// Union types (PHP 8+)
function qiymat_olish(string $kalit): int|string|null {
    // ...
}

// Never — funksiya hech qachon qaytmaydi
function xato_chiqar(string $xabar): never {
    throw new Exception($xabar);
    // exit() ham Never
}
```

### Kuchli funksiya misollari (Real loyiha)

```php
<?php
/**
 * Parolni xavfsiz hash qilish
 */
function parol_xashlash(string $parol): string {
    return password_hash($parol, PASSWORD_BCRYPT, ['cost' => 12]);
}

/**
 * Xashlangan parolni tekshirish
 */
function parol_tekshir(string $parol, string $xash): bool {
    return password_verify($parol, $xash);
}

/**
 * Tasodifiy token yaratish (API key, email tasdiqlash uchun)
 */
function token_yaratish(int $uzunlik = 32): string {
    return bin2hex(random_bytes($uzunlik));
}

/**
 * Slugify — URL uchun matn tozalash
 * "Mening Maqolam!" → "mening-maqolam"
 */
function slugify(string $matn): string {
    // Kirill harflarini lotinga o'tkazish
    $transl = [
        'а'=>'a','б'=>'b','в'=>'v','г'=>'g','д'=>'d',
        'е'=>'e','ж'=>'j','з'=>'z','и'=>'i','й'=>'y',
        'к'=>'k','л'=>'l','м'=>'m','н'=>'n','о'=>'o',
        'п'=>'p','р'=>'r','с'=>'s','т'=>'t','у'=>'u',
        'ф'=>'f','х'=>'x','ц'=>'ts','ч'=>'ch','ш'=>'sh',
        'щ'=>'sch','ъ'=>'','ы'=>'y','ь'=>'','э'=>'e',
        'ю'=>'yu','я'=>'ya',
    ];
    
    $matn = strtr(mb_strtolower($matn), $transl);
    $matn = preg_replace('/[^a-z0-9\-]/', '-', $matn);
    $matn = preg_replace('/-+/', '-', $matn);
    return trim($matn, '-');
}

echo slugify("Mening Maqolam!"); // mening-maqolam

/**
 * Fayl hajmini o'qilishi mumkin formatga o'tkazish
 */
function fayl_hajmi(int $baytlar): string {
    $birliklar = ['B', 'KB', 'MB', 'GB', 'TB'];
    $indeks = 0;
    
    while ($baytlar >= 1024 && $indeks < count($birliklar) - 1) {
        $baytlar /= 1024;
        $indeks++;
    }
    
    return round($baytlar, 2) . ' ' . $birliklar[$indeks];
}

echo fayl_hajmi(1024);         // 1 KB
echo fayl_hajmi(1048576);      // 1 MB
echo fayl_hajmi(2684354560);   // 2.5 GB
```

### Anonymous funksiyalar va Closures

```php
<?php
// Anonymous funksiya
$kvadrat = function(int $son): int {
    return $son ** 2;
};

echo $kvadrat(5); // 25

// use — tashqi o'zgaruvchini olish
$oshirish = 10;
$oshir = function(int $son) use ($oshirish): int {
    return $son + $oshirish;
};

echo $oshir(5); // 15

// Arrow funksiyalar (PHP 7.4+)
$kvadrat = fn($son) => $son ** 2;
echo $kvadrat(4); // 16

// Arrow funksiyalar avtomatik tashqi o'zgaruvchilarni oladi
$chegirma = 20;
$chegirmali_narx = fn($narx) => $narx * (1 - $chegirma / 100);

echo $chegirmali_narx(100000); // 80000

// Real loyiha: array funksiyalari bilan
$mahsulotlar = [
    ['nomi' => 'Noutbuk', 'narxi' => 8500000, 'kategoriya' => 'texnika'],
    ['nomi' => 'Stol', 'narxi' => 1200000, 'kategoriya' => 'mebel'],
    ['nomi' => 'Telefon', 'narxi' => 3200000, 'kategoriya' => 'texnika'],
];

// Filtrlash
$texnikalar = array_filter($mahsulotlar, fn($m) => $m['kategoriya'] === 'texnika');

// Narxlarni olish
$narxlar = array_map(fn($m) => $m['narxi'], $mahsulotlar);

// Eng qimmat narx
$eng_qimmat = max($narxlar); // 8500000

// Saralash
usort($mahsulotlar, fn($a, $b) => $a['narxi'] <=> $b['narxi']);
```

### Rekursiya

```php
<?php
// Faktorial
function faktorial(int $n): int {
    if ($n <= 1) return 1;
    return $n * faktorial($n - 1);
}

echo faktorial(5); // 120 (5*4*3*2*1)

// Real loyiha: Kategoriyalar daraxti
function kategoriya_daraxti(array $kategoriyalar, int $ota_id = 0, int $daraja = 0): void {
    foreach ($kategoriyalar as $kat) {
        if ($kat['ota_id'] === $ota_id) {
            echo str_repeat("  ", $daraja) . "- " . $kat['nomi'] . "\n";
            kategoriya_daraxti($kategoriyalar, $kat['id'], $daraja + 1);
        }
    }
}

$kategoriyalar = [
    ['id' => 1, 'ota_id' => 0, 'nomi' => 'Elektronika'],
    ['id' => 2, 'ota_id' => 1, 'nomi' => 'Telefonlar'],
    ['id' => 3, 'ota_id' => 1, 'nomi' => 'Noutbuklar'],
    ['id' => 4, 'ota_id' => 2, 'nomi' => 'Samsung'],
    ['id' => 5, 'ota_id' => 0, 'nomi' => 'Kiyim'],
];

kategoriya_daraxti($kategoriyalar);
// - Elektronika
//   - Telefonlar
//     - Samsung
//   - Noutbuklar
// - Kiyim
```

---

## 9. STRINGLAR (MATNLAR) {#9-stringlar}

### Muhim string funksiyalari

```php
<?php
$matn = "Salom, Dunyo! PHP o'rganamiz.";

// Uzunlik
echo strlen($matn);           // 30 (baytlar soni)
echo mb_strlen($matn, 'UTF-8'); // UTF-8 uchun (O'zbek harflari)

// Katta/kichik harf
echo strtolower("SALOM");     // salom
echo strtoupper("salom");     // SALOM
echo mb_strtolower("SALOM", 'UTF-8'); // UTF-8 uchun

// Qidirish
echo strpos($matn, "Dunyo");  // 7 (pozitsiya)
echo strrpos($matn, "o");     // Oxirgi "o" pozitsiyasi

// Mavjudmi tekshirish
if (strpos($matn, "PHP") !== false) {
    echo "PHP mavjud";
}
// PHP 8+ yangi yo'l:
if (str_contains($matn, "PHP")) {
    echo "PHP mavjud";
}
if (str_starts_with($matn, "Salom")) {
    echo "Salom bilan boshlanadi";
}
if (str_ends_with($matn, "amiz.")) {
    echo "amiz. bilan tugaydi";
}

// Almashtirish
echo str_replace("Dunyo", "O'zbekiston", $matn);

// Kesish (substring)
echo substr($matn, 0, 5);    // Salom (0 dan 5 ta)
echo mb_substr($matn, 7, 5); // Dunyo

// Bo'shliklarni tozalash
$kirlangan = "  salom  ";
echo trim($kirlangan);       // "salom"
echo ltrim($kirlangan);      // "salom  " (faqat chap)
echo rtrim($kirlangan);      // "  salom" (faqat o'ng)

// Ajratish va birlashtirish
$qatorlar = explode(",", "olma,nok,banan");
// ["olma", "nok", "banan"]

$birlashgan = implode(" | ", $qatorlar);
// "olma | nok | banan"

// Takrorlash
echo str_repeat("*", 5);     // *****
echo str_pad("42", 5, "0", STR_PAD_LEFT); // 00042 (chek raqami uchun)

// Hisoblash
echo str_word_count("Salom dunyo");  // 2
echo substr_count($matn, "o");       // Nechta "o" bor

// Formatlash
echo sprintf("Narx: %'.10d so'm", 5000); // Narx:       5000 so'm
echo number_format(1234567.89, 2, '.', ' '); // 1 234 567.89

printf("Salom, %s! Siz %d yoshdasiz.", "Ali", 25);
// Salom, Ali! Siz 25 yoshdasiz.
```

### Regex (Muntazam ifodalar)

```php
<?php
// Telefon raqamni tekshirish
function telefon_tekshir(string $raqam): bool {
    return (bool) preg_match('/^\+998[0-9]{9}$/', $raqam);
}

var_dump(telefon_tekshir("+998901234567")); // true
var_dump(telefon_tekshir("901234567"));     // false

// Email tekshirish
function email_tekshir(string $email): bool {
    return (bool) filter_var($email, FILTER_VALIDATE_EMAIL);
}

// Matndan raqamlarni ajratib olish
$matn = "Narx: 15 000 so'm, chegirma 20%";
preg_match_all('/\d+/', $matn, $mosliklar);
print_r($mosliklar[0]); // ["15", "000", "20"]

// Almashtirish
$tozalangan = preg_replace('/[^a-zA-Z0-9\s]/', '', "Hello! World @ 2024");
echo $tozalangan; // Hello World 2024

// Real loyiha: URL dan parametrlarni ajratish
$url = "https://sayt.uz/maqola/php-kursi?sahifa=2&tur=yangi";
preg_match('/\/maqola\/([^?]+)/', $url, $mos);
echo $mos[1]; // php-kursi
```

### Real loyiha: Validatsiya klass

```php
<?php
class Validatsiya {
    private array $xatolar = [];
    
    public function email(string $qiymat, string $maydon = 'email'): static {
        if (!filter_var($qiymat, FILTER_VALIDATE_EMAIL)) {
            $this->xatolar[$maydon] = "Noto'g'ri email manzil";
        }
        return $this;
    }
    
    public function uzunlik(string $qiymat, int $min, int $max, string $maydon): static {
        $uzunlik = mb_strlen($qiymat);
        if ($uzunlik < $min || $uzunlik > $max) {
            $this->xatolar[$maydon] = "$maydon $min-$max belgi orasida bo'lishi kerak";
        }
        return $this;
    }
    
    public function telefon(string $qiymat, string $maydon = 'telefon'): static {
        if (!preg_match('/^\+998[0-9]{9}$/', $qiymat)) {
            $this->xatolar[$maydon] = "Telefon +998XXXXXXXXX formatida bo'lishi kerak";
        }
        return $this;
    }
    
    public function muvaffaqiyatli(): bool {
        return empty($this->xatolar);
    }
    
    public function xatolarni_olish(): array {
        return $this->xatolar;
    }
}

// Ishlatish
$valid = new Validatsiya();
$valid
    ->email($_POST['email'] ?? '')
    ->uzunlik($_POST['ism'] ?? '', 2, 50, 'ism')
    ->telefon($_POST['telefon'] ?? '');

if ($valid->muvaffaqiyatli()) {
    echo "Barcha ma'lumotlar to'g'ri";
} else {
    foreach ($valid->xatolarni_olish() as $maydon => $xato) {
        echo "<p class='xato'>$maydon: $xato</p>";
    }
}
```

---

## 10. ARRAYLAR (MASSIVLAR) {#10-arraylar}

Bu bo'lim eng muhim bo'lim — PHP da deyarli hamma narsa array bilan ishlaydi!

### Array turlari

```php
<?php
// 1. Ketma-ket array (Indexed)
$ranglar = ["qizil", "yashil", "ko'k"];
$ranglar[] = "sariq"; // Oxiriga qo'shish

echo $ranglar[0]; // qizil
echo $ranglar[3]; // sariq

// 2. Assotsiativ array (Kalit-qiymat)
$foydalanuvchi = [
    "ism"    => "Ali",
    "yosh"   => 25,
    "shahar" => "Toshkent",
    "faol"   => true,
];

echo $foydalanuvchi["ism"]; // Ali

// 3. Ko'p o'lchamli array
$o'quvchilar = [
    [
        "ism"   => "Ali",
        "ball"  => [85, 90, 78],
        "sinf"  => "10A"
    ],
    [
        "ism"   => "Vali",
        "ball"  => [92, 88, 95],
        "sinf"  => "10B"
    ],
];

echo $o'quvchilar[0]["ism"];        // Ali
echo $o'quvchilar[0]["ball"][1];    // 90
echo $o'quvchilar[1]["sinf"];       // 10B
```

### Array yaratish usullari

```php
<?php
// Klassik
$a = array(1, 2, 3);
// Zamonaviy (tavsiya etiladi)
$a = [1, 2, 3];

// range() — ketma-ket sonlar/harflar
$sonlar = range(1, 10);      // [1,2,3,4,5,6,7,8,9,10]
$toq = range(1, 10, 2);      // [1,3,5,7,9]
$harflar = range('a', 'e');  // ['a','b','c','d','e']

// array_fill() — bir qiymat bilan to'ldirish
$nollar = array_fill(0, 5, 0);  // [0,0,0,0,0]

// array_combine() — ikki arraydan kalit-qiymat
$kalitlar = ['a', 'b', 'c'];
$qiymatlar = [1, 2, 3];
$birlashgan = array_combine($kalitlar, $qiymatlar);
// ['a'=>1, 'b'=>2, 'c'=>3]

// compact() — o'zgaruvchilardan array
$ism = "Ali";
$yosh = 25;
$shahar = "Toshkent";
$ma'lumot = compact('ism', 'yosh', 'shahar');
// ['ism'=>'Ali', 'yosh'=>25, 'shahar'=>'Toshkent']

// extract() — arraydan o'zgaruvchilar
extract(['rang' => 'qizil', 'hajm' => 'katta']);
echo $rang;  // qizil
echo $hajm;  // katta
```

### Elementlar bilan ishlash

```php
<?php
$mevalar = ["olma", "nok", "banan", "uzum"];

// Qo'shish
array_push($mevalar, "shaftoli");  // Oxiriga
$mevalar[] = "gilos";              // Qisqaroq yo'l
array_unshift($mevalar, "anor");   // Boshiga

// O'chirish
$oxirgi = array_pop($mevalar);    // Oxirgisini o'chiradi va qaytaradi
$birinchi = array_shift($mevalar); // Birinchisini o'chiradi va qaytaradi

// O'rta elementni o'chirish
unset($mevalar[2]); // Indeks 2 ni o'chiradi, lekin indekslar buzilib qoladi
$mevalar = array_values($mevalar); // Indekslarni qayta tartibga keltirish

// array_splice() — qo'shish/o'chirish
$mevalar = ["olma", "nok", "banan"];
array_splice($mevalar, 1, 1); // Indeks 1 dan, 1 ta o'chiradi
// ["olma", "banan"]

array_splice($mevalar, 1, 0, ["gilos", "uzum"]); // Indeks 1 dan, 0 o'chirib, 2 ta qo'shish
// ["olma", "gilos", "uzum", "banan"]

// Qidiruv
$bor = in_array("olma", $mevalar);           // bool
$indeks = array_search("olma", $mevalar);    // indeks yoki false
```

### Array funksiyalari (Eng muhimlari)

```php
<?php
$sonlar = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5];

// Saralash
sort($sonlar);          // O'sish tartibida (indekslarni qayta beradi)
rsort($sonlar);         // Kamayish tartibida
asort($sonlar);         // O'sish, indekslarni saqlaydi
arsort($sonlar);        // Kamayish, indekslarni saqlaydi
ksort($massiv);         // Kalitlar bo'yicha o'sish
krsort($massiv);        // Kalitlar bo'yicha kamayish

// Maxsus saralash
usort($mahsulotlar, function($a, $b) {
    return $a['narxi'] <=> $b['narxi']; // Narx bo'yicha
});

// Statistika
echo count($sonlar);    // 11
echo min($sonlar);      // 1
echo max($sonlar);      // 9
echo array_sum($sonlar); // 44
echo array_product([1, 2, 3, 4]); // 24

// Noyob qiymatlar
$noyob = array_unique($sonlar); // Takrorlarni olib tashlaydi

// Kesish
$birinchi_uchta = array_slice($sonlar, 0, 3);   // [3,1,4]
$so_ngi_uchta = array_slice($sonlar, -3);         // [3,5]

// Birlashtirish
$a = [1, 2, 3];
$b = [4, 5, 6];
$c = array_merge($a, $b);    // [1,2,3,4,5,6]
$d = [...$a, ...$b];          // Spread operatori (PHP 7.4+)

// Assotsiativ birlashtirish
$default = ['rang' => 'qizil', 'hajm' => 'M', 'narxi' => 100];
$kiritilgan = ['rang' => 'ko\'k', 'narxi' => 150];
$natija = array_merge($default, $kiritilgan);
// ['rang'=>'ko\'k', 'hajm'=>'M', 'narxi'=>150]

// PHP 8+ union:
$natija = $default + $kiritilgan; // Farq: kiritilgan ustun turadi
```

### array_map, array_filter, array_reduce

```php
<?php
$sonlar = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// array_map — har bir elementga funksiya qo'llash
$kvadratlar = array_map(fn($son) => $son ** 2, $sonlar);
// [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

// Bir nechta array bilan
$a = [1, 2, 3];
$b = [10, 20, 30];
$yig_indi = array_map(fn($x, $y) => $x + $y, $a, $b);
// [11, 22, 33]

// array_filter — shart bo'yicha filtrlash
$juftlar = array_filter($sonlar, fn($son) => $son % 2 === 0);
// [2, 4, 6, 8, 10]

$kattalari = array_filter($sonlar, fn($son) => $son > 5);
// [6, 7, 8, 9, 10]

// Bo'sh qiymatlarni filtrlash
$ma'lumotlar = ["Ali", "", null, "Vali", false, 0, "Sali"];
$tozalangan = array_filter($ma'lumotlar); // Bo'sh/false qiymatlarni olib tashlaydi
// ["Ali", "Vali", "Sali"]

// array_reduce — bitta qiymatga kamaytirish
$jami = array_reduce($sonlar, fn($carry, $item) => $carry + $item, 0);
// 55

$faktorial = array_reduce(range(1, 5), fn($carry, $item) => $carry * $item, 1);
// 120

// Real loyiha: Buyurtmani hisoblash
$savat = [
    ['mahsulot' => 'Noutbuk', 'narxi' => 8500000, 'soni' => 1],
    ['mahsulot' => 'Sichqoncha', 'narxi' => 150000, 'soni' => 2],
    ['mahsulot' => 'Klaviatura', 'narxi' => 280000, 'soni' => 1],
];

$jami = array_reduce($savat, function($carry, $element) {
    return $carry + ($element['narxi'] * $element['soni']);
}, 0);

echo number_format($jami, 0, '.', ' ') . " so'm";
// 8 930 000 so'm
```

### Array bilan ishlash — Amaliy misollar

```php
<?php
// ===== MISOL 1: Foydalanuvchilarni qayta ishlash =====

$foydalanuvchilar = [
    ['id' => 1, 'ism' => 'Ali', 'yosh' => 20, 'faol' => true],
    ['id' => 2, 'ism' => 'Vali', 'yosh' => 17, 'faol' => false],
    ['id' => 3, 'ism' => 'Sali', 'yosh' => 25, 'faol' => true],
    ['id' => 4, 'ism' => 'Qori', 'yosh' => 15, 'faol' => true],
];

// Faol, 18+ yoshli foydalanuvchilar
$kattalar = array_filter($foydalanuvchilar, 
    fn($u) => $u['faol'] && $u['yosh'] >= 18
);

// Faqat ismlarni olish
$ismlar = array_map(fn($u) => $u['ism'], $kattalar);
// ['Ali', 'Sali']

// ID bo'yicha indekslash (tez qidirish uchun)
$id_indeks = array_column($foydalanuvchilar, null, 'id');
$foydalanuvchi = $id_indeks[3]; // Sali ni topish

// ===== MISOL 2: Statistika =====

$buyurtmalar = [
    ['sana' => '2024-01', 'summa' => 500000],
    ['sana' => '2024-01', 'summa' => 300000],
    ['sana' => '2024-02', 'summa' => 700000],
    ['sana' => '2024-02', 'summa' => 200000],
    ['sana' => '2024-03', 'summa' => 900000],
];

// Oylik jami
$oylik_jami = [];
foreach ($buyurtmalar as $buyurtma) {
    $oylik_jami[$buyurtma['sana']] = 
        ($oylik_jami[$buyurtma['sana']] ?? 0) + $buyurtma['summa'];
}
// ['2024-01' => 800000, '2024-02' => 900000, '2024-03' => 900000]

// ===== MISOL 3: Mahsulotlarni kategoriyalash =====

$mahsulotlar = [
    ['nomi' => 'iPhone', 'kategoriya' => 'telefon', 'narxi' => 12000000],
    ['nomi' => 'Samsung', 'kategoriya' => 'telefon', 'narxi' => 8000000],
    ['nomi' => 'MacBook', 'kategoriya' => 'noutbuk', 'narxi' => 25000000],
    ['nomi' => 'HP', 'kategoriya' => 'noutbuk', 'narxi' => 9000000],
];

// Kategoriya bo'yicha guruhlash
$guruhlangan = [];
foreach ($mahsulotlar as $mahsulot) {
    $guruhlangan[$mahsulot['kategoriya']][] = $mahsulot;
}

// Yoki array_reduce bilan:
$guruhlangan = array_reduce($mahsulotlar, function($carry, $mahsulot) {
    $carry[$mahsulot['kategoriya']][] = $mahsulot;
    return $carry;
}, []);

// ===== MISOL 4: array_column (juda foydali!) =====

$xodimlar = [
    ['id' => 1, 'ism' => 'Ali', 'boʻlim' => 'IT'],
    ['id' => 2, 'ism' => 'Vali', 'boʻlim' => 'HR'],
    ['id' => 3, 'ism' => 'Sali', 'boʻlim' => 'IT'],
];

// Faqat ismlarni olish
$ismlar = array_column($xodimlar, 'ism');
// ['Ali', 'Vali', 'Sali']

// ID bo'yicha indekslash
$id_bilan = array_column($xodimlar, null, 'id');
// [1 => [...Ali...], 2 => [...Vali...], 3 => [...Sali...]]

// Ism: bo'lim
$ism_bolim = array_column($xodimlar, 'boʻlim', 'ism');
// ['Ali' => 'IT', 'Vali' => 'HR', 'Sali' => 'IT']

// ===== MISOL 5: Array tekshirish =====

// Barchasi shartni qanoatlantiradimi?
$barchasi_katta = array_reduce(
    $foydalanuvchilar, 
    fn($carry, $u) => $carry && $u['yosh'] >= 18, 
    true
); // false (Vali va Qori yosh)

// PHP 8.1+ da built-in yo'q, lekin qo'lda:
function array_every(array $arr, callable $fn): bool {
    foreach ($arr as $element) {
        if (!$fn($element)) return false;
    }
    return true;
}

function array_some(array $arr, callable $fn): bool {
    foreach ($arr as $element) {
        if ($fn($element)) return true;
    }
    return false;
}

$hammasi_faol = array_every($foydalanuvchilar, fn($u) => $u['faol']);  // false
$birortasi_katta = array_some($foydalanuvchilar, fn($u) => $u['yosh'] >= 18); // true
```

---

## 11. FAYL BILAN ISHLASH {#11-fayllar}

```php
<?php
// Faylga yozish
file_put_contents('jurnal.txt', "Yangi yozuv\n");
file_put_contents('jurnal.txt', "Qo'shildi\n", FILE_APPEND); // Qo'shib yozish

// Fayldan o'qish
$mazmun = file_get_contents('jurnal.txt');
$qatorlar = file('jurnal.txt', FILE_IGNORE_NEW_LINES); // Array qilib o'qish

// Fayl mavjudligini tekshirish
if (file_exists('jurnal.txt')) {
    echo "Fayl mavjud";
    echo "Hajmi: " . filesize('jurnal.txt') . " bayt";
}

// Papka yaratish
if (!is_dir('yuklangan')) {
    mkdir('yuklangan', 0755, true); // recursive: true
}

// Real loyiha: Rasm yuklash
function rasm_yuklash(array $fayl, string $papka = 'uploads/'): string|false {
    $ruxsat_etilgan = ['image/jpeg', 'image/png', 'image/webp'];
    $max_hajm = 5 * 1024 * 1024; // 5MB
    
    // Tekshirishlar
    if (!in_array($fayl['type'], $ruxsat_etilgan)) {
        throw new Exception("Faqat JPEG, PNG, WebP ruxsat etilgan");
    }
    
    if ($fayl['size'] > $max_hajm) {
        throw new Exception("Fayl hajmi 5MB dan oshmasligi kerak");
    }
    
    if ($fayl['error'] !== UPLOAD_ERR_OK) {
        throw new Exception("Yuklash xatosi");
    }
    
    // Noyob nom yaratish
    $kengaytma = pathinfo($fayl['name'], PATHINFO_EXTENSION);
    $yangi_nom = uniqid('img_', true) . '.' . strtolower($kengaytma);
    $yo_l = $papka . $yangi_nom;
    
    if (!is_dir($papka)) {
        mkdir($papka, 0755, true);
    }
    
    if (move_uploaded_file($fayl['tmp_name'], $yo_l)) {
        return $yo_l;
    }
    
    return false;
}

// CSV faylni o'qish
function csv_o_qish(string $fayl_yo_li): array {
    $natija = [];
    $dastlabki = true;
    $sarlavhalar = [];
    
    if (($fp = fopen($fayl_yo_li, 'r')) !== false) {
        while (($satr = fgetcsv($fp, 0, ',')) !== false) {
            if ($dastlabki) {
                $sarlavhalar = $satr;
                $dastlabki = false;
                continue;
            }
            $natija[] = array_combine($sarlavhalar, $satr);
        }
        fclose($fp);
    }
    
    return $natija;
}

// Log yozish
function log_yoz(string $daraja, string $xabar, array $kontekst = []): void {
    $vaqt = date('Y-m-d H:i:s');
    $kontekst_str = $kontekst ? ' ' . json_encode($kontekst) : '';
    $qator = "[$vaqt] $daraja: $xabar$kontekst_str" . PHP_EOL;
    
    file_put_contents('logs/app.log', $qator, FILE_APPEND | LOCK_EX);
}

log_yoz('INFO', 'Foydalanuvchi kirdi', ['id' => 42, 'ip' => '127.0.0.1']);
log_yoz('ERROR', 'Ma\'lumotlar bazasiga ulanib bo\'lmadi');
```

---

## 12. FORMLAR VA POST/GET {#12-formlar}

```php
<?php
// HTML forma:
/*
<form method="POST" action="qayta_ishlash.php">
    <input type="text" name="ism">
    <input type="email" name="email">
    <input type="password" name="parol">
    <input type="checkbox" name="eslab_qol" value="1">
    <select name="shahar">
        <option value="toshkent">Toshkent</option>
    </select>
    <input type="submit" value="Yuborish">
</form>
*/

// qayta_ishlash.php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Ma'lumotlarni olish va tozalash
    $ism   = trim(htmlspecialchars($_POST['ism'] ?? ''));
    $email = trim($_POST['email'] ?? '');
    $parol = $_POST['parol'] ?? '';
    $eslab = isset($_POST['eslab_qol']); // checkbox
    $shahar = $_POST['shahar'] ?? '';
    
    // Validatsiya
    $xatolar = [];
    
    if (empty($ism)) {
        $xatolar['ism'] = "Ism majburiy";
    } elseif (mb_strlen($ism) < 2) {
        $xatolar['ism'] = "Ism kamida 2 ta belgidan iborat bo'lishi kerak";
    }
    
    if (empty($email) || !filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $xatolar['email'] = "To'g'ri email kiriting";
    }
    
    if (strlen($parol) < 8) {
        $xatolar['parol'] = "Parol kamida 8 ta belgi bo'lishi kerak";
    }
    
    if (empty($xatolar)) {
        // Saqlash...
        $xashlangan_parol = password_hash($parol, PASSWORD_BCRYPT);
        echo "Muvaffaqiyatli ro'yxatdan o'tdingiz!";
    } else {
        foreach ($xatolar as $maydon => $xato) {
            echo "<p class='xato'>$xato</p>";
        }
    }
}

// GET so'rovi
// URL: sayt.uz/qidirish.php?q=noutbuk&sahifa=2&tur=yangi

$qidiruv = htmlspecialchars($_GET['q'] ?? '');
$sahifa = max(1, (int) ($_GET['sahifa'] ?? 1));
$tur = in_array($_GET['tur'] ?? '', ['yangi', 'eski', 'mashhur']) 
    ? $_GET['tur'] 
    : 'yangi';

// CSRF himoya
function csrf_token_yaratish(): string {
    if (session_status() === PHP_SESSION_NONE) session_start();
    if (empty($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function csrf_tekshir(): bool {
    return isset($_POST['csrf_token']) && 
           isset($_SESSION['csrf_token']) &&
           hash_equals($_SESSION['csrf_token'], $_POST['csrf_token']);
}

// HTML formada:
// <input type="hidden" name="csrf_token" value="<?= csrf_token_yaratish() ?>">
```

---

## 13. OOP — OB'EKTGA YO'NALTIRILGAN DASTURLASH {#13-oop}

### Asosiy klass

```php
<?php
class Mahsulot {
    // Xossalar (Properties)
    private int $id;
    public string $nomi;
    protected float $narxi;
    private static int $umumiy_soni = 0;
    
    // Konstruktor
    public function __construct(int $id, string $nomi, float $narxi) {
        $this->id = $id;
        $this->nomi = $nomi;
        $this->narxi = $narxi;
        self::$umumiy_soni++;
    }
    
    // Getter/Setter
    public function id_olish(): int {
        return $this->id;
    }
    
    public function narx_olish(): float {
        return $this->narxi;
    }
    
    public function narx_o_rnatish(float $narxi): void {
        if ($narxi < 0) throw new InvalidArgumentException("Narx manfiy bo'lmaydi");
        $this->narxi = $narxi;
    }
    
    // Metod
    public function chegirmali_narx(float $foiz): float {
        return $this->narxi * (1 - $foiz / 100);
    }
    
    // Statik metod
    public static function umumiy_soni(): int {
        return self::$umumiy_soni;
    }
    
    // Magic metodlar
    public function __toString(): string {
        return "{$this->nomi} ({$this->narxi} so'm)";
    }
    
    public function __destruct() {
        // Ob'ekt yo'q qilinganda chaqiriladi
    }
}

$mahsulot = new Mahsulot(1, "Noutbuk", 8500000);
echo $mahsulot;                          // Noutbuk (8500000 so'm)
echo $mahsulot->chegirmali_narx(10);    // 7650000
echo Mahsulot::umumiy_soni();            // 1
```

### Meros (Inheritance)

```php
<?php
// Ota klass
abstract class Transport {
    protected string $marka;
    protected int $tezlik; // km/soat
    
    public function __construct(string $marka, int $tezlik) {
        $this->marka = $marka;
        $this->tezlik = $tezlik;
    }
    
    // Abstract — bola klasslar amalga oshirishi shart
    abstract public function harakat_turi(): string;
    
    // Umumiy metod
    public function ma'lumot(): string {
        return "{$this->marka} - {$this->harakat_turi()} - {$this->tezlik} km/soat";
    }
}

class Avtomobil extends Transport {
    private int $eshiklar_soni;
    
    public function __construct(string $marka, int $tezlik, int $eshiklar) {
        parent::__construct($marka, $tezlik); // Ota konstruktor
        $this->eshiklar_soni = $eshiklar;
    }
    
    public function harakat_turi(): string {
        return "Quruqlik";
    }
}

class Samolyot extends Transport {
    private int $balandlik; // metr
    
    public function __construct(string $marka, int $tezlik, int $balandlik) {
        parent::__construct($marka, $tezlik);
        $this->balandlik = $balandlik;
    }
    
    public function harakat_turi(): string {
        return "Havo";
    }
}

$mashina = new Avtomobil("BMW", 200, 4);
echo $mashina->ma'lumot(); // BMW - Quruqlik - 200 km/soat

$samolyot = new Samolyot("Boeing", 900, 10000);
echo $samolyot->ma'lumot(); // Boeing - Havo - 900 km/soat
```

### Interface

```php
<?php
interface To'lanishi_Mumkin {
    public function to'lov_qilish(float $miqdor): bool;
    public function balans(): float;
}

interface Eksportlanishi_Mumkin {
    public function json_ga(): string;
    public function csv_ga(): string;
}

// Bir klass bir nechta interfacelarni amalga oshirishi mumkin
class Hamyon implements To'lanishi_Mumkin, Eksportlanishi_Mumkin {
    private float $balans_miqdori = 0;
    private array $tarixi = [];
    
    public function to'lov_qilish(float $miqdor): bool {
        if ($this->balans_miqdori < $miqdor) return false;
        $this->balans_miqdori -= $miqdor;
        $this->tarixi[] = ['tur' => 'chiqim', 'miqdor' => $miqdor, 'vaqt' => time()];
        return true;
    }
    
    public function to'ldirish(float $miqdor): void {
        $this->balans_miqdori += $miqdor;
        $this->tarixi[] = ['tur' => 'kirim', 'miqdor' => $miqdor, 'vaqt' => time()];
    }
    
    public function balans(): float {
        return $this->balans_miqdori;
    }
    
    public function json_ga(): string {
        return json_encode(['balans' => $this->balans_miqdori, 'tarix' => $this->tarixi]);
    }
    
    public function csv_ga(): string {
        $qatorlar = ["tur,miqdor,vaqt"];
        foreach ($this->tarixi as $yozuv) {
            $qatorlar[] = "{$yozuv['tur']},{$yozuv['miqdor']},{$yozuv['vaqt']}";
        }
        return implode("\n", $qatorlar);
    }
}
```

### Traits

```php
<?php
// Trait — kodni qayta ishlatish (meros emas!)
trait Vaqt_Belgilari {
    private ?DateTime $yaratilgan_vaqt = null;
    private ?DateTime $yangilangan_vaqt = null;
    
    public function yaratilgan_vaqt_o'rnatish(): void {
        $this->yaratilgan_vaqt = new DateTime();
    }
    
    public function yangilangan_vaqt_o'rnatish(): void {
        $this->yangilangan_vaqt = new DateTime();
    }
    
    public function yaratilgan(): ?string {
        return $this->yaratilgan_vaqt?->format('Y-m-d H:i:s');
    }
}

trait Yumshoq_O'chirish {
    private bool $o'chirilganmi = false;
    private ?DateTime $o'chirilgan_vaqt = null;
    
    public function o'chirish(): void {
        $this->o'chirilganmi = true;
        $this->o'chirilgan_vaqt = new DateTime();
    }
    
    public function tiklash(): void {
        $this->o'chirilganmi = false;
        $this->o'chirilgan_vaqt = null;
    }
    
    public function o'chirilganmi(): bool {
        return $this->o'chirilganmi;
    }
}

class Maqola {
    use Vaqt_Belgilari, Yumshoq_O'chirish;
    
    public function __construct(
        private string $sarlavha,
        private string $mazmun
    ) {
        $this->yaratilgan_vaqt_o'rnatish();
    }
}

$maqola = new Maqola("PHP Kursi", "PHP haqida...");
echo $maqola->yaratilgan(); // 2024-01-15 10:30:00

$maqola->o'chirish();
echo $maqola->o'chirilganmi() ? "O'chirilgan" : "Faol"; // O'chirilgan
```

### Real loyiha: Repository pattern

```php
<?php
// Ma'lumotlar bazasi bilan ishlash uchun pattern

interface FoydalanuvchiRepositoryInterface {
    public function id_bilan_topish(int $id): ?array;
    public function email_bilan_topish(string $email): ?array;
    public function barcha(): array;
    public function saqlash(array $ma'lumot): int;
    public function yangilash(int $id, array $ma'lumot): bool;
    public function o'chirish(int $id): bool;
}

class PDOFoydalanuvchiRepository implements FoydalanuvchiRepositoryInterface {
    public function __construct(private PDO $db) {}
    
    public function id_bilan_topish(int $id): ?array {
        $stmt = $this->db->prepare("SELECT * FROM users WHERE id = ?");
        $stmt->execute([$id]);
        $natija = $stmt->fetch(PDO::FETCH_ASSOC);
        return $natija ?: null;
    }
    
    public function email_bilan_topish(string $email): ?array {
        $stmt = $this->db->prepare("SELECT * FROM users WHERE email = ?");
        $stmt->execute([$email]);
        $natija = $stmt->fetch(PDO::FETCH_ASSOC);
        return $natija ?: null;
    }
    
    public function barcha(): array {
        return $this->db->query("SELECT * FROM users ORDER BY id")->fetchAll(PDO::FETCH_ASSOC);
    }
    
    public function saqlash(array $ma'lumot): int {
        $stmt = $this->db->prepare(
            "INSERT INTO users (ism, email, parol) VALUES (?, ?, ?)"
        );
        $stmt->execute([$ma'lumot['ism'], $ma'lumot['email'], $ma'lumot['parol']]);
        return (int) $this->db->lastInsertId();
    }
    
    public function yangilash(int $id, array $ma'lumot): bool {
        $stmt = $this->db->prepare(
            "UPDATE users SET ism = ?, email = ? WHERE id = ?"
        );
        return $stmt->execute([$ma'lumot['ism'], $ma'lumot['email'], $id]);
    }
    
    public function o'chirish(int $id): bool {
        $stmt = $this->db->prepare("DELETE FROM users WHERE id = ?");
        return $stmt->execute([$id]);
    }
}
```

---

## 14. MA'LUMOTLAR BAZASI (MySQL + PDO) {#14-malumotlar-bazasi}

### Ulanish

```php
<?php
function db_ulanish(): PDO {
    static $pdo = null;
    
    if ($pdo === null) {
        try {
            $dsn = "mysql:host=localhost;dbname=mening_db;charset=utf8mb4";
            $pdo = new PDO($dsn, 'root', 'parol', [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
            ]);
        } catch (PDOException $e) {
            // Xato xabarini foydalanuvchiga ko'rsatmang!
            error_log($e->getMessage());
            throw new RuntimeException("Ma'lumotlar bazasiga ulanib bo'lmadi");
        }
    }
    
    return $pdo;
}
```

### CRUD operatsiyalari

```php
<?php
$db = db_ulanish();

// ===== CREATE =====
function foydalanuvchi_yaratish(PDO $db, array $ma'lumot): int {
    $sql = "INSERT INTO users (ism, email, parol, yaratilgan) VALUES (:ism, :email, :parol, NOW())";
    $stmt = $db->prepare($sql);
    $stmt->execute([
        ':ism'   => $ma'lumot['ism'],
        ':email' => $ma'lumot['email'],
        ':parol' => password_hash($ma'lumot['parol'], PASSWORD_BCRYPT),
    ]);
    return (int) $db->lastInsertId();
}

// ===== READ =====
function foydalanuvchi_topish(PDO $db, int $id): ?array {
    $stmt = $db->prepare("SELECT id, ism, email, yaratilgan FROM users WHERE id = ?");
    $stmt->execute([$id]);
    return $stmt->fetch() ?: null;
}

function barcha_foydalanuvchilar(PDO $db, int $sahifa = 1, int $hajmi = 10): array {
    $offset = ($sahifa - 1) * $hajmi;
    $stmt = $db->prepare("SELECT id, ism, email FROM users LIMIT :hajmi OFFSET :offset");
    $stmt->bindValue(':hajmi', $hajmi, PDO::PARAM_INT);
    $stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
    $stmt->execute();
    return $stmt->fetchAll();
}

// ===== UPDATE =====
function foydalanuvchi_yangilash(PDO $db, int $id, array $ma'lumot): bool {
    $sql = "UPDATE users SET ism = :ism, email = :email WHERE id = :id";
    $stmt = $db->prepare($sql);
    return $stmt->execute([
        ':ism'   => $ma'lumot['ism'],
        ':email' => $ma'lumot['email'],
        ':id'    => $id,
    ]);
}

// ===== DELETE =====
function foydalanuvchi_o'chirish(PDO $db, int $id): bool {
    $stmt = $db->prepare("DELETE FROM users WHERE id = ?");
    return $stmt->execute([$id]);
}

// ===== QIDIRUV =====
function foydalanuvchilarni_qidirish(PDO $db, string $qidiruv): array {
    $stmt = $db->prepare(
        "SELECT id, ism, email FROM users 
         WHERE ism LIKE :q OR email LIKE :q 
         ORDER BY ism LIMIT 20"
    );
    $stmt->execute([':q' => "%$qidiruv%"]);
    return $stmt->fetchAll();
}
```

### Tranzaksiyalar

```php
<?php
function pul_o'tkazish(PDO $db, int $kimdan, int $kimga, float $miqdor): void {
    $db->beginTransaction();
    
    try {
        // Balansni tekshirish
        $stmt = $db->prepare("SELECT balans FROM wallets WHERE user_id = ? FOR UPDATE");
        $stmt->execute([$kimdan]);
        $hamyon = $stmt->fetch();
        
        if (!$hamyon || $hamyon['balans'] < $miqdor) {
            throw new RuntimeException("Mablag' yetarli emas");
        }
        
        // Ayirish
        $db->prepare("UPDATE wallets SET balans = balans - ? WHERE user_id = ?")
           ->execute([$miqdor, $kimdan]);
        
        // Qo'shish
        $db->prepare("UPDATE wallets SET balans = balans + ? WHERE user_id = ?")
           ->execute([$miqdor, $kimga]);
        
        // Tarixga yozish
        $db->prepare("INSERT INTO transfers (kimdan, kimga, miqdor, vaqt) VALUES (?,?,?,NOW())")
           ->execute([$kimdan, $kimga, $miqdor]);
        
        $db->commit();
        echo "Pul muvaffaqiyatli o'tkazildi";
        
    } catch (Exception $e) {
        $db->rollBack(); // Xato bo'lsa bekor qilish
        throw $e;
    }
}
```

### SQL Injection dan himoya

```php
<?php
// ❌ XAVFLI — Hech qachon bunday qilmang!
$id = $_GET['id'];
$sql = "SELECT * FROM users WHERE id = $id";
// URL: ?id=1 OR 1=1  — barcha foydalanuvchilarni ko'rsatadi!
// URL: ?id=1; DROP TABLE users -- barcha ma'lumotlarni o'chiradi!

// ✅ TO'G'RI — Prepared statements
$id = (int) $_GET['id'];
$stmt = $db->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
$foydalanuvchi = $stmt->fetch();
```

---

## 15. SESSION VA COOKIE {#15-session-cookie}

```php
<?php
// Session boshlash (har bir sahifada)
session_start();

// ===== SESSION =====
// Yozish
$_SESSION['foydalanuvchi_id'] = 42;
$_SESSION['rol'] = 'admin';
$_SESSION['kirgan_vaqt'] = time();

// O'qish
$id = $_SESSION['foydalanuvchi_id'] ?? null;

// O'chirish
unset($_SESSION['foydalanuvchi_id']);

// Hammasini o'chirish (chiqish)
session_destroy();

// ===== COOKIE =====
// Yaratish
setcookie(
    'eslab_qol',
    'token_qiymati',
    time() + (30 * 24 * 60 * 60), // 30 kun
    '/',      // yo'l
    '',       // domen
    true,     // faqat HTTPS
    true      // JavaScript ko'ra olmaydi (HttpOnly)
);

// O'qish
$token = $_COOKIE['eslab_qol'] ?? null;

// O'chirish
setcookie('eslab_qol', '', time() - 3600);

// Real loyiha: Login tizimi
class AuthService {
    private PDO $db;
    
    public function __construct(PDO $db) {
        $this->db = $db;
    }
    
    public function kirish(string $email, string $parol, bool $eslab_qol = false): bool {
        $stmt = $this->db->prepare("SELECT * FROM users WHERE email = ? AND faol = 1");
        $stmt->execute([$email]);
        $foydalanuvchi = $stmt->fetch();
        
        if (!$foydalanuvchi || !password_verify($parol, $foydalanuvchi['parol'])) {
            return false;
        }
        
        // Session yozish
        session_regenerate_id(true); // Session fixation dan himoya
        $_SESSION['foydalanuvchi'] = [
            'id'    => $foydalanuvchi['id'],
            'ism'   => $foydalanuvchi['ism'],
            'email' => $foydalanuvchi['email'],
            'rol'   => $foydalanuvchi['rol'],
        ];
        
        // Eslab qolish
        if ($eslab_qol) {
            $token = bin2hex(random_bytes(32));
            $this->db->prepare(
                "INSERT INTO remember_tokens (user_id, token, muddati) VALUES (?,?,?)"
            )->execute([$foydalanuvchi['id'], hash('sha256', $token), date('Y-m-d', strtotime('+30 days'))]);
            
            setcookie('eslab_qol', $token, time() + 30*24*60*60, '/', '', true, true);
        }
        
        return true;
    }
    
    public function chiqish(): void {
        unset($_SESSION['foydalanuvchi']);
        
        if (isset($_COOKIE['eslab_qol'])) {
            $token = $_COOKIE['eslab_qol'];
            $this->db->prepare(
                "DELETE FROM remember_tokens WHERE token = ?"
            )->execute([hash('sha256', $token)]);
            setcookie('eslab_qol', '', time() - 3600, '/', '', true, true);
        }
        
        session_destroy();
    }
    
    public function joriy_foydalanuvchi(): ?array {
        return $_SESSION['foydalanuvchi'] ?? null;
    }
    
    public function kirganmi(): bool {
        return isset($_SESSION['foydalanuvchi']);
    }
}
```

---

## 16. XATOLIKLARNI BOSHQARISH {#16-xatoliklar}

```php
<?php
// Istisnolar (Exceptions)
try {
    $natija = bo'lish(10, 0);
} catch (DivisionByZeroError $e) {
    echo "Nolga bo'lish xatosi: " . $e->getMessage();
} catch (InvalidArgumentException $e) {
    echo "Noto'g'ri argument: " . $e->getMessage();
} catch (Exception $e) {
    echo "Umumiy xato: " . $e->getMessage();
    error_log($e->getTraceAsString()); // Log ga yozish
} finally {
    echo "Bu har doim bajariladi";
}

function bo'lish(float $a, float $b): float {
    if ($b == 0) throw new DivisionByZeroError("Nolga bo'lib bo'lmaydi");
    return $a / $b;
}

// Maxsus istisno klasslari
class ValidationException extends RuntimeException {
    private array $xatolar;
    
    public function __construct(array $xatolar) {
        parent::__construct("Validatsiya xatosi");
        $this->xatolar = $xatolar;
    }
    
    public function xatolarni_olish(): array {
        return $this->xatolar;
    }
}

class NotFoundException extends RuntimeException {
    public function __construct(string $resurs, int $id) {
        parent::__construct("$resurs #$id topilmadi", 404);
    }
}

// Ishlatish
function foydalanuvchi_tekshir(array $ma'lumot): void {
    $xatolar = [];
    
    if (empty($ma'lumot['ism'])) $xatolar['ism'] = "Ism kiritilishi shart";
    if (empty($ma'lumot['email'])) $xatolar['email'] = "Email kiritilishi shart";
    
    if (!empty($xatolar)) {
        throw new ValidationException($xatolar);
    }
}

try {
    foydalanuvchi_tekshir(['ism' => '', 'email' => '']);
} catch (ValidationException $e) {
    foreach ($e->xatolarni_olish() as $maydon => $xato) {
        echo "$maydon: $xato\n";
    }
}

// Global xato ishlovchi
set_exception_handler(function(Throwable $e) {
    error_log($e->getMessage() . "\n" . $e->getTraceAsString());
    
    if (getenv('APP_DEBUG') === 'true') {
        echo "<pre>" . $e->getMessage() . "\n" . $e->getTraceAsString() . "</pre>";
    } else {
        echo "Xato yuz berdi. Iltimos keyinroq urinib ko'ring.";
    }
});
```

---

## 17. REAL LOYIHA: BLOG TIZIMI {#17-real-loyiha}

### Papka strukturasi

```
blog/
├── config/
│   └── database.php
├── src/
│   ├── Database.php
│   ├── Auth.php
│   ├── Maqola.php
│   └── Router.php
├── templates/
│   ├── layout.php
│   ├── maqolalar_royxati.php
│   └── maqola_korsatish.php
├── public/
│   └── index.php
└── .htaccess
```

### config/database.php

```php
<?php
return [
    'host'     => 'localhost',
    'dbname'   => 'blog_db',
    'username' => 'root',
    'password' => '',
    'charset'  => 'utf8mb4',
];
```

### src/Database.php

```php
<?php
class Database {
    private static ?PDO $instance = null;
    
    public static function ulanish(): PDO {
        if (self::$instance === null) {
            $config = require __DIR__ . '/../config/database.php';
            
            $dsn = "mysql:host={$config['host']};dbname={$config['dbname']};charset={$config['charset']}";
            
            self::$instance = new PDO($dsn, $config['username'], $config['password'], [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
            ]);
        }
        
        return self::$instance;
    }
}
```

### src/Maqola.php

```php
<?php
class Maqola {
    private PDO $db;
    
    public function __construct() {
        $this->db = Database::ulanish();
    }
    
    public function barcha_olish(int $sahifa = 1, int $hajmi = 10): array {
        $offset = ($sahifa - 1) * $hajmi;
        
        $stmt = $this->db->prepare("
            SELECT m.id, m.sarlavha, m.slug, m.qisqa_mazmun, m.yaratilgan,
                   u.ism as muallif_ismi
            FROM maqolalar m
            JOIN users u ON m.muallif_id = u.id
            WHERE m.nashr_etilganmi = 1
            ORDER BY m.yaratilgan DESC
            LIMIT :hajmi OFFSET :offset
        ");
        $stmt->bindValue(':hajmi', $hajmi, PDO::PARAM_INT);
        $stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
        $stmt->execute();
        
        return $stmt->fetchAll();
    }
    
    public function jami_soni(): int {
        return (int) $this->db->query(
            "SELECT COUNT(*) FROM maqolalar WHERE nashr_etilganmi = 1"
        )->fetchColumn();
    }
    
    public function slug_bilan_topish(string $slug): ?array {
        $stmt = $this->db->prepare("
            SELECT m.*, u.ism as muallif_ismi
            FROM maqolalar m
            JOIN users u ON m.muallif_id = u.id
            WHERE m.slug = ? AND m.nashr_etilganmi = 1
        ");
        $stmt->execute([$slug]);
        return $stmt->fetch() ?: null;
    }
    
    public function saqlash(array $ma'lumot): int {
        $stmt = $this->db->prepare("
            INSERT INTO maqolalar 
            (sarlavha, slug, qisqa_mazmun, mazmun, muallif_id, yaratilgan, nashr_etilganmi)
            VALUES (:sarlavha, :slug, :qisqa_mazmun, :mazmun, :muallif_id, NOW(), :nashr)
        ");
        
        $stmt->execute([
            ':sarlavha'     => $ma'lumot['sarlavha'],
            ':slug'         => $this->slug_yaratish($ma'lumot['sarlavha']),
            ':qisqa_mazmun' => substr(strip_tags($ma'lumot['mazmun']), 0, 200),
            ':mazmun'       => $ma'lumot['mazmun'],
            ':muallif_id'   => $ma'lumot['muallif_id'],
            ':nashr'        => $ma'lumot['nashr'] ?? 0,
        ]);
        
        return (int) $this->db->lastInsertId();
    }
    
    private function slug_yaratish(string $sarlavha): string {
        $slug = mb_strtolower($sarlavha);
        $slug = preg_replace('/[^a-z0-9\s\-]/', '', $slug);
        $slug = preg_replace('/[\s\-]+/', '-', $slug);
        $slug = trim($slug, '-');
        
        // Noyobligini tekshirish
        $asosiy_slug = $slug;
        $raqam = 1;
        
        while ($this->slug_mavjudmi($slug)) {
            $slug = "$asosiy_slug-$raqam";
            $raqam++;
        }
        
        return $slug;
    }
    
    private function slug_mavjudmi(string $slug): bool {
        $stmt = $this->db->prepare("SELECT COUNT(*) FROM maqolalar WHERE slug = ?");
        $stmt->execute([$slug]);
        return (bool) $stmt->fetchColumn();
    }
}
```

### SQL: Jadvallar yaratish

```sql
-- Ma'lumotlar bazasi
CREATE DATABASE blog_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE blog_db;

-- Foydalanuvchilar
CREATE TABLE users (
    id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    ism         VARCHAR(100) NOT NULL,
    email       VARCHAR(200) NOT NULL UNIQUE,
    parol       VARCHAR(255) NOT NULL,
    rol         ENUM('admin', 'muharrir', 'o\'quvchi') DEFAULT 'o\'quvchi',
    faol        TINYINT(1) DEFAULT 1,
    yaratilgan  DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email)
);

-- Maqolalar
CREATE TABLE maqolalar (
    id               INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    sarlavha         VARCHAR(255) NOT NULL,
    slug             VARCHAR(255) NOT NULL UNIQUE,
    qisqa_mazmun     TEXT,
    mazmun           LONGTEXT NOT NULL,
    muallif_id       INT UNSIGNED NOT NULL,
    nashr_etilganmi  TINYINT(1) DEFAULT 0,
    korishlar_soni   INT UNSIGNED DEFAULT 0,
    yaratilgan       DATETIME DEFAULT CURRENT_TIMESTAMP,
    yangilangan      DATETIME ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (muallif_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_slug (slug),
    INDEX idx_nashr (nashr_etilganmi),
    INDEX idx_yaratilgan (yaratilgan)
);

-- Izohlar
CREATE TABLE izohlar (
    id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    maqola_id   INT UNSIGNED NOT NULL,
    muallif_id  INT UNSIGNED,
    ism         VARCHAR(100),
    email       VARCHAR(200),
    mazmun      TEXT NOT NULL,
    tasdiqlandi TINYINT(1) DEFAULT 0,
    yaratilgan  DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (maqola_id) REFERENCES maqolalar(id) ON DELETE CASCADE,
    FOREIGN KEY (muallif_id) REFERENCES users(id) ON DELETE SET NULL
);
```

### public/index.php (Router)

```php
<?php
session_start();

require_once '../src/Database.php';
require_once '../src/Auth.php';
require_once '../src/Maqola.php';

$url = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$url = rtrim($url, '/');
$url = $url ?: '/';

// Router
switch (true) {
    case $url === '/':
    case $url === '/maqolalar':
        $maqola = new Maqola();
        $sahifa = max(1, (int) ($_GET['sahifa'] ?? 1));
        $maqolalar = $maqola->barcha_olish($sahifa);
        $jami = $maqola->jami_soni();
        $jami_sahifalar = ceil($jami / 10);
        require '../templates/maqolalar_royxati.php';
        break;
    
    case preg_match('/^\/maqola\/([a-z0-9\-]+)$/', $url, $mos):
        $maqola_obj = new Maqola();
        $maqola = $maqola_obj->slug_bilan_topish($mos[1]);
        if (!$maqola) {
            http_response_code(404);
            echo "404 - Sahifa topilmadi";
            exit;
        }
        require '../templates/maqola_korsatish.php';
        break;
    
    case $url === '/login' && $_SERVER['REQUEST_METHOD'] === 'GET':
        require '../templates/login.php';
        break;
    
    case $url === '/login' && $_SERVER['REQUEST_METHOD'] === 'POST':
        $auth = new Auth();
        if ($auth->kirish($_POST['email'] ?? '', $_POST['parol'] ?? '')) {
            header('Location: /');
        } else {
            $xato = "Email yoki parol noto'g'ri";
            require '../templates/login.php';
        }
        break;
    
    default:
        http_response_code(404);
        echo "404 - Sahifa topilmadi";
}
```

---

## XULOSA

PHP ni o'rganishda muhim tamoyillar:

1. **Xavfsizlik birinchi** — SQL injection, XSS, CSRF dan doim himoyalaning
2. **Prepared statements** — Ma'lumotlar bazasi bilan ishlashda faqat shuni ishlating
3. **Validatsiya** — Har qanday tashqi ma'lumotni tekshiring
4. **Xatoliklarni boshqaring** — try/catch, log yozish
5. **OOP** — Katta loyihalarda kod tarkibini yaxshilaydi
6. **Real loyiha quring** — Kitob o'qish yetarli emas!

### Keyingi qadamlar

| Daraja | O'rganish kerak |
|--------|----------------|
| **Hozir** | Laravel framework |
| **Keyin** | Composer, PSR standartlari |
| **Ilg'or** | Design Patterns, Testing, Redis, Queue |

---

*Bu kitob real PHP dasturlash amaliyotiga asoslangan holda yozilgan.*
*Versiya: 1.0 | PHP 8.2+*
