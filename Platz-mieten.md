# Platz mieten

Im Bereich **Platz mieten** vermieten Vereine stundenweise einzelne Bahnen oder die komplette Boulehalle bzw. den kompletten Bouleplatz. Spieler fragen einen Wunschtermin im Kalender an, der Verein bestätigt oder lehnt die Anfrage ab. Die Plattform verwaltet nur die Reservierung; Bezahlung und Schlüsselübergabe klären Mieter und Verein direkt.

Das Menü **Platz mieten** enthält drei Einträge:

| Eintrag | Für wen | Inhalt |
|---|---|---|
| **Angebote ansehen** | alle Besucher | Liste aller öffentlichen Mietangebote mit Kalender |
| **Meine Reservierungen** | angemeldete Benutzer | eigene Anfragen und Reservierungen, Stornieren |
| **Vermietung verwalten** | angemeldete Benutzer; nutzbar für Vereinsverwalter, Angebotsverwalter und Admins | Angebote anlegen, Anfragen bestätigen oder ablehnen |

## Angebote finden

**Angebote ansehen** zeigt alle Mietangebote. Die Kacheln oben zeigen die Anzahl der Angebote; ein Klick auf **Nur Boulehallen** bzw. **Nur Bouleplätze** grenzt die Liste ein, das Filter-Etikett darunter hebt den Filter mit **×** wieder auf. Jedes Angebot nennt Spielort, Verein, Adresse, Anzahl der Bahnen und den Preis. Ist kein Preis eingetragen, steht dort **Preis auf Anfrage**; ein Preis von 0 wird als **kostenlos** angezeigt. Vermietet ein Angebot auch komplett, steht der Komplettpreis dabei, zum Beispiel „Einzelne Bahnen: 10,00 € pro Bahn und Stunde · Komplette Halle: 35,00 € pro Stunde".

Auf der Detailseite eines Angebots stehen:

- die formatierte Beschreibung des Vereins,
- die Buchungsregeln, etwa „Buchbar in vollen Stunden, 1 bis 3 Stunden am Stück, bis 60 Tage im Voraus",
- der Name des Spielorts als Link: Er öffnet die Karte unter [Vereine und Bouleplätze](Vereine-und-Bouleplaetze), gefiltert auf genau diesen Spielort,
- **Teilen** für einen direkten Link auf das Angebot (nur bei öffentlichen Angeboten),
- **Nachricht an Vermieter** (siehe unten),
- für Verwalter des Vereins oder des Angebots **Angebot bearbeiten**: öffnet direkt den Bearbeiten-Dialog dieses Angebots unter **Vermietung verwalten**,
- der Wochenkalender.

## Kalender und Monatsübersicht

Der Wochenkalender zeigt für jede Stunde, wie viele Bahnen noch frei sind, zum Beispiel „3/4":

| Farbe | Bedeutung |
|---|---|
| Grün | frei |
| Orange | teilweise belegt – es sind noch Bahnen frei |
| Rot | ausgebucht |
| Gestrichelt und schraffiert | ein Teil der Belegung ist erst **angefragt** und noch nicht vom Verein bestätigt; die Stunde kann wieder frei werden |
| Grau bzw. schraffiert | vergangen, geschlossen oder nicht buchbar |
| Blau | deine aktuelle Auswahl |

Mit **Vorherige Woche** und **Nächste Woche** blätterst du wochenweise. Ein Klick auf den angezeigten Zeitraum öffnet einen **Monatskalender**: Er markiert jeden Tag als frei, teilweise belegt, ausgebucht, geschlossen oder nicht buchbar. Ein gewählter Tag springt direkt zur Woche ab diesem Tag.

Der Tooltip einer Stunde nennt zusätzlich, wie viele Bahnen davon nur angefragt sind, etwa „2 von 4 Bahnen frei, 2 angefragt“. Wer gebucht hat, sehen Besucher und Mieter nicht.

Teilen sich mehrere Angebote denselben Spielort, teilen sie sich auch dessen Bahnen. Der Kalender und die Buchung berücksichtigen deshalb immer die Belegung des gesamten Spielorts.

Wird ein Angebot **nur komplett** vermietet, sind nur Stunden wählbar, in denen alle Bahnen frei sind; teilweise belegte Stunden erscheinen dann wie ausgebuchte. Im Monatskalender gilt ein Tag ohne eine solche Stunde als ausgebucht.

## Reservierung anfragen

1. Melde dich an oder registriere dich kostenlos. Ohne Anmeldung kannst du den Kalender ansehen und eine Startzeit anklicken; statt des Formulars erscheint dann der Hinweis zum Anmelden.
2. Klicke im Kalender auf die gewünschte Startstunde. Direkt an der Stunde öffnet sich ein kleines Popup **Dauer** mit den Längen, die ab dort frei und erlaubt sind, etwa **1 Std.**, **2 Std.** oder **3 Std.**. Ein Klick darauf markiert den Block im Kalender und springt zum Anfrageformular; Escape oder ein Klick daneben schließt das Popup. Ist ab der Stunde nicht einmal die Mindestdauer frei, steht dort ein Hinweis. Ist die komplette Öffnungszeit des Tages durchgehend frei und liegt sie innerhalb von Mindest- und Höchstdauer des Angebots, steht oben zusätzlich **Ganzer Tag** (zum Beispiel „Ganzer Tag (00:00–24:00)“): Er wählt unabhängig von der angeklickten Stunde die gesamte Öffnungszeit dieses Tages.
3. Im Formular lässt sich die **Dauer** noch ändern; wähle außerdem – je nach Angebot – den **Umfang**:
   - **Einzelne Bahnen**: Wähle zusätzlich die Anzahl **Bahnen**.
   - **Komplette Halle** bzw. **Kompletter Platz**: Reserviert alle Bahnen des Angebots. Das geht nur, wenn im gewählten Zeitraum alle Bahnen frei sind; sonst erscheint „In diesem Zeitraum sind nicht alle Bahnen frei.".

   Vermietet ein Angebot nur einzelne Bahnen oder nur komplett, entfällt die Auswahl. Ist ab der gewählten Uhrzeit nicht einmal die Mindestdauer frei, weist die Anwendung darauf hin.
4. Gib die **Anzahl Personen** an (Pflichtfeld, 1 bis 500). Der Verein sieht sie bei der Anfrage und in allen Mails zur Reservierung, etwa für Preise pro Person.
5. Ergänze bei Bedarf eine **Nachricht an den Verein**, zum Beispiel „Vereinstraining, bitte Licht an".
6. Wähle **Reservierung anfragen**.

Die Anfrage hat zunächst den Status **Angefragt**. Der Verein erhält eine E-Mail an die Kontakt-E-Mail des Angebots, seine Verwalter zusätzlich eine Postbox-Nachricht; dann entscheidet er. Sobald er bestätigt oder ablehnt, bekommst du eine E-Mail und eine Postbox-Nachricht. Eine bestätigte Reservierung enthält einen Kalendereintrag (`termin.ics`) zum Import in den eigenen Kalender sowie Links zur Reservierung, zum Angebot, zur Anfahrt und zum Stornieren.

Pro Angebot kann jeder Benutzer höchstens zehn offene Anfragen gleichzeitig haben (noch nicht entschieden und in der Zukunft). Darüber hinaus erscheint „Du hast für dieses Angebot schon zu viele offene Anfragen". Sobald der Verein entscheidet, du eine Anfrage stornierst oder ihr Termin vorbei ist, ist wieder Platz.

**Beispiel:** Ein Doublette-Team möchte am Mittwochabend vor einem Turnier in der Halle trainieren. Es wählt im Kalender Mittwoch 18:00 Uhr, 2 Stunden, 1 Bahn, gibt 2 Personen an, schreibt „Turniervorbereitung" und fragt an. Der Verein bestätigt am nächsten Tag; die Bestätigungsmail enthält den Termin für den Handykalender.

**Beispiel Komplettmiete:** Ein Verein richtet am Samstag ein internes Turnier aus und braucht die ganze Halle. Er wählt Samstag 9:00 Uhr, 4 Stunden, Umfang **Komplette Halle**, gibt 24 Personen an und fragt an.

## Meine Reservierungen

Unter **Meine Reservierungen** stehen alle eigenen Anfragen mit Status:

| Status | Bedeutung |
|---|---|
| **Angefragt** | Der Verein hat noch nicht entschieden. |
| **Bestätigt** | Die Bahnen sind für dich reserviert. |
| **Abgelehnt** | Der Verein hat die Anfrage abgelehnt; eine eventuelle Begründung steht unter „Nachricht vom Verein". |
| **Storniert** | Die Reservierung wurde von dir oder vom Verein storniert. |

Angefragte und bestätigte Reservierungen lassen sich bis zum Beginn mit **Stornieren** zurückziehen; der Verein wird darüber per E-Mail und Postbox informiert. Storniert der Verein eine bestätigte Reservierung, enthält die E-Mail eine passende Absage für den Kalender, damit der Termin dort verschwindet.

## Nachricht an Vermieter

**Nachricht an Vermieter** auf der Seite eines öffentlichen Angebots öffnet dein E-Mail-Programm mit einer neuen Mail an die Kontakt-E-Mail des Angebots; der Betreff ist der Titel des Angebots. Das funktioniert auch ohne Anmeldung. Wer das Angebot selbst verwaltet, sieht den Button nicht.

## Vermietung verwalten (für Vereine)

Vermieten können Owner und Bearbeiter eines Vereins (siehe [Vereine und Bouleplätze](Vereine-und-Bouleplaetze)). Voraussetzungen:

- Der Verein ist von einem Administrator freigegeben.
- Der Verein hat mindestens einen freigegebenen Spielort.

Fehlt eine Voraussetzung, zeigt **Vermietung verwalten** einen Hinweis und den Weg zu **Meine Vereine**; **Neues Angebot** und **Bearbeiten** sind dann gesperrt. Verwaltet man mehrere Vereine, wählt man oben den Verein aus. Administratoren können über eine durchsuchbare Vereinsauswahl die Vermietung jedes Vereins betreuen. In der Vereinsauswahl lassen sich häufig betreute Vereine mit dem Stern als **Favoriten** oben anheften; darunter stehen die **zuletzt verwendeten** Vereine. Favoriten und Verlauf werden pro Benutzer im jeweiligen Browser gespeichert.

### Angebot anlegen

Mit **Neues Angebot** werden diese Angaben erfasst:

| Feld | Bedeutung |
|---|---|
| **Spielort** | Ein freigegebener Spielort des Vereins. |
| **Titel** | Zum Beispiel „Boulehalle – Bahnen stundenweise". |
| **Kontakt-E-Mail** | Pflichtfeld. An diese Adresse gehen Reservierungsanfragen, Stornos und **Nachricht an Vermieter**. Bei einem neuen Angebot ist sie mit der Kontakt-E-Mail des Vereins vorbelegt (falls vorhanden) und kann abweichen, etwa für eine eigene Hallenadresse. |
| **Beschreibung** | Formatierter Text mit demselben Editor wie bei Vereinen und Turnieren. |
| **Anzahl Bahnen** | Wie viele Bahnen dieses Angebot höchstens gleichzeitig vergibt. |
| **Status** | **Aktiv (öffentlich buchbar)** oder **Pausiert**. |
| **Vermietung** | **Einzelne Bahnen**, **Nur komplett** (Komplette Halle bzw. Kompletter Platz) oder **Einzelne Bahnen oder komplett**. Komplett bedeutet: alle Bahnen dieses Angebots auf einmal. |
| **Währung** | Gilt für beide Preise. |
| **Preis**, **Preis-Hinweis** | Preis für einzelne Bahnen. Preis leer = „Preis auf Anfrage"; der Hinweis erklärt etwa „pro Bahn und Stunde". Entfällt bei **Nur komplett**. |
| **Preis komplett**, **Preis-Hinweis komplett** | Nur bei Komplettmiete: eigener Preis für die komplette Halle bzw. den kompletten Platz, etwa „pro Stunde". |
| **Mindestdauer / Höchstdauer (Stunden)** | Buchbare Dauer am Stück. Soll ein ganzer Tag buchbar sein, muss die Höchstdauer mindestens so lang sein wie die Öffnungszeit (bei 0–24 Uhr also 24). |
| **Buchbar im Voraus (Tage)** | Wie weit in die Zukunft Anfragen möglich sind. |
| **Öffnungszeiten** | Pro Wochentag an/aus mit Uhrzeit von–bis. |

Ein aktives Angebot ist öffentlich sichtbar, solange Verein und Spielort freigegeben sind. Ist das nicht (mehr) der Fall, steht es in der Verwaltung als „Aktiv – öffentlich sichtbar, sobald Verein und Spielort freigegeben sind".

Sobald Reservierungen bestehen, verhindert die Anwendung Änderungen, die diese ungültig machen würden – etwa weniger Bahnen, ein anderer Spielort oder kürzere Öffnungszeiten. Mindest- und Höchstdauer bleiben änderbar.

**Tipp:** Soll „komplett“ wirklich die ganze Halle sein, lege das Angebot mit allen Bahnen der Halle an. Gibt es am selben Spielort mehrere Angebote, belegt eine Komplettbuchung nur die Bahnen des gebuchten Angebots.

### Verwalter für einzelne Angebote

Wie bei Turnieren lassen sich einem Angebot weitere **Verwalter** zuordnen, zum Beispiel dem Hallenwart, der nicht den ganzen Verein verwalten soll. Owner und Bearbeiter des Vereins (und Admins) öffnen dazu das Angebot mit **Bearbeiten** und wählen unter **Bearbeitungsrechte verwalten** bei **Benutzer hinzufügen** einen registrierten Benutzer aus; **Entfernen** nimmt die Rechte wieder weg.

Ein Angebotsverwalter

- sieht unter **Vermietung verwalten** den Verein und darin nur die ihm zugeordneten Angebote mit deren Anfragen und Reservierungen,
- kann diese Angebote bearbeiten und löschen sowie Anfragen bestätigen, ablehnen und stornieren,
- erhält zu neuen Anfragen und Stornos dieser Angebote eine Postbox-Nachricht,
- kann keine neuen Angebote anlegen und keine weiteren Verwalter vergeben.

Owner und Bearbeiter des Vereins haben immer Zugriff auf alle Angebote und müssen nicht zusätzlich eingetragen werden.

### Belegung und Mieter (nur für Verwalter)

Verwalter des Angebots (Owner und Bearbeiter des Vereins, Angebotsverwalter, Admins) sehen auf der Angebotsseite unter dem Kalender **Belegung dieser Woche**: Zeitraum, Mieter, Umfang, Personen und Status jeder Reservierung dieses Angebots, bei bestätigten Reservierungen außerdem „Bestätigt von … am …“. Am Desktop nennt auch der Tooltip einer belegten Stunde den Mieter. Aus Datenschutzgründen bekommen nur Verwalter diese Namen vom Server; öffentlich erscheinen ausschließlich Zahlen.

### Anfragen bearbeiten

Unter **Offene Anfragen** stehen alle neuen Reservierungswünsche mit Mieter, Umfang und Anzahl Personen; Komplettbuchungen sind als **Komplette Halle** bzw. **Kompletter Platz** gekennzeichnet. Für jede Anfrage gibt es **Bestätigen** und **Ablehnen**; bestätigte Reservierungen lassen sich unter **Bestätigte Reservierungen** bis zu ihrem Ende wieder **Stornieren**. Dort steht jeweils, welcher Verwalter wann bestätigt hat. Zu jeder Entscheidung kann eine **Nachricht an den Mieter (optional)** mitgeschickt werden. Beim Bestätigen prüft die Anwendung erneut, ob die Bahnen noch frei sind; sonst erscheint „Für diesen Zeitraum sind nicht mehr genug Bahnen frei". Hat jemand anderes die Anfrage inzwischen bearbeitet oder der Mieter sie storniert, erscheint „Die Reservierung wurde bereits bearbeitet".

### Kalender abonnieren (Google, Apple, Outlook)

Verwalter können offene Anfragen und bestätigte Reservierungen ihrer Angebote in ihren eigenen Kalender holen. Unter **Vermietung verwalten** → **Kalender abonnieren** → **Anzeigen** steht ein persönlicher Kalender-Link. Er enthält alle Angebote, die du gerade verwaltest (als Owner oder Bearbeiter des Vereins oder als Angebotsverwalter). Wenn du mehrere Angebote verwaltest, kannst du den Link auf einzelne Angebote beschränken.

- **Google Kalender:** **In Google Kalender abonnieren** öffnet Google Kalender mit dem Abo. Alternativ in Google Kalender unter *Weitere Kalender → Per URL* den kopierten Link einfügen.
- **Apple Kalender (iPhone/Mac):** *Ablage → Neues Kalenderabonnement* (Mac) bzw. *Einstellungen → Kalender → Accounts → Account hinzufügen → Andere → Kalenderabo hinzufügen* (iPhone) und den Link einfügen.
- **Outlook:** *Kalender hinzufügen → Aus dem Internet abonnieren* und den Link einfügen.

Offene Anfragen stehen mit „❓ Anfrage“ im Titel. Abgelehnte und stornierte Reservierungen verschwinden beim nächsten Abruf. Interne Notizen und Kontaktdaten der Mieter enthält das Abo nicht.

**Verzögerung:** Google Kalender ruft abonnierte Kalender nur etwa alle 8–24 Stunden ab; das lässt sich nicht beschleunigen. Apple und Outlook aktualisieren meist häufiger. Für schnelle Reaktionen auf neue Anfragen bleiben Postfach und Push-Benachrichtigung zuständig.

**Link geheim halten:** Wer den Link kennt, sieht die Reservierungen. Ist er in falsche Hände geraten, erzeugt **Neuen Link erzeugen** sofort einen neuen; der alte funktioniert dann nicht mehr und muss im Kalender ersetzt werden. Verlierst du die Verwalterrechte, bleibt dein Kalender leer.
