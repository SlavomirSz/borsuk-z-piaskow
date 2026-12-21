# Borsuk z Piasków

Polskojęzyczna gra przeglądarkowa PWA: **„Borsuk z Piasków. Fryzjerska Klątwa”**.
Sterowanie działa na komputerze i telefonie, a cała gra jest osadzona w jednym pliku `index.html`.

## Zawartość

- `index.html` - gra, styl i cała logika JavaScript.
- `manifest.webmanifest` - metadane PWA.
- `sw.js` - service worker zapewniający buforowanie i działanie offline.
- `borduk-pwa.zip` - oryginalne archiwum źródłowe.

## Uruchomienie lokalne

```bash
python3 -m http.server 8080
```

Następnie otwórz `http://localhost:8080/`.

## GitHub Pages

Repozytorium zawiera workflow `.github/workflows/pages.yml`, który publikuje zawartość
katalogu głównego na GitHub Pages po każdym pushu do gałęzi `main`.
