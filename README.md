# Spotify Clone

Shazam API (RapidAPI) üzerinden şarkı arayıp önizlemesini dinlemeye yarayan Spotify arayüzü klonu.

![Uygulama ekrani](docs/ekran.png)

## Özellikler

- Popüler şarkıları listeleme
- Şarkı arama
- Alt kısımda oynatıcı (play / pause olayları)
- SCSS ile değişken ve mixin kullanımı

## Kullanılan teknolojiler

- HTML5
- SCSS
- JavaScript (fetch, class, ES Modules)
- RapidAPI – Shazam

## Çalıştırma

Kod `fetch` ve ES Modules kullandığı için dosyayı çift tıklayıp açmak yerine yerel bir sunucuyla açın:

```bash
npx http-server . -p 5500
```

ya da VS Code'da **Live Server** eklentisiyle `index.html`'i açın.

## API anahtarı

Uygulama RapidAPI'deki **Shazam** API'sini kullanır. Anahtar GitHub'a yüklenmez:

1. [rapidapi.com](https://rapidapi.com/apidojo/api/shazam) üzerinden ücretsiz plana abone olun ve anahtarınızı alın.
2. `js/config.example.js` dosyasını kopyalayıp adını `js/config.js` yapın.
3. `RAPIDAPI_KEY` alanına kendi anahtarınızı yazın.

`js/config.js` `.gitignore` içinde olduğu için depoya girmez.

---

Udemig Full Stack & Mobil Uygulama Geliştirme programı kapsamında geliştirilmiştir.
