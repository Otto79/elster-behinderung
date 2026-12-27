# elster-behinderung

Ein Skill für [Claude Code](https://claude.com/claude-code), der Eltern in Deutschland hilft, die Steuerentlastungen für ein **Kind mit Behinderung oder Pflegegrad** zu finden und einzutragen. **Absenden macht immer der Mensch.**

> **Keine Steuerberatung, keine Gewähr.** Kein Angebot der Finanzverwaltung und nicht mit ELSTER verbunden. Ergebnisse vor der Abgabe selbst oder durch eine Steuerberatung prüfen.

## Worum es geht

| Posten | Betrag 2025 und 2026 |
|---|---|
| Behinderten-Pauschbetrag | 384 bis 2.840 €, mit Merkzeichen H, Bl, TBl oder Pflegegrad 4/5: 7.400 € |
| Fahrtkostenpauschale | 900 oder 4.500 € (wirkt erst über der zumutbaren Belastung) |
| Pflege-Pauschbetrag | 600, 1.100 oder 1.800 € |

Der Skill fragt die Voraussetzungen ab, rechnet und nennt die Zeilen der Anlage Kind und der Anlage Außergewöhnliche Belastungen. Auch getrennte Eltern, Wohngruppe und Volljährigkeit sind berücksichtigt.

## Was er nicht kann
- Eigene Behinderung der Eltern oder Pflege anderer Angehöriger
- Zeilen für andere Jahre als 2025
- Kinderfreibeträge und die endgültige Steuer berechnen
- Sozialleistungen beurteilen. Kostenlos berät die [EUTB](https://www.teilhabeberatung.de/)
- Das Eintragen ist nicht in Mein ELSTER erprobt

## Installation
Benötigt Claude Code und Python 3, keine weiteren Pakete.

1. Auf dieser Seite **Code → Download ZIP** wählen und entpacken.
2. Den Ordner in `elster-behinderung` umbenennen und hierhin legen:
   - Windows: `%USERPROFILE%\.claude\skills\elster-behinderung`
   - macOS/Linux: `~/.claude/skills/elster-behinderung`
3. Claude Code neu starten. `SKILL.md` muss direkt in diesem Ordner liegen.

## Benutzen
Zum Beispiel schreiben: „Meine Tochter hat einen Schwerbehindertenausweis. Was kann ich in der Steuererklärung 2025 eintragen?“

Nachweise kannst du als Kopien in einen eigenen Ordner legen und den Pfad nennen oder als Foto, Screenshot oder PDF in den Chat einfügen. Oft reicht es, Grad, Merkzeichen und Pflegegrad zu tippen.

Nur rechnen, ohne Claude (unter Windows `python` statt `python3`):

```
python3 scripts/behinderung.py --beispiel > eingabe.json
python3 scripts/behinderung.py eingabe.json
```

## Datenschutz
- Was Claude liest, wird zur Verarbeitung an Anthropic übertragen. Diagnosen, Name des Kindes, Steuer-ID und IBAN sind nicht nötig: vorher schwärzen.
- Nie echte Ausweise, Bescheide oder Gesundheitsdaten in Issues, Forks oder Pull Requests hochladen.

## Fehler melden
Bitte mit Rechtsgrundlage und erfundenen Zahlen. Test: `python3 tests/test_behinderung.py`

Vermietest du auch? Dafür gibt es [elster-vermieter](https://github.com/Otto79/elster-vermieter).

## Lizenz
MIT, siehe [LICENSE](LICENSE).
