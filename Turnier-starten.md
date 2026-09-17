# Turnier starten

Für geeignete eigene Turniere steht im Hauptmenü der Bereich „Turnier starten" zur Verfügung. Hier wird aus den bestätigten Meldungen der tatsächliche Spieltag vorbereitet: Teilnehmer werden als aktiv oder inaktiv markiert, Runden erzeugt, Ergebnisse erfasst und die Rangliste fortgeschrieben.

Ein Turnier erscheint nur dann in der Auswahl dieses Bereichs, wenn eine von zwei Konstellationen aus Turniersystem, Anmeldetyp und Formation zutrifft:

- Turniersystem **Schweizer** mit Anmeldetyp **Formée** (jede Formation) oder Anmeldetyp **Mêlée** (Doublette oder Triplette, feste Teams über das ganze Turnier; bei Formation „Andere" werden die Mêlée-Teams wie bei Doublette zu zweit gebildet), oder
- Turniersystem **Rangliste** mit Anmeldetyp **Supermêlée** (Doublette, Triplette oder „Andere" – bei „Andere" gilt dieselbe Grundteamgröße wie bei Triplette; Supermêlée verwendet immer Rangliste, siehe [Turnierverwaltung](Turnierverwaltung#formation-anmeldeart-und-turniersystem)). Die Teamgröße wird dabei pro Runde automatisch an die aktive Teilnehmerzahl angepasst: Geht die Anzahl nicht glatt in 2er- bzw. 3er-Teams auf, bildet die Auslosung einzelne „Ausnahme-Spiele" mit einer abweichenden Teamgröße, damit alle aktiven Spieler eingeteilt werden.

Alle anderen Turniersysteme (K.-o., Liga, Formule X, Poule A/B, Maastrichter, Jeder-gegen-Jeden, Kaskaden-KO und Trip-Tête) lassen sich beim Anlegen eines Turniers zwar auswählen (siehe dort die Tabelle „Gültige Kombinationen"), aber noch nicht online durch Runden führen. Für diese Formate steht der [Pétanque-Turnier-Manager für LibreOffice Calc](https://github.com/michaelmassee/Petanque-Turnier-Manager) zur Verfügung – die Desktop-Version, die alle Turniersysteme beherrscht.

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

Bei Schweizer-Mêlée-Turnieren müssen vor der ersten Runde zunächst die Mêlée-Teams ausgelost werden. Erst anschließend kann die Runde erzeugt werden.

### 4. Ergebnisse eintragen

In der offenen Runde werden die Punkte beider Teams eingetragen und anschließend gespeichert. Unentschieden sind nicht zulässig. Ein bereits gespeichertes Ergebnis kann korrigiert werden.

Sind alle Begegnungen einer Runde erfasst, ist sie abgeschlossen. Erst dann wird „Nächste Runde starten" freigegeben. Das verhindert, dass Paarungen der folgenden Runde auf unvollständigen Ergebnissen beruhen.

### 5. Nächste Runde und Rangliste

Vor jeder weiteren Auslosung nochmals die aktiven Teilnehmer kontrollieren. Danach „Nächste Runde starten" wählen. Die Paarungen und die Rangliste werden mit den Ergebnissen der abgeschlossenen Runden fortgeschrieben.

Vergangene Runden bleiben aufklappbar. Die Rangliste kann ebenfalls aufgeklappt werden. Im Schweizer System werden – je nach Turniereinstellung – Buchholz- und Feinbuchholz-Werte angezeigt.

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

## Besonderheit Mêlée und Supermêlée

Bei einem Schweizer-Mêlée-Turnier werden vor der ersten Runde die Mêlée-Teams per „Mêlée-Teams auslosen" gebildet. Dafür werden mindestens sechs Teams benötigt:

- Doublette: mindestens 12 aktive, bestätigte Spieler
- Triplette: mindestens 18 aktive, bestätigte Spieler

Erst nach der Team-Auslosung kann die erste Runde gestartet werden. Werden Teilnehmer später aktiv oder inaktiv gesetzt, sollte die Turnierleitung vor der nächsten Auslosung prüfen, ob die Teamaufteilung weiterhin sinnvoll ist.

## Praxisbeispiel: Schweizer System

Ein Doublette-Turnier beginnt mit 32 bestätigten Teams. Beim Einschreiben fehlen drei Teams; diese werden inaktiv gesetzt. Die Turnierleitung startet mit 29 aktiven Teams, erzeugt Runde 1 und erfasst alle Ergebnisse. Vor Runde 2 meldet sich ein fehlendes Team zurück und wird aktiviert. Nach der Kontrolle der Teilnehmerliste wird Runde 2 erzeugt. Die Rangliste berücksichtigt dabei alle bisher gespielten Begegnungen; das zurückgekehrte Team nimmt erst ab Runde 2 teil.

## Praxisbeispiel: Supermêlée

Für ein Doublette-Supermêlée stehen 16 Spieler bereit. Alle werden aktiv gesetzt und die erste Runde ausgelost. Nach Runde 2 muss ein Spieler gehen: Sein Häkchen wird entfernt, bevor Runde 3 erzeugt wird. Der Spieler bleibt mit seinen bisherigen Ergebnissen in der Historie, wird aber für die neue Runde nicht mehr eingeplant. Kommt später ein neuer Spieler hinzu, kann er über „Spieler hinzufügen" aufgenommen werden und spielt ab der folgenden Runde mit.

## Checkliste vor jeder neuen Runde

- Sind alle Ergebnisse der aktuellen Runde gespeichert?
- Stimmen die aktiven Teilnehmer mit den tatsächlich anwesenden Spielern überein?
- Sind Nachrücker oder neue Teilnehmer ergänzt und aktive Kontrollkästchen korrekt gesetzt?
- Erfüllt die aktive Spielerzahl die Anforderungen von System und Formation?
- Wurde bei Schweizer Mêlée die Team-Auslosung vorgenommen?

Die öffentliche Turnieransicht kann verwendet werden, um Ergebnisse und Ranglisten während des Turniers sichtbar zu machen.
