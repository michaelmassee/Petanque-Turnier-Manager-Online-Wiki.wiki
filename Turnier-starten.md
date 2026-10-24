# Turnier starten

Für geeignete eigene Turniere steht im Hauptmenü der Bereich „Turnier starten" zur Verfügung. Hier wird aus den bestätigten Meldungen der tatsächliche Spieltag vorbereitet: Teilnehmer werden als aktiv oder inaktiv markiert, Runden erzeugt, Ergebnisse erfasst und die Rangliste fortgeschrieben.

Ein Turnier erscheint in der Auswahl dieses Bereichs, wenn sein Turniersystem online durchgeführt werden kann:

| Turniersystem | Anmeldetyp | Mindestanzahl für eine Runde |
|---|---|---|
| **Schweizer** | Formée oder Mêlée | 6 Teams |
| **Formule X** | Formée oder Mêlée | 4 Teams |
| **Jeder gegen Jeden** | Formée oder Mêlée | 3 Teams |
| **K.-o.** | Formée oder Mêlée | 2 Teams |
| **Rangliste** | Supermêlée | 4 Spieler |

- Bei **Mêlée** melden sich Spieler einzeln an; die Teams werden vor der ersten Runde online ausgelost und bleiben danach fest (siehe [Besonderheit Mêlée](#besonderheit-mêlée)). Die Mindestanzahl gilt dann für die ausgelosten Teams.
- Bei **Supermêlée** werden die Teams vor jeder Runde neu gebildet. Geht die Zahl der aktiven Spieler nicht glatt in 2er- bzw. 3er-Teams auf, bildet die Auslosung einzelne „Ausnahme-Spiele" mit abweichender Teamgröße, damit alle aktiven Spieler eingeteilt werden.
- Bei **K.-o.** legt die Turnierverwaltung fest, ob ein **Spiel um Platz 3** ausgetragen wird.
- **Formule X** hat keine feste Rundenzahl: Die Turnierverwaltung lost so viele Runden aus, wie sie spielen möchte, und schließt das Turnier dann mit **Turnier abschließen** ab.

Die übrigen Turniersysteme (Liga, Poule A/B, Maastrichter, Kaskaden-KO und Trip-Tête) lassen sich beim Anlegen eines Turniers zwar auswählen, aber noch nicht online durch Runden führen. Der Bereich nennt solche Turniere mit dem Hinweis, dass ihr Turniertyp nicht unterstützt wird. Für diese Formate steht der [Pétanque-Turnier-Manager für LibreOffice Calc](https://github.com/michaelmassee/Petanque-Turnier-Manager) zur Verfügung; über ein verbundenes Turnierdokument erscheinen auch sie mit Spielplan und Rangliste online (siehe [Desktop-Integration und API](Desktop-Integration-und-API)).

> Ist ein Turnier mit einem LibreOffice-Turnierdokument verbunden, führt das Dokument das Turnier. Online-Start, Auslosung und Ergebniseingabe sind dann in diesem Bereich gesperrt; der Bereich zeigt den Hinweis „Dieses Turnier wird nicht online durchgeführt".

## Grundprinzip: bestätigt und aktiv

Für eine Auslosung zählen nur **bestätigte und aktive** Meldungen.

- **Bestätigt** bedeutet: Die Anmeldung ist verbindlich in der Teilnehmerliste. Ausstehende, stornierte oder reine Wartelisten-Meldungen werden nicht verwendet.
- **Aktiv** bedeutet: Der Teilnehmer spielt am aktuellen Turniertag mit und darf in einer *neu erzeugten* Runde ausgelost werden.
- **Inaktiv** bedeutet: Die bestätigte Meldung bleibt erhalten, nimmt aber an künftigen Auslosungen nicht teil.

Die Anzeige im Bereich „Turnier starten" nennt beide Zahlen, zum Beispiel: „Bestätigte Meldungen: 36 (34 aktiv)". Damit ist vor jeder Auslosung sichtbar, ob die tatsächliche Spielerzahl zur gewünschten Formation passt.

> Eine bereits erzeugte offene Runde wird durch das Umschalten von Aktiv/Inaktiv nicht verändert. Die Einstellung wirkt erst beim Start der nächsten Runde.

## Ablauf am Turniertag

### 1. Turnier auswählen und Teilnehmer prüfen

1. Im Hauptmenü „Turnier starten" öffnen.
2. Das eigene Turnier auswählen.
3. In der aufklappbaren Sektion „Teilnehmer" die bestätigten Meldungen prüfen.
4. Nicht erschienene oder ausgeschiedene Spieler abwählen. Nachrücker und vor Ort gemeldete Spieler bei Bedarf ergänzen.

Erst danach sollte das Turnier gestartet werden. Dadurch entspricht die erste Auslosung der tatsächlich anwesenden Spielerschaft.

### 2. Turnier starten

Mit „Turnier starten" wechselt das Turnier in den laufenden Spielbetrieb. Danach stehen die Teilnehmerverwaltung und die Aktion „Erste Runde starten" zur Verfügung.

Der Start allein erzeugt noch keine Paarungen. So bleibt Zeit für einen letzten Abgleich der anwesenden Teilnehmer.

### 3. Erste Runde erzeugen

„Erste Runde starten" erzeugt die Paarungen anhand der aktiven Teilnehmer und des eingestellten Spielsystems. Die Anwendung prüft vorher die Mindestanzahl und die für die Formation notwendige Teamaufteilung. Falls etwas fehlt, wird der Grund direkt angezeigt.

Bei Mêlée-Turnieren müssen vor der ersten Runde zunächst die Mêlée-Teams ausgelost werden. Erst anschließend kann die Runde erzeugt werden.

### 4. Ergebnisse eintragen

In der offenen Runde werden die Punkte beider Teams eingetragen. Unentschieden sind nicht zulässig.

- **Ergebnis speichern** speichert eine einzelne Partie.
- **Alle speichern** speichert alle eingetippten Ergebnisse der Runde auf einmal. Noch nicht gespeicherte Eingaben bleiben auch beim Aktualisieren der Seite erhalten.
- **Ergebnis ändern** korrigiert ein bereits gespeichertes Ergebnis. Vor dem Überschreiben fragt die Anwendung nach („Für diese Partie liegt bereits ein Ergebnis vor: 13:7. Möchtest du es wirklich überschreiben?"). Hat inzwischen jemand anderes ein anderes Ergebnis gespeichert, wird das Überschreiben abgelehnt und muss erneut bestätigt werden.

**Von Spielern gemeldete Ergebnisse:** Ist in der [Live-Ansicht](Live-Ansicht#ergebnis-melden) die Ergebnismeldung durch Spieler freigeschaltet, erscheinen gemeldete Ergebnisse direkt in der Runde mit dem Hinweis **Ergebnis gemeldet von …**. Meldungen, die seit dem Öffnen der Seite eingegangen sind, tragen zusätzlich die Markierung **Neu**; ein Hinweis oben („Neue Ergebnismeldungen von Teams: 3") verschwindet mit **Gesehen**. Eigentümer und Bearbeiter des Turniers mit eingeschalteten Push-Benachrichtigungen erhalten außerdem eine Push-Nachricht „Ergebnis gemeldet"; ein Klick darauf öffnet direkt den Spielbetrieb des Turniers. Speichert die Turnierleitung das Ergebnis selbst, wird der Hinweis auf den meldenden Spieler entfernt.

Sind alle Begegnungen einer Runde erfasst, ist sie abgeschlossen. Erst dann wird „Nächste Runde starten" freigegeben. Das verhindert, dass Paarungen der folgenden Runde auf unvollständigen Ergebnissen beruhen.

### 5. Nächste Runde und Rangliste

Vor jeder weiteren Auslosung nochmals die aktiven Teilnehmer kontrollieren. Danach „Nächste Runde starten" wählen. Die Paarungen und die Rangliste werden mit den Ergebnissen der abgeschlossenen Runden fortgeschrieben.

Vergangene Runden bleiben aufklappbar. Die Rangliste kann ebenfalls aufgeklappt werden. Sie zeigt je nach Turniersystem die passenden Wertungsspalten, etwa Siege, Niederlagen, Punktedifferenz sowie im Schweizer System – je nach Turniereinstellung – Buchholz und Feinbuchholz.

### 6. Turnier abschließen

Sobald mindestens eine Runde existiert, steht direkt unter „Nächste Runde starten" die Aktion **Turnier abschließen** bereit. Danach können keine weiteren Runden gestartet werden. Fehlen in der aktuellen Runde noch Ergebnisse, ist das Abschließen trotzdem möglich; die Rückfrage weist darauf hin, dass diese Spiele nicht für die Rangliste zählen. Beim Abschließen gehen die üblichen Statusbenachrichtigungen an die Teilnehmer, anschließend öffnet sich die Rangliste mit den Funktionen zum Veröffentlichen.

### 7. Endrangliste veröffentlichen

Nach dem Turnierende kann die Turnierleitung im Bereich **Rangliste** die **Endrangliste veröffentlichen**:

1. Rangliste prüfen.
2. Optional **An alle bestätigten Teilnehmer senden (E-Mail, Postfach, Push)** ankreuzen.
3. **Endrangliste veröffentlichen** wählen.

Die veröffentlichte Endrangliste wird als feste Momentaufnahme gespeichert. Sie erscheint auf der Turnierseite im Reiter **Rangliste** – unabhängig davon, ob die Teilnehmerliste öffentlich ist – und zeigt Vereinslogo und PTM-Logo. Mit **PDF herunterladen** entsteht ein druckfertiges PDF direkt im Browser.

Die Benachrichtigung geht als Postbox-Nachricht, Push und kurze E-Mail mit Link an alle bestätigten Teilnehmer; einen Anhang gibt es nicht. Ein zweiter Versand ist über **Endrangliste erneut veröffentlichen** möglich und muss ausdrücklich bestätigt werden. Bei privaten Turnieren setzt der Versand einen aktiven Freigabe-Link voraus, damit die Teilnehmer die Rangliste öffnen können.

Wird ein abgeschlossenes Turnier wieder geöffnet, zieht die Anwendung die veröffentlichte Endrangliste zurück. Ein späterer erneuter Versand muss wieder bestätigt werden.

## Teilnehmer aktiv oder inaktiv setzen

Die Teilnehmerliste hat bei jeder bestätigten Meldung ein Kontrollkästchen.

| Situation | Aktion | Wirkung |
|---|---|---|
| Spieler ist beim Start nicht erschienen | Häkchen entfernen | Er wird nicht ausgelost. |
| Spieler kommt später | Häkchen setzen, bevor die nächste Runde erzeugt wird | Er nimmt ab der nächsten Auslosung teil. |
| Spieler scheidet vorzeitig aus | Häkchen entfernen | Er bleibt in bisherigen Ergebnissen erhalten, spielt aber keine weitere Runde. |
| Spieler kehrt zurück | Häkchen wieder setzen | Er kann ab der nächsten Runde wieder berücksichtigt werden. |

**Beispiel:** Von 24 bestätigten Spielern fehlen beim Einschreiben zwei. Beide werden auf inaktiv gesetzt; die erste Runde wird mit 22 aktiven Spielern erzeugt. Nach der Mittagspause kommt einer der beiden doch noch. Vor „Nächste Runde starten" wird er wieder aktiviert und nimmt ab dieser Runde teil.

> Bei einer ungeraden oder nicht zur Formation passenden Anzahl zeigt die Anwendung die fehlende Voraussetzung. In diesem Fall sollte die Teilnehmerliste korrigiert oder ein zusätzlicher Teilnehmer ergänzt werden, bevor die Runde erzeugt wird.

## Neue Teilnehmer am Turniertag hinzufügen

Unterhalb der Teilnehmerliste können neue Spieler direkt erfasst werden. Das ist für Nachmeldungen am Platz gedacht.

1. Vorname und Nachname eintragen.
2. Bei Lizenzpflicht zusätzlich die Lizenznummer angeben.
3. „Spieler hinzufügen" wählen.

Der neue Spieler wird als bestätigte Meldung angelegt und ist sofort aktiv. Er wird jedoch erst bei der **nächsten** erzeugten Runde ausgelost; eine bereits offene Runde bleibt unverändert.

**Beispiel:** Nach Runde 1 meldet sich Jana Müller nach. Die Ergebnisse von Runde 1 werden vollständig eingetragen. Jana wird unter „Teilnehmer" ergänzt und ist aktiv. Beim Start von Runde 2 berücksichtigt die Auslosung Jana automatisch.

Bei Doublette oder Triplette sollte eine Nachmeldung als vollständige, bestätigte Team-Meldung über die Anmeldungsverwaltung vorbereitet werden. Die Schnellaufnahme in diesem Bereich ist für einzelne Spieler ausgelegt.

## Besonderheit Mêlée

Bei Mêlée-Turnieren (Schweizer, Formule X, Jeder gegen Jeden oder K.-o.) werden vor der ersten Runde die Teams per **Mêlée-Teams auslosen** gebildet. Die Mindestzahl des Turniersystems gilt für die Teams, beim Schweizer System also zum Beispiel:

- Doublette: mindestens 12 aktive, bestätigte Spieler (6 Teams)
- Triplette: mindestens 18 aktive, bestätigte Spieler (6 Teams)

Die Auslosung folgt der Mêlée-Übernahme des LibreOffice-Hauptprogramms:

- Gemischt werden nur aktive Spieler, die noch kein Team haben. Bereits ausgeloste Teams bleiben bestehen; neue Teams werden angehängt. Geht die Zahl nicht auf, bleiben die zuletzt angemeldeten Spieler vorerst ohne Team.
- Spieler mit derselben Setzposition (größer 0) kommen nicht ins selbe Team; das Team erhält die niedrigste Setzposition seiner Mitglieder.
- Die Durchführung zeigt vor Runde 1 die **Ausgelosten Mêlée-Teams** mit ihren Mitgliedern und einen Hinweis wie „6 Mêlée-Teams ausgelost, insgesamt 6 Teams. 1 aktive Spieler ohne Team."
- **Auslosung zurücksetzen** löst alle Teams wieder auf.

Verlässt ein ausgelostes Mitglied vor der ersten Runde das Feld (storniert, inaktiv gesetzt, gelöscht oder verdrängt), wird sein Team automatisch aufgelöst; die übrigen Mitglieder kommen in die nächste Auslosung. Neu hinzugefügte Spieler spielen erst mit, wenn sie per „Mêlée-Teams auslosen" einem Team zugeteilt sind.

Ab der ersten Runde stehen die Teams fest. Neue Spieler werden dann keinem Team mehr zugeteilt und spielen nicht mit. Teampartner sehen ihr ausgelostes Team auch in der [Live-Ansicht](Live-Ansicht).

## Besonderheit Supermêlée

Bei Supermêlée wird vor jeder Runde neu ausgelost. Die Auslosung entspricht der des LibreOffice-Hauptprogramms:

- Niemand spielt zweimal mit demselben Partner, und Spieler mit derselben Setzposition (größer 0) kommen nicht ins selbe Team.
- Spieler, die sich schon in einer früheren Partie gegenüberstanden, werden möglichst getrennt; Gegnerwiederholungen werden minimiert.
- Ausnahme-Teams mit abweichender Teamgröße werden fair auf die Spieler verteilt, die bisher am seltensten davon betroffen waren.

In der Rangliste stehen alle aktiven Spieler, auch wenn sie noch keine Partie gespielt haben. Eine vollständig eingetragene Runde, in der ein aktiver Spieler nicht gespielt hat, zählt für ihn als 0:13.

## Praxisbeispiel: Schweizer System

Ein Doublette-Turnier beginnt mit 32 bestätigten Teams. Beim Einschreiben fehlen drei Teams; diese werden inaktiv gesetzt. Die Turnierleitung startet mit 29 aktiven Teams, erzeugt Runde 1 und erfasst alle Ergebnisse. Vor Runde 2 meldet sich ein fehlendes Team zurück und wird aktiviert. Nach der Kontrolle der Teilnehmerliste wird Runde 2 erzeugt. Die Rangliste berücksichtigt dabei alle bisher gespielten Begegnungen; das zurückgekehrte Team nimmt erst ab Runde 2 teil.

## Praxisbeispiel: Supermêlée

Für ein Doublette-Supermêlée stehen 16 Spieler bereit. Alle werden aktiv gesetzt und die erste Runde ausgelost. Nach Runde 2 muss ein Spieler gehen: Sein Häkchen wird entfernt, bevor Runde 3 erzeugt wird. Der Spieler bleibt mit seinen bisherigen Ergebnissen in der Historie, wird aber für die neue Runde nicht mehr eingeplant. Kommt später ein neuer Spieler hinzu, kann er über „Spieler hinzufügen" aufgenommen werden und spielt ab der folgenden Runde mit.

## Checkliste vor jeder neuen Runde

- Sind alle Ergebnisse der aktuellen Runde gespeichert?
- Stimmen die aktiven Teilnehmer mit den tatsächlich anwesenden Spielern überein?
- Sind Nachrücker oder neue Teilnehmer ergänzt und aktive Kontrollkästchen korrekt gesetzt?
- Erfüllt die aktive Spielerzahl die Anforderungen von System und Formation?
- Wurde bei Mêlée die Team-Auslosung vorgenommen?

Während des Turniers zeigt die öffentliche Turnierseite im Reiter **Spielplan** die Runden und den aktuellen Stand; gemeldete Spieler sehen ihre Partien in der [Live-Ansicht](Live-Ansicht), sofern sie in der Turnierverwaltung freigeschaltet ist. Nach dem Turnier ersetzt die veröffentlichte Endrangliste den Spielplan auf der Turnierseite.
