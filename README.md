<div align="center">

<img src="docs/logo.png" alt="AquilaShield" width="100" />

# AquilaShield — OCR Language Packs

![Release](https://img.shields.io/badge/packs-v1-1f6bff)
![Languages](https://img.shields.io/badge/languages-11-16a34a)
![Integrity](https://img.shields.io/badge/integrity-SHA--256%20pinned-0a1d47)
[![Data license](https://img.shields.io/badge/language%20data-Apache%202.0-blue)](LICENSE)

Part of **AquilaShield (سپر عقاب)** by Hamid Yarali ·
[Local edition](https://github.com/HamidYaraliOfficial/AquilaShield-Local)

</div>

---

Language data that the **AquilaShield (سپر عقاب)** browser extension downloads on demand to read text inside images
(screenshots, scanned documents, photos of cards) before they are uploaded, so sensitive values can be masked or the upload blocked.

بسته‌های زبان OCR افزونهٔ **سپر عقاب**: افزونه هنگام نیاز، دادهٔ زبان را از همین مخزن دریافت و نصب می‌کند تا متن داخل تصاویر را پیش از
بارگذاری بخواند و اطلاعات حساس را بپوشاند یا ارسال را متوقف کند.

## Packs / بسته‌ها

| Code | Language | Size (gzip) | SHA-256 |
|---|---|---|---|
| `eng` | English | 1.88 MB | `f22e6d9b2804c62b69c5d2afd9007724469ded1c523f939be743bf829fcf9c6d` |
| `fas` | Persian (فارسی) | 0.29 MB | `36b06ed69b1bf7d9c0ea98de1e0d73e9f2d4213d9dccba1c73005d1a978a5f99` |
| `ara` | Arabic (العربية) | 0.68 MB | `6f2683d88a1f93f02b71a35be7d7d08f4a18e9fbfacdec98f6966362b54ae2d2` |
| `chi_sim` | Chinese simplified (简体中文) | 1.64 MB | `ed85cc1662e3b47492c22a63e9e7e71bdbc67d638a0a783520244b2d7fa7e15a` |
| `spa` | Spanish (Español) | 1.08 MB | `809333af68aa83502859921c85b8965b011528baef4c49836668872b69dbd6a3` |
| `hin` | Hindi (हिन्दी) | 0.88 MB | `8fa12cc307ccfe0bfbb95b31232aa8cce815693cb7564ba00f9f57023ec0668a` |
| `fra` | French (Français) | 0.58 MB | `fcbca540f9f28d259716771707ea3f8e9ea0a909d0c9661287cda900cca81ea2` |
| `rus` | Russian (Русский) | 1.53 MB | `aba5ad36f83aa102cda23b8d7fb6682ce976da34796f91787a3e490727a8372d` |
| `por` | Portuguese (Português) | 0.95 MB | `052409525705eb2bf0dce146f8293e8a8302d3b061ee4497ffbdea76e17d3305` |
| `deu` | German (Deutsch) | 0.81 MB | `1227db2cc58218d255733a08491a4fc28a3d24463b37c4dc05be63e5cde63162` |
| `jpn` | Japanese (日本語) | 1.45 MB | `aad7bdb8ea84183a957ae283fee93d38e449a9243c5069d14c2b07c591e2726a` |

- Manifest (machine readable): [`packs/manifest.json`](packs/manifest.json)
- Download base used by the extension: `https://raw.githubusercontent.com/HamidYaraliOfficial/AquilaShield-Language-Packs/v1/packs`
- English and Persian ship inside the extension; the others are installed from here when a user (standalone mode) or an
  administrator (managed mode) enables them. The URL is a setting, so organizations can point it at an internal mirror.

## Integrity / امنیت

The extension verifies every downloaded file against the SHA-256 in its own built-in list (for the packs above) before
installing it, so a modified file is rejected. Packs added here later (new languages) are verified against `manifest.json`.

## Add a language / افزودن زبان

1. Take `<code>.traineddata` from [tesseract-ocr/tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast).
2. `gzip -9 -n <code>.traineddata` and put it in `packs/`.
3. Add `{"code", "name", "file", "size", "sha256"}` to `packs/manifest.json`, commit, and create a new tag (e.g. `v2`).
4. Point the extension's *language pack source* setting at the new tag.

## License

Language data: © Google / Tesseract OCR contributors, [Apache License 2.0](LICENSE), taken unchanged (gzip only) from
`tesseract-ocr/tessdata_fast`. Packaging for AquilaShield by Hamid Yarali (حمید یارعلی).

The name "AquilaShield" / «سپر عقاب» and the logo (`docs/logo.png`) are © 2026 Hamid Yarali, all rights reserved; they are
not covered by the Apache License and may not be used for other products.
