# Dijital Ahi

**Dijital Ahi dükkânınıza gelir, birlikte dijitale taşırsınız.**

COSMOPOL Hackathon 2026 (Yerel işletmeleri dijitalleştirme) için ekip **cortex** tarafından hazırlandı.

## Problem

Dijitalleşmek isteyen ama araçları öğrenecek vakti ve yönetecek ekibi olmayan küçük esnaf, işini online'a taşıyamıyor. Özellikle orta yaş ve üzeri esnaf için uygulama ve ilan açıp başvuru okumak zor.

## Çözüm

Dijital Ahi, esnafı bölümü uygun üniversite öğrencisiyle eşleştirir. Öğrenci esnafın dükkânına gelir, dijital işi (web sitesi, pazaryeri mağazası, sosyal medya, Google Haritalar, WhatsApp, ürün çekimi ve katalog, stok girişi, online ödeme, tasarım) onunla birlikte yapar ve nasıl yapıldığını gösterir.

- Esnaf için: ilan açmak birkaç seçimle bitiyor, başvuru okumuyor, sistem tek bir öğrenci öneriyor. Kabul ya da red.
- Öğrenci için: gerçek bir dükkânda deneyim ve gelir.
- Gelir modeli: her ödemeden %15 komisyon.

Akışın ayrıntısı için [docs/mvp-akisi.md](docs/mvp-akisi.md).

## Çalıştırma

Bağımsız tek dosya, kurulum gerekmez.

```bash
# index.html'i tarayıcıda açın
# ya da yerel sunucuyla:
npx serve .
```

Telefonda açıp "ana ekrana ekle" derseniz uygulama gibi çalışır.

Demo bağlantısı: _eklenecek_

## Klasörler

| Yol | İçerik |
|---|---|
| `index.html` | Uygulama (HTML, CSS, JavaScript) |
| `theme/theme.json`, `theme/theme.css` | Renk, yazı tipi ve ölçü değerleri |
| `docs/mvp-akisi.md` | MVP akışı ve gerçek/simüle edilen kısımlar |

## Notlar

- Belge taraması, ödeme ve öğrenci/fiyat verileri bu sürümde örnektir. Ayrıntı: `docs/mvp-akisi.md`.
- API anahtarlarını depoya koymayın. `.env` dosyaları `.gitignore` içindedir.
