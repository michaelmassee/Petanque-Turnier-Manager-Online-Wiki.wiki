# App, Postbox und Benachrichtigungen

PTM Online funktioniert im Browser auf Handy, Tablet und PC. Als Progressive Web App kann die Plattform zusätzlich wie eine App auf dem Gerät abgelegt werden.

## App installieren

Öffne PTM Online im Browser und wähle je nach Gerät „App installieren", „Zum Startbildschirm" oder die entsprechende Installationsfunktion des Browsers. Die Installation erstellt einen direkten Startpunkt; ein separater App-Store ist nicht erforderlich.

## Offline-Modus

PTM Online erkennt eine fehlende Internetverbindung zentral und zeigt in jedem Bereich einen deutlichen Hinweis. Die Anwendung bleibt dabei stehen und startet nicht wiederholt neu. Der Offline-Modus ist ein **lesender Notbetrieb**, kein Ersatz für eine Internetverbindung.

### Woran erkenne ich den Offline-Modus?

Oben in der Anwendung erscheint der Hinweis, dass die Verbindung fehlt und angezeigte Daten veraltet sein können. Er gilt für alle Bereiche – auch für Turniere, Vereine und Bouleplätze, Boule-Treff, Verwaltung und Postbox.

Falls eine Seite oder ihr Programmteil vorher noch nicht geladen wurde, kann sie offline nicht geöffnet werden. Statt einer weißen Seite oder wiederholten Neustarts zeigt PTM Online dann eine feste Meldung: Stelle die Verbindung wieder her und versuche die Seite anschließend erneut.

### Was kann offline noch angezeigt werden?

Der Browser kann bereits erfolgreich geladene öffentliche Inhalte lokal bereithalten. Dazu gehören insbesondere:

- die Turnierliste und bereits geöffnete Turnier-Stammdaten,
- zuvor geladene Ergebnislisten von **Boule-Plätze / Vereine**,
- zuvor geladene Ergebnislisten aus dem **Boule-Treff**,
- Programmteile und Bilder, die auf dem Gerät schon geladen wurden.

Das ist keine Zusage, dass alle Inhalte jederzeit offline vorhanden sind: Ein neuer Filter, eine noch nie geöffnete Detailseite, eine Karte oder ein externes Bild kann weiterhin eine Verbindung benötigen. Kartenkacheln und Navigation in einer externen Karten-App stehen offline nicht verlässlich zur Verfügung.

Alle Offline-Daten sind eine Momentaufnahme. Prüfe nach der Wiederverbindung insbesondere Termin, freien Plätze, Anmeldestatus und Ranglisten erneut.

### Was ist offline gesperrt?

Funktionen, die Daten an den Server senden, werden zentral abgefangen und bis zur Wiederverbindung nicht ausgeführt. Es gibt keine lokale Warteschlange und keine spätere automatische Übertragung. Dazu gehören insbesondere:

- Konto anlegen, anmelden oder Kontodaten ändern,
- Turniere, Anmeldungen, Spielorte, Vereine, Mitspielgesuche oder Ergebnisse anlegen, bearbeiten, bestätigen oder löschen,
- Favoriten und Bewertungen ändern,
- Nachrichten über die Postbox senden,
- Turniere starten, Runden auslosen und Ergebnisse erfassen,
- Verwaltungs-, Freigabe- und Moderationsaktionen.

So bleiben Daten eindeutig: Eine offline ausgelöste Änderung wird nicht stillschweigend zwischengespeichert oder später ohne erneute Bestätigung übertragen.

### So arbeitest du nach einer Unterbrechung weiter

1. Lies den Offline-Hinweis und gehe davon aus, dass sichtbare Daten älter sein können.
2. Notiere wichtige Eingaben außerhalb der App, bevor du die Seite schließt oder neu lädst. Nicht gesendete Formulare werden nicht als Entwurf gespeichert.
3. Stelle WLAN oder mobile Daten wieder her.
4. Warte, bis der Offline-Hinweis verschwindet. Führe die gewünschte Aktion dann erneut aus.
5. Falls eine Liste oder Seite noch nicht aktuell aussieht, aktualisiere die Seite oder öffne den Bereich erneut.

Beim Abmelden werden zwischengespeicherte API-Listen entfernt. Auf gemeinsam genutzten Geräten verhindert das, dass ein späterer Benutzer offline Daten aus der vorherigen Sitzung sieht.

Für aktuelle Turnierdaten, Anmeldungen und Ergebnisse ist weiterhin eine Internetverbindung erforderlich. Nach der Wiederverbindung stehen die Online-Funktionen wieder zur Verfügung.

## Sprache

Die Sprache kann über die Sprachwahl in der Kopfzeile gewechselt werden. Verfügbar sind Deutsch, Englisch, Niederländisch, Französisch und Spanisch. Die Einstellung wird im Browser gespeichert.

## Postbox

Die Postbox steht angemeldeten Benutzern in den Bereichen Turniere, Bouleplätze und Boule-Treff zur Verfügung. Sie zeigt:

- direkte interne Nachrichten
- Systemhinweise zu Turnier- und Anmeldungsstatus
- Aufgaben, etwa offene Anmeldungen oder eine zu prüfende Warteliste. „Wartelisten prüfen“ erscheint nur, wenn du handeln musst: Das automatische Nachrücken ist ausgeschaltet, oder trotz Warteliste ist ein Startplatz frei. Ist ein Turnier voll und das Nachrücken aktiv, regelt sich die Warteliste selbst.
- Hinweise zu gespeicherten Suchen

Neue Nachrichten und Aufgaben erscheinen als Zahl am Postbox-Symbol. Beim Öffnen der Postbox werden die sichtbaren Nachrichten gesammelt als gelesen markiert. Beim Verfassen wird ein verfügbarer Empfänger gewählt.

Der Nachrichteneditor unterstützt einfache Formatierungen: **fett**, *kursiv*, unterstrichen und durchgestrichen, Überschriften sowie Aufzählungen und nummerierte Listen. Internetadressen werden als anklickbare Links dargestellt. Das Limit beträgt 500 sichtbare Zeichen; Formatierungsdaten zählen nicht zusätzlich als Nachrichtentext.

### Direkte Nachrichten

Eine direkte Nachricht wird an das ausgewählte Benutzerkonto in dessen Postbox zugestellt. Sie ist nicht öffentlich. Ist für dieses Konto eine Push-Benachrichtigung eingerichtet, kann der Browser zusätzlich über die neue Nachricht informieren. Direkte Postbox-Nachrichten werden nicht als E-Mail versendet – mit einer Ausnahme: Nachrichten an Administratoren gehen zusätzlich an deren bestätigte E-Mail-Adresse (siehe unten).

### Nachricht an Admin

Ganz oben in der Empfängerliste steht **Admin** („Nachricht an Admin"). Eine Nachricht an diesen Empfänger erreicht alle Administratoren auf einmal, etwa für Fragen zur Plattform, Fehlermeldungen oder die [Übernahme eines Vereins](Vereine-und-Bouleplaetze#verein-übernehmen). In deiner Postbox erscheint sie einmal als **Du → Admin**; jeder Administrator bekommt eine eigene Kopie mit eigenem Lesestatus. Die Antwort kommt als normale Postbox-Nachricht.

Jeder Administrator erhält die Nachricht außerdem als E-Mail an seine bestätigte Adresse, in seiner Kontosprache, mit Absender, Nachrichtentext und einem Link zur App; geantwortet wird über die Postbox. Das gilt auch für direkte Nachrichten an einen einzelnen Administrator. Zusätzlich steht die Nachricht im [täglichen Statusbericht](Administration-und-API#tägliche-statusmail).

### Nachricht an alle Teilnehmer eines Turniers

Als Turnierersteller kannst du im Empfängerfeld einen Eintrag unter **Turnier-Broadcasts** wählen. Im Dropdown trägt er die Form **„Alle Teilnehmer von [Turniername] · [Datum] · [Anzahl] Anmeldungen“**. Das Datum erleichtert die Unterscheidung gleichnamiger Turniere; die Anzahl umfasst die aktuell ausstehenden und bestätigten Meldungen. Wartelisten, stornierte oder zurückgezogene Meldungen zählen nicht mit. Nach der Auswahl zeigt das Eingabefeld platzsparend nur Turniername und Datum.

Nach dem Absenden erscheint der Broadcast in der Postbox der angemeldeten Teilnehmerkonten. Für verknüpfte Teilnehmerkonten wird außerdem eine Push-Benachrichtigung vorgemerkt, falls sie im Browser aktiviert wurde. Auch Broadcasts können formatiert werden und dürfen höchstens 500 sichtbare Zeichen lang sein.

Zusätzlich wird die Nachricht per E-Mail an die bei den offenen oder bestätigten Meldungen hinterlegten Spieler- und Partneradressen versendet. Formatierungen und Links werden darin lesbar übernommen; ein Klartextteil bleibt für E-Mail-Programme ohne HTML erhalten. Gleiche E-Mail-Adressen erhalten sie nur einmal; der Organisator wird nicht erneut angeschrieben. Voraussetzung ist, dass der E-Mail-Versand für das Turnierkonto freigeschaltet ist; ohne diese Freischaltung funktionieren Postbox und Push weiterhin, es wird aber keine Broadcast-E-Mail versendet.

Broadcasts stehen nur dem Ersteller eines eigenen Turniers mit Online-Anmeldung zur Verfügung. Sie sind für organisatorische Hinweise gedacht, etwa eine geänderte Startzeit oder einen Wetterhinweis.

## Push-Benachrichtigungen

In der Postbox kann die Browser-Berechtigung für Push-Benachrichtigungen angefordert werden. Sind Push-Benachrichtigungen auf dem Gerät aktiv, zeigt die Postbox statt des Buttons nur eine kleine grüne Glocke neben der Überschrift **Postbox** (Tooltip „Push-Benachrichtigungen sind aktiviert.“). Die Berechtigung wird vom Browser verwaltet und kann dort jederzeit wieder entzogen werden. Wird sie abgelehnt oder unterstützt das Gerät keine Push-Nachrichten, bleibt die Postbox innerhalb der Anwendung verfügbar.

Push-Nachrichten gibt es unter anderem für:

| Anlass | Empfänger | Einschalten |
|---|---|---|
| Neue Postbox-Nachricht oder Turnier-Broadcast | Empfänger | Push in der Postbox aktivieren |
| Neuer Treffer einer gespeicherten Suche | Ersteller der Suche | [Gespeicherte Suchen](Gespeicherte-Suchen-und-Teilen) |
| Anmeldung eines Turniers öffnet (zusätzlich per E-Mail) | Benutzer, die die Erinnerung eingeschaltet haben (**Erinnern** bzw. Glocke) | Turnierseite oder Turnierliste, siehe [Online-Anmeldung](Online-Anmeldung#wann-ist-eine-anmeldung-möglich) |
| Neue Runde ausgelost | gemeldete Spieler | [Live-Ansicht](Live-Ansicht#benachrichtigung-bei-neuer-runde) |
| Ein Team hat ein Ergebnis gemeldet | Eigentümer und Bearbeiter des Turniers | Push in der Postbox aktivieren |
| Endrangliste veröffentlicht | bestätigte Teilnehmer | wird beim Veröffentlichen von der Turnierleitung ausgelöst |
| Neues Mitspielgesuch im Boule-Treff | Benutzer mit eingeschalteter Option | [Boule-Treff](Spielerboerse#benachrichtigung-bei-neuen-gesuchen) |
| Neue Reservierungsanfrage oder Storno durch den Mieter | Verwalter des vermietenden Vereins | Push in der Postbox aktivieren, siehe [Platz mieten](Platz-mieten) |
| Antwort auf eine Platzreservierung | Mieter | [Platz mieten](Platz-mieten) |

## E-Mails

Transaktions-E-Mails – etwa Anmeldebestätigung, Statusänderung, Reservierungsbestätigung oder Endrangliste – enthalten die wichtigsten Aktionen als Buttons, zum Beispiel „Turnier ansehen", „Live-Ansicht öffnen", „Anfahrt planen", „Anmeldung stornieren", „WhatsApp-Gruppe öffnen" oder „Nachricht an Turnierleitung". In der Nur-Text-Fassung stehen die Links ausgeschrieben. Eine bestätigte Platzreservierung enthält zusätzlich einen Kalendereintrag (`termin.ics`); storniert der Verein sie später, enthält die Mail eine passende Absage, damit der Termin aus dem Kalender verschwindet.
