# 🎨 Fake Artist · Die gefälschte Weihnachtskarte

**Tür 20** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Sonntag, 20. Dezember 2026 · Minigame

> Ihr zeichnet gemeinsam eine Weihnachtskarte. Eine Person kennt das Motiv nicht und muss sich mit einem überzeugenden Strich durchmogeln. Am Ende habt ihr ein Bild, das ihr verschicken könnt.

## MVP / PoC

- [x] 4–8 Spieler mit Namen und Farbe
- [x] Kategorie + Wort; Rollen einzeln verdeckt zeigen (Handy weiterreichen)
- [x] Gemeinsames Canvas, jeder ein Strich pro Runde, 2 Runden
- [x] Abstimmung; der Fake darf das Wort raten

**Fertig, wenn** Eine Partie zu fünft auf einem Handy funktioniert.

## Optionale Ziel-Funktionen

- [x] Geheime Briefumschläge für Rollen und Abstimmung
- [x] Zeitraffer «Der verdächtige Strich» mit Lupe pro Person
- [x] Geheime Einzelabstimmung mit Auszählung
- [x] Letzte Chance: Der erwischte Fake rät das Motiv
- [x] Familienmodus (einfache Motive) und Profi-Modus (Szenen)
- [x] Weihnachtspost: Rahmen, Briefmarke, Gruss, Bild teilen oder speichern
- [x] Varianten: Fast gleich, Doppelagent, Blindstart
- [x] Punktestand über mehrere Runden
- [x] Timer pro Strich (nur Profi)
- [ ] Wortlisten auf FR und IT

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web · Risiko: Wortliste
- Ähnlichster bekannter Titel: 90% A Fake Artist Goes to New York

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Redesign 19.12. mit Claude: «Die gefälschte Weihnachtskarte» für junge Zeichnerinnen und Zeichner
- Link: https://24times26.github.io/11-fake-artist/
