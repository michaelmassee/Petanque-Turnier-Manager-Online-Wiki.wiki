# Platz mieten

Im Bereich **Platz mieten** vermieten Vereine Bahnen in ihrer Boulehalle oder auf ihrem Bouleplatz stundenweise. Spieler fragen einen Wunschtermin im Kalender an, der Verein bestätigt oder lehnt die Anfrage ab. Die Plattform verwaltet nur die Reservierung; Bezahlung und Schlüsselübergabe klären Mieter und Verein direkt.

Das Menü **Platz mieten** enthält drei Einträge:

| Eintrag | Für wen | Inhalt |
|---|---|---|
| **Angebote ansehen** | alle Besucher | Liste aller öffentlichen Mietangebote mit Kalender |
| **Meine Reservierungen** | angemeldete Benutzer | eigene Anfragen und Reservierungen, Stornieren |
| **Vermietung verwalten** | Vereinsverwalter und Admins | Angebote anlegen, Anfragen bestätigen oder ablehnen |

## Angebote finden

**Angebote ansehen** zeigt alle Mietangebote. Über die Suche und die Filter **Nur Boulehallen** bzw. **Nur Bouleplätze** lässt sich die Liste eingrenzen. Jedes Angebot nennt Spielort, Verein, Adresse, Anzahl der Bahnen und den Preis-Hinweis. Ist kein Preis eingetragen, steht dort **Preis auf Anfrage**; ein Preis von 0 wird als **kostenlos** angezeigt.

Auf der Detailseite eines Angebots stehen:

- die formatierte Beschreibung des Vereins,
- die Buchungsregeln, etwa „Buchbar in vollen Stunden, 1 bis 3 Stunden am Stück, bis 60 Tage im Voraus",
- der Name des Spielorts als Link: Er öffnet die Karte unter [Vereine und Bouleplätze](Vereine-und-Bouleplaetze), gefiltert auf genau diesen Spielort,
- **Teilen** für einen direkten Link auf das Angebot,
- **Nachricht an Vermieter** (nur für angemeldete Benutzer, siehe unten),
- der Wochenkalender.

## Kalender und Monatsübersicht

Der Wochenkalender zeigt für jede Stunde, wie viele Bahnen noch frei sind, zum Beispiel „3/4":

| Farbe | Bedeutung |
|---|---|
| Grün | frei |
| Orange | teilweise belegt – es sind noch Bahnen frei |
| Rot | ausgebucht |
| Grau bzw. schraffiert | vergangen, geschlossen oder nicht buchbar |
| Blau | deine aktuelle Auswahl |

Mit **Vorherige Woche** und **Nächste Woche** blätterst du wochenweise. Ein Klick auf den angezeigten Zeitraum öffnet einen **Monatskalender**: Er markiert jeden Tag als frei, teilweise belegt, ausgebucht, geschlossen oder nicht buchbar. Ein gewählter Tag springt direkt zur Woche ab diesem Tag.

Teilen sich mehrere Angebote denselben Spielort, teilen sie sich auch dessen Bahnen. Der Kalender und die Buchung berücksichtigen deshalb immer die Belegung des gesamten Spielorts.

## Reservierung anfragen

1. Melde dich an oder registriere dich kostenlos. Ohne Konto ist der Kalender nur lesbar.
2. Klicke im Kalender auf die gewünschte Startstunde.
3. Wähle **Dauer** und Anzahl **Bahnen**. Ist ab der gewählten Uhrzeit nicht einmal die Mindestdauer frei, weist die Anwendung darauf hin.
4. Ergänze bei Bedarf eine **Nachricht an den Verein**, zum Beispiel „Vereinstraining mit 12 Personen".
5. Wähle **Reservierung anfragen**.

Die Anfrage hat zunächst den Status **Angefragt**. Der Verein erhält eine Nachricht und entscheidet. Sobald er bestätigt oder ablehnt, bekommst du eine E-Mail und eine Postbox-Nachricht. Eine bestätigte Reservierung enthält einen Kalendereintrag (`termin.ics`) zum Import in den eigenen Kalender sowie Links zur Reservierung, zum Angebot, zur Anfahrt und zum Stornieren.

**Beispiel:** Ein Doublette-Team möchte am Mittwochabend vor einem Turnier in der Halle trainieren. Es wählt im Kalender Mittwoch 18:00 Uhr, 2 Stunden, 1 Bahn, schreibt „Turniervorbereitung, 2 Personen" und fragt an. Der Verein bestätigt am nächsten Tag; die Bestätigungsmail enthält den Termin für den Handykalender.

## Meine Reservierungen

Unter **Meine Reservierungen** stehen alle eigenen Anfragen mit Status:

| Status | Bedeutung |
|---|---|
| **Angefragt** | Der Verein hat noch nicht entschieden. |
| **Bestätigt** | Die Bahnen sind für dich reserviert. |
| **Abgelehnt** | Der Verein hat die Anfrage abgelehnt; eine Begründung steht unter „Nachricht vom Verein". |
| **Storniert** | Die Reservierung wurde von dir oder vom Verein storniert. |

Angefragte und bestätigte Reservierungen lassen sich bis zum Beginn mit **Stornieren** zurückziehen. Storniert der Verein eine bestätigte Reservierung, enthält die E-Mail eine passende Absage für den Kalender, damit der Termin dort verschwindet.

## Nachricht an Vermieter

Angemeldete Benutzer, die das Angebot nicht selbst verwalten, finden auf der Angebotsseite **Nachricht an Vermieter**. Die Nachricht geht als direkte Postbox-Nachricht an alle Verwalter des Vereins und zusätzlich per E-Mail an die Kontaktadresse des Vereins. Die Antwort erscheint in deiner [Postbox](App-und-Benachrichtigungen#postbox). Pro Absender und Verein sind höchstens fünf Nachrichten pro Stunde möglich.

## Vermietung verwalten (für Vereine)

Vermieten können Owner und Bearbeiter eines Vereins (siehe [Vereine und Bouleplätze](Vereine-und-Bouleplaetze)). Voraussetzungen:

- Der Verein ist von einem Administrator freigegeben.
- Der Verein hat mindestens einen freigegebenen Spielort.

Fehlt eine Voraussetzung, zeigt **Vermietung verwalten** einen Hinweis und den Weg zu **Meine Vereine**. Verwaltet man mehrere Vereine, wählt man oben den Verein aus. Administratoren können über eine durchsuchbare Vereinsauswahl die Vermietung jedes Vereins betreuen.

### Angebot anlegen

Mit **Neues Angebot** werden diese Angaben erfasst:

| Feld | Bedeutung |
|---|---|
| **Titel** | Zum Beispiel „Boulehalle – Bahnen stundenweise". |
| **Spielort** | Ein freigegebener Spielort des Vereins. |
| **Anzahl Bahnen** | Wie viele Bahnen dieses Angebot höchstens gleichzeitig vergibt. |
| **Mindestdauer / Höchstdauer (Stunden)** | Buchbare Dauer am Stück. |
| **Buchbar im Voraus (Tage)** | Wie weit in die Zukunft Anfragen möglich sind. |
| **Preis**, **Währung**, **Preis-Hinweis** | Preis leer = „Preis auf Anfrage"; der Hinweis erklärt etwa „pro Bahn und Stunde". |
| **Beschreibung** | Formatierter Text mit demselben Editor wie bei Vereinen und Turnieren. |
| **Öffnungszeiten** | Pro Wochentag an/aus mit Uhrzeit von–bis. |
| **Status** | **Aktiv** (öffentlich buchbar) oder **Pausiert**. |

Ein aktives Angebot ist öffentlich sichtbar, sobald Verein und Spielort freigegeben sind. Solange der Verein noch nicht freigegeben ist, wird das Angebot als „noch nicht öffentlich" gekennzeichnet.

Sobald Reservierungen bestehen, verhindert die Anwendung Änderungen, die diese ungültig machen würden – etwa weniger Bahnen, ein anderer Spielort oder kürzere Öffnungszeiten. Mindest- und Höchstdauer bleiben änderbar.

### Anfragen bearbeiten

Unter **Offene Anfragen** stehen alle neuen Reservierungswünsche. Für jede Anfrage gibt es **Bestätigen** und **Ablehnen**; bestätigte Reservierungen lassen sich unter **Bestätigte Reservierungen** wieder **Stornieren**. Zu jeder Entscheidung kann eine **Nachricht an den Mieter** mitgeschickt werden. Beim Bestätigen prüft die Anwendung erneut, ob die Bahnen noch frei sind; hat sich die Anfrage inzwischen geändert, erscheint eine entsprechende Fehlermeldung.
