# Marketing Facts Kompakt für Claude und Gemini

Evidenz-Check für Marketing-Weisheiten direkt im KI-Assistenten. Das Plugin verbindet Claude bzw. Gemini mit der Studiendatenbank von [marketing-facts.de](https://marketing-facts.de/studien/): rund 400 geprüfte Marketing-Studien mit deutscher Kernaussage, geprüften Zahlen, Einschränkungen, Interessenlage und dem **MFK-Score**, dazu die Folgen des Podcasts „Marketing Facts Kompakt".

*English summary: Read-only access to the German marketing evidence database marketing-facts.de — about 400 vetted marketing studies rated with the MFK-Score (robustness of the evidence, not whether a result is good), plus podcast episodes. No account, no API key.*

## Was drin ist

- **Remote-MCP-Server** `https://mcp.marketing-facts.de/mcp` — sechs Werkzeuge, alle nur lesend, keine Anmeldung
- **Skill „Marketing-Studien einordnen"** (Claude) bzw. **GEMINI.md** (Gemini) — sagt dem Assistenten, wie er nachschlägt und den Score richtig liest
- **Befehle** `/mfk-check`, `/mfk-mythen`, `/mfk-folge` (Claude)

| Werkzeug | Wofür |
|---|---|
| `mfk_search_studien` | Studien suchen und filtern: Thema, Richtung (z. B. widerlegt), Studientyp, Mindest-Score, Jahr, Podcastfolge |
| `mfk_get_studie` | Eine Studie vollständig: Kernaussage, Zahlen, Methode, Einschränkungen, Interessenlage, alle Score-Achsen |
| `mfk_list_themen` | Die 14 Themen mit Anzahl, Score-Median, Richtungen und den belastbarsten Studien |
| `mfk_search_podcast` | Podcastfolgen suchen |
| `mfk_get_folge` | Eine Folge mit Quellen und den bewerteten Studien |
| `mfk_get_methodik` | Wie der MFK-Score entsteht und wie man richtig zitiert |

## Installation

### Claude Code

```
/plugin marketplace add phoeser/marketing-facts-kompakt-plugin
/plugin install marketing-facts-kompakt@marketing-facts-kompakt
```

### Claude (Desktop, Web, App) ohne Plugin

Einstellungen → Konnektoren → **Eigenen Konnektor hinzufügen** → Name `Marketing Facts Kompakt`, URL `https://mcp.marketing-facts.de/mcp`. Eine Anmeldung ist nicht nötig.

### Gemini CLI

```
gemini extensions install https://github.com/phoeser/marketing-facts-kompakt-plugin
```

### Andere MCP-fähige Programme

Streamable-HTTP-Endpunkt: `https://mcp.marketing-facts.de/mcp` (ohne Authentifizierung).

## Beispielfragen

- „Stimmt die 60/40-Regel von Binet & Field?"
- „Welche Marketing-Mythen sind am besten widerlegt?"
- „Wie belastbar sind die Studien zu Multi-Touch-Attribution?"
- „Was weiß man über GEO und KI-Suche – seit 2024?"
- „Wirkt der Vorname in der Betreffzeile?"
- „Gibt es eine Folge zu Loyalitätsprogrammen?"

## Den MFK-Score richtig lesen

Der MFK-Score (0–10) bewertet die **Belastbarkeit der Befundlage**, nicht ob ein Ergebnis gut ist: 30 % Design, 15 % Datenbasis, 20 % Unabhängigkeit, 25 % Replikation, 10 % Übertragbarkeit. Die Richtung sagt, ob die populär zitierte Aussage bestätigt, gemischt, widerlegt oder offen ist. Methodik: [marketing-facts.de/studien/methodik/](https://marketing-facts.de/studien/methodik/).

Die Inhalte der Datenbank stehen unter CC BY 4.0 (Quelle: marketing-facts.de), der Code in diesem Repository unter MIT.
