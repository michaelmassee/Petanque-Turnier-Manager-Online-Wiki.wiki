# Administration und API

Einige Funktionen sind nur für Turnierleiter oder Administratoren sichtbar. Berechtigungen werden serverseitig geprüft; ein sichtbarer Menüpunkt allein verleiht keine zusätzlichen Rechte.

## Admin-Dashboard

Administratoren erreichen über ihr Profilmenü das **Admin Dashboard**. Es bündelt den Einstieg in Turnierverwaltung, laufenden Spielbetrieb, Anmeldungen, Benutzerverwaltung, Vereins- und Platzmoderation, API-Schlüssel, Pétanque-Aktuell-Import und die Moderation von Mitspielgesuchen. Kennzahlen markieren offene Vorgänge; die Berechtigungsprüfung erfolgt weiterhin bei jeder einzelnen Aktion.

## Turnierleiter und Bearbeiter

Der Eigentümer eines Turniers verwaltet dessen Eckdaten, Anmeldungen und Spielbetrieb. Er kann weitere Bearbeiter für die Zusammenarbeit hinzufügen. Bearbeiter erhalten Zugriff auf die freigegebenen Turnieraufgaben, aber nicht auf fremde Turniere oder die Benutzerverwaltung.

Administratoren können den Eigentümer eines Turniers wechseln, etwa bei einem Wechsel der Turnierleitung. Diese Aktion sollte nur nach Prüfung des Zielkontos erfolgen.

## Benutzerverwaltung

Administratoren können Benutzer suchen, anlegen und bearbeiten. Dazu gehören Rolle, E-Mail-Bestätigung, mögliche Passwortänderung beim nächsten Anmelden sowie individuelle Turnierlimits. Diese Eingriffe sind für die Plattformverwaltung gedacht, nicht für die normale Turnierorganisation.

## Vereins- und Platzmoderation

Die Moderation prüft Vereinsanfragen, neue oder geänderte Vereins-Spielflächen sowie gemeldete Bouleplätze ohne Vereinszuordnung. Ein eigenständiger Bouleplatz erscheint nach Veröffentlichung in Karte und Liste. Eine Vereins-Spielfläche ist dem Verein zugeordnet und erscheint nur bei räumlicher Trennung zusätzlich als Kartenmarker. Details stehen unter [Vereine und Bouleplätze](Vereine-und-Bouleplaetze).

## Pétanque Aktuell importieren

Administratoren können Kalenderdaten aus Pétanque Aktuell prüfen und importieren. Die Ansicht trennt neue und bereits importierte Einträge. Der Import dient der Ergänzung des öffentlichen Kalenders; ein importierter Kalendereintrag ersetzt keine eigene Online-Anmeldung oder Turnierverwaltung.

## API-Zugänge für Turniersoftware

Der Bereich „API-Zugänge" verbindet berechtigte externe Turnierleitungs-Software mit PTM Online.

1. Turnierleiter beantragen einen Schlüssel und vergeben eine eindeutige Bezeichnung, etwa „Turnierrechner Vereinshaus".
2. Ein Administrator prüft und genehmigt den Zugang.
3. Der geheime Schlüssel wird nur einmal angezeigt und muss sicher abgelegt werden.
4. Die externe Software verwendet den Schlüssel für autorisierte Synchronisation.

Jeder Zugang kann gesperrt oder widerrufen werden. Der Schlüssel ist auf die Turniere seines Besitzers beschränkt und gewährt weder Zugriff auf andere Turniere noch auf die Benutzerverwaltung. Schlüssel gehören nie in Screenshots, öffentliche Dokumente oder Quellcode.

Weitere Hinweise zur Datenübertragung stehen unter [Desktop-Integration und API](Desktop-Integration-und-API).
