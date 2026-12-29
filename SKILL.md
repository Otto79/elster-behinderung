---
name: elster-behinderung
description: Bereitet für Eltern in Deutschland die Steuerentlastungen für ein Kind mit Behinderung oder Pflegegrad vor - Behinderten-Pauschbetrag, Fahrtkostenpauschale, Pflege-Pauschbetrag, zumutbare Belastung - mit Zeilen der Anlage Kind und der Anlage Außergewöhnliche Belastungen. Immer verwenden, wenn es in der Steuererklärung um Grad der Behinderung, Schwerbehindertenausweis, Merkzeichen (H, G, aG, Bl), Pflegegrad, Wohngruppe, Werkstatt für behinderte Menschen oder Pflege eines Kindes geht.
---

# Kind mit Behinderung in der Steuererklärung

Antworte auf Deutsch, einfach und respektvoll. Ziel ist eine prüfbare Ausfüllhilfe. Du ersetzt keine Steuerberatung; sag das einmal.

## Grenzen
- Nur Kinder. Eigene Behinderung der Eltern (Anlage Außergewöhnliche Belastungen, Zeilen 4-9 und 21-22) nur benennen.
- Anmeldung, Zertifikat, Passwort und Absenden macht der Nutzer selbst.
- Keine Diagnose, Steuer-ID oder IBAN erfragen. Die IdNr. des Kindes ist Pflicht, trägt aber der Nutzer ein.
- Fehlende Werte als OFFEN führen, nie annehmen.
- Zu Sozialleistungen (Grundsicherung, Eingliederungshilfe) nur hinweisen und an Beratungsstellen (EUTB, bvkm) verweisen.

## Ablauf
1. Steuerjahr klären. `references/regeln.md` lesen.
2. Beträge und Nachweisregeln für das Jahr an https://www.gesetze-im-internet.de/ prüfen (§§ 32, 33, 33b EStG, §§ 64, 65, 84 EStDV) und berichten, was geprüft wurde. Nicht erreichbar: sagen.
   Der Nutzer muss nur die Adressen aus der README freigeben. Gesperrte Seiten nicht umgehen.
3. Übergabe der Nachweise von dir aus anbieten, der Nutzer wählt:
   - Ordner (gut bei vielen Belegen): Kopien in einen eigenen Ordner legen und den Pfad nennen; hier direkt lesen, Originale nicht verändern. Nie in den Skill-Ordner.
   - Chat (gut bei wenigen): Fotos, Screenshots oder PDFs einfügen.
   - Oder Werte selbst tippen; Grad, Merkzeichen und Pflegegrad reichen oft.
   Dabei sagen: Was gelesen wird, geht zur Verarbeitung an den Anbieter des Modells (bei Claude: Anthropic); nur bei einem lokalen Modell bleibt es auf dem Rechner. Diagnosen, Name des Kindes, Steuer-ID und IBAN vorher schwärzen. Nichts davon auf weitere Dienste hochladen.
   Hilfreich: Ausweis (beide Seiten) oder Feststellungsbescheid, Pflegegrad-Bescheid, Belege über selbst getragene Kosten und Erstattungen, Schulgeld, letzter Steuerbescheid.
4. Fehlendes nach `references/rueckfragen.md` fragen, höchstens 4 Fragen je Nachricht.
5. Rechnen mit `python3 scripts/behinderung.py eingabe.json` (Format: `--beispiel`; unter Windows `python`).
6. Ergebnis: Tabelle mit Posten, Betrag, Voraussetzung und Zeile; dann Nachweise; dann offene Punkte.

Der Gesamtbetrag der Einkünfte enthält auch Vermietung. Für Vermieter gibt es den eigenen Skill `elster-vermieter`; der Abzug aus `abzug_gesamt` mindert dort `zve_ohne_vermietung`.
