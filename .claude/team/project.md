# Teaminstellingen voor wine-next
Het agent-team (plugin `wijn-agent-team`) leest dit bestand bij elke run. Alleen Aidan past het aan; de hook weigert het voor agents.
Alles wat hier staat, is per project; de rest van de regels staat in `CLAUDE.md`.

## Bron
Dit is een herbouw: de specificatie staat in wine. De volgorde hieronder is ook de rangorde bij een verschil.
- `CLAUDE.md` – regels voor dit project, en wat "beter" betekent
- `../wine/pilotplan-marcs-wijnclub.md` – begin bij "Herbouwen: lees dit eerst"; wint bij functie en regels
- `../wine/docs/bouwspecificatie.md` – wint bij gegevens, aanroepen en foutcodes
- `../wine/design-v4/DESIGN.md` en `../wine/design-v4/schermen/`, aangevuld met `../wine/design-v3/` – wint bij uiterlijk
- `../wine/docs/schermteksten.md` – de teksten op de schermen
- `../wine/contract/` en `../wine/tests/gedeeld/regels.json` – de meetlat
- `../wine/docs/beveiliging.md` en `../wine/docs/usability-beheer.md` – wat beter moet
- `../wine/app/` en `../wine/functions/` – alleen om gedrag na te kijken, niet om te kopiëren

## Controles
Nog geen code. Fundament stap 1 en 2 stellen de commando's voor in `build.md` onder "Voorstel voor project.md"; Aidan neemt ze hier over.
Tot dan draait de tester alleen:
```bash
git status --short
```

## Feature-checklist
- de regel in het document (een eigen versie in `docs/` als hij afwijkt van wine);
- een domeintest;
- een integratietest als er een transactie bijkomt;
- het schema in het contract als er een aanroep bijkomt, met een contracttest die ook de gevallen van wine haalt;
- een browsertest voor wat een lid ziet;
- wat er beter is dan in wine, toetsbaar in de succescriteria.

## Gevoelige stromen
- bestellen, betalen, bieden

## Beschermde paden
<!-- ../wine en alles buiten dit project is altijd geblokkeerd door de plugin. -->
- `photos/*`
- `.github/workflows/productie.yml`
