# Anmeldungen und Warteliste

Im Bereich „Anmeldungen" wird zunächst ein eigenes Turnier ausgewählt. Die Turnierauswahl ist durchsuchbar; mit dem Stern lassen sich häufig genutzte Turniere als Favoriten oben anheften. Die Liste enthält die zugehörigen Meldungen mit ihrem Status und den für die Durchführung notwendigen Angaben; Zeilen sind zur besseren Lesbarkeit abwechselnd hinterlegt.

## Mögliche Status

| Status | Bedeutung |
|---|---|
| Offen | Die Meldung wartet auf die Freigabe durch die Turnierleitung. |
| Bestätigt | Der Startplatz ist bestätigt. |
| Warteliste | Die Meldung wartet auf einen Startplatz; Nachrücken richtet sich nach VIP-Stufe, Meldezeitpunkt und Turniereinstellungen. |
| Storniert | Die Meldung nimmt nicht mehr teil. |
| Abgelehnt | Die Turnierleitung hat die Meldung abgelehnt. |

Die Turnierleitung kann Meldungen bestätigen, auf die Warteliste setzen, stornieren oder ablehnen. Wie Status, VIP, Warteliste und Bestätigung zusammenspielen, zeigt die [Anmeldelogik im Überblick](#anmeldelogik-im-überblick).

## Meldungen ablehnen

Offene Meldungen lassen sich direkt in der Liste mit **Ablehnen** zurückweisen – nicht nur im Freigabe-Eingang, der über die Postbox geöffnet wird. Im Dialog **Anmeldung ablehnen** kann ein **Ablehnungsgrund** angegeben werden; er ist optional und wird nur dem betroffenen Team mitgeteilt.

Abgelehnte Meldungen gelten als inaktiv: Sie blockieren keinen Teamnamen, zählen nicht als Teilnehmer und haben keinen Zugang zur Live-Ansicht. Wird der Status später wieder geändert, entfallen Grund und Zeitpunkt der Ablehnung.

## Filter

Über der Liste stehen eine Suche (**Name oder Team suchen**) und Filter für Status, Tarif, Teilnehmerfragen, Nachrichten an die Turnierleitung und VIP (**Alle Meldungen**, **Nur VIP**, **Ohne VIP**, **VIP Gold**, **VIP Silber**, **VIP Bronze**). Alle Filter werden gemeinsam zurückgesetzt und beim Wechsel des Turniers geleert.

## Meldungen bearbeiten

In der geschützten Liste lassen sich die Angaben einer Anmeldung prüfen und bei Bedarf korrigieren. Je nach Turnierkonfiguration gehören dazu Spieler- und Teamnamen, Verein, Lizenznummern, Kontaktdaten, Startgeld-Tarife pro Spieler, zusätzliche Teilnehmerfragen und private Nachricht an die Turnierleitung.

Der gewählte Tarif wird mit Name und Betrag bei der Anmeldung gespeichert. Auch wenn ein Veranstalter einen Tarif später umbenennt, deaktiviert oder entfernt, bleiben bereits gespeicherte Tarifangaben nachvollziehbar.

Teilnehmerfragen werden für Hauptspieler und – bei Formée-Teams – für die jeweiligen Partner getrennt angezeigt. Die Antworten sind in der Liste und im CSV-Export sichtbar. Wird eine Frage in der Turnierverwaltung entfernt, entfernt die Anwendung auch die dazugehörigen Antworten aus bestehenden Anmeldungen.

Bei Auswahlfragen (z. B. Essen) zeigt die Liste darüber die Zählung je Eintrag über offene und bestätigte Meldungen, ohne Warteliste, und wie viele Spieler noch **ohne Auswahl** sind – etwa ältere oder von der Turnierleitung eingetragene Meldungen. Der Filter **Frage beantwortet** bietet jeden Eintrag einzeln an, der CSV-Export enthält den gewählten Eintrag.

Das Beispiel [Fragetyp „Auswahl“: Pizzabrötchen für den Turniertag](Fragetyp-Auswahl) erklärt die Einrichtung, getrennte Antworten pro Spieler und die Mengenplanung für den Thekendienst.

Die Funktion „Alle bestätigen" ist sinnvoll, wenn keine manuelle Prüfung erforderlich ist und die offenen Meldungen bereits vollständig kontrolliert wurden. Bei Lizenzpflicht, unvollständigen Teams oder besonderen Zahlungsbedingungen sollten Meldungen einzeln geprüft werden.

Über die Auswahl **VIP-Stufe** in jeder Zeile (oder im Bearbeiten-Dialog) bekommt eine Meldung Vorrang, etwa für Ehrengäste, Sponsoren oder Titelverteidiger. Es gibt drei Stufen: **VIP Gold** vor **VIP Silber** vor **VIP Bronze** vor Meldungen **ohne VIP**. Die Zwischenstufen passen z. B., wenn bei einer Doublette nur ein Spieler Vorrang hat („halbes VIP“). Die Stufe gilt für die gesamte Meldung und wird von der Turnierleitung vergeben; sie wird nicht automatisch aus den Spielern ermittelt. Bisherige VIP-Meldungen wurden bei der Umstellung zu Gold. VIP-Meldungen tragen in der Verwaltung und in der öffentlichen Meldeliste ein Badge in der Farbe ihrer Stufe; das **?** neben der Auswahl erklärt die Regeln.

> **Die Auswahl in der Meldezeile speichert sofort. Prüfe die neue VIP-Logik vor dem Einsatz im Turnier in einem privaten Testturnier.** VIP kann andere Meldungen verdrängen und ohne Warteliste stornieren. Die vollständige Anleitung mit Rangfolge, Beispielen und Testfällen steht unter [VIP-Stufen: Gold, Silber und Bronze](VIP-Stufen).

Bei Anmeldungen mit hinterlegter **Setzposition** berücksichtigt die Mêlée- und Supermêlée-Auslosung diese: Spieler mit gleicher Setzposition kommen nicht ins selbe Team (siehe [Turnier starten](Turnier-starten#besonderheit-mêlée)).

## Meldungen aus CSV importieren

Über **CSV** → Reiter **Importieren** nimmt die Turnierleitung eine ganze Namensliste auf einmal in die Meldeliste auf – als Datei oder per Einfügen in das Textfeld, z. B. aus einer Tabelle kopiert. Es werden **nur Namen** übernommen:

| Anmeldeeinheit | Eine Zeile |
|---|---|
| Tête, Mêlée, Supermêlée | `Vorname;Nachname` |
| Doublette (Formée) | `Vorname;Nachname;Vorname;Nachname` |
| Triplette (Formée) | zwei oder drei Namenspaare |

- Trennzeichen Semikolon, Komma oder Tabulator; eine Kopfzeile ist erlaubt. Alternativ steht je Person der ganze Name in einer Spalte („Max Muster“, der letzte Teil gilt als Nachname).
- Eine mit **CSV** → **Exportieren** → **Nur Namen** erzeugte Datei lässt sich direkt wieder einlesen.
- Die **Vorschau** zeigt je Zeile, ob sie übernommen wird. Übersprungen werden zu kurze Namen (unter 2 Zeichen), eine falsche Spielerzahl für die Formation und bereits gemeldete Namen.
- Importierte Meldungen sind sofort **bestätigt**, ohne E-Mail-Adresse; ist das Turnier voll, kommen sie auf die Warteliste. Das Teilnehmer-Limit gilt wie bei jeder Anmeldung. Pro Import höchstens 200 Zeilen.
- Es werden keine Benachrichtigungen verschickt; das Protokoll verzeichnet jede importierte Meldung.

## Protokoll der Meldeliste

Über **Protokoll** neben **CSV** öffnet die Turnierleitung die Änderungshistorie aller Meldungen des Turniers. Jeder Eintrag zeigt **wann** etwas geändert wurde, **welche Meldung** betroffen ist, **was** sich geändert hat (z. B. „Status: Offen → Bestätigt“) und **wer** es war – mit Name und Rolle (Turnierleitung, Mitverwaltung, Admin, Spieler, Anmeldeformular, Turnierdokument (PTM) oder **Automatisch** für Vorgänge ohne handelnde Person). Die neuesten Einträge stehen oben, über **Protokoll durchsuchen** lässt sich nach Team, Spieler, Vorgang oder Person filtern. Angezeigt werden die letzten 500 Einträge.

Protokolliert werden:

| Bereich | Vorgänge |
|---|---|
| Anmeldung | Anmelden (Formular, Turnierleitung, Turnierdokument), Nachmeldung über die Kapazität, Löschen einer Meldung (mit Teamname und letztem Status) |
| Status | jeder Statuswechsel, z. B. auf die Warteliste setzen, bestätigen, stornieren, ablehnen (mit Grund); **Alle bestätigen**; Absage durch den Spieler (Konto oder Abmelde-Link); Nachrücken von der Warteliste; geänderter Ablehnungsgrund |
| VIP | Änderung der VIP-Stufe; Verdrängung einer Meldung durch eine VIP-Meldung – mit der Person, die die VIP-Stufe vergeben hat |
| Besetzung und Angaben | Teamname, Spielernamen, Verein und Lizenznummer je Spieler, Kontakt- und Spieler-E-Mails, Telefon, Setzposition, Kontoverknüpfungen |
| Tarife und Fragen | Änderung der Tarifauswahl und der Antworten auf Teilnehmerfragen – nur *dass* geändert wurde, die Inhalte stehen in der Meldung selbst |
| Teilnahme | aktiv, inaktiv oder ausgesetzt – einzeln, über **Alle aktivieren**/**Alle deaktivieren** und beim automatischen Check-in zum Turnierstart |
| Turnierdokument | Status-, Besetzungs- und Teamnamen-Änderungen, die PTM übermittelt |

Konto-Kennungen werden nie angezeigt. Wird ein Turnier gelöscht, werden auch seine Protokolleinträge gelöscht.

Das Protokoll wird zwischengespeichert, damit wiederholtes Öffnen schnell geht und den Server wenig belastet. Jede neue Änderung ist trotzdem sofort sichtbar. Nur Angaben, die sich ohne neuen Protokolleintrag ändern – etwa der Name einer handelnden Person in ihrem Profil –, können bis zu einer Stunde verzögert erscheinen.

## Nachricht an ein Team

Mit **Nachricht an Team** schreibt die Turnierleitung allen Mitgliedern einer einzelnen Meldung. Die Nachricht geht per E-Mail an alle Teammitglieder und in die Postbox verknüpfter Konten; der Link zum Turnier wird mitgeschickt. Für eine Nachricht an alle Teilnehmer gibt es den [Turnier-Broadcast](App-und-Benachrichtigungen#nachricht-an-alle-teilnehmer-eines-turniers).

## Export und manuelle Meldungen

Die Anmeldeliste kann als CSV exportiert werden. Zusätzlich lassen sich Teilnehmer für eigene Turniere manuell erfassen – etwa für Meldungen, die am Telefon oder am Spielort eingehen. Beim Tippen von Vor- oder Nachname schlägt das Formular registrierte Benutzer vor (siehe [Online-Anmeldung](Online-Anmeldung#registrierte-spieler-auswählen)); eine freie Eingabe bleibt jederzeit möglich.

Private Hinweise aus einer Online-Anmeldung sind nur in dieser geschützten Verwaltungsansicht sichtbar. Für den Spieltag werden bestätigte Meldungen anschließend unter [Turnier starten](Turnier-starten) als aktiv oder inaktiv geführt.

## Anmeldelogik im Überblick

Welchen Status eine neue Meldung bekommt, hängt von drei Turniereinstellungen und der VIP-Kennzeichnung ab:

- **Max. Meldungen** – Anzahl der Startplätze; `0` bedeutet unbegrenzt. Ohne Begrenzung gibt es weder Warteliste noch VIP-Verdrängung.
- **Anmeldungen vor der Bestätigung durch den Turnierleiter prüfen** (Bestätigung erforderlich).
- **Warteliste ermöglichen** und optional **Automatisch von der Warteliste nachrücken**.

Einen Startplatz belegen nur **Offen** und **Bestätigt**. Eine offene Meldung hält ihren Platz also schon vor der Freigabe. Warteliste, Storniert und Abgelehnt belegen keinen Platz.

### Kombinationsmatrix

Die VIP-Zeilen gelten für von der Turnierleitung vergebene Stufen Gold, Silber und Bronze. Die Verdrängung bei voller Kapazität setzt voraus, dass eine Meldung mit **niedrigerer** Stufe einen Startplatz belegt. Andernfalls landet die neue Meldung auf der Warteliste oder wird ohne Warteliste abgewiesen.

| VIP | Bestätigung erforderlich | Warteliste | Plätze frei | Ausgebucht |
|---|---|---|---|---|
| nein | nein | nein | Bestätigt | wird abgewiesen („ausgebucht“) |
| nein | nein | ja | Bestätigt | Warteliste |
| nein | ja | nein | Offen | wird abgewiesen („ausgebucht“) |
| nein | ja | ja | Offen | Warteliste |
| ja | nein | nein | Bestätigt | Bestätigt; eine niedriger eingestufte Meldung (siehe unten) wird **storniert** |
| ja | nein | ja | Bestätigt | Bestätigt; eine niedriger eingestufte Meldung (siehe unten) rückt auf die **Warteliste** |
| ja | ja | nein | Offen | Offen; eine niedriger eingestufte Meldung (siehe unten) wird **storniert** |
| ja | ja | ja | Offen | Offen; eine niedriger eingestufte Meldung (siehe unten) rückt auf die **Warteliste** |

Ergänzungen:

- **VIP vergibt nur die Turnierleitung.** Bei Selbstanmeldungen wird ein VIP-Wunsch ignoriert, damit niemand andere Teams verdrängen kann.
- **Verdrängt wird** unter den Meldungen mit Startplatz (Offen oder Bestätigt) die mit der niedrigsten Stufe unterhalb der eigenen – zuerst Meldungen ohne VIP, dann Bronze, dann Silber –, bei gleicher Stufe die zuletzt gemeldete. Das betroffene Team erhält eine E-Mail und eine Postbox-Nachricht; die Turnierleitung sieht nach dem Speichern eine Warnung mit dem Namen der verschobenen Meldung. Gleiche oder höhere Stufen werden nie verdrängt: Belegen nur noch gleich- oder höherrangige Meldungen die Plätze, landet die neue Meldung wie eine normale auf der Warteliste oder wird abgewiesen.
- **Reihenfolge der Warteliste:** Höhere Stufen stehen vorn, innerhalb einer Stufe zählt der Meldezeitpunkt. In dieser Reihenfolge rücken Meldungen nach.
- **VIP nachträglich vergeben oder hochstufen:** Steht die Meldung auf der Warteliste, bekommt sie einen Platz, sofern einer frei ist oder eine Meldung mit niedrigerer Stufe verdrängt werden kann. Sie wird dann wie beim Nachrücken **Offen**, wenn eine Bestätigung erforderlich ist, sonst **Bestätigt**. Diese gezielte VIP-Platzvergabe ist unabhängig von der Option für automatisches Nachrücken. Auch erneutes Speichern einer Wartelisten-Meldung mit unveränderter oder herabgesetzter positiver VIP-Stufe kann sie auslösen. Stornierte oder abgelehnte Meldungen bleiben trotz VIP unverändert. Bei bereits platzierten Meldungen bleibt der Startplatz beim Herabstufen oder Ausschalten erhalten; frühere Verdrängungen werden nicht rückgängig gemacht. Siehe [Nachträgliche Änderungen](VIP-Stufen#nachträgliche-änderungen-und-erneutes-speichern).
- **Manuelle Meldungen der Turnierleitung** folgen derselben Matrix. Beim schnellen Hinzufügen unter [Turnier starten](Turnier-starten) wird die Meldung sofort bestätigt, auch wenn eine Bestätigung erforderlich ist.

### Nachrücken von der Warteliste

| Frage | Antwort |
|---|---|
| Wann? | Wenn ein Startplatz frei wird: Absage oder Stornierung, Ablehnung, Löschen, Statuswechsel weg von Offen/Bestätigt oder Erhöhen von **Max. Meldungen**. Setzt die Turnierleitung selbst eine Meldung auf die Warteliste, rückt niemand nach. |
| Voraussetzung | **Automatisch von der Warteliste nachrücken** ist eingeschaltet, Startplätze sind begrenzt, und das Turnier ist weder Entwurf noch gestartet oder beendet und wird nicht von einem Turnierdokument geführt. |
| Reihenfolge | **Gold → Silber → Bronze → ohne VIP**; innerhalb derselben Stufe die früheste Meldung zuerst. Beispiele stehen unter [VIP-Stufen](VIP-Stufen#warteliste-und-automatisches-nachrücken). |
| Neuer Status | **Offen**, wenn eine Bestätigung erforderlich ist, sonst **Bestätigt**. Das Team wird per E-Mail und Postbox informiert. |

Ist das automatische Nachrücken ausgeschaltet, setzt die Turnierleitung den Status der nächsten Meldung selbst.

### Sichtbarkeit in der öffentlichen Meldeliste

| Status | Abschnitt in der Meldeliste | Sichtbar |
|---|---|---|
| Bestätigt | Hauptteil der Liste | immer |
| Warteliste | **Warteliste** | immer |
| Offen | **Wartet auf Bestätigung** (am Ende) | sobald es offene Meldungen gibt (regulär nur bei Bestätigungspflicht) |
| Storniert, Abgelehnt | – | nie |

Die Zusammenfassung unter der Liste zeigt die Anzahl je Status und **Gesamt**. Offene Meldungen zählt sie unter **Wartet auf Bestätigung**. Diesen Wert zeigt sie bei Turnieren mit Bestätigung immer, sonst nur, wenn es offene Meldungen gibt. **Absagen** sieht nur, wer zur jeweiligen Meldung gehört.

## Vor dem Turnierstart

Vor Turnierbeginn die tatsächlich anwesenden bestätigten Teilnehmer unter [Turnier starten](Turnier-starten) aktiv setzen.
