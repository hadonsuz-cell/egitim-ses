# Pırpır Akademi — Ses Dosyaları (CDN)

Bu repo, **Pırpır Akademi** ilkokul eğitim uygulamasının seslendirme dosyalarını (`.ogg`) barındırır.

- Ana uygulama deposu **private**'tır; bu repo yalnızca sesleri **jsDelivr CDN** üzerinden sunmak için **public**'tir.
- İçerik zaten canlı sitede herkese açık dinlenebilmektedir; burada yeni bir bilgi yoktur.
- Sesler **Inworld TTS-2** (Hana / tr-TR) ile üretilmiştir. İngilizce derslerinde saf İngilizce öğeler `en-US` ile seslendirilir.

## Yapı

```
sinif/<sınıf>/<ders>/<konu>/audio/<dosya>.ogg
```

## Erişim (jsDelivr)

```
https://cdn.jsdelivr.net/gh/hadonsuz-cell/egitim-ses@main/sinif/2/matematik/01_geometrik_cisimler/audio/hero.ogg
```
