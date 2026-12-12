# MVP akışı

Çırak, küçük esnafı dijital işleri birlikte yapacak üniversite öğrencisiyle eşleştirir. Öğrenci esnafın dükkânına gelir, işi onunla birlikte yapar ve nasıl yapıldığını öğretir.

## Esnaf akışı

1. **İlan:** Esnaf dijital işleri seçer (web sitesi, pazaryeri, Instagram, Google Haritalar, WhatsApp, online ödeme, ürün çekimi, katalog, stok girişi, tasarım). Birden fazla seçilebilir. Ürüne bağlı işlerde ürün sayısı sorulur. İsterse kendi cümlesini yazar.
2. **Görev kartı:** Sistem işleri, tahmini süreyi ve sabit toplam ücreti çıkarır.
3. **Eşleşme:** Sistem esnafa tek bir öğrenci önerir (bölüm, transkript, dükkâna yakınlık, puan). Esnaf kabul eder ya da reddeder. Reddederse sıradaki öğrenci gelir.
4. **Ziyaret:** Esnaf öğrencinin gelme zamanını seçer (hafta içi sabah, öğleden sonra, hafta sonu). Ödeme uygulamada emanette durur. İş bitince esnaf onaylar, ödeme serbest kalır. Esnafa "birlikte öğrendikleriniz" listesi gösterilir.

## Öğrenci akışı

- Öğrenci belgesi ve transkript yüklenir. Yapay zekâ bölümü ve dersleri tarar, hangi işleri yapabileceğini çıkarır.
- Esnaf kabul edince iş "Size atanan iş" olarak görünür (ziyaret günü, ücret, komisyon sonrası kazanç).
- Öğrenci pazarlık yapmaz, teklif vermez. Eşleşme doğrudandır.

## Gelir modeli

Platform her ödemeden %15 komisyon alır. Örnek: 2.400 TL'lik iş için 360 TL komisyon, öğrenciye 2.040 TL.

## Gerçek ve simüle edilen kısımlar

| Kısım | Durum |
|---|---|
| Esnaf ve öğrenci ekranları, akış, eşleşme puanı, komisyon hesabı | Çalışıyor (istemci tarafında) |
| Belge ve transkript taraması | Simüle. Örnek transkript gösterilir |
| Ödeme ve emanet | Simüle. Akış olarak gösterilir |
| Öğrenci ve fiyat verisi | Örnek veri. Esnaf görüşmeleriyle doğrulanacak |
| Mikrofon ile ilan | Tarayıcıya bağlı. Yedek olarak yazı ve seçenek var |
