# Pilot V6 — test sonuçları

- M3U sürümü: `3989b3507e5ec7b0c4e6dc5a16f31ff7c8a6054b`
- [Teknik kontrol](https://github.com/erkanaras1907/Ip-Tv/actions/runs/48661064458)
- TV testi: kullanıcı tarafından IBO Player ile Belçika'da bildirildi.

| Kanal | TV testi | GitHub teknik test | En yüksek tespit edilen çözünürlük | FPS |
|---|---|---|---|---|
| ATV Avrupa | Açılmıyor | HTTP 403 | — | — |
| NTV | Sorunsuz | OK | 1920x1080 | 25 |
| Halk TV | Sorunsuz | OK | 1920x1080 | 25 |
| CNN Türk | Açılmıyor | HTTP 403 | — | — |
| Habertürk | Açılmıyor | HTTP 403 | — | — |
| TRT Diyanet Çocuk | Sorunsuz | OK | 2560x1440 | 25 |

Ana liste: teknik 7/8; test listesi: teknik 5/9. Önceki TV testlerinde Euro D ve A Haber de çalıştı. Toplam 12/17 teknik başarılı. V6 yeni adaylar: 3/6, TV ve teknik sonuçlar uyumlu.

Çözünürlükler ffprobe ile tespit edilen en yüksek akış bilgisi olup TV'de fiilen oynatılan çözünürlük veya uzun süreli istikrar garantisi değildir. Başarılı adaylar test listesinde korunur; herkese açık M3U paylaşım koşulları doğrulanmadan ana listeye geçirilmez. HTTP 403 olan adresler için yalnızca izinli alternatifler araştırılır; erişim kısıtlamaları aşılmaz. Ana ve test listeleri bu rapor ile değiştirilmez.
