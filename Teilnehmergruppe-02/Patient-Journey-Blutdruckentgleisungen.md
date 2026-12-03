# Patient Journey: Wiederkehrende Blutdruckentgleisungen bei ungeklärter Ursache

*Teilnehmergruppe 02 · Visuelle Darstellung: [Patient-Journey-Blutdruckentgleisungen.pptx](./Patient-Journey-Blutdruckentgleisungen.pptx)*

## Ausgangsszenario

Eine Patientin kommt wegen stark erhöhter Blutdruckwerte in die Notaufnahme von Krankenhaus A, bleibt nach der Anamnese einige Tage stationär zur Kontrolle und medikamentösen Einstellung und wird anschließend mit Arztbrief entlassen. Danach folgen Kontrollen beim Hausarzt; da der reguläre Facharzttermin in der Endokrinologie erst in vier Monaten verfügbar ist, sucht sie zwischenzeitlich zusätzlich einen privaten Endokrinologen als Selbstzahlerin auf. Ein Jahr später wird sie mit einer erneuten Blutdruckkrise über die Notaufnahme in Krankenhaus B stationär in der Kardiologie aufgenommen; unter Hinzuziehung von Endokrinologie und Radiologie soll nun die Ursache abgeklärt werden, da bislang nur das Symptom Bluthochdruck behandelt wurde. Aus den verschiedenen Klinik- und Praxiskontakten stapeln sich inzwischen die Arztbriefe, durch die sich der aufnehmende Arzt erst mühsam „durchwühlen“ muss, um den bisherigen Verlauf zu rekonstruieren.

## Strukturelle Abweichungen & offene Modellierungsfragen

1. **Übergang ZNA → mehrtägig stationär (`.class` & Ort vs. Abteilung):** Retrospektiver Klassenwechsel (`AMB`/`EMER` → `IMP`) bzw. gemischte `.class` unter einem Einrichtungskontakt; ZNA oft ohne §-301-Fachabteilungsschlüssel (`AK` vs. `Location` am `AK Station`).
2. **Wartezeit (4 Monate) & Selbstzahler-Zwischenkontakt:** Quartalswechsel zwischen Terminbuchung und Facharzttermin (`planned`-Encounter ohne gültigen Quartals-`Account`?); Wechsel GKV ↔ Selbstzahler/GOÄ (Privatpraxis ohne TI/KVNR oder Chefarzt-Privatambulanz im KIS-Silo) sowie zeitliche Inversion gegenüber der ursprünglichen Überweisung.
3. **Paralleles Konsil (Endokrinologie) & Diagnostik (Radiologie) in Krankenhaus B:** Überlappende Kontakte während laufendem `AK Kardiologie`; `partOf`-Konflikt (`VK` unter fachfremdem `AK` vs. Ebenensprung `VK → EK` vs. paralleler `AMB`-`AK`); Prozeduren am `VK` fehlen in der ISiK-Standardsuche über `type=abteilungskontakt`.
4. **Fehlende Längsschnitt-Klammer & Diagnose-Lebenszyklus:** Bei > 12 Monaten Abstand und Hauswechsel (`KH A ≠ KH B`) greifen weder `Account` noch `Einrichtungskontakt`; ohne `EpisodeOfCare` und mit rein fallbezogenen `Condition`-Kopien bleibt klinisch nur das „Arztbriefe-Wühlen“.
