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
Benötigt Claude Code und Python 3, keine weiteren Pakete. Es geht auch mit [LM Studio oder Ollama](#ohne-claude-lm-studio-oder-ollama-mit-gemma-oder-qwen) und mit [Antigravity oder Qwen Code](#mit-antigravity-oder-qwen-code).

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

## Welche Seiten freigeben?
Claude fragt beim ersten Abruf einer Seite nach. Für diesen Skill reichen diese Adressen:

| Adresse | Wofür | Nötig? |
|---|---|---|
| `www.gesetze-im-internet.de` | Gesetzestexte | ja |
| `esth.bundesfinanzministerium.de` | Amtliches Einkommensteuer-Handbuch | empfohlen |
| `www.bundesfinanzministerium.de` | Schreiben des Finanzministeriums | empfohlen |
| `www.bundesfinanzhof.de` | Urteile des Bundesfinanzhofs | empfohlen |
| `www.recht.bund.de` | Bundesgesetzblatt: neue Gesetze | empfohlen |
| `www.formulare-bfinv.de` | Amtliche Vordrucke mit Zeilennummern | empfohlen |
| `www.teilhabeberatung.de` | Kostenlose Beratung (EUTB) | nur bei Bedarf |
| `www.elster.de` | Nur wenn Claude im Browser ausfüllen soll | nur bei Bedarf |

Fehlt der Zugriff, sagt Claude, dass die Beträge nicht am Gesetz geprüft wurden. Alles andere kannst du ablehnen. Die Seiten werden nur gelesen, deine Daten gehören dort nicht hin.

`www.elster.de` am besten jedes Mal einzeln erlauben, nie dauerhaft. Manche Claude-Versionen sperren die Seite ganz; dann trägst du die Werte selbst ein. Anmelden und Absenden machst immer du.

**Damit Claude Code nicht jedes Mal fragt**, diese Regeln in `~/.claude/settings.json` ergänzen (Windows: `%USERPROFILE%\.claude\settings.json`). Steht dort schon etwas, nur die Zeilen in die vorhandene Liste `allow` übernehmen:

```json
{
  "permissions": {
    "allow": [
      "WebFetch(domain:www.gesetze-im-internet.de)",
      "WebFetch(domain:esth.bundesfinanzministerium.de)",
      "WebFetch(domain:www.bundesfinanzministerium.de)",
      "WebFetch(domain:www.bundesfinanzhof.de)",
      "WebFetch(domain:www.recht.bund.de)",
      "WebFetch(domain:www.formulare-bfinv.de)"
    ]
  }
}
```

## Ohne Claude: LM Studio oder Ollama mit Gemma oder Qwen
`scripts/lokal.py` nutzt den Skill mit einem Modell auf deinem Rechner. **Belege und Angaben bleiben dort.** Benötigt nur Python 3 und eines der beiden Programme.

| | [LM Studio](https://lmstudio.ai/) | [Ollama](https://ollama.com/) |
|---|---|---|
| Modell laden | in der App nach Gemma 4 12B oder Qwen 3.5 9B suchen | `ollama pull gemma4:12b` oder `ollama pull qwen3.5:9b` |
| Vorbereiten | Kontextlänge auf mindestens 32768 stellen, Modell laden, `lms server start` | nichts, das Programm stellt den Kontext selbst ein |
| Starten | `python3 scripts/lokal.py --server lmstudio` | `python3 scripts/lokal.py --server ollama` |

Unter Windows `python` statt `python3`. Belege: `--belege ORDNER` (PNG, JPG, TXT, CSV; PDF nur mit installiertem `pdftotext`). Bestimmtes Modell: `--modell NAME`. Beenden: `ende`.

**Größe:** Diese beiden Modelle sind etwa 7 bis 8 GB groß; am besten passt das Modell ganz in den Speicher der Grafikkarte. Größere Modelle (`gemma4:26b`, `qwen3.6:27b`) brauchen deutlich mehr. Andere Programme auf der Grafikkarte, etwa Spiele, machen es sehr langsam.

**So geht es:** Angaben in eigenen Worten schreiben, dann `rechnen` eintippen. Das Modell überträgt deine Angaben in ein Formular, du prüfst es, und das Programm rechnet. Stimmt etwas nicht: `nein`, Fehler beschreiben, wieder `rechnen`.

**Kleine Modelle ordnen Angaben falsch zu und erfinden Zahlen.** Deshalb:
- Gerechnet wird nie vom Modell und erst, wenn du jede Zeile des Formulars mit `ja` bestätigt hast. **Lies es genau, das ist die wichtigste Prüfung.**
- Das Programm markiert Zahlen, die du nicht genannt hast, sowie unmögliche Werte und zeigt Änderungen seit dem letzten Mal.
- Antworten mit Beträgen, die weder von dir noch aus einem Beleg oder dem Rechner stammen, zeigt es nicht an. Nach dem Lesen von Bildern ist diese Sperre aus. Falsche Aussagen oder Zeilennummern im Text erkennt es nicht: Es gilt nur „Ergebnis des Rechners“.
- Cloud-Modelle und fremde Server werden abgelehnt. Im Internet liest es nur die sechs amtlichen Adressen oben (ohne ELSTER und Beratung).
- Änderungen im Steuerrecht prüfst du selbst auf den Seiten oben.

**Stand der Erprobung (Dezember 2026):** Unter Windows mit Gemma 4 12B in LM Studio an wenigen erfundenen Fällen getestet. Die Ergebnisse stimmten. Qwen und Ollama sind eingebaut, aber noch nicht mit echten Modellen getestet.

### Claude Code mit lokalem Modell
Wer Claude Code installiert hat, kann es stattdessen mit dem lokalen Modell verbinden. Dann gelten die Sperren oben **nicht**, und die Modelle brauchen viel mehr Kontext (Ollama empfiehlt [mindestens 64.000](https://docs.ollama.com/integrations/claude-code)). Nicht erprobt.

- Ollama: `ollama launch claude` und ein Modell **ohne** `cloud` im Namen wählen
- LM Studio: `ANTHROPIC_BASE_URL=http://localhost:1234` und `ANTHROPIC_AUTH_TOKEN=lmstudio` setzen, dann `claude --model NAME` ([Anleitung](https://lmstudio.ai/docs/integrations/claude-code))

## Mit Antigravity oder Qwen Code
[Google Antigravity](https://antigravity.google/docs/skills) und [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/) lesen laut ihren Anleitungen dasselbe Skill-Format. Noch nicht erprobt.

1. Den Ordner `elster-behinderung` hierhin legen, beide Programme finden ihn dort:
   - Windows: `%USERPROFILE%\.agents\skills\elster-behinderung`
   - macOS/Linux: `~/.agents/skills/elster-behinderung`
2. Programm neu starten und `/elster-behinderung` eintippen oder das Anliegen beschreiben.

**Seiten freigeben:** dieselben Adressen wie [oben](#welche-seiten-freigeben), aber anders geschrieben. Wer nichts einträgt, wird normalerweise vor dem Abruf gefragt.

| Programm | Schreibweise je Adresse | Wo |
|---|---|---|
| Antigravity | `read_url(www.gesetze-im-internet.de)` | [Settings > Permissions](https://antigravity.google/docs/permissions), dort nur die Adresse ohne `read_url(…)` einfügen |
| Qwen Code | `WebFetch(www.gesetze-im-internet.de)` | [`settings.json`](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/settings/), Liste `permissions.allow` |

- **Datenschutz:** Was das Programm liest, geht an den Anbieter des gewählten Modells. Nur mit einem lokalen Modell bleibt es auf dem Rechner; Qwen Code kann [Ollama und LM Studio](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/model-providers/) nutzen.
- **Keine Sperren:** Die Sperren aus `lokal.py` gelten hier nicht. Nur Zahlen aus der Ausgabe des Rechners übernehmen. Für kleine lokale Modelle ist `lokal.py` die sicherere Wahl.

## Datenschutz
- Was Claude liest, wird zur Verarbeitung an Anthropic übertragen. Mit `lokal.py` nicht, bei anderen Programmen an den Anbieter des gewählten Modells. Diagnosen, Name des Kindes, Steuer-ID und IBAN sind nicht nötig: vorher schwärzen.
- Nie echte Ausweise, Bescheide oder Gesundheitsdaten in Issues, Forks oder Pull Requests hochladen.

## Fehler melden
Bitte mit Rechtsgrundlage und erfundenen Zahlen. Tests: `python3 tests/test_behinderung.py` und `python3 tests/test_lokal.py`

Vermietest du auch? Dafür gibt es [elster-vermieter](https://github.com/Otto79/elster-vermieter).

## Lizenz
MIT, siehe [LICENSE](LICENSE).
