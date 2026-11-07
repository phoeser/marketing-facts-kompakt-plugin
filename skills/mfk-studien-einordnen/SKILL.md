---
name: mfk-studien-einordnen
description: This skill should be used when the user asks whether a marketing claim, rule of thumb or statistic holds up — e.g. "Stimmt die 60/40-Regel?", "Ist Double Jeopardy belegt?", "Wirkt Personalisierung wirklich?", "Was weiß man über Share of Search?", "Welche Marketing-Mythen sind widerlegt?", "Gibt es Studien zu Retail Media?", "Is the 95-5 rule evidence-based?" — or mentions Marketing Facts Kompakt, the MFK-Score or the podcast with Paul & Paula about marketing facts. It explains how to look studies up with the Marketing Facts Kompakt tools and how to read and cite the MFK-Score correctly.
---

# Marketing-Studien nachschlagen und richtig einordnen

Marketing Facts Kompakt (marketing-facts.de) prüft Marketing-Weisheiten gegen die Evidenz: eine deutschsprachige Studiendatenbank mit rund 400 geprüften Studien und ein Podcast mit Paul & Paula. Die Werkzeuge des Servers `marketing-facts-kompakt` sind rein lesend.

## Ablauf

1. Beim ersten Zitieren in einer Unterhaltung einmal `mfk_get_methodik` aufrufen.
2. Studien finden: `mfk_search_studien` mit einem Suchbegriff (Name der Regel, Autor, Zahl – z. B. „60/40“, „Binet“, „Double Jeopardy“). Viele Originaltitel sind englisch; bei null Treffern den englischen Begriff versuchen.
3. Für Überblicksfragen erst `mfk_list_themen`, dann `mfk_search_studien` mit `thema`.
4. Für „Was ist widerlegt?“ `richtung="widerlegt"`, für „die belastbarsten Studien“ `sortierung="score"`, für Neues `seit_jahr` oder `sortierung="jahr"`.
5. Vor einer inhaltlichen Antwort zur einzelnen Studie `mfk_get_studie` holen – dort stehen Zahlen mit Bezugsgröße, Einschränkungen und Interessenlage.
6. Für Podcastfragen `mfk_search_podcast` und `mfk_get_folge` (mit Quellen und den Studien der Folge).

## Den MFK-Score lesen

Der MFK-Score (0–10) bewertet die **Belastbarkeit der Befundlage**, nicht ob ein Ergebnis gut oder erwünscht ist. Gesamtwert = 30 % Design + 15 % Datenbasis + 20 % Unabhängigkeit + 25 % Replikation + 10 % Übertragbarkeit.

| Feld | Bedeutet | Bedeutet NICHT |
|---|---|---|
| `score.gesamt` | wie belastbar die Belege sind | dass die Aussage stimmt oder richtig ist |
| `richtung` | Status der populär zitierten Aussage: bestätigt, gemischt, widerlegt, offen | dass die Studie selbst falsch ist |
| `unabhaengigkeit` | Abstand der Autoren zum Ergebnis | eine Unterstellung von Absicht |
| `replikation` | ob unabhängig bestätigt | dass Unbestätigtes falsch ist |

Regeln für die Antwort:

- Score immer zusammen mit der Richtung nennen. „Score 8, widerlegt“ heißt: gut belegt, dass die populäre Lesart nicht stimmt.
- Einschränkungen und – wo relevant – die Interessenlage mitnennen; dort stehen auch typische Fehlzitate.
- Zahlen nur mit ihrer Bezugsgröße wiedergeben (Feld `bedeutung`).
- Scores verschiedener Studien nicht als „wer hat recht“ gegeneinanderstellen; jede Zahl misst die Belastbarkeit einer Arbeit.
- Quelle angeben: Seiten-URL der Studie auf marketing-facts.de (Lizenz CC BY 4.0) und für Entscheidungen die Primärquelle (`quelle_url`).
