# Turnierverwaltung

Nach der Anmeldung steht im Bereich „Turnierverwaltung" die Liste der eigenen Turniere zur Verfügung. Jede Karte zeigt einen farbigen Status, der den tatsächlichen Anmeldestand wiedergibt (siehe [Status und Sichtbarkeit](#status-und-sichtbarkeit)). Dort lassen sich Turniere anlegen, bearbeiten, veröffentlichen, teilen, mit einem Anmelde-QR-Code verbreiten und für den Spielbetrieb vorbereiten.

Diese Seite beschreibt alle Einstellungen eines regulären Turniers mit Online-Anmeldung. Ein reiner Kalendereintrag, der über „Turnier melden" eingereicht wurde, hat bewusst weniger Einstellungen, weil er keine Anmeldungen verwaltet.

## Empfohlener Ablauf

1. Neues Turnier zunächst als **Entwurf** und **privat** anlegen.
2. Grunddaten, Spielort, Spielmodus und Anmeldebedingungen vollständig eintragen.
3. Die Anmeldung mit einem Test prüfen; bei privaten Turnieren dazu einen Freigabe-Link erzeugen.
4. Sobald alles stimmt, Sichtbarkeit und Status auf **Öffentlich** und **Anmeldung offen** setzen.
5. Nach dem Anmeldeschluss den Status anpassen und die bestätigten Teilnehmer für [Turnier starten](Turnier-starten) vorbereiten.

## Grunddaten und Ort

| Einstellung | Bedeutung und Empfehlung |
|---|---|
| **Name** | Öffentlicher Turniername, zum Beispiel „Linden Open 2026". Er erscheint in Suche, Detailseite und Bestätigungen und ist immer einzeilig. |
| **Datum** | Turniertag. Vergangene Turniere werden nicht in der öffentlichen Suche geführt. |
| **Startzeit** | Geplante Startzeit; sie wird zusammen mit dem Ort angezeigt. |
| **Ort** | Ein Suchfeld für beides: Es schlägt beim Tippen gespeicherte Bouleplätze und Vereins-Spielorte (gesucht wird nach Verein, Name und Adresse) sowie gefundene Adressen vor. Ein gewählter Spielort übernimmt Adresse, Koordinaten und gegebenenfalls das Vereinslogo. Ein bestätigter Ort ermöglicht die Karten- und Umkreissuche. |
| **Verein** | Ausrichtender Verein. Er wird beim Wählen eines Vereins-Spielorts vorbelegt, beim Tippen aus bekannten Vereinen vorgeschlagen und – falls leer – beim Speichern aus dem verknüpften Spielort ergänzt. Auf der Turnierseite steht er zwischen Datum und Ort. |
| **Koordinaten manuell anpassen** | Nur verwenden, wenn die automatisch ermittelten Koordinaten nicht exakt sind. Breitengrad und Längengrad bestimmen den Kartenpunkt und die Entfernungssuche. |
| **Beschreibung** | Öffentliche Informationen wie Einschreibung, Verpflegung, Spielmodus, Parken oder Zeitplan. |
| **Interne Notizen** | Nur für die Turnierverwaltung; niemals für Informationen verwenden, die Teilnehmer sehen sollen. |

**Beispiel:** Für einen Vereinsspieltag wird im Feld „Ort" der Vereinsname eingetippt und der Vereins-Spielort aus den Vorschlägen gewählt. Dadurch erscheinen Verein, Adresse und Kartenposition automatisch korrekt; beim späteren Bearbeiten bleibt die Verknüpfung mit dem Spielort erhalten, und manuell angepasste Koordinaten gehen bei einer Ortsänderung nicht verloren. Die Spielfläche ist nur dann ein eigener Marker in der Platzkarte, wenn sie räumlich getrennt vom Verein gepflegt wurde. In die Beschreibung kommt „Einschreibung bis 09:30 Uhr, Spielbeginn 10:00 Uhr; Verpflegung vor Ort".

## Formation, Anmeldeart und Turniersystem

Diese drei Einstellungen gehören zusammen:

| Einstellung | Legt fest |
|---|---|
| **Formation** | Wie viele Spieler ein Team hat: Tête, Doublette, Triplette oder „Andere". |
| **Anmeldetyp** | Wann und wie Teams gebildet werden: Formée, Mêlée oder Supermêlée. |
| **Turniersystem** | Wie die Teams gegeneinander spielen, etwa Schweizer, Formule X, Poule A/B oder K.-o. |

### Formation

- **Tête:** ein Spieler pro Team. Der Anmeldetyp ist fest auf Formée gesetzt.
- **Doublette:** zwei Spieler pro Team.
- **Triplette:** drei Spieler pro Team.
- **Andere:** für Sonderformate; die genaue Zusammensetzung gehört in die Beschreibung. Anmeldetyp und Turniersystem sind frei wählbar wie bei Doublette/Triplette; bei der Anmeldung gibt es weiterhin kein Partner-Feld. Gemeldet wird ein **Teamname** mit einer Kontaktperson: **Teamname abfragen** ist dabei immer eingeschaltet, und der Teamname ist Pflicht. Im LibreOffice-Turnierdokument entspricht das der Formation „Nur Teamname“.

Sobald für das Turnier aktive Anmeldungen oder Wartelistenplätze vorliegen, ist die Formation gesperrt: Das Feld ist ausgegraut mit dem Hinweis „Die Formation kann nicht mehr geändert werden, weil bereits Anmeldungen vorliegen." Das gilt auch für Änderungen aus einem verbundenen Turnierdokument.

### Anmeldetyp

- **Formée:** Spieler melden sich bereits als feste Mannschaft an. Geeignet für klassische Doublette- und Triplette-Turniere.
- **Mêlée:** Spieler melden sich einzeln an. Vor Turnierbeginn werden Teams ausgelost und bleiben anschließend fest.
- **Supermêlée:** Spieler melden sich einzeln an; die Teams werden vor jeder Runde neu ausgelost. Diese Einstellung verwendet automatisch das Turniersystem „Rangliste".

### Turniersystem

Zur Auswahl stehen Formule X, Jeder gegen Jeden, K.-o., Kaskaden-KO, Liga, Maastrichter, Poule A/B, Schweizer und Trip-Tête. **Rangliste** gibt es nur zusammen mit dem Anmeldetyp Supermêlée, **Trip-Tête** nur mit der Formation Triplette (zwei Spieler eines Teams spielen Doublette, der dritte Tête). Online durchführen lassen sich Schweizer, Formule X, Jeder gegen Jeden und K.-o. (jeweils mit Formée oder Mêlée) sowie Supermêlée; siehe [Turniersystem und Online-Durchführung](#turniersystem-und-online-durchführung) und [Turnier starten](Turnier-starten). Bei K.-o. wird zusätzlich festgelegt, ob ein Spiel um Platz 3 ausgetragen wird (**Spiel um Platz 3 austragen**). Formule X hat keine feste Rundenzahl, die Turnierverwaltung schließt das Turnier selbst ab.

Bei **Schweizer** lässt sich der Ranglistenmodus wählen:

- **Mit Buchholz und Feinbuchholz:** Rangfolge berücksichtigt zusätzlich die Stärke der Gegner über Buchholz und Feinbuchholz.
- **Ohne Buchholz:** Rangfolge ohne diese Zusatzwerte.

Dieser Modus kann nicht mehr geändert werden, sobald das Turnier läuft oder abgeschlossen ist.

**Beispiel:** Für ein offenes Doublette-Turnier mit festen Teams: Formation „Doublette", Anmeldetyp „Formée", Turniersystem „Schweizer". Für einen lockeren Einzelspielertag: Formation „Doublette", Anmeldetyp „Supermêlée"; das System steht dann auf Rangliste.

### Gültige Kombinationen

| Formation | Anmeldetyp | Turniersystem |
|---|---|---|
| Tête | Formée | alle außer Rangliste und Trip-Tête |
| Tête | Mêlée oder Supermêlée | **nicht möglich** |
| Doublette / Andere | Formée oder Mêlée | alle außer Rangliste und Trip-Tête |
| Triplette | Formée oder Mêlée | alle außer Rangliste |
| Doublette / Triplette | Supermêlée | **nur Rangliste** |

Die Anwendung verhindert unzulässige Kombinationen bereits im Formular: Bei Tête ist der Anmeldetyp fest auf Formée beschränkt; bei „Andere" ist er frei wählbar. Wird bei Tête Supermêlée gewählt, springt die Formation automatisch auf Doublette und das Turniersystem fest auf Rangliste. Wechselst du von Supermêlée zu einem anderen Anmeldetyp, springt das Turniersystem auf Formule X. Wählst du Trip-Tête, springt die Formation auf Triplette und lässt sich nicht mehr umstellen. Ein direkter Versuch mit einer nicht erlaubten Kombination wird zusätzlich beim Speichern mit einer Fehlermeldung abgelehnt.

Ältere Turniere, die noch mit einer heute nicht mehr erlaubten Kombination angelegt wurden, bleiben bearbeitbar, solange Formation, Anmeldetyp und Turniersystem unverändert bleiben.

### Turniersystem und Online-Durchführung

Liga, Poule A/B, Kaskaden-KO und Trip-Tête lassen sich anlegen, und die Online-Anmeldung funktioniert auch für sie. Runden und Ergebnisse lassen sich online aber nicht führen; das übernimmt **PTM Desktop**, der [Pétanque-Turnier-Manager für LibreOffice Calc](https://github.com/michaelmassee/Petanque-Turnier-Manager). Damit das niemand erst am Turniertag merkt, ist es für die Turnierleitung deutlich gekennzeichnet:

- **Im Formular** erscheint unter Formation, Anmeldetyp und Turniersystem ein roter Hinweis **✕ Nicht online durchführbar** mit den online unterstützten Systemen und dem Link **PTM Desktop entdecken**.
- **In der Turnierliste** der Turnierverwaltung trägt das Turnier ein rotes Kennzeichen **✕ Nicht online durchführbar**.
- **Unter [Turnier starten](Turnier-starten)** steht es rot markiert in der Auswahl; statt „Turnier starten" erscheint derselbe rote Hinweis.

Turniere, die mit einem Turnierdokument verbunden sind, und Kalendereinträge sind nicht gekennzeichnet. Teilnehmer und Besucher sehen die Kennzeichnung nirgends.

## Status und Sichtbarkeit

### Status

| Status | Wirkung |
|---|---|
| **Entwurf** | Nicht öffentlich sichtbar; ideal während der Vorbereitung. |
| **Anmeldung offen** | Anmeldungen können eingehen, wenn die Zeit- und Platzbedingungen ebenfalls erfüllt sind. |
| **Läuft** | Das Turnier befindet sich im Spielbetrieb. Neue Runden werden im Bereich „Turnier starten" verwaltet. |
| **Abgeschlossen** | Das Turnier ist beendet und wird nicht mehr als kommendes Turnier geführt. |

Der Status „Anmeldung offen" allein genügt nicht: Ein eingestellter Anmeldebeginn darf nicht in der Zukunft liegen und eine Meldefrist darf nicht überschritten sein.

### Angezeigter Anmeldestand

In der Turnierliste, auf den Turnierkarten der Startseite und auf der Turnierseite zeigt ein farbiges Status-Badge, was für Interessierte tatsächlich gilt:

| Farbe | Beispiel | Bedeutung |
|---|---|---|
| Grün | „12 von 32 Plätzen frei" bzw. „12 angemeldet" | Es sind noch Startplätze frei (ohne Obergrenze wird die Zahl der Anmeldungen genannt). |
| Orange | „Anmeldung Warteliste möglich" | Alle Plätze sind belegt, die Warteliste ist aber aktiviert und nimmt Meldungen an – auch wenn noch niemand darauf steht. |
| Rot | „Anmeldung nicht mehr möglich", „Anmeldung geschlossen" | Meldefrist abgelaufen oder ausgebucht ohne Warteliste (der Grund „Anmeldeschluss abgelaufen" bzw. „ausgebucht" steht unter dem Text), manuell geschlossen oder Turnier begonnen. |
| Blau | „Anmeldung ab 01.05.2026 08:00" | Die Anmeldung öffnet zu einem späteren Zeitpunkt. |

Entwurf, laufende und abgeschlossene Turniere behalten ihr normales Status-Label. Ist keine Anmeldung möglich, wird der Anmelde-Button auf der Turnierseite ausgeblendet.

### Anmeldung schließen und wieder öffnen

Bei Turnieren mit Status „Anmeldung offen" steht in der Turnierliste **Anmeldung schließen**. Es sperrt neue Anmeldungen einschließlich Warteliste; Sichtbarkeit und bestehende Wartelistenplätze bleiben unverändert. **Anmeldung öffnen** hebt die Sperre wieder auf. Ein Hinweis neben dem Button erklärt, was aktuell gilt, und die Meldung nach dem Umschalten nennt, ob danach wirklich wieder Anmeldungen möglich sind – etwa „Die manuelle Anmeldesperre wurde aufgehoben. Die Meldefrist ist abgelaufen. Für neue Anmeldungen muss sie angepasst werden."

### Laufstatus zurücksetzen

Ein versehentlich gestartetes Turnier lässt sich mit **Laufstatus zurücksetzen** wieder in die Anmeldephase bringen, solange online noch kein Rundenergebnis vorliegt. Die Anmeldung bleibt danach geschlossen, bis sie wieder geöffnet wird.

### Sichtbarkeit

- **Öffentlich:** Das Turnier kann in der öffentlichen Suche erscheinen. Bei offenem Status und aktivierter Online-Anmeldung ist eine öffentliche Anmeldung möglich.
- **Privat:** Das Turnier erscheint nicht in der öffentlichen Suche. Der Veranstalter kann über „Turnier teilen" einen geschützten Freigabe-Link erzeugen und später wieder deaktivieren.

Private Turniere eignen sich zum Beispiel für interne Vereinsturniere, die nicht in der öffentlichen Suche erscheinen, sondern nur von den Personen erreichbar sein sollen, die den Freigabe-Link erhalten.

**Empfehlung:** Ein Turnier erst testen, solange es privat ist. Erst danach veröffentlichen. Ein Entwurf kann nicht geteilt werden.

## QR-Code für die Anmeldung

In der Turnierliste öffnet **QR-Code** den Gestaltungsdialog für einen Anmelde-QR-Code. Er kann als PNG oder SVG heruntergeladen, als Bild geteilt oder als Link kopiert werden. Der Code verwendet einen festen Link des Turniers; Ausdrucke bleiben daher bei Designänderungen gültig. Für private Turniere aktiviert das Öffnen des QR-Codes zugleich die Freigabe für Personen mit dem Code.

Die vollständige Anleitung mit Gestaltungs-, Druck- und Praxisbeispielen steht unter [QR-Code für Turnieranmeldung](QR-Code-fuer-Turnieranmeldung).

## Flyer erstellen

In der Turnierliste öffnet **Flyer erstellen** einen Editor für A4- oder A5-Flyer mit Turnierdaten, Logo und Anmelde-QR-Code. Es stehen mehrere Vorlagen sowie ein eigenes, ausschließlich lokales Hintergrundbild zur Verfügung. Gestaltung und Hintergrund werden automatisch nur auf dem verwendeten Gerät gespeichert; PNG und PDF entstehen im Browser und werden heruntergeladen.

Die vollständige Schritt-für-Schritt-Anleitung mit Beispiel, Hintergrundbild, Transparenz und Aufbewahrung steht unter [Flyer erstellen](Flyer-erstellen).

## Plätze, Warteliste und Anmeldezeitraum

| Einstellung | Wirkung |
|---|---|
| **Max. Meldungen** | Obergrenze für Meldungen. Der Wert `0` bedeutet keine feste Begrenzung. Bei Formée zählt eine Anmeldung als Team; bei Einzelanmeldungen zählt die einzelne Meldung. Zum Schutz vor Missbrauch nimmt ein Turnier unabhängig davon höchstens so viele Meldungen an (inkl. Warteliste), wie das **Teilnehmer-Limit** deines Kontos erlaubt – standardmäßig 70; mehr kann ein Admin in der Benutzerverwaltung freigeben. |
| **Warteliste ermöglichen** | Ist die Obergrenze erreicht, können neue Meldungen auf die Warteliste gelangen. Ohne Warteliste ist die Anmeldung bei voller Kapazität geschlossen. |
| **Automatisch von der Warteliste nachrücken** | Freie Startplätze werden vor dem Turnierstart nach VIP-Stufe (Gold, Silber, Bronze, ohne VIP) und innerhalb einer Stufe nach Meldezeitpunkt aufgefüllt. Ausgeschaltet bleibt die allgemeine automatische Nachbesetzung aus; eine gezielte VIP-Bearbeitung kann weiterhin einen Platz vergeben oder eine niedrigere Stufe verdrängen. |
| **Anmeldung möglich ab** | Startzeitpunkt der Online-Anmeldung. Vorher sehen Interessierte noch keine aktive Anmeldung. |
| **Meldefrist** | Endzeitpunkt der Online-Anmeldung. Danach werden keine neuen Online-Meldungen angenommen. |
| **Anmeldungen vor der Bestätigung durch den Turnierleiter prüfen** | Neue Meldungen stehen zunächst auf „Offen" und müssen in der Anmeldungsverwaltung bestätigt werden. Ohne diese Prüfung können zulässige Meldungen direkt bestätigt werden. |

Alle Zeitangaben gelten am Turnierort; die Anwendung ordnet sie automatisch der passenden Zeitzone zu.

**Beispiel:** 32 Startplätze, Warteliste aktiv, Anmeldebeginn 1. Mai um 08:00 Uhr und Meldefrist 14. Juni um 18:00 Uhr. Ohne VIP-Sonderfälle belegen die ersten 32 zulässigen Meldungen Plätze; danach können Meldungen auf die Warteliste. Storniert ein Team, rückt bei aktivierter Nachrückoption die höchste VIP-Stufe nach, innerhalb einer Stufe die älteste Meldung. Mit Bestätigungspflicht muss die Turnierleitung den Nachrücker anschließend bestätigen; ohne Bestätigungspflicht ist er sofort bestätigt.

### VIP-Stufen bei der Anmeldung

Die VIP-Stufe wird unter **Anmeldungen** pro Meldung vergeben. Es gilt **Gold → Silber → Bronze → ohne VIP**. Bei vollem Turnier kann eine höhere Stufe eine niedrigere verdrängen: mit Warteliste auf die Warteliste, ohne Warteliste in den Status **Storniert**. Gleiche und höhere Stufen bleiben geschützt. Bestehende VIP-Meldungen wurden bei der Umstellung zu Gold.

> **Die neue VIP-Logik vor der Verwendung im Turnier in einem privaten Testturnier prüfen.** Die Auswahl in der Meldezeile speichert sofort und kann Statusänderungen und E-Mails auslösen. Anleitung, Beispiele und Testfälle: [VIP-Stufen: Gold, Silber und Bronze](VIP-Stufen).

## Startgeld und Tarife

| Einstellung | Wirkung |
|---|---|
| **Startgeld** | Regulärer Betrag pro Meldung in der gewählten Währung. |
| **Währung** | Währung des Startgelds und aller Tarife, standardmäßig EUR. |
| **Ermäßigte Startgelder** | Bis zu zehn zusätzliche Tarife mit Name und Betrag, zum Beispiel „Jugend" oder „Vereinsmitglied". |
| **Für neue Meldungen verfügbar** | Deaktivierte Tarife bleiben für bestehende Daten erhalten, werden neuen Anmeldungen aber nicht mehr angeboten. |

Jeder zusätzliche Tarif hat diese Attribute:

| Attribut | Beschreibung |
|---|---|
| **Tarifname** | Pflichtfeld mit der verständlichen Bezeichnung, etwa „Jugend U18", „Vereinsmitglied" oder „Schüler". Er erscheint bei der Anmeldung und in der geschützten Meldeliste. |
| **Startgeld** | Betrag dieses Tarifs in der oben gewählten Währung. Der Betrag gilt pro Person, nicht pro Team. |
| **Für neue Meldungen verfügbar** | Steuert, ob der Tarif bei neuen Online- und manuellen Meldungen auswählbar ist. Deaktivieren ist sinnvoll, wenn eine Ermäßigung abgelaufen ist. |

Gibt es mehrere aktive Tarife, wählt jede angemeldete Person ihren Tarif selbst. Bei genau einem aktiven Tarif ordnet die Anwendung ihn automatisch zu; bei keinem aktiven Tarif wird kein Startgeld-Tarif ausgewählt. Ein nicht mehr benötigter zusätzlicher Tarif kann über **Tarif entfernen** gelöscht werden. Bereits gespeicherte Tarifauswahlen in Anmeldungen bleiben dabei als Name- und Betragssnapshot erhalten. Die Plattform erfasst die Tarifauswahl, die tatsächliche Zahlung und Kontrolle am Turniertag bleibt Aufgabe des Veranstalters.

**Beispiel:** Regulär 10 EUR, „Jugend U18" 5 EUR. Nach Ende der Jugend-Meldephase wird der Jugendtarif deaktiviert, ohne frühere Anmeldungen zu verändern.

## Zusätzliche Teilnehmerfragen

Unter **Zusätzliche Teilnehmerfragen** können bis zu zehn Fragen angelegt werden: freiwillige Ankreuzfragen, etwa „Ich benötige einen Stellplatz“, oder Auswahlfragen mit genau einer Antwort pro Spieler, etwa zur Essensart. Jede Frage hat einen **Fragetext** als Pflichtfeld (2 bis 250 Zeichen). Die Nummerierung „Frage 1", „Frage 2" und so weiter dient nur der Bearbeitung; maßgeblich für Teilnehmer ist der eingegebene Fragetext.

Die Fragen erscheinen bei der Online- und der manuellen Anmeldung für jeden tatsächlich gemeldeten Spieler: Hauptspieler sowie – bei Formée-Teams – Partner und Partner 2. Eine nicht angekreuzte Checkbox bedeutet keine bejahende Antwort; sie blockiert die Anmeldung nicht. Die Turnierleitung sieht bejahte Antworten mit der zugehörigen Person in der Anmeldungsverwaltung und im CSV-Export.

Über den **Fragetyp** wird aus einer Frage eine **Auswahl (Pflicht)**, etwa „Essen“ mit den Einträgen „Schinken-Salami-Pizzabrötchen“, „Vegetarische Pizzabrötchen“ und „Ich möchte nichts essen“. Eine Auswahlfrage hat 2 bis 20 Einträge (je bis 80 Zeichen), die mit **Eintrag hinzufügen** und **Eintrag entfernen** gepflegt werden. Bei der Online-Anmeldung muss jeder gemeldete Spieler genau einen Eintrag wählen; das Feld startet leer mit „Bitte wählen …“, damit niemand ungefragt einem Eintrag zugerechnet wird. Trägt die Turnierleitung eine Meldung selbst ein, ist die Auswahl freiwillig. In den **Anmeldungen** steht über der Liste die Zählung je Eintrag (z. B. für den Einkauf) sowie die Zahl der Spieler **ohne Auswahl**.

Die Schritt-für-Schritt-Anleitung [Fragetyp „Auswahl“: eine Antwort pro Spieler](Fragetyp-Auswahl) zeigt am Pizzabrötchen-Beispiel, wie drei einzelne Checkboxen durch eine eindeutige Auswahl ersetzt werden und wie der Thekendienst die Mengen abliest.

Nicht mehr benötigte Fragen lassen sich mit **Frage entfernen** löschen. Bereits gespeicherte Antworten zu dieser Frage – bzw. bei **Eintrag entfernen** zu diesem Eintrag – werden dann aus den Anmeldungen entfernt; deshalb sollte eine Frage erst nach der Auswertung gelöscht werden.

## Angaben im Anmeldeformular

| Einstellung | Wirkung |
|---|---|
| **Lizenznummer erforderlich** | Jede Online-Meldung muss eine Lizenznummer angeben. Auch bei der Schnellaufnahme unter [Turnier starten](Turnier-starten) wird sie dann verlangt. |
| **Telefonnummer erforderlich** | Das Feld **Telefonnummer** im Anmeldeformular wird zur Pflichtangabe. Ohne Haken bleibt es optional. |
| **Teamname abfragen** | Ergänzt das Anmeldeformular um einen freiwilligen Teamnamen zusätzlich zu den Spielern. Sinnvoll für Formée-Teams. Bei der Formation „Andere“ immer eingeschaltet, der Teamname ist dann Pflicht. Bei einem verbundenen Turnierdokument stellt das Dokument diesen Schalter ein. |
| **Meldeliste öffentlich sichtbar** | Erlaubt die öffentliche Anzeige der Meldeliste. Der Turnierersteller bestätigt dabei, für die Veröffentlichung verantwortlich zu sein und Teilnehmer entsprechend zu informieren. Unbestätigte Meldungen erscheinen dort nicht; die Warteliste wird als eigener Abschnitt angezeigt. |

**Live-Ansicht** und **Ergebnismeldung durch Spieler** stehen nicht in diesem Formular, sondern unter [Turnier starten → Live-Ansicht und Ergebnismeldung](Turnier-starten#live-ansicht-und-ergebnismeldung). Bei einem mit einem Turnierdokument verbundenen Turnier stellt die Turnierleitung sie im Dokument ein.

Private Hinweise aus der Anmeldung bleiben ausschließlich in der geschützten [Anmeldungsverwaltung](Anmeldungen-und-Warteliste).

## Kontakt, Website und Bilder

| Einstellung | Verwendung |
|---|---|
| **Kontaktname** | Ansprechpartner auf der Turnierseite. |
| **Kontakt-E-Mail** | Öffentliche Kontaktmöglichkeit für Fragen zum Turnier. |
| **Kontakt-Telefon** | Zusätzliche öffentliche Kontaktmöglichkeit. |
| **Website** | Link zu Turnier-, Vereins- oder Ausschreibungsseite. |
| **Logo-Bildlink** | Öffentliche URL zu einem Turnier- oder Vereinslogo. |
| **Flyer-Bildlink** | Öffentliche URL zu einem Flyer oder Veranstaltungsbild. |
| **WhatsApp-Gruppe (Einladungslink)** | Einladungslink zu einer WhatsApp-Gruppe des Turniers. Er wird nicht öffentlich angezeigt, sondern in jede E-Mail an die Gemeldeten und ihre Teammitglieder eingefügt. |

Die Kontakt-Telefonnummer wird beim Anlegen aus der Mobilnummer im eigenen [Profil](Benutzerkonto-und-Profil) vorbelegt, sofern dort eine hinterlegt ist. Ist eine Kontakt-E-Mail eingetragen, bietet die Turnierseite den Besuchern **E-Mail an die Turnierleitung** an.

Für Website und Bilder nur dauerhaft erreichbare `https://`-Links verwenden. Keine privaten Dateien oder Zugangsdaten in URLs eintragen.

## Berechtigungen und Zusammenarbeit

Der Ersteller ist Eigentümer des Turniers und kann die zugehörigen Anmeldungen verwalten. Der Eigentümer kann weitere Bearbeiter einbinden; diese dürfen das Turnier im freigegebenen Umfang mitbetreuen. Im Bearbeiten-Dialog wählt er dafür registrierte Benutzer aus; Benutzer erscheinen mit ihrem eindeutigen Benutzernamen (@name), damit gleichnamige Personen unterscheidbar sind. Die Turnierseite nennt, von wem das Turnier erstellt wurde.

Administratoren können bei Bedarf den Eigentümer eines Turniers wechseln. Das ist beispielsweise sinnvoll, wenn die Turnierleitung wechselt. Der Eigentümerwechsel sollte erst erfolgen, nachdem geprüft wurde, dass der neue Eigentümer das richtige Benutzerkonto hat.

## Turnier duplizieren

Über **Duplizieren** in der Turnierliste lässt sich ein bestehendes Turnier als Vorlage für ein neues verwenden, etwa für eine wiederkehrende Veranstaltung:

- Die Kopie übernimmt alle Eckdaten (Ort, Formation, Anmeldetyp, Turniersystem, Startgeld/Tarife, Zusätzliche Teilnehmerfragen, Kontakt- und Präsentationsangaben) sowie die Bearbeitungsrechte des Originals.
- Der Status der Kopie wird immer auf **Entwurf** zurückgesetzt, unabhängig vom Status des Originals.
- Anmeldungen werden **nicht** mitkopiert; die Kopie startet ohne Teilnehmer und ohne Warteliste.
- Der Name erhält den Zusatz „ Kopie #1", bei wiederholtem Duplizieren fortlaufend „ Kopie #2", „ Kopie #3" und so weiter. Wird eine bereits kopierte Kopie erneut dupliziert, zählt die Nummerierung vom ursprünglichen Namen aus weiter, statt „ Kopie #1 Kopie #1" anzuhängen.

Nach dem Duplizieren empfiehlt es sich, Datum, Anmeldezeitraum und Sichtbarkeit der Kopie zu prüfen und bei Bedarf anzupassen, bevor sie veröffentlicht wird.

## Prüfliste vor der Veröffentlichung

- Sind Name, Datum, Startzeit und Ort korrekt?
- Passen Formation, Anmeldetyp und Turniersystem zusammen?
- Sind maximale Meldungen, Warteliste, Anmeldebeginn und Meldefrist bewusst gesetzt?
- Wurden Startgeld, mögliche Tarife und Lizenzpflicht geprüft?
- Sind Kontaktangaben und öffentliche Links wirklich für die Veröffentlichung bestimmt?
- Ist die Meldeliste nur dann öffentlich, wenn die erforderliche Information der Teilnehmer sichergestellt ist?
- Ist der Status „Anmeldung offen" und die Sichtbarkeit „Öffentlich" erst gesetzt, wenn alles geprüft ist?

Nach der Veröffentlichung regelmäßig die [Anmeldungen und Warteliste](Anmeldungen-und-Warteliste) kontrollieren. Am Turniertag erfolgt der nächste Schritt unter [Turnier starten](Turnier-starten).
