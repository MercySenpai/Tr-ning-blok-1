# Tréning – osobná appka

Webová appka (PWA) na zápis tréningu. Beží na GitHub Pages, dáta sú len v mobile (localStorage).

## Nový blok
V mobile: **Záloha → Nahrať nový plán (JSON)**. Zápisy ostanú (párujú sa podľa dátumu a `id` cviku).
V pláne musí byť nová hodnota `meta.version` (napr. dátum vytvorenia).

Druhá možnosť: nahradiť `plan.json` v tomto repozitári. Po zmene ostatných súborov zvýš `VERZIA` v `sw.js`.
