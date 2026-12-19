# SCHATTENBURG STAFF MANAGER – Web Edition

Responsive installierbare PWA für PC und Smartphone.

## Funktionen
- Dashboard mit Kennzahlen
- Mitarbeiter anlegen, bearbeiten, löschen und suchen
- Profilbilder und Mitarbeiterinformationen
- Abteilungen verwalten
- Projekte erfassen
- Daten lokal im Browser (IndexedDB) speichern
- JSON-Backup exportieren und importieren
- Service Worker für Offline-Aufruf nach dem ersten Laden

## Lokal testen
Einfach `index.html` öffnen. Für PWA-Installation und Offline-Cache muss die Website über HTTPS oder `localhost` bereitgestellt werden.

## Auf iPhone installieren
1. Website über eine HTTPS-Adresse in Safari öffnen.
2. Teilen antippen.
3. „Zum Home-Bildschirm“ auswählen.

## Wichtige Einschränkung
Diese erste Web-Version speichert Daten lokal im jeweiligen Browser. PC und iPhone teilen daher noch keine Daten. Für geräteübergreifende Synchronisierung muss ein Backend mit Benutzeranmeldung und gemeinsamer Datenbank eingerichtet werden. Mitarbeiterdaten sind personenbezogen: Website nur mit HTTPS, Zugriffsschutz und geeigneten Datenschutzmaßnahmen veröffentlichen.
