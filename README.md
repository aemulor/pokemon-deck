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

## Wycena kolekcji

Ceny startowe wszystkich 199 pozycji to migawka rynku europejskiego pobrana 31 grudnia 2026 r. (TCG Chase; dla energii Sparkl, Cardlytics i PKMN Collectors). To orientacyjne ceny rynkowe, a nie gwarantowane ceny sprzedaży. Kurs początkowy NBP: 4,4405 PLN/EUR (31.12.2026).

- Cena jednostkowa oraz suma za posiadane egzemplarze są widoczne na kartach.
- Wycena całkowita uwzględnia duplikaty; osobno pokazano wartość unikalnych kart i brakujących pozycji.
- Sortowanie według ceny, a eksport CSV zawiera wartości PLN.
- Przycisk **Odśwież ceny** sprawdza publiczne API TCGdex dla całego katalogu (maks. 4 równoległe żądania, przerwanie przy niedostępności) oraz publiczne API NBP dla kursu walutowego. Preferowana jest 30-dniowa średnia Cardmarket; następnie średnia/trend, w zależności od dostępności.
- Nowe dane są zapisywane lokalnie, brakujące pozostają w kopii. Szczegóły karty pokazują źródłową metrykę i datę. Wycena nie podlega automatycznej synchronizacji między urządzeniami.
- Dane źródłowe nie uwzględniają indywidualnego stanu karty, wysyłki, prowizji ani różnic cen według języka. Katalog nie rozbija kart na wszystkie warianty folii.

## Źródła

- https://github.com/PokemonTCG/pokemon-tcg-data (me55, me55c)
- https://cdn.tcgalbum.com/images/checklists/30th/30th_web_cardlist_en.pdf
- https://scrydex.com/ (adresy ilustracji w katalogu)
- https://www.dripshop.live/blog/pokemon-30th-celebration-card-list (liczba kart wraz z RGB Mew i energiami)

- https://tcgchase.app/browse/30th
- https://tcgchase.app/browse/30th-c
- https://sparkl.gg/pokemon/mega-evolution-energies/
- https://cardlytics.app/basic-psychic-energy-013-30th-celebration-price
- https://www.pkmncollectors.com/cards/basic-metal-energy-mega-evolution-energy-016-common
- https://tcgdex.dev/markets-prices
- https://api.nbp.pl/

Nieoficjalny projekt kolekcjonerski; znaki towarowe i ilustracje należą do ich właścicieli.
