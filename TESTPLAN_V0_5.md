# Stempeluhr – Testplan V0.5

Dieser Testplan gilt für den Entwicklungszweig `entwicklung-v0.5`. Die veröffentlichte Hauptversion V0.4 bleibt unverändert.

## Vor dem Test
- Nur im sicher geparkten Fahrzeug oder am Schreibtisch testen.
- Ausschließlich Testdaten verwenden, keine echten Arbeitszeitdaten.
- Vorhandene Testdaten bei Bedarf als JSON sichern.
- V0.5 ist weiterhin eine Browser-Testversion und noch keine installierte Android-App.

## Prüfschritte

1. **Erster Tourstart**
   - „Tour Anfang“ drücken.
   - Erwartung: Buchung wird gespeichert; grüner Tourstatus mit Datum und Uhrzeit erscheint.

2. **Doppelter Tourstart**
   - Während die Tour läuft, erneut „Tour Anfang“ drücken.
   - Erwartung: verständliche Warnung; kein zweiter Tourstart wird gespeichert.

3. **Tourende**
   - „Tour Ende“ drücken.
   - Erwartung: Tour wird beendet; Status zeigt Datum und Uhrzeit.
   - Danach „Tour Ende“ ohne offene Tour drücken.
   - Erwartung: Warnung; keine zusätzliche Tourende-Buchung.

4. **Auftrag mit Start und Ziel**
   - Auftrag anlegen und Startort sowie Zielort eingeben.
   - Erwartung: beide Orte werden getrennt angezeigt; Auftragsnummer wird vergeben.

5. **Mehrere parallele Aufträge**
   - Zwei Testaufträge starten.
   - Den zweiten Auftrag zuerst beenden.
   - Erwartung: nur der ausgewählte Auftrag wird erledigt; der andere bleibt aktiv.

6. **Status nach Neuladen**
   - Testseite neu laden.
   - Erwartung: Tourstatus und Auftragsstatus bleiben sichtbar und korrekt.

7. **Datensicherung**
   - JSON-Sicherung herunterladen.
   - Testdaten nur dann löschen, wenn die Sicherung vorhanden ist.
   - Sicherung wiederherstellen.
   - Erwartung: Ereignisse und Aufträge erscheinen wieder; vorhandene Einträge werden anhand ihrer IDs zusammengeführt.

8. **GPS unabhängig von Zeitstempel**
   - Ein Testereignis buchen.
   - Erwartung: Zeitstempel wird sofort gespeichert, auch wenn GPS keine Position liefert.

## Noch nicht durch diesen Testplan nachgewiesen
- Vollständige Android-APK und Installation.
- Dauerhafte, geräteübergreifende Synchronisierung.
- Schutz vor Datenverlust beim Löschen von Browserdaten ohne vorherige JSON-Sicherung.
- Rechtliche Eignung als Arbeitszeit- oder Tachographenersatz (die App ist kein Tachographenersatz).

