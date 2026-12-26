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

## Review en security op elke PR

`.github/workflows/team-review.yml` laat de reviewer en de security-agent van het team elke PR beoordelen. Ze plaatsen hun rapport als commentaar. De workflow heeft het secret `CLAUDE_CODE_OAUTH_TOKEN` nodig (maak het met `claude setup-token`), of `ANTHROPIC_API_KEY` als je de regel in de workflow omzet.
