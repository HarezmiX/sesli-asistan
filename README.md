# HarezmiX Sesli Asistan Modelleri

HarezmiX mobil uygulaması için çevrimdışı **Türkçe + İngilizce** sesli komut → katı JSON eylem planı üreten ince ayarlı GGUF modelleri (`llama.cpp` + GBNF uyumlu).

## Aktif Sürüm: `v1.3-0.5b` (TR + EN Çift Dilli)
- **Dosya:** `harezmix-voice-q4_k_m.gguf`
- **Temel Model:** `Qwen2.5-0.5B-Instruct` (`Q4_K_M`, Unsloth QLoRA `r=32`, `9.500` eğitim / `950` doğrulama, `3 epoch`)
- **Diller:** Türkçe + İngilizce (tek model)
- **Boyut:** `397,813,248` byte (~`380 MB`)
- **Desteklenen Adım Türleri (9 op):** `drive`, `drive_distance`, `turn_angle`, `led` (`red`, `green`, `blue`, `yellow`, `white`, `rainbow`, `off`), `buzzer` (`beep`, `double`, `alarm`), `lcd_text`, `lcd_draw` (28 piksel ikon & yüz ifadesi), `wait`, `stop`
- **Doğrulama:**
  - `eval_report.json`: **%98.0** geçerli JSON, **%97.0** şema uyumu, **%95.0** adım doğruluğu
  - Yerel `llama.cpp` 81 komutluk stres testi (Katman 1 kapalı): **71/81 (%87.7)** — 60 TR+EN ana test **53/60 (%88.3)** (TR gürültülü %100, TR sohbet/negatif reddi %100, EN gürültülü %100), 21 zorlu/karışık test **18/21 (%85.7)**, ortalama **2.00 sn/komut**
- **SHA-256:** `3252408be6c4ebafba95eccc8191bb3587f3d0b8752def491198fe9badef4d28`
- **İndirme Adresi:** https://github.com/HarezmiX/sesli-asistan/releases/download/v1.3-0.5b/harezmix-voice-q4_k_m.gguf

## Sürüm Geçmişi

| Sürüm | Özellikler | Boyut | SHA-256 (ilk 12) |
|---|---|---:|---|
| **`v1.3-0.5b`** | **TR + EN çift dilli**, gürültü/sohbet reddi, çoklu tur (`N kere dön`), süreli dönüş, renk+kapat, koşullu sensör reddi | 380 MB | `3252408be6c4` |
| `v1.2-0.5b` | 16×2 LCD metin + 28 piksel ikon/yüz (`lcd_text`, `lcd_draw`), 8'li RGB `rainbow` | 380 MB | `d1426238a785` |
| `v1.1-0.5b` | Enkoder mesafe (`drive_distance`) + jiroskop açılı dönüş (`turn_angle`) | 380 MB | — |
| `v1.0-0.5b` | İlk çevrimdışı Türkçe 0.5B sürüm | 380 MB | `b9d07f572527` |

> Not: `.gguf` model dosyaları 100 MB sınırını aştığı için Git deposu yerine **GitHub Releases** altında dağıtılır.
