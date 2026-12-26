# E-commerce-sxemasini-noldan-qayta-loyihalash
Quyida dastlabki e-commerce sxemasining (**v1**) arxitektura tanqidi (nimasi to'g'ri va qanday nuqsonlari borligi) hamda ushbu kursda o'rganilgan barcha tamoyillar asosida qayta loyihalashtirilgan **v2** sxemasi va asoslashlari keltirilgan.

---

### 1. Asl sxema (v1) va dizayner tanqidi

```sql
-- ============================================================================
-- ASL SXEMA (v1) — TANQIDIY TAHLIL
-- ============================================================================
-- NIMANI TO'G'RI QILGAN (v2 ga o'tkaziladi):
--   1. Pul qiymatlari uchun FLOAT/DOUBLE o'rniga aniq NUMERIC(12, 2) ishlatilgan.
--   2. Vaqt belgilari uchun zona ma'lumotini saqlovchi TIMESTAMPTZ tanlangan.
--   3. `buyurtma_elementlari.narx_birlik` orqali sotuv paytidagi tarixiy narx
--      saqlab qolingan.
--   4. `buyurtmalar.holat` da ruxsat etilgan qiymatlar `CHECK` bilan cheklangan.
--   5. `buyurtmalar -> buyurtma_elementlari` uchun `ON DELETE CASCADE` va
--      `mahsulotlar -> buyurtma_elementlari` uchun `ON DELETE RESTRICT` to'g'ri
--      tanlangan.
--
-- ANIQ DEFEKTLAR (v2 da tuzatiladi):
--   1. Dublikat-qator defekti (ENG MUHIMI): `buyurtma_elementlari` da `id`
--      surrogate PK bor, lekin `(buyurtma_id, mahsulot_id)` bo'yicha `UNIQUE`
--      yo'q! Natijada bitta mahsulot bitta buyurtmada ikki marta alohida qator
--      bo'lib tushib qolishi mumkin (miqdorni oshirish o'rniga).
--   2. Natural kalitlarning yo'qligi / zaifligi: `mahsulotlar` da `SKU` (natural
--      biznes kalit) yo'q; `kategoriyalar.nomi` da `UNIQUE` yo'q (bir xil
--      kategoriya nomi qayta-qayta yaratilishi mumkin).
--   3. Manfiy va nol qiymatlar: `miqdor` da `CHECK (miqdor > 0)` yo'q (0 yoki -3 ta
--      mahsulot buyurtma qilish mumkin); `narx` da `CHECK (narx >= 0)` yo'q.
--   4. `SERIAL` eskirgan sintaksisi: Zamonaviy PostgreSQL standarti bo'lgan
--      `GENERATED ALWAYS AS IDENTITY` ishlatilmagan.
--   5. Katalogdan o'chirish muammosi (Soft-delete yo'qligi): `ON DELETE RESTRICT`
--      sotilgan mahsulotni jismonan o'chirishni to'sadi (bu yaxshi), lekin
--      mahsulotni sotuvdan olib tashlash/arxivlash uchun `faol_mi` yoki
--      `ochirilgan_vaqt` (soft-delete) ustuni ko'zda tutilmagan.
--   6. To'lovlar tarixi yo'qligi: Buyurtma holati ('tolangan') bor, lekin bir
--      buyurtmaga bir nechta to'lov yoki qaytarish (refund) operatsiyalarini
--      qayd etuvchi `tolovlar` (1:N) jadvali mavjud emas.
-- ============================================================================

CREATE TABLE kategoriyalar (
    id   SERIAL PRIMARY KEY,
    nomi VARCHAR(100) NOT NULL
);

CREATE TABLE mahsulotlar (
    id            SERIAL PRIMARY KEY,
    kategoriya_id INT REFERENCES kategoriyalar(id) ON DELETE SET NULL,
    nomi          VARCHAR(150) NOT NULL,
    narx          NUMERIC(12, 2) NOT NULL
);

CREATE TABLE ec_mijozlar (
    id              SERIAL PRIMARY KEY,
    ism             VARCHAR(120) NOT NULL,
    email           VARCHAR(150) NOT NULL UNIQUE,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE buyurtmalar (
    id              SERIAL PRIMARY KEY,
    mijoz_id        INT NOT NULL REFERENCES ec_mijozlar(id) ON DELETE RESTRICT,
    holat           VARCHAR(30) NOT NULL DEFAULT 'yangi'
                    CHECK (holat IN ('yangi', 'tolangan', 'yuborilgan', 'bekor_qilingan')),
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE buyurtma_elementlari (
    id          SERIAL PRIMARY KEY,
    buyurtma_id INT NOT NULL REFERENCES buyurtmalar(id) ON DELETE CASCADE,
    mahsulot_id INT NOT NULL REFERENCES mahsulotlar(id) ON DELETE RESTRICT,
    miqdor      INT NOT NULL,
    narx_birlik NUMERIC(12, 2) NOT NULL
);

```

---

### 2. Qayta loyihalashtirilgan sxema (v2)

```sql
-- ============================================================================
-- E-COMMERCE SXEMASI (v2) — POSTGRESQL
-- ============================================================================

-- 1. KATEGORIYALAR
CREATE TABLE kategoriyalar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nomi            VARCHAR(100) NOT NULL UNIQUE,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. MAHSULOTLAR
-- Surrogate PK (`id`) + natural kalit (`sku` UNIQUE) + soft-delete (`ochirilgan_vaqt`)
CREATE TABLE mahsulotlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kategoriya_id   BIGINT NULL,
    sku             VARCHAR(50) NOT NULL UNIQUE,
    nomi            VARCHAR(150) NOT NULL,
    narx            NUMERIC(12, 2) NOT NULL CHECK (narx >= 0),
    ochirilgan_vaqt TIMESTAMPTZ NULL, -- Soft-delete: NULL = sotuvda faol, aks holda arxivlangan
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- ON DELETE SET NULL: Kategoriya o'chirilsa, unga bog'liq mahsulotlar
    -- yo'qolib ketmaydi, faqat kategoriyasiz (NULL) holatga o'tadi.
    CONSTRAINT fk_mahsulotlar_kategoriya
        FOREIGN KEY (kategoriya_id)
        REFERENCES kategoriyalar(id)
        ON DELETE SET NULL
);

-- 3. EC_MIJOZLAR
-- `email` o'zgaruvchan va shaxsiy ma'lumot bo'lgani uchun PK emas, UNIQUE qilindi.
CREATE TABLE ec_mijozlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    ism             VARCHAR(120) NOT NULL,
    email           VARCHAR(150) NOT NULL UNIQUE,
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. BUYURTMALAR
CREATE TABLE buyurtmalar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    mijoz_id        BIGINT NOT NULL,
    holat           VARCHAR(30) NOT NULL DEFAULT 'yangi'
                    CHECK (holat IN ('yangi', 'tolangan', 'yuborilgan', 'bekor_qilingan')),
    yaratilgan_vaqt TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- ON DELETE RESTRICT: Buyurtma tarixi bor mijozni o'chirishni taqiqlaydi
    -- (moliyaviy va soliq audit izini saqlab qolish uchun).
    CONSTRAINT fk_buyurtmalar_mijoz
        FOREIGN KEY (mijoz_id)
        REFERENCES ec_mijozlar(id)
        ON DELETE RESTRICT
);

-- 5. BUYURTMA_ELEMENTLARI
-- Kompozit PRIMARY KEY (buyurtma_id, mahsulot_id) bitta buyurtmada bitta
-- mahsulotning ikki marta dublikat qator bo'lib tushishini qat'iy taqiqlaydi.
--
-- NEGA `narx_birlik` DENORMALIZATSIYA EMAS?
--   `mahsulotlar.narx` — mahsulotning HOZIRGI katalog narxi.
--   `buyurtma_elementlari.narx_birlik` — sotuv sodir bo'lgan VAQTDAGI tarixiy
--   narx (point-in-time snapshot). Ular bir xil atributning ikki nusxasi emas,
--   balki ikki xil biznes hodisa (vaqt nuqtasi) ga tegishli mustaqil faktlardir.
--   Agar narx ko'chirilmasa, kelajakda katalog narxi o'zgarganda o'tgan yilgi
--   buyurtmalar summasi buzilib ketardi.
CREATE TABLE buyurtma_elementlari (
    buyurtma_id BIGINT NOT NULL,
    mahsulot_id BIGINT NOT NULL,
    miqdor      INT NOT NULL CHECK (miqdor > 0),
    narx_birlik NUMERIC(12, 2) NOT NULL CHECK (narx_birlik >= 0),

    PRIMARY KEY (buyurtma_id, mahsulot_id),

    -- ON DELETE CASCADE: Buyurtma o'chirilganda uning ichidagi elementlar
    -- mustaqil ma'noga ega emasligi sababli avtomatik o'chiriladi.
    CONSTRAINT fk_elementlar_buyurtma
        FOREIGN KEY (buyurtma_id)
        REFERENCES buyurtmalar(id)
        ON DELETE CASCADE,

    -- ON DELETE RESTRICT: Sotuv tarixida qatnashgan mahsulotni bazadan
    -- o'chirishni taqiqlaydi (o'chirish o'rniga soft-delete ishlatiladi).
    CONSTRAINT fk_elementlar_mahsulot
        FOREIGN KEY (mahsulot_id)
        REFERENCES mahsulotlar(id)
        ON DELETE RESTRICT
);

-- 6. TOLOVLAR (1:N -> buyurtmalar)
-- Bir buyurtma bo'yicha bir nechta to'lov urinishlari, qisman to'lov yoki
-- qaytarishlarni (audit izi bilan) qayd etish uchun alohida jadval.
CREATE TABLE tolovlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    buyurtma_id     BIGINT NOT NULL,
    summa           NUMERIC(12, 2) NOT NULL CHECK (summa > 0),
    usul            VARCHAR(30) NOT NULL
                    CHECK (usul IN ('karta', 'naqd', 'otkazma')),
    holat           VARCHAR(30) NOT NULL DEFAULT 'kutilmoqda'
                    CHECK (holat IN ('kutilmoqda', 'muvaffaqiyatli', 'rad_etilgan', 'qaytarilgan')),
    tolangan_vaqt   TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- ON DELETE RESTRICT: Moliyaviy tranzaksiya tarixi mavjud bo'lgan
    -- buyurtmani o'chirib yuborishni taqiqlaydi.
    CONSTRAINT fk_tolovlar_buyurtma
        FOREIGN KEY (buyurtma_id)
        REFERENCES buyurtmalar(id)
        ON DELETE RESTRICT
);

-- Tashqi kalitlar va tezkor qidiruv uchun indekslar
CREATE INDEX idx_mahsulotlar_kategoriya_id ON mahsulotlar (kategoriya_id);
CREATE INDEX idx_mahsulotlar_faol ON mahsulotlar (id) WHERE ochirilgan_vaqt IS NULL;
CREATE INDEX idx_buyurtmalar_mijoz_id ON buyurtmalar (mijoz_id);
CREATE INDEX idx_buyurtma_elementlari_mahsulot_id ON buyurtma_elementlari (mahsulot_id);
CREATE INDEX idx_tolovlar_buyurtma_id ON tolovlar (buyurtma_id);

```

---

### 3. v1 dan v2 ga o'tishdagi o'zgarishlar asosnomasi

| O'zgarish | Nimani hal qiladi / Asoslash |
| --- | --- |
| **`PRIMARY KEY (buyurtma_id, mahsulot_id)`** (`buyurtma_elementlari`) | Asosiy dublikat-qator defektini bartaraf etadi: bitta mahsulot bir buyurtmada ikkita alohida qator bo'lib tushmaydi, faqat `miqdor` yangilanadi. |
| **`sku VARCHAR(50) NOT NULL UNIQUE`** (`mahsulotlar`) va `kategoriyalar.nomi UNIQUE` | Surrogate `BIGINT` kalit yonida biznesning tabiiy (natural) kalitlarini `UNIQUE` cheklovi bilan himoyalaydi va katalog dublikatlarini to'sadi. |
| **`GENERATED ALWAYS AS IDENTITY`** (barcha jadvallarda) | Eskirgan `SERIAL` o'rniga SQL standartiga mos, sequence sinxronizatsiyasi buzilishidan himoyalangan zamonaviy surrogate PK mexanizmini beradi. |
| **`CHECK (miqdor > 0)`** va **`CHECK (narx >= 0)`** | Ilova yoki migratsiya xatosi tufayli bazaga manfiy yoki nol miqdor/narx yozilishini ma'lumotlar bazasi darajasida to'xtatadi. |
| **`ochirilgan_vaqt` (Soft-delete)** (`mahsulotlar`) | `ON DELETE RESTRICT` sotilgan mahsulotni tarix uchun saqlab turgan bir paytda, mahsulotni vitrinadan yashirish va arxivlash imkonini beradi. |
| **`tolovlar` jadvali (1:N)** (`buyurtmalar` ga bog'langan) | Buyurtma holati (`holat`) bilan moliyaviy tranzaksiyalar tarixini ajratadi: muvaffaqiyatsiz urinishlar, bir necha qismli to'lovlar va qaytarishlarni to'liq kuzatish imkonini beradi. |
