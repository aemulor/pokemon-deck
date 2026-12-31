# Pokédex 30 — tracker kolekcji

Statyczna, responsywna checklista angielskiego Pokémon TCG 30th Celebration (2026): 158 numerowanych kart, 3 Mew RGB, 30 Classic Collection i 8 energii (199 pozycji). Nie wymaga backendu ani klucza API.

## Uruchomienie

Otwórz `index.html` lokalnie lub w GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root) → Save. Na bezpłatnym planie GitHub repozytorium musi być publiczne.

## Dane

- Zaznaczenie karty i liczba egzemplarzy są zapisywane lokalnie w localStorage.
- W ustawieniach można pobrać i wczytać JSON oraz wyeksportować listę brakujących kart do CSV.
- Dane nie synchronizują się automatycznie między urządzeniami.
- Link z fragmentem `#add=m23,m54,c17` umożliwia dodanie wskazanych kart po potwierdzeniu. Fragment nie jest publikowany w kodzie repozytorium.
- Katalog liczy unikalne pozycje, nie wszystkie warianty promocyjne ani alternatywne druki.
- Karty energii oraz niedostępne ilustracje mają tekstowy placeholder. Obrazki są ładowane z zewnętrznego CDN.

## Źródła

- https://github.com/PokemonTCG/pokemon-tcg-data (me55, me55c)
- https://cdn.tcgalbum.com/images/checklists/30th/30th_web_cardlist_en.pdf
- https://scrydex.com/ (adresy ilustracji w katalogu)
- https://www.dripshop.live/blog/pokemon-30th-celebration-card-list (liczba kart wraz z RGB Mew i energiami)

Nieoficjalny projekt kolekcjonerski; znaki towarowe i ilustracje należą do ich właścicieli.
