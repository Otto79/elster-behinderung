# Rückfragen
"Weiß nicht" bleibt OFFEN. Bestätigtes "keine" ausdrücklich eintragen (0, [], {}, false).

Je Kind:
1. Grad der Behinderung (`gdb`) und **alle** Merkzeichen (`merkzeichen`)
2. Pflegegrad (`pflegegrad`, 0 = keiner)
3. Ausweis oder Bescheid im Steuerjahr gültig (`nachweis_gueltig`)?
4. Volljährig im Steuerjahr (`volljaehrig`)? Schule, Ausbildung, Werkstatt?
5. Lebt es in Wohngruppe oder Heim (`wohngruppe`)? Seit wann, und an wie vielen Tagen wurde es im Jahr zu Hause gepflegt (`pflege.tage_zu_hause`, einschließlich der Monate vor dem Einzug)?
6. Wer pflegt zu Hause (`pflege.durch`: 1 = Person A, 2 = Person B, 3 = beide), wie viele weitere private Personen (`pflege.weitere_personen`)? Niemand: `pflege: false`

Einmal je Erklärung:
7. Zusammenveranlagung? Sonst Anteil je Elternteil (`anteil`)
8. Gesamtbetrag der Einkünfte und Zahl der Kinder mit Kindergeld- oder Freibetragsanspruch
9. Selbst getragene Kosten und Erstattungen: Krankheit, Behinderung, Sonstiges
10. Schulgeld und Kinderbetreuung
