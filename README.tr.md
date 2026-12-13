# playstore-review

[English](README.md) | **Türkçe**

[![skills.sh](https://skills.sh/b/bymustfa/playstore-review)](https://skills.sh/bymustfa/playstore-review) [![installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbymustfa%2Fplaystore-review%2Fbadges%2Finstalls.json)](https://skills.sh/bymustfa/playstore-review/playstore-review)

Bir Android uygulamasını Google Play'e çıkmadan önce inceleyen bir agent skill'i. Projeyi okur, onu bir sürümü en sık
engelleyen Play gereksinimlerine göre kontrol eder, her bulguyu kodla doğrular ve kısa bir rapor verir: düzeltmesiyle
birlikte gerçek engeller, yanlış alarmlar ve sadece senin yapabileceğin Play Console kontrolleri.

Sadece okur. Build çalıştırmaz, ağ çağrısı yapmaz, kimlik bilgisi istemez ve sen "evet" demeden kodu değiştirmez.

## Kurulum

```bash
npx skills add bymustfa/playstore-review
```

Ardından agent'ından uygulamayı incelemesini iste ya da `/playstore-review [path]` yaz.

## Neleri kontrol eder

| Alan | Kontroller |
|---|---|
| Build | hedef API seviyesi, Android App Bundle, native kod için 16 KB sayfa boyutu, release'te R8, release'te debug kodu |
| Ödeme | dijital ürünler için Play Billing, Billing Library sürümü, paywall'da abonelik bilgilendirmesi |
| Gizlilik | gizlilik politikası, Data Safety (bulduğu SDK'lardan veri tablosunu çıkarır), hesap silme, secret saklama |
| İzinler | kısıtlı izinler (SMS, arama kaydı, arka planda konum, tüm dosyalar, tüm paketler, fotoğraflar, tam zamanlı alarmlar, …), çalışma zamanı izin akışı, foreground service türleri |
| İçerik | içerik derecelendirmesi girdileri, kullanıcı içeriği, üretken yapay zekâ, Families politikası, mağaza sayfası metni |
| Hesap | yeni kişisel hesaplarda 14 gün boyunca 12 test kullanıcılı kapalı test, geliştirici doğrulaması, AB tüccar statüsü |

Her kontrolün nasıl doğrulandığı ve resmi kaynağıyla birlikte tam liste
[`references/play-checks.md`](references/play-checks.md) dosyasında. Skill'in sana bıraktığı Play Console maddeleri
[`references/console-checklist.md`](references/console-checklist.md) dosyasında.

Play her yıl bazı gereksinimlerini değiştirir (hedef API seviyesi, Billing Library sürümü). Skill, agent'a tarihli
gereksinimleri dosyadaki tarihe güvenmek yerine bağlantısı verilen resmi sayfadan doğrulamasını söyler.

## İsteğe bağlı tarayıcı

Üçüncü taraf [app-store-compliance](https://github.com/mjmirza/app-store-compliance) playbook'u gibi ayrı bir uyumluluk
tarayıcısı kullanıyorsan skill onu salt okuma modunda çalıştırıp çıktısını doğrulanacak ipuçları olarak kullanabilir.
Pakete dahil değildir, zorunlu değildir ve kendi lisansı vardır.

## Dosya düzeni

```
SKILL.md                         agent'ın izlediği prosedür
references/play-checks.md        her Play kontrolü: gereksinim, doğrulama, düzeltme, kaynak
references/console-checklist.md  kullanıcıya kalan Play Console maddeleri
```

## Katkı

Katkı kuralları [CONTRIBUTING.md](CONTRIBUTING.md) dosyasında, güvenlik açığı bildirimi [SECURITY.md](SECURITY.md)
dosyasında, davranış kuralları [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) dosyasında (hepsi İngilizce).

## Lisans

[MIT](LICENSE)
