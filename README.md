# trybcomfort.pl

Statyczna strona marki **trybcomfort.** (DRT sp. z o.o.) — strona główna z logo
i kontaktem oraz polityka prywatności.

Czysty HTML + CSS. **Zero zależności**: brak JavaScriptu, brak zewnętrznych
fontów, skryptów i trackerów. Strona nie wysyła żadnych żądań do podmiotów
trzecich i nie zapisuje plików cookie — dokładnie tak, jak deklaruje pkt 10
polityki prywatności.

## Struktura

```
index.html                        →  trybcomfort.pl/
polityka-prywatnosci/index.html   →  trybcomfort.pl/polityka-prywatnosci
404.html                          →  strona błędu
assets/css/style.css              →  jedyny arkusz stylów
assets/img/                       →  logo, ikony, obrazek do social mediów
favicon.ico  site.webmanifest  robots.txt  sitemap.xml  CNAME
```

Adres `trybcomfort.pl/polityka-prywatnosci` działa dzięki katalogowi
`polityka-prywatnosci/` z plikiem `index.html` — tak samo na GitHub Pages,
Netlify, Vercel, Apache i nginx.

## Podgląd lokalny

```bash
python3 -m http.server 8000
```

Następnie otwórz <http://localhost:8000>.

## Publikacja na GitHub Pages

1. Wypchnij zmiany na gałąź `main`.
2. W repozytorium: **Settings → Pages → Build and deployment**
   → Source: *Deploy from a branch*, Branch: `main`, folder: `/ (root)`.
3. W polu **Custom domain** wpisz `trybcomfort.pl` (plik `CNAME` jest już
   w repozytorium) i zaznacz **Enforce HTTPS**.
4. W panelu DNS domeny ustaw:

   | Typ   | Nazwa | Wartość |
   |-------|-------|---------|
   | A     | `@`   | `185.199.108.153` |
   | A     | `@`   | `185.199.109.153` |
   | A     | `@`   | `185.199.110.153` |
   | A     | `@`   | `185.199.111.153` |
   | CNAME | `www` | `macienty7.github.io.` |

   Certyfikat HTTPS wystawia się automatycznie, zwykle w kilkanaście minut.

Przy hostingu innym niż GitHub Pages (Netlify, Vercel, zwykły FTP) plik `CNAME`
można usunąć — jest ignorowany.

## Co zmienić przy aktualizacji polityki

* treść — `polityka-prywatnosci/index.html`,
* datę w dwóch miejscach: `<time datetime="…">` oraz widoczny tekst
  „Obowiązuje od …",
* `<lastmod>` w `sitemap.xml`.
