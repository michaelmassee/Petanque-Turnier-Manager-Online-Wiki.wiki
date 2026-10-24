# Administration und API

Einige Funktionen sind nur für Turnierleiter oder Administratoren sichtbar. Berechtigungen werden serverseitig geprüft; ein sichtbarer Menüpunkt allein verleiht keine zusätzlichen Rechte.

## Admin-Dashboard

Administratoren erreichen über ihr Profilmenü das **Admin Dashboard**. Es bündelt den Einstieg in Turnierverwaltung, laufenden Spielbetrieb, Anmeldungen, Benutzerverwaltung, Vereins- und Platzmoderation, API-Schlüssel, Pétanque-Aktuell-Import, gemeldete Benutzernamen und die Moderation von Mitspielgesuchen. Kennzahlen markieren offene Vorgänge; die Berechtigungsprüfung erfolgt weiterhin bei jeder einzelnen Aktion.

## Statistiken und Auslastung

Das Dashboard enthält mehrere Statistik-Panels, jeweils mit Zeitraum 30, 90 oder 365 Tage, Tagesdiagramm und **Als Tabelle anzeigen**:

| Panel | Inhalt |
|---|---|
| **Besucher** | Eindeutige Besucher pro Tag (UTC), gestapelt nach angemeldeten Nutzern und Gästen, mit Wert für heute, den Zeitraum und gesamt. Wer sich im Lauf eines Tages anmeldet, zählt einmal als Gast und einmal als Nutzer. |
| **Registrierte Benutzer** | Gesamtbestand und Neuregistrierungen pro Tag. Der Systembenutzer für Turniermeldungen zählt nicht mit; gelöschte Konten fehlen im Verlauf. |
| **Turniere** | Angelegte Turniere ohne Kalendereinträge pro Tag; gelöschte Turniere fehlen im Verlauf. |
| **Cloudflare-Auslastung** | Verbrauch gegenüber den Tageslimits des Cloudflare-Free-Plans. Die Limits gelten bis 00:00 UTC; Werte können einige Minuten verzögert sein. |

Wie die Besucherzählung datensparsam funktioniert, steht unter [Datenschutz und Sicherheit](Datenschutz-und-Sicherheit#besucherstatistik).

## Tägliche Statusmail

Jeder Administrator mit bestätigter E-Mail-Adresse erhält einmal täglich nach den nächtlichen Wartungsjobs einen Statusbericht in seiner Kontosprache. Er fasst Bestand und Neuzugänge der letzten 24 Stunden (Benutzerkonten, Turniere, Kalendereinträge, Anmeldungen nach Status), offene Freigaben, Besucher des Vortags, die Ergebnisse der Wartungsjobs und den Zustand der Mail-Warteschlange zusammen. Pro Tag wird der Bericht höchstens einmal versendet.

Außerdem listet der Bericht die direkten Postbox-Nachrichten, die der Administrator im Berichtszeitraum erhalten hat, mit Absender, Zeitpunkt (UTC) und vollständigem Text als Klartext – auch Nachrichten an **Admin** (alle Administratoren, siehe [Postbox](App-und-Benachrichtigungen#nachricht-an-admin)). Nachrichten an andere Administratoren, Systemnachrichten und Turnier-Broadcasts gehören nicht dazu. Die Liste geht nicht verloren, wenn die Postbox ihre Begrenzung auf 25 Nachrichten erreicht: Die Plattform hält die Nachrichten an Administratoren dafür sieben Tage lang gesondert vor.

## Automatische Datenlöschung

Mit **Automatische Löschung einschalten (täglich)** löscht die Plattform personenbezogene Daten beendeter Turniere nach Ablauf der Aufbewahrungsfrist (E-Mail-Adressen, Tarife, Antworten, Nachrichten; das Protokoll wird pseudonymisiert). Das Dashboard zeigt vorher, wie viele beendete Turniere ein Löschlauf betreffen würde; das Löschen lässt sich nicht rückgängig machen.

## Turnierleiter und Bearbeiter

Der Eigentümer eines Turniers verwaltet dessen Eckdaten, Anmeldungen und Spielbetrieb. Er kann weitere Bearbeiter für die Zusammenarbeit hinzufügen. Bearbeiter erhalten Zugriff auf die freigegebenen Turnieraufgaben, aber nicht auf fremde Turniere oder die Benutzerverwaltung.

Administratoren können den Eigentümer eines Turniers wechseln, etwa bei einem Wechsel der Turnierleitung. Diese Aktion sollte nur nach Prüfung des Zielkontos erfolgen.

## Benutzerverwaltung

Administratoren können Benutzer suchen, anlegen und bearbeiten. Dazu gehören Rolle, E-Mail-Bestätigung, mögliche Passwortänderung beim nächsten Anmelden sowie individuelle Turnierlimits. Diese Eingriffe sind für die Plattformverwaltung gedacht, nicht für die normale Turnierorganisation.

## Vereins- und Platzmoderation

Die Moderation prüft Vereinsanfragen, neue oder geänderte Vereins-Spielflächen sowie gemeldete Bouleplätze ohne Vereinszuordnung. Ein eigenständiger Bouleplatz erscheint nach Veröffentlichung in Karte und Liste. Eine Vereins-Spielfläche ist dem Verein zugeordnet und erscheint immer zusätzlich als eigener Kartenmarker. Details stehen unter [Vereine und Bouleplätze](Vereine-und-Bouleplaetze).

## Pétanque Aktuell importieren

Administratoren können Kalenderdaten aus Pétanque Aktuell prüfen und importieren. Die Ansicht trennt neue und bereits importierte Einträge. Der Import dient der Ergänzung des öffentlichen Kalenders; ein importierter Kalendereintrag ersetzt keine eigene Online-Anmeldung oder Turnierverwaltung.

### Sperrliste nach Turniernamen

Unter **Gesperrte Turniernamen** pflegen Administratoren Muster für Termine, die nicht importiert werden sollen – ein Muster pro Zeile, Groß-/Kleinschreibung egal:

- **Platzhalter:** `*` steht für beliebig viele Zeichen, `?` für genau ein Zeichen. Das Muster muss auf den ganzen Namen passen, zum Beispiel `*Vereinsmeisterschaft*`.
- **Regulärer Ausdruck:** In Schrägstrichen, zum Beispiel `/liga|ranglisten/`; er darf irgendwo im Namen treffen.

Gesperrte Termine werden ausgeblendet, lassen sich nicht importieren und zählen im Dashboard nicht als „Noch nicht importiert". Der Filter **Durch Sperrliste ausgeblendet** zeigt sie; **Alle in der Sperrliste** zeigt zusätzlich bereits importierte Termine, die auf ein Muster passen. Bereits importierte Termine bleiben unverändert.

## Vermietung

Administratoren können unter **Platz mieten → Vermietung verwalten** über eine durchsuchbare Vereinsauswahl die Mietangebote und Reservierungen jedes Vereins betreuen (eigene Vereine stehen oben). Siehe [Platz mieten](Platz-mieten).

## API-Zugänge für Turniersoftware

Der Bereich „API-Zugänge" verbindet berechtigte externe Turnierleitungs-Software mit PTM Online.

1. Turnierleiter beantragen einen Schlüssel und vergeben eine eindeutige Bezeichnung, etwa „Turnierrechner Vereinshaus".
2. Ein Administrator prüft und genehmigt den Zugang.
3. Der geheime Schlüssel wird nur einmal angezeigt und muss sicher abgelegt werden.
4. Die externe Software verwendet den Schlüssel für autorisierte Synchronisation.

Jeder Zugang kann gesperrt oder widerrufen werden. Der Schlüssel ist auf die Turniere seines Besitzers beschränkt und gewährt weder Zugriff auf andere Turniere noch auf die Benutzerverwaltung. Schlüssel gehören nie in Screenshots, öffentliche Dokumente oder Quellcode.

Weitere Hinweise zur Datenübertragung stehen unter [Desktop-Integration und API](Desktop-Integration-und-API).
