# Sri Lankan Administrative Division (`gsd`) SQL Parser & Translator

A zero-dependency, client-side web application for parsing Sri Lankan Grama Niladhari Division (`gsd`) SQL dumps, translating administrative names into **Sinhala (සිංහල)** and **Tamil (தமிழ்)**, and exporting clean **JSON** or **CSV** datasets directly in the browser.

## Live Demo

Once deployed via GitHub Pages, access the tool at:
`http://developer-rp.github.io/Sri-Lanka-Administrative-Data-Converter/`

---

## Key Features

- **100% Client-Side SQL Parsing:** Upload `.sql` dump files (including large 14,000+ row `GND.sql` datasets) via drag-and-drop or file picker. Uses a state-machine tuple parser that safely handles escaped quotes and commas without sending your files to an external server.
- **Trilingual Translation & Phonetic Transliteration:**
  - Built-in offline dictionaries covering all **9 Provinces**, **25 Districts**, major **Divisional Secretariat (DS) Divisions**, and directional/positional modifiers (`North`, `South`, `East`, `West`, `Ihala`, `Pahala`, `Maha`, `Kuda`, `Town`, etc.).
  - Automatic Latin/Singlish-to-Sinhala and Tamil phonetic transliteration for Grama Niladhari (`gsd`) names.
  - Inline cell editing for manual corrections, plus optional **AI Refinement (Gemini API)** using your own API key.
- **Cascading Filters & Search:** Filter records by **Province → District → DS Division** or search across English, Sinhala, Tamil, and GN codes in real time.
- **Customizable Exports:**
  - Select specific columns to include in your output.
  - Export JSON in either **Flat Array** format or **Nested Hierarchy** (`Province → District → DS Division → GN Divisions`).
  - Export Excel-compatible **CSV files with UTF-8 BOM** encoding so Sinhala and Tamil Unicode characters render properly.

---

## Expected SQL Schema

The parser extracts `INSERT INTO` statements targeting the `gsd` table with the following column structure:

```sql
CREATE TABLE `gsd` (
  `id` int NOT NULL,
  `province` varchar(100),
  `district` varchar(100),
  `dsd` varchar(100),
  `gsd` varchar(150),
  `gsd_code` varchar(50)
);
