# Marcs wijnclub, next gen

Een herbouw van Marcs wijnclub: dezelfde app, beter gebouwd. De specificatie staat in de repository `wine`; zie `CLAUDE.md`.

Gebouwd met het agent-team uit de plugin `wijn-agent-team`, in de repository [software-factory](https://github.com/aidanvanlatestein-jpg/software-factory). Start een run met `/team <opdracht>` in Claude Code, bijvoorbeeld `/team fundament stap 1, de opzet`.

## Het agent-team installeren

Zet de drie repositories naast elkaar:

```
wine/               ← MarcsWijnClub, de specificatie
wine-next/          ← deze repository
software-factory/   ← de plugin met het agent-team
```

Voeg daarna in Claude Code, in `wine-next`, de marketplace toe en installeer de plugin:

```
/plugin marketplace add ../software-factory
/plugin install wijn-agent-team@wijn-lokaal
```

## Het team in GitHub Actions

Je laptop hoeft niet aan te staan. Maak een issue met de opdracht als titel, bijvoorbeeld "fundament stap 1", en zet het label `team` erop. `.github/workflows/team.yml` start dan het team op een computer van GitHub.

- Heeft het team een vraag, dan zet het die als reactie in het issue. Antwoord met `@claude` en je keuzes, bijvoorbeeld `@claude 1A 2B`. Dat start een nieuwe run die verdergaat.
- Is het klaar, dan opent het een PR die het issue sluit als je hem merget.
- Alleen de eigenaar van de repository kan het team starten.

## Review en security op elke PR

`.github/workflows/team-review.yml` laat de reviewer en de security-agent van het team elke PR beoordelen. Ze plaatsen hun rapport als commentaar. De workflow heeft het secret `CLAUDE_CODE_OAUTH_TOKEN` nodig (maak het met `claude setup-token`), of `ANTHROPIC_API_KEY` als je de regel in de workflow omzet.
