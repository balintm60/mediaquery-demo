# Media Query Demo

A CSS media query-k működését bemutató demó. Az oldal háttérszíne és elrendezése a böngészőablak méretétől függően változik.

## Töréspontok (breakpoints)

| Eszköz  | Szélesség | Háttérszín  | Elrendezés                     |
| ------- | --------- | ----------- | ------------------------------ |
| Mobil   | < 768px   | világoszöld | egy oszlopos, rejtett oldalsáv |
| Tablet  | 768–991px | világoskék  | nagyobb szöveg                 |
| Desktop | ≥ 992px   | lila        | oldalsáv megjelenik            |

## Használat

1. Nyisd meg az `index.html` fájlt egy böngészőben
2. Méretezd át a böngészőablakot, és figyeld meg a változásokat
3. Vagy használd a böngésző fejlesztői eszköztárát (F12 → Ctrl+Shift+M) különböző eszközméretek szimulálásához

## Technológiák

- HTML5 szemantikus elemek (`<main>`, `<aside>`)
- CSS3 media query-k (mobile-first megközelítés)
