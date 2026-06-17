# Black Needle — Studio Tatuażu

Strona-wizytówka fikcyjnego studia tatuażu artystycznego **Black Needle** z Warszawy.

## Styl

- **Paleta**: czerń #000000 / #0c0c0c, kość/biel #e8e6e1, krwista czerwień #b91c1c, ciemny szary #2a2a2a
- **Fonty**: Bebas Neue (display), Barlow Condensed (body) — Google Fonts
- **Vibe**: mroczny, surowy, undergroundowy, artystyczny — glitch na hero, grain overlay, czerwone akcenty
- **Animacje**: scroll reveal (Intersection Observer), stagger dzieci, glitch efekt na tytule

## Sekcje

1. **Nawigacja** — fixed z efektem blur po scrollu, burger mobile
2. **Hero** — pełnoekranowe ciemne tło, glitch tytuł, CTA, statystyki
3. **O studiu** — tekst + zdjęcie z dekoracyjnymi ramkami
4. **Artyści** — 4 karty z imionami, pseudonimami i specjalizacją
5. **Style i techniki** — realizm, blackwork, fine line, kolor, geometria
6. **Galeria prac** — siatka z filtrowaniem po stylu
7. **Proces i FAQ** — 4-kroki + accordion
8. **Rezerwacja** — formularz + dane kontaktowe + mapa OSM (iframe)
9. **Footer** — nawigacja, dane, credit stronainternetowa.biz

## Stack

- **Astro 5** + **Tailwind CSS 4** (przez `@tailwindcss/vite`)
- Vanilla JS (Intersection Observer, filtry galerii, FAQ accordion, nav scroll)

## Komendy

```bash
npm install      # instalacja zależności
npm run dev      # serwer deweloperski (http://localhost:4321)
npm run build    # produkcyjny build do ./dist/
npm run preview  # podgląd zbudowanej wersji
```

## Hosting

Gotowe do wdrożenia na [Vercel](https://vercel.com) — wystarczy `vercel --prod` lub połączyć repo z projektem Vercel.
