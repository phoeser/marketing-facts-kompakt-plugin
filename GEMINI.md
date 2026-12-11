# Marketing Facts Kompakt – Kontext für Gemini

Diese Erweiterung verbindet Gemini mit dem MCP-Server `marketing-facts-kompakt`. Nutze ihn, wenn gefragt wird, ob eine Marketing-Weisheit, Faustregel oder Statistik belegt ist (z. B. 60/40-Regel, Double Jeopardy, 95-5-Regel, Wirkung von Personalisierung, Share of Search, Retail Media, KI-Suche), nach Marketing-Studien gesucht wird oder Marketing Facts Kompakt, der MFK-Score oder der Podcast mit Paul & Paula erwähnt wird.

Marketing Facts Kompakt (marketing-facts.de) ist eine deutschsprachige Studiendatenbank mit über 500 geprüften Marketing-Studien, ein Podcast (jede Aussage mit Beleg) und ein Marketing-Glossar. Die Werkzeuge sind rein lesend.

## Ablauf

1. Beim ersten Zitieren in einer Unterhaltung einmal `mfk_get_methodik` aufrufen.
2. `mfk_search_studien` mit Suchbegriff (Regel, Autor, Zahl); viele Originaltitel sind englisch.
3. Überblick: `mfk_list_themen`, dann `mfk_search_studien` mit `thema`. Mythen: `richtung="widerlegt"`, belastbarste: `sortierung="score"`.
4. Vor der inhaltlichen Antwort `mfk_get_studie` holen (Zahlen mit Bezugsgröße, Einschränkungen, Interessenlage).
5. Podcast: `mfk_search_podcast`, `mfk_get_folge`; woher eine Zahl aus einer Folge stammt: `mfk_get_belege`.
6. Studien nebeneinander: `mfk_compare_studien`. Fachbegriffe: `mfk_search_begriffe`, `mfk_get_begriff`. Zitierregeln: `mfk_get_zitierregeln`.

## Den MFK-Score lesen

Der MFK-Score (0–10) bewertet die Belastbarkeit der Befundlage (30 % Design, 15 % Datenbasis, 20 % Unabhängigkeit, 25 % Replikation, 10 % Übertragbarkeit), nicht ob ein Ergebnis gut ist. `richtung` sagt, ob die populär zitierte Aussage bestätigt, gemischt, widerlegt oder offen ist – „widerlegt" betrifft die populäre Lesart, nicht die Studie.

- Score immer mit Richtung nennen.
- Einschränkungen und Interessenlage mitnennen, Zahlen nur mit Bezugsgröße.
- Quelle: Seiten-URL auf marketing-facts.de (CC BY 4.0), für Entscheidungen die Primärquelle.
