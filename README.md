# TOPNET svetainė

UAB „TOPNET“ (Kuršėnai) interneto svetainė. Paprastas statinis puslapis, talpinamas per GitHub Pages.

## Failai
- `index.html` – visa svetainė (HTML, CSS ir JavaScript viename faile)
- `logo.png` – logotipas
- `nuotraukos/` – prekių galerijos nuotraukos

## Turinio keitimas – failas `turinys.json`

### Nauja naujiena
Į `"naujienos"` sąrašą pridėkite bloką (blokus skiria kablelis):
```json
{
  "data": "2026-12-01",
  "pavadinimas": "Atvežėme kalėdinių prekių",
  "tekstas": "Užsukite – lentynos pilnos!",
  "nuotrauka": "nuotraukos/kaledos.jpg"
}
```
Naujienos rikiuojamos pagal datą, naujausia – pirma. Jei nuotraukos nėra, palikite `""`.

### Parduotuvės nuotraukos
Įkelkite nuotraukas į aplanką `nuotraukos/` ir įrašykite jas į `"galerija"`:
```json
"galerija": ["nuotraukos/lentyna1.jpg", "nuotraukos/lentyna2.jpg"]
```

Po pakeitimų: Commit → Push. Po minutės pakeitimas matomas svetainėje.

> Patarimas: kabutės ir kableliai JSON faile svarbūs. Jei suklysite, naujienos neberodomos – patikrinkite failą su https://jsonlint.com.

### Peržiūra savo kompiuteryje
Atidarius `index.html` tiesiai iš aplanko, naujienos neįsikels (naršyklė draudžia skaityti failus). Naudokite VS Code plėtinį **Live Server** arba žiūrėkite jau paskelbtą svetainę.

## Paskelbimas
GitHub repozitorijoje: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
