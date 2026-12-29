# Marcs wijnclub, next gen

## Waar dit over gaat

Een herbouw van Marcs wijnclub (`../wine`): dezelfde app, beter gebouwd. Een besloten web-app voor de wijnverkoop van Marc, een privéchef in Roermond. Leden kopen wijn op twee manieren: van **de lijst** tegen vaste prijs, op een avond die enkele uren duurt, en in **de veiling** (in code: de bieding) van één bijzondere fles, waar het hoogste bod op de eindtijd wint.

Wine blijft draaien voor de pilot. Wine-next neemt het pas over als het dezelfde contracten en gedeelde gevallen haalt als wine, en Aidan dat besluit.

## De specificatie staat in wine

Lees eerst "Herbouwen: lees dit eerst" in `../wine/pilotplan-marcs-wijnclub.md`. Daar staat welke documenten samen de specificatie zijn en welk document wint bij een verschil. In het kort:

| Document | Wint bij |
| --- | --- |
| `../wine/pilotplan-marcs-wijnclub.md` | Functie en regels |
| `../wine/docs/bouwspecificatie.md` | Gegevens, aanroepen, foutcodes |
| `../wine/design-v4/DESIGN.md` en `../wine/design-v4/schermen/`, aangevuld met `../wine/design-v3/` | Uiterlijk, opmaak en interactie |
| `../wine/docs/schermteksten.md` | De teksten op de schermen |
| `../wine/contract/` en `../wine/tests/gedeeld/regels.json` | De meetlat: wine-next moet ze halen |

- Neem **gedrag** over, geen code. Code uit wine kopiëren mag alleen als het bouwplan zegt waarom.
- Spreken bronnen elkaar tegen, of staat iets nergens: vraag het Aidan. Niet gokken.
- Zodra wine-next een eigen versie van een document nodig heeft, komt die in `docs/` hier, met een regel waar hij vandaan komt.

### Wat "beter" betekent

De planner schrijft per bouwplan op wat er beter moet dan in wine, en de reviewer toetst dat. Kandidaten, totdat Aidan ze vastlegt:

- één bron van waarheid voor regels, contract en typen, in plaats van dezelfde regel in Python en in de web-app;
- de verbeterpunten uit `../wine/docs/beveiliging.md` vanaf het begin ingebouwd;
- de bevindingen uit `../wine/docs/usability-beheer.md` (minder werk voor Marc) vanaf het begin in het ontwerp.

De keuze van talen, frameworks en architectuur is nog open. Die valt in de eerste run van het team (playbook `fundament`, stap 1), met Aidans akkoord.

## Eigendom en accounts

Dit project is van Aidan en is tegelijk onderzoek voor zijn werk: hoe een agent-team een app bouwt.

- Claude Code, ook in de cloud, draait op Aidans werkaccount bij Claude. Dat is toegestaan.
- De code staat op Aidans persoonlijke GitHub-account (`aidanvanlatestein-jpg`), en AWS draait op zijn eigen account (zie hieronder).
- Gebruik geen andere voorzieningen of gegevens van de werkgever of van klanten, zoals Jira, Confluence, gedeelde schijven of interne vaardigheden en sjablonen, tenzij Aidan dat per geval zegt.
- De git-identiteit is alleen voor deze repository ingesteld, met een noreply-adres. Stel geen identiteit in voor de hele machine.
- De repository is openbaar. Alles wat je vastlegt, is voor iedereen zichtbaar en blijft in de geschiedenis staan.
- AWS: nog niet besloten of wine-next een eigen account krijgt of het account van wine deelt. In het gedeelde account raak je alleen onderdelen aan met het voorvoegsel `WijnclubNext-` of `wijnclub-next-`, en nooit iets van wine (`Wijnclub-`), de CDK-bootstrap of de OIDC-koppelingen van andere projecten.
- De beveiligingsregels die op deze machine gelden, blijven van kracht. Dit project gebruikt de beheerde diensten van AWS: Cognito voor inloggen en Secrets Manager voor sleutels.

## Marc en zijn leden zijn echte mensen

- Leg Marc geen woorden in de mond: voorbeeldteksten in zijn stem zijn altijd als voorbeeld gemarkeerd.
- Publiceer niets onder zijn naam of in zijn huisstijl zonder dat Aidan daar uitdrukkelijk om vraagt.
- Namen, telefoonnummers en adressen van leden komen nooit in de repository, in testgegevens of in logbestanden. Gebruik verzonnen leden, zoals `lid-1`. De map `../wine/photos/` blijft buiten dit project.

## Werken in dit project

Het werk loopt via het agent-team: de plugin `wijn-agent-team` uit de repository [software-factory](https://github.com/aidanvanlatestein-jpg/software-factory), naast dit project gekloond als `../software-factory`. Typ `/team <opdracht>`. De instellingen per project staan in `.claude/team/project.md`, de lessen van het team in `.claude/team/MEMORY.md`, de werkbestanden per run in `.team/` (buiten git).

- Draai de controles uit `.claude/team/project.md` voordat je zegt dat iets werkt.
- Rol niet uit zonder een uitdrukkelijk ja van Aidan. Noem eerst het actieve AWS-account en de omgeving. Deny-regels en de hooks van de plugin blokkeren `cdk deploy`, `cdk bootstrap` en `cdk destroy`; Aidan draait ze zelf.
- Eén onderwerp per PR, op een eigen branch. Push nooit rechtstreeks naar `main` en nooit met `--force`. Commit en push alleen een afgerond onderwerp (controles groen, review PASS), of als Aidan erom vraagt. In GitHub Actions mag het team een tussenstand naar zijn eigen branch pushen als het op een antwoord van Aidan wacht; een PR komt pas als het onderwerp af is. Controleer voor elke commit dat er geen geheimen of gegevens van leden in staan.
- Productie gaat alleen via een tag `v*` met goedkeuring van Aidan; maak die tag nooit zelf.
- Stel een vraag aan Aidan, of een keuze die hij moet maken, met het vragenvenster (`AskUserQuestion`) en keuzes om aan te klikken, niet in lopende tekst.
- `.mcp.json` heeft alleen `aws-docs`: de documentatie van AWS, zonder inloggegevens. Voeg geen MCP-server met AWS-inloggegevens toe zonder een uitdrukkelijk ja van Aidan; een met toegang tot productie komt er nooit. Zet geen persoonsgegevens, geheimen of gegevens van leden in zoekvragen.

## Afspraken in de code

Deze gelden voor elke stack die gekozen wordt.

- Taal: documenten, schermteksten en namen in het domein zijn Nederlands (`lid`, `lijst`, `wijn`, `bod`, `bestelling`), in de je-vorm voor leden.
- Bedragen zijn hele centen. Tijden zijn UTC-tekst, zoals `2026-11-19T15:40:00Z`.
- Het lid komt uit het token, niet uit de aanvraag. Een lid ziet alleen zijn eigen gegevens.
- Regels staan in een domeinlaag zonder cloud, zodat ze snel en zonder account te testen zijn. De handlers voeren alleen uit.
- Fouten naar de web-app zijn algemeen. Details staan alleen in het logboek, zonder persoonsgegevens.
- Geen geheimen in de code of in omgevingsvariabelen. De sleutel van Mollie staat in Secrets Manager; in test is dat de testsleutel.
- Vaste versies voor elke afhankelijkheid. Meld bekende kwetsbaarheden bij een nieuw pakket.
- Inloggen wordt niet zelf gebouwd: het loopt via Cognito, alleen op uitnodiging.
- Tijdens bouwen en testen wordt niet echt betaald: gebruik de testmodus van Mollie.
- Tabellen worden alleen uitgebreid, nooit van sleutel veranderd. Raakt een wijziging bestellen, betalen of bieden, dan komt eerst de test van die stroom.
