# Sri Lanka Grama Niladhari Division (`gsd`) SQL Parser & Translator

A free, client-side web tool to parse, translate, filter, and export **Sri Lanka Grama Niladhari Division (GN / GND)** datasets. Convert raw `gsd` SQL database dumps into clean, structured **JSON** and **CSV** files with **English, Sinhala (සිංහල), and Tamil (தமிழ்)** administrative names directly in your browser.

🔗 **Live Web App:** `https://developer-rp.github.io/Sri-Lanka-Grama-Niladhari-Division-Parser/`

---

## Why Use This Tool?

Working with Sri Lankan administrative hierarchy data—**9 Provinces, 25 Districts, 340+ Divisional Secretariats (DS Divisions), and 14,000+ Grama Niladhari Divisions (Grama Niladari / GN Divisions)**—often requires converting legacy SQL dumps (`GND.sql` / `gsd`) into modern API formats with localized Sinhala and Tamil labels.

- **Zero Server Uploads (100% Client-Side):** Processes 14,000+ Grama Niladhari records locally in your browser using a custom state-machine SQL parser. Your `.sql` files never leave your device.
- **Trilingual Support (English, Sinhala & Tamil):**
  - Built-in dictionary covering all Sri Lankan **Provinces**, **Districts**, **Divisional Secretariat Divisions (DSD)**, and common place modifiers (`North`, `South`, `East`, `West`, `Ihala`, `Pahala`, `Maha`, `Kuda`, `Town`, `New`, etc.).
  - Automatic phonetic Latin/Singlish-to-Sinhala (`සිංහල`) and Tamil (`தமிழ்`) transliteration for every Grama Niladhari division (`gsd`) name.
  - Inline table editing for manual corrections + optional **AI Refinement (Google Gemini API)** using your own key.
- **Instant Filtering & Search:** Filter by **Province → District → Divisional Secretariat (DSD)** or search by GN Division name or GN Code (`gsd_code`).
- **Developer-Ready JSON & CSV Exports:**
  - **Flat JSON Array:** Ideal for SQL/NoSQL database seeding, dropdowns, and REST APIs.
  - **Nested Hierarchy JSON:** Structured as `Country → Province → District → DS Division → Grama Niladhari Divisions`.
  - **UTF-8 BOM CSV:** Opens cleanly in Microsoft Excel and Google Sheets without breaking Sinhala or Tamil Unicode characters.

---

## Supported Sri Lankan Administrative Levels

| Level | Count | Included Fields |
| :--- | :---: | :--- |
| **Province** | 9 | English, Sinhala (`පළාත`), Tamil (`மாகாணம்`) |
| **District** | 25 | English, Sinhala (`දිස්ත්‍රික්කය`), Tamil (`மாவட்டம்`) |
| **Divisional Secretariat (DSD)** | 340+ | English, Sinhala (`ප්‍රාදේශීය ලේකම් කොට්ඨාසය`), Tamil (`பிரதேச செயலாளர் பிரிவு`) |
| **Grama Niladhari Division (GND / GSD)** | 14,000+ | GN Code (`gsd_code`), English, Sinhala (`ග්‍රාම නිලධාරී වසම`), Tamil (`கிராம அலுவலர் பிரிவு`) |

---

## Expected SQL Table Schema

Upload any `.sql` file containing `INSERT INTO` statements for the `gsd` table:

```sql
CREATE TABLE `gsd` (
  `id` int NOT NULL,
  `province` varchar(100),
  `district` varchar(100),
  `dsd` varchar(100),
  `gsd` varchar(150),
  `gsd_code` varchar(50)
);
