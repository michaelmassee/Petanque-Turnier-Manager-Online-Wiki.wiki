# Turnier starten

Für geeignete eigene Turniere steht im Hauptmenü der Bereich „Turnier starten" zur Verfügung. Hier wird aus den bestätigten Meldungen der tatsächliche Spieltag vorbereitet: Teilnehmer werden als aktiv oder inaktiv markiert, Runden erzeugt, Ergebnisse erfasst und die Rangliste fortgeschrieben.

Online durchführen lassen sich diese Turniersysteme:

| Turniersystem | Anmeldetyp | Mindestanzahl für eine Runde |
|---|---|---|
| **Schweizer** | Formée oder Mêlée | 6 Teams |
| **Formule X** | Formée oder Mêlée | 4 Teams |
| **Jeder gegen Jeden** | Formée oder Mêlée | 3 Teams |
| **K.-o.** | Formée oder Mêlée | 2 Teams |
| **Maastrichter** | Formée oder Mêlée | 6 Teams |
| **Rangliste** | Supermêlée | 4 Spieler |

- Bei **Mêlée** melden sich Spieler einzeln an; die Teams werden beim Turnierstart online ausgelost, lassen sich bis zur ersten Runde beliebig oft neu auslosen und bleiben danach fest; im Schweizer System und bei Formule X kommen Nachzügler als neue Teams dazu (siehe [Besonderheit Mêlée](#besonderheit-mêlée)). Die Mindestanzahl gilt dann für die ausgelosten Teams.
- Bei **Supermêlée** werden die Teams vor jeder Runde neu gebildet. Geht die Zahl der aktiven Spieler nicht glatt in 2er- bzw. 3er-Teams auf, bildet die Auslosung einzelne „Ausnahme-Spiele" mit abweichender Teamgröße, damit alle aktiven Spieler eingeteilt werden.
- Bei **K.-o.** legen die [Turnieroptionen](#turnieroptionen) fest, ob ein **Spiel um Platz 3** ausgetragen wird.
- **Maastrichter** spielt zuerst die eingestellte Zahl **Schweizer Vorrunden** (Standard 3). Danach bildet **Nächste Runde starten** aus der Vorrunden-Rangliste die **Finalgruppen A, B, C …** und lost deren erste K.-o.-Runde aus. Die Gruppen entstehen entweder **nach Gruppengröße** (Plätze der Rangliste in Blöcken der Gruppengröße aus den Turnieroptionen; eine zu kleine letzte Gruppe kommt zur vorherigen) oder **nach Siegen** (A = alle Vorrunden gewonnen, B = eine Niederlage, …; eine Stufe mit nur einem Team spielt kein K.-o.). Jede Gruppe spielt danach parallel K.-o. mit Cadrage und optionalem Spiel um Platz 3. Anzahl Vorrunden, Gruppenmodus und Spiel um Platz 3 stehen in den [Turnieroptionen](#turnieroptionen); nach Beginn der Finalrunde sind Vorrunden und Gruppenmodus fest. Die Rangliste ist die Vorrunden-Rangliste, darüber stehen die **Sieger der KO-Runden** je Gruppe.
- **Formule X** hat keine feste Rundenzahl: Die Turnierverwaltung lost so viele Runden aus, wie sie spielen möchte, und schließt das Turnier dann mit **Turnier abschließen** ab.

Die übrigen Turniersysteme (Liga, Poule A/B, Kaskaden-KO und Trip-Tête) lassen sich beim Anlegen eines Turniers auswählen, und die Online-Anmeldung funktioniert auch für sie. Runden und Ergebnisse lassen sich online aber nicht führen. Solche Turniere stehen trotzdem in der Turnierauswahl, sind dort aber rot mit **✕ Nicht online durchführbar** gekennzeichnet. Wählst du eines aus, erscheint statt „Turnier starten" ein roter Hinweis: Er nennt das Turniersystem, die online unterstützten Systeme und verweist auf **PTM Desktop**, den [Pétanque-Turnier-Manager für LibreOffice Calc](https://github.com/michaelmassee/Petanque-Turnier-Manager), der diese Systeme durchführt. Über ein verbundenes Turnierdokument erscheinen auch sie mit Spielplan und Rangliste online (siehe [Desktop-Integration und API](Desktop-Integration-und-API)). Vorausgewählt ist immer ein Turnier, das sich online durchführen lässt.

Dieselbe Kennzeichnung siehst du schon beim Anlegen in der [Turnierverwaltung](Turnierverwaltung#turniersystem-und-online-durchführung). Teilnehmer und Besucher sehen davon nichts.

> Ist ein Turnier mit einem LibreOffice-Turnierdokument verbunden, führt das Dokument das Turnier. Online-Start, Auslosung und Ergebniseingabe sind dann in diesem Bereich gesperrt; der Bereich zeigt den Hinweis „Dieses Turnier wird nicht online durchgeführt", dazu die Anzeige für den Bildschirm und den Stand von Live-Ansicht und Ergebnismeldung (eingestellt im Dokument).

## Schnellstart

Für ein spontanes Turnier – etwa einen Trainingsabend – gibt es im Menü unter „Turniere" den Eintrag **⚡ Schnellstart**. Dort wählst du zuerst die **Formation** (Tête, Doublette oder Triplette, vorausgewählt ist Doublette) und dann das **System** – Supermêlée, Schweizer, Formule X, Jeder gegen Jeden, K.O. oder Maastrichter (3 Vorrunden, Finalgruppen nach Gruppengröße; änderbar in den Turnieroptionen). Live-Ansicht und Ergebnismeldung durch Spieler sind beim Schnellstart gleich eingeschaltet. Supermêlée gibt es nicht als Tête und wird dann ausgeblendet. Mit dem Klick auf das System wird das Turnier ohne weitere Fragen angelegt und die **Anmeldung geöffnet**, gestartet wird es erst von dir.

Ein Schnellstart-Turnier ist immer **privat**, es erscheint also nicht in der öffentlichen Turnierliste. Es heißt wie System und Formation mit dem heutigen Datum (z. B. „Supermêlée Doublette 2026-10-28"), eine Startzeit wird nicht gesetzt (sonst wäre die Selbstanmeldung durch den automatischen Anmeldeschluss zum Turnierbeginn sofort wieder geschlossen), als Ort wird dein Verein aus dem Profil eingetragen (ohne Verein „Schnellstart").

### Schritt „Selbstanmeldung"

Nach dem Anlegen bleibt der Schnellstart offen und zeigt den Schritt **Selbstanmeldung**. Hier kommen die Meldungen auf zwei Wegen zusammen:

- **QR-Code zur Anmeldung** (mit Teilen, PNG und Link kopieren): Spieler scannen ihn und melden sich auf der Turnierseite selbst an. Der Freigabe-Link des privaten Turniers ist dafür beim Schnellstart schon aktiv.
- **Spieler eintragen:** Du trägst Spieler oder Teams direkt ein (dasselbe Formular wie unter [Neue Teilnehmer am Turniertag hinzufügen](#neue-teilnehmer-am-turniertag-hinzufügen)). Über **CSV** rechts daneben importierst du eine ganze Namensliste oder exportierst die bisherigen Meldungen (Format wie unter [Anmeldungen und Warteliste](Anmeldungen-und-Warteliste#meldungen-aus-csv-importieren)); importierte Meldungen sind ebenfalls sofort aktiv.

Darunter steht die Liste **Gemeldet** mit der Anzahl; neue Selbstanmeldungen erscheinen ohne Neuladen. Weil sich beim Schnellstart jeder vor Ort anmeldet, sind diese Meldungen **sofort aktiv** – einchecken musst du hier niemanden. Mit **Weiter zu „Turnier starten"** geht es zum Start, mit **Zurück** zur Systemauswahl. Ein Schnellstart-Turnier aus der Liste **Meine Schnellstart-Turniere** öffnet wieder diesen Schritt, solange die Anmeldung offen ist; ein bereits gestartetes führt direkt zu „Turnier starten".

Den Anmelde-QR-Code gibt es nur hier im Schnellstart. Bei normalen Turnieren kommt die Anmeldung über die [Online-Anmeldung](Online-Anmeldung) und die [Meldeliste](Anmeldungen-und-Warteliste). Mit **Turnier starten** schließt die Selbstanmeldung, danach meldest nur noch du nach. Name, Ort und alle weiteren Einstellungen kannst du jederzeit in der [Turnierverwaltung](Turnierverwaltung) ändern.

## Grundprinzip: bestätigt und aktiv

Für eine Auslosung zählen nur **bestätigte und aktive** Meldungen.

- **Bestätigt** bedeutet: Die Anmeldung ist verbindlich in der Meldeliste. Ausstehende, stornierte oder reine Wartelisten-Meldungen werden nicht verwendet.
- **Aktiv** bedeutet: Der Teilnehmer spielt am aktuellen Turniertag mit und darf in einer *neu erzeugten* Runde ausgelost werden.
- **Inaktiv** bedeutet: Die bestätigte Meldung bleibt erhalten, nimmt aber an künftigen Auslosungen nicht teil.

Vor dem Start steht neben „Turnier starten" zum Beispiel „34 von 36 Meldungen aktiv", danach „Bestätigte Meldungen: 36 (34 aktiv)". Damit ist vor jeder Auslosung sichtbar, ob die tatsächliche Spielerzahl zur gewünschten Formation passt.

Neue Meldungen sind zunächst **inaktiv**; eingecheckt wird erst am Turniertag (siehe unten). Ausnahmen: Meldungen eines [Schnellstart](#schnellstart)-Turniers sind sofort aktiv, ebenso Nachmeldungen nach dem Start.

> Eine bereits erzeugte offene Runde wird durch das Umschalten von Aktiv/Inaktiv nicht verändert. Die Einstellung wirkt erst beim Start der nächsten Runde.

## Ablauf am Turniertag

### 1. Turnier auswählen und einchecken

1. Im Hauptmenü „Turnier starten" öffnen.
2. Das eigene Turnier auswählen.
3. Im Bereich „Teilnehmer" (vor dem Start aufgeklappt) alle Anwesenden auf **Aktiv** setzen – einzeln über den Schalter in jeder Zeile oder mit **Alle aktivieren** und danach die Fehlenden wieder abwählen.

Vor dem Start gibt es hier kein Eintragungsformular: Fehlende Meldungen trägst du in der [Meldeliste](Anmeldungen-und-Warteliste) ein, beim Schnellstart im Schritt [Selbstanmeldung](#schritt-selbstanmeldung). Die CSV-Funktion steht neben „Turnier starten".

Reichen die aktiven Meldungen noch nicht, ist **Turnier starten** gesperrt und darunter steht der Grund, etwa „Das Turnier kann noch nicht gestartet werden: Es werden mindestens 6 aktive Meldungen benötigt, aktiv sind 4." Sind noch bestätigte Meldungen inaktiv, weist die Liste darauf hin.

### 2. Turnier starten – ein Klick

**Turnier starten** schließt die Anmeldung und erzeugt sofort die Paarungen der **ersten Runde** aus den aktiven Meldungen; die Meldung lautet „Turnier wurde gestartet, Runde 1 ist ausgelost." Eine Rückfrage gibt es nicht. War jemand doch nicht da, setzt du ihn auf inaktiv und nutzt **Aktuelle Runde neu auslosen**, solange noch kein Ergebnis eingetragen ist.

Lässt sich die erste Runde nicht auslosen, bleibt das Turnier in der Anmeldephase; es wird dann auch keine Startnachricht verschickt.

### 3. Besonderheit beim Start von Mêlée-Turnieren

Bei Mêlée werden beim Start zuerst die Teams gebildet: **Turnier starten** schließt die Anmeldung und lost gleich die Mêlée-Teams aus. Mit **Teams neu auslosen** mischst du alle aktiven Spieler bis zur ersten Runde beliebig oft neu. Danach erzeugt **Erste Runde starten** die Paarungen (siehe [Besonderheit Mêlée](#besonderheit-mêlée)). Vor dem Start muss die Zahl der aktiven Spieler für die Teams reichen, sonst ist „Turnier starten" gesperrt („Für die Mêlée-Auslosung werden mindestens 12 aktive Spieler benötigt, aktiv sind 10.").

Ein abgeschlossenes Turnier lässt sich mit **Turnier wieder aufnehmen** wieder öffnen; dabei wird keine neue Runde ausgelost.

### 4. Ergebnisse eintragen

In der offenen Runde werden die Punkte beider Teams eingetragen. Unentschieden sind nicht zulässig.

- **Ergebnis speichern** speichert eine einzelne Partie.
- **Alle speichern** speichert alle eingetippten Ergebnisse der Runde auf einmal. Noch nicht gespeicherte Eingaben bleiben auch beim Aktualisieren der Seite erhalten.
- **Ergebnis ändern** korrigiert ein bereits gespeichertes Ergebnis. Vor dem Überschreiben fragt die Anwendung nach („Für diese Partie liegt bereits ein Ergebnis vor: 13:7. Möchtest du es wirklich überschreiben?"). Hat inzwischen jemand anderes ein anderes Ergebnis gespeichert, wird das Überschreiben abgelehnt und muss erneut bestätigt werden.

**Von Spielern gemeldete Ergebnisse:** Ist in der [Live-Ansicht](Live-Ansicht#ergebnis-melden) die Ergebnismeldung durch Spieler freigeschaltet, erscheinen gemeldete Ergebnisse sofort in der Runde mit dem Hinweis **Ergebnis gemeldet von …**. Noch nicht bestätigte Meldungen tragen die Markierung **Neu**, oben steht „Neue Ergebnismeldungen von Teams: 3". Auf der Turnierseite, in der Rangliste und in den Live-Ansichten erscheinen sie erst, wenn du sie mit **Gesehen** bestätigst; die beteiligten Teams sehen bis dahin „Die Turnierleitung bestätigt das Ergebnis." Als bestätigt gilt eine Meldung auch, wenn du das Ergebnis selbst speicherst, die nächste Runde startest oder das Turnier abschließt. Eigentümer und Bearbeiter des Turniers mit eingeschalteten Push-Benachrichtigungen erhalten außerdem eine Push-Nachricht „Ergebnis gemeldet"; ein Klick darauf öffnet direkt den Spielbetrieb des Turniers. Speichert die Turnierleitung das Ergebnis selbst, wird der Hinweis auf den meldenden Spieler entfernt.

Sind alle Begegnungen einer Runde erfasst, ist sie abgeschlossen. Erst dann wird „Nächste Runde starten" freigegeben. Das verhindert, dass Paarungen der folgenden Runde auf unvollständigen Ergebnissen beruhen.

### 5. Nächste Runde und Rangliste

Vor jeder weiteren Auslosung nochmals die aktiven Teilnehmer kontrollieren. Danach „Nächste Runde starten" wählen. Die Paarungen und die Rangliste werden mit den Ergebnissen der abgeschlossenen Runden fortgeschrieben.

Vergangene Runden bleiben aufklappbar. Ist das Turnier **beendet**, stehen alle Runden nur noch zugeklappt unter **Runden**, jeweils als Tabelle wie die Spielrunde im PTM Desktop (ggf. Bahn bzw. Stufe, Team A, Team B, Ergebnis) und ohne Eingabefelder; Ergebnisse lassen sich erst nach **Turnier wieder aufnehmen** ändern. Die Rangliste kann ebenfalls aufgeklappt werden. Sie zeigt je nach Turniersystem alle Spalten, die für die Wertung zählen (siehe [Spalten der Rangliste](#spalten-der-rangliste)).

#### Spalten der Rangliste

Live-Ansicht, Turnierseite, Spielverwaltung und das PDF der Endrangliste zeigen dieselben Spalten. Der Tabellenkopf ist zweizeilig: Einzelspalten wie Platz und Team gehen über beide Zeilen, **Spiele** und **Punkte** sind Gruppen mit den Unterspalten `+` (gewonnen bzw. erzielt), `−` (erhaltene Punkte) und `Δ` (Differenz). Differenzen stehen mit Vorzeichen, z. B. `+3` oder `−2`.

| Turniersystem | Spalten (in der Reihenfolge der Wertung) |
|---|---|
| **Schweizer**, Maastrichter | Siege, BHZ, FBHZ (nur mit Buchholz), Punkte `+` `−` `Δ` |
| **Formule X** | Siege, Wertung, Punkte `+` `−` `Δ` |
| **Supermêlée**, **Jeder gegen Jeden**, **K.-o.** | Spiele `+` (Siege) `Δ` (Spieldifferenz), Punkte `+` `−` `Δ` |

BHZ und FBHZ sind ganze Zahlen – im Pétanque gibt es kein Unentschieden und damit keine halben Buchholz-Punkte (zum Freilos siehe **Buchholz-Wertung des Freiloses** unter [Turnieroptionen](#turnieroptionen)).

Gewertet wird zuerst nach Siegen, dann nach den weiteren Spalten von links nach rechts; bei den Punkten zählt erst die Differenz `Δ`, dann die erzielten Punkte `+`. Niederlagen sind kein Wertungskriterium und werden deshalb nicht angezeigt. Bei Formule X entscheidet bei Gleichstand zweier Teams zusätzlich der direkte Vergleich.

### 6. Turnier abschließen

Sobald mindestens eine Runde existiert, steht direkt unter „Nächste Runde starten" die Aktion **Turnier abschließen** bereit. Danach können keine weiteren Runden gestartet werden. Fehlen in der aktuellen Runde noch Ergebnisse, ist das Abschließen trotzdem möglich; die Rückfrage weist darauf hin, dass diese Spiele nicht für die Rangliste zählen. Beim Abschließen gehen die üblichen Statusbenachrichtigungen an die Teilnehmer, anschließend öffnet sich die Rangliste mit den Funktionen zum Veröffentlichen.

### 7. Endrangliste veröffentlichen

Nach dem Turnierende kann die Turnierleitung im Bereich **Rangliste** die **Endrangliste veröffentlichen**:

1. Rangliste prüfen.
2. Optional **An alle bestätigten Teilnehmer senden (E-Mail, Postfach, Push)** ankreuzen.
3. **Endrangliste veröffentlichen** wählen.

Die veröffentlichte Endrangliste wird als feste Momentaufnahme gespeichert. Sie erscheint auf der Turnierseite im Reiter **Rangliste** – unabhängig davon, ob die Meldeliste öffentlich ist – und zeigt Vereinslogo und PTM-Logo. Mit **PDF herunterladen** entsteht ein druckfertiges PDF direkt im Browser, mit denselben Spalten wie am Bildschirm (siehe [Spalten der Rangliste](#spalten-der-rangliste)).

Die Benachrichtigung geht als Postbox-Nachricht, Push und kurze E-Mail mit Link an alle bestätigten Teilnehmer; einen Anhang gibt es nicht. Ein zweiter Versand ist über **Endrangliste erneut veröffentlichen** möglich und muss ausdrücklich bestätigt werden. Bei privaten Turnieren setzt der Versand einen aktiven Freigabe-Link voraus, damit die Teilnehmer die Rangliste öffnen können.

Wird ein abgeschlossenes Turnier wieder geöffnet, zieht die Anwendung die veröffentlichte Endrangliste zurück. Ein späterer erneuter Versand muss wieder bestätigt werden.

## Teilnehmer aktiv oder inaktiv setzen

Im Bereich „Teilnehmer" hat jede bestätigte Meldung einen Aktiv-Schalter – vor dem Start zum Einchecken, danach für Spieler, die später kommen oder früher gehen.

| Situation | Aktion | Wirkung |
|---|---|---|
| Spieler ist beim Start nicht erschienen | Vor dem Start nicht aktivieren bzw. wieder abwählen | Er wird nicht ausgelost. |
| Spieler kommt später | Häkchen setzen, bevor die nächste Runde erzeugt wird | Er nimmt ab der nächsten Auslosung teil. |
| Spieler scheidet vorzeitig aus | Häkchen entfernen | Er bleibt in bisherigen Ergebnissen erhalten, spielt aber keine weitere Runde. |
| Spieler kehrt zurück | Häkchen wieder setzen | Er kann ab der nächsten Runde wieder berücksichtigt werden. |

**Beispiel:** Von 24 bestätigten Spielern fehlen beim Einschreiben zwei. Beide werden auf inaktiv gesetzt; die erste Runde wird mit 22 aktiven Spielern erzeugt. Nach der Mittagspause kommt einer der beiden doch noch. Vor „Nächste Runde starten" wird er wieder aktiviert und nimmt ab dieser Runde teil.

> Bei einer ungeraden oder nicht zur Formation passenden Anzahl zeigt die Anwendung die fehlende Voraussetzung. In diesem Fall sollte die Meldeliste korrigiert oder ein zusätzlicher Teilnehmer ergänzt werden, bevor die Runde erzeugt wird.

## Neue Teilnehmer am Turniertag hinzufügen

Unterhalb der Meldeliste können Nachmeldungen direkt erfasst werden, auch wenn das Turnier schon läuft. Das Formular richtet sich nach der Anmeldeeinheit des Turniers:

| Turnier | Erfasst wird | Button |
|---|---|---|
| Tête, Mêlée, Supermêlée | eine Person: Vorname, Nachname | **Spieler hinzufügen** |
| Doublette (Formée) | Spieler und Partner, beide Pflicht | **Team hinzufügen** |
| Triplette (Formée) | Spieler und Partner (Pflicht), Partner 2 optional | **Team hinzufügen** |

Das Formular steht nach dem Start im Bereich **Teilnehmer** und beim [Schnellstart](#schritt-selbstanmeldung) im Schritt „Selbstanmeldung"; vor dem Start eines normalen Turniers trägst du in der [Meldeliste](Anmeldungen-und-Warteliste) ein.

Mehrere Spieler auf einmal: **CSV** → **Importieren** liest eine Namensliste ein, **CSV** → **Exportieren** speichert die Meldeliste als Datei – vor dem Start neben **Turnier starten**, danach im Bereich **Teilnehmer**. Das Format steht unter [Anmeldungen und Warteliste](Anmeldungen-und-Warteliste#meldungen-aus-csv-importieren).

Bei Lizenzpflicht kommt je Person die Lizenznummer dazu. Trägst du bei Partner 2 etwas ein, muss der Name vollständig sein.

Beim Tippen von Vor- oder Nachname erscheinen Vorschläge aus den registrierten Benutzern, wie bei der [Online-Anmeldung](Online-Anmeldung#registrierte-spieler-auswählen). Wählst du einen Vorschlag, übernimmt das Formular Name und Lizenznummer und verknüpft die Meldung mit dem Konto: Der Spieler sieht das Turnier dann unter **Live → Meine Turniere** und bekommt eine Bestätigungsmail mit seinem Live-Link. Eine freie Eingabe bleibt möglich, etwa für Spieler ohne Konto; ändert sich der Name nach der Auswahl, wird die Verknüpfung wieder gelöst. Beim Wechsel zu einem anderen Turnier wird das Formular geleert.

Ohne ausgewähltes Konto wird die Nachmeldung als bestätigte Meldung ohne E-Mail-Adresse angelegt. In beiden Fällen ist sie nach dem Start bzw. beim Schnellstart sofort aktiv.

Vor dem Anlegen prüft die Anwendung, ob eine der eingegebenen Personen schon angemeldet ist, auch auf der Warteliste oder als gerade nicht aktiver Teilnehmer. Groß-/Kleinschreibung, Akzente und Leerzeichen spielen dabei keine Rolle. Bei einem Treffer erscheint die Rückfrage „Bereits angemeldet: … Trotzdem hinzufügen?“. Mit **Abbrechen** wird nichts angelegt; ist der Spieler schon gemeldet, aber nicht aktiv, setzt du ihn stattdessen in der Meldeliste auf **Aktiv**. Bestätigen ist nur für eine andere Person mit gleichem Namen gedacht. Abgesagte oder abgelehnte Meldungen zählen nicht. Das gilt auch beim [Schnellstart](#schnellstart), denn dort trägst du die Spieler ebenfalls über dieses Formular ein. Sie wird jedoch erst bei der **nächsten** erzeugten Runde ausgelost; eine bereits offene Runde bleibt unverändert.

**Beispiel:** Nach Runde 1 meldet sich Jana Müller nach. Die Ergebnisse von Runde 1 werden vollständig eingetragen. Jana wird unter „Teilnehmer" ergänzt und ist aktiv. Beim Start von Runde 2 berücksichtigt die Auslosung Jana automatisch.

Ist das Turnier mit einem Turnierdokument verbunden und dort gestartet, werden Nachmeldungen nur noch im Dokument erfasst.

## Besonderheit Mêlée

Bei Mêlée-Turnieren (Schweizer, Formule X, Jeder gegen Jeden oder K.-o.) werden die Teams beim **Turnier starten** automatisch ausgelost und lassen sich bis zur ersten Runde mit **Teams neu auslosen** beliebig oft neu bilden. Die Mindestzahl des Turniersystems gilt für die Teams, beim Schweizer System also zum Beispiel:

- Doublette: mindestens 12 aktive, bestätigte Spieler (6 Teams)
- Triplette: mindestens 18 aktive, bestätigte Spieler (6 Teams)

Die Auslosung folgt der Mêlée-Übernahme des LibreOffice-Hauptprogramms:

- **Teams neu auslosen** (vor der ersten Runde) mischt alle aktiven Spieler neu; die Meldung lautet etwa „Alle Mêlée-Teams wurden neu ausgelost: 6 Teams. 1 aktive Spieler ohne Team." Eine Rückfrage gibt es nicht.
- **Mêlée-Teams auslosen** mischt nur aktive Spieler, die noch kein Team haben – etwa wenn beim Start niemand ausgelost werden konnte oder nach der ersten Runde für Nachzügler. Bereits ausgeloste Teams bleiben dann bestehen; neue Teams werden hinten angehängt. Geht die Zahl nicht auf, bleiben die zuletzt angemeldeten Spieler vorerst ohne Team.
- Spieler mit derselben Setzposition (größer 0) kommen nicht ins selbe Team; das Team erhält die niedrigste Setzposition seiner Mitglieder.
- Gibt es unter den Spielern gleiche Namen, fragt die Anwendung vor der Auslosung nach („Doppelte Namen: … Trotzdem auslosen?"). Gleichnamige Personen gibt es; die Rückfrage soll nur doppelt erfasste Meldungen auffallen lassen.
- Die Durchführung zeigt vor Runde 1 die **Ausgelosten Mêlée-Teams** mit ihren Mitgliedern und einen Hinweis wie „6 Mêlée-Teams ausgelost, insgesamt 6 Teams. 1 aktive Spieler ohne Team."

Wie die Teams gebildet werden, legt die [Turnieroption](#turnieroptionen) **Mêlée-Teams** fest:

| Einstellung | Teams |
|---|---|
| **Feste Teamgröße aus der Formation (Freilos möglich)** | Standard. Doublette-Turniere losen 2er-, Triplette-Turniere 3er-Teams aus. Bei ungerader Teamzahl hat ein Team ein Freilos. |
| **Ohne Freilos, Doubletten bevorzugt** | Gemischte 2er- und 3er-Teams wie im Supermêlée, möglichst viele Doubletten. Es entsteht immer eine gerade Teamzahl, niemand hat ein Freilos. |
| **Ohne Freilos, Triplettes bevorzugt** | Wie oben, aber möglichst viele Triplettes. |

Die Einstellung gilt für die nächste Auslosung; vor der ersten Runde also einfach **Teams neu auslosen**. Ohne Freilos braucht ein neues Team nach Turnierstart mindestens 4 Spieler ohne Team.

Verlässt ein ausgelostes Mitglied vor der ersten Runde das Feld (storniert, inaktiv gesetzt, gelöscht oder verdrängt), wird sein Team automatisch aufgelöst; die übrigen Mitglieder kommen in die nächste Auslosung. Neu hinzugefügte Spieler spielen erst mit, wenn sie per „Mêlée-Teams auslosen" bzw. „Teams neu auslosen" einem Team zugeteilt sind.

**Ab der ersten Runde** stehen die bisherigen Teams fest; sie lassen sich weder neu auslosen noch zurücksetzen. Was mit Nachzüglern passiert, hängt vom Turniersystem ab:

| Turniersystem | Nachzügler nach Turnierstart |
|---|---|
| **Schweizer**, **Formule X** | Neue Spieler werden per **Mêlée-Teams auslosen** zu neuen Teams zusammengelost und spielen ab der nächsten Runde mit. Die Durchführung weist darauf hin: „Die bisherigen Mêlée-Teams stehen seit der ersten Runde fest. Neue Spieler spielen ab der nächsten Runde mit, wenn sie per „Mêlée-Teams auslosen" einem neuen Team zugeteilt sind." Ohne Freilos braucht ein neues Team mindestens 4 Spieler; ein Neu-Auslosen aller Teams gibt es nach Turnierstart nicht mehr. |
| **Jeder gegen Jeden**, **K.-o.** | Spielplan bzw. Turnierbaum stehen fest. Neue Spieler werden keinem Team mehr zugeteilt und spielen nicht mit. |

Teampartner sehen ihr ausgelostes Team auch in der [Live-Ansicht](Live-Ansicht).

## Besonderheit Supermêlée

Bei Supermêlée wird vor jeder Runde neu ausgelost. Die Auslosung entspricht der des LibreOffice-Hauptprogramms:

- Niemand spielt zweimal mit demselben Partner, und Spieler mit derselben Setzposition (größer 0) kommen nicht ins selbe Team.
- Spieler, die sich schon in einer früheren Partie gegenüberstanden, werden möglichst getrennt; Gegnerwiederholungen werden minimiert.
- Ausnahme-Teams mit abweichender Teamgröße werden fair auf die Spieler verteilt, die bisher am seltensten davon betroffen waren.

In der Rangliste stehen alle aktiven Spieler, auch wenn sie noch keine Partie gespielt haben. Eine vollständig eingetragene Runde, in der ein aktiver Spieler nicht gespielt hat, zählt für ihn als 0:13.

## Praxisbeispiel: Schweizer System

Ein Doublette-Turnier beginnt mit 32 bestätigten Teams. Beim Einschreiben fehlen drei Teams; diese werden inaktiv gesetzt. Die Turnierleitung startet mit 29 aktiven Teams, erzeugt Runde 1 und erfasst alle Ergebnisse. Vor Runde 2 meldet sich ein fehlendes Team zurück und wird aktiviert. Nach der Kontrolle der Meldeliste wird Runde 2 erzeugt. Die Rangliste berücksichtigt dabei alle bisher gespielten Begegnungen; das zurückgekehrte Team nimmt erst ab Runde 2 teil.

## Praxisbeispiel: Supermêlée

Für ein Doublette-Supermêlée stehen 16 Spieler bereit. Alle werden aktiv gesetzt und die erste Runde ausgelost. Nach Runde 2 muss ein Spieler gehen: Sein Häkchen wird entfernt, bevor Runde 3 erzeugt wird. Der Spieler bleibt mit seinen bisherigen Ergebnissen in der Historie, wird aber für die neue Runde nicht mehr eingeplant. Kommt später ein neuer Spieler hinzu, kann er über „Spieler hinzufügen" aufgenommen werden und spielt ab der folgenden Runde mit.

## Turnierseite und Ankündigung

Unter der Turnierauswahl steht der Kasten **Turnierseite und Anzeige**. Er lässt sich zuklappen und ist am Handy anfangs zugeklappt, damit Runden und Ergebnisse oben stehen. Es gibt nur eine Turnierseite: eine reine Anzeige **ohne Menü und ohne Bedienelemente**, gedacht für Spieler und Zuschauer am Handy ebenso wie für einen zweiten Bildschirm oder Beamer vor Ort.

- Der **Link unter dem QR-Code** öffnet die Turnierseite in einem neuen Tab, mit Ankündigung, aktueller Runde und Rangliste. Die Runde steht als Tabelle wie die Spielrunde im PTM Desktop (ggf. Bahn bzw. Stufe, Team A, Team B, Ergebnis; offene Partien mit „–“). Am Handy und in der normalen Ansicht folgen darunter die **vergangenen Runden** zugeklappt zum Nachschauen; auf einem Bildschirm im Querformat läuft nur die aktuelle Runde. Oben stehen Turniername, Datum (mit Startzeit, sofern eine eingetragen ist) und der Veranstalter mit dem Vereinslogo, wenn das Turnier einen Logo-Bildlink hat. Auf großen Bildschirmen im Querformat stehen Runde und Rangliste nebeneinander und laufen von selbst durch. Die Seite aktualisiert sich sofort bei jeder Änderung, etwa einem eingetragenen Ergebnis, einer neuen Runde oder einer Ankündigung; unten rechts steht dann **● Live**. Benachrichtigungen muss der Browser dafür nicht erlauben. Der Button **Vollbild** oben rechts schaltet in den Vollbildmodus und verschwindet dann; auf dem Handy wird er nicht angezeigt.
- Der **QR-Code zur Turnierseite** steht im selben Design wie der QR-Code zum Turnier auf der Info-Seite: zum Scannen vom Bildschirm, mit **Teilen** (Bild und Link), **PNG herunterladen** (z. B. zum Ausdrucken als Aushang) und **Link kopieren**.
- Unter dem QR-Code steht groß ein **Kurzlink** wie `ptmonline.org/k/7kq4mx` – kurz genug, um ihn am Fernseher mit der Fernbedienung abzutippen. Groß-/Kleinschreibung spielt keine Rolle, `o` und `0` sowie `i`/`l` und `1` werden nicht verwechselt. QR-Code, Teilen und Link kopieren nutzen den Kurzlink; der lange Link mit dem Anzeige-Schlüssel steht klein darunter.
- **Neuen Anzeige-Link erzeugen** (unten im Kasten, mit Rückfrage) tauscht Kurzlink und Anzeige-Schlüssel gemeinsam aus – etwa wenn der Link an Personen gelangt ist, die ihn nicht haben sollen. Der bisherige Kurzlink zeigt danach „Kurzlink nicht gefunden“, der lange Link und bereits geöffnete Anzeigen verlieren den Zugriff; auf dem Bildschirm vor Ort öffnest du dann den neuen Link. Gedruckte Aushänge mit dem alten QR-Code musst du ersetzen. Anmeldung, Freigabe-Link und persönliche Live-Links bleiben unberührt.

Anzeige und geteilter Link enthalten einen **Anzeige-Schlüssel**, den nur die Turnierleitung bekommt. Damit öffnen sie Spielplan und Rangliste **ohne Anmeldung** – bei öffentlichen wie privaten Turnieren und auch dann, wenn die Meldeliste **nicht veröffentlicht** ist. Gib den Link also nur weiter, wenn die Teilnehmer ihn sehen dürfen; ein kurzer Hinweis im Kasten erinnert daran. Der Schlüssel gilt nur für die Turnierseite: Anmelden oder der QR-Code der Anmeldung werden damit nicht freigeschaltet. Ohne Schlüssel sind Spielplan und Rangliste auf der Turnierseite wie bisher nur sichtbar, wenn die Meldeliste veröffentlicht ist.

Darunter steht die **Ankündigung** („Mitteilung an alle Teilnehmer", höchstens 300 Zeichen). Du kannst sie schon **vor dem Turnierstart** schreiben, etwa „Einschreiben bis 9:30 Uhr". Sie erscheint in der [Live-Ansicht](Live-Ansicht) und auf der Turnierseite, bis du sie löschst oder das Turnier abschließt. Spieler mit Live-Benachrichtigung erhalten sie sofort als Push.

### Timer

Sobald das Turnier gestartet ist, steht unter der Ankündigung der aufklappbare Kasten **⏱ Timer** für die Rundenzeit, wie der Timer im LibreOffice-Hauptprogramm. Gib die **Dauer (MM:SS)** ein (höchstens 99:59; eine reine Zahl gilt als Minuten, mit **−1**/**+1** lässt sie sich minutenweise ändern) und optional eine **Bezeichnung** wie „Runde 3“, dann **Timer starten**. Dauer und Bezeichnung werden beim nächsten Mal vorbelegt.

Solange der Timer läuft, zeigt der Kasten den Countdown und die Buttons **−1 Minute**, **+1 Minute**, **Anhalten** bzw. **Fortsetzen** und **Stoppen**; **Neu starten** beginnt mit der eingetragenen Dauer von vorn. Der Timer erscheint groß auf der Turnierseite und kompakt in der [Live-Ansicht](Live-Ansicht): Grün läuft, Gelb ist angehalten, Rot blinkend heißt „Zeit abgelaufen“. Jede Änderung kommt sofort auf allen offenen Seiten an. Die abgelaufene Zeit bleibt stehen, bis du den Timer stoppst oder neu startest; mit dem Turnierende verschwindet er.

Auf der Turnierseite steht unter dem Timer **Ton aktivieren**. Wird das am Bildschirm einmal angetippt (Browser spielen Ton erst nach einer Bedienung ab), ertönt bei Ablauf alle 5 Sekunden ein Gong, bis jemand **Gong aus** antippt, der Timer gestoppt oder neu gestartet wird, längstens drei Minuten.

## Turnieroptionen

Unter Ankündigung und Timer und vor den Teilnehmern steht der aufklappbare Kasten **Turnieroptionen**. Er entspricht den Turnieroptionen im LibreOffice-Hauptprogramm und zeigt je Turniersystem nur die Einstellungen, die es dort gibt. Änderungen werden erst mit **Speichern** übernommen; die Anwendung bestätigt das mit „Turnieroptionen gespeichert." Nach dem Turnierende ist der Kasten nicht mehr zu sehen.

| Option | Turniersysteme | Wirkung |
|---|---|---|
| **Spielbahn** | alle | **Keine Bahn (nur laufende Nr.)** – Standard, die Runde zeigt statt der Bahn eine laufende Nummer #. **Leer (Bahn händisch eintragen)** – jede Partie bekommt ein Feld **Bahn**; eine doppelt vergebene Bahn wird rot markiert („Bahn doppelt vergeben"). **Durchnummerieren (1-n)** – Bahnen 1, 2, 3 … in der Reihenfolge der Partien. **Zufällig vergeben** – Bahnen 1 bis n in zufälliger Reihenfolge. Freilose bekommen keine Bahn. |
| **Bahn nur in Runde 1** | K.-o. | Standard. Ab Runde 2 vergibt die Auslosung keine Bahn mehr. Bei einer Cadrage gilt die Cadrage-Runde als Runde 1. |
| **Freilos** (Plus- und Minuspunkte) | Schweizer, Jeder gegen Jeden, Formule X | Ein Freilos zählt als Sieg mit diesen Punkten, Standard 13:7. Die Pluspunkte müssen größer sein als die Minuspunkte. |
| **Buchholz-Wertung des Freiloses** | Schweizer (nur mit Buchholz) | **Null (BPV-Regel: 0 Buchholz)** – Standard: Das Freilos bringt keinen Buchholz. Weil das Freilos ein geschenkter Sieg ist, steht das Freilos-Team damit am Ende seiner Sieggruppe – das gleicht den geschenkten Sieg weitgehend aus. **Neutral (fiktiver Durchschnittsgegner)** – Option: Das Freilos zählt wie ein Gegner mit ausgeglichener Bilanz, je Freilos `(Runden − 1) / 2` Buchholz (abgerundet, also keine halben Punkte) und `eigene Siege + (Runden − 1) · Runden / 2` Feinbuchholz. Nach Runde 1 hat das Freilos-Team damit dieselben Werte wie jeder andere Sieger; insgesamt bevorzugt das Freilos-Teams leicht. Gezählt werden nur Runden mit mindestens einem Ergebnis. Kopierte Turniere übernehmen die Einstellung. |
| **Nicht gespielte Runde** (Plus- und Minuspunkte) | Supermêlée | Wer in einer Runde fehlt (inaktiv gesetzt, später gekommen), bekommt diese Punkte, Standard 0:13. Mehr Minus- als Pluspunkte zählen als Niederlage. |
| **Vorrunden und Finalgruppen** (Anzahl Vorrunden, Finalgruppen bilden) | Maastrichter | Zahl der Schweizer Vorrunden (Standard 3) und ob die Finalgruppen **nach Gruppengröße** (Standard) oder **nach Siegen** gebildet werden. Nicht weniger Vorrunden als schon ausgelost; ab Beginn der Finalrunde fest. |
| **Turnierbaum** (Maximale Teams pro Gruppe, Mindestgröße der letzten Gruppe, Spiel um Platz 3) | K.-o., Maastrichter | Bei mehr Teams als der Gruppengröße (Standard 16) entstehen mehrere Gruppen A, B, C …; eine letzte Gruppe unter der Mindestgröße (Standard 4) wird in die vorherige aufgenommen. Gilt beim Auslosen der ersten Runde bzw. (Maastrichter) der ersten Finalrunde. **Spiel um Platz 3 austragen** ist standardmäßig an. |
| **Team-Anzeige in der Spielrunde** | alle außer Supermêlée | Wie die Teams in den Runden heißen: **Teamname (sonst Spielernamen)** (Standard), **Spielernamen** oder **Teamnummer**. |
| **Team-Anzeige in der Rangliste** | alle außer Supermêlée und K.-o. | Dieselbe Auswahl für die Rangliste. |
| **Mêlée-Teams** | Mêlée-Turniere | Feste Teamgröße oder gemischte Teams ohne Freilos, siehe [Besonderheit Mêlée](#besonderheit-mêlée). |
| **Rückrunde spielen** | Jeder gegen Jeden | Nach der Hinrunde spielt jede Paarung ein zweites Mal mit getauschten Seiten. Lässt sich auch noch nach abgeschlossener Hinrunde einschalten; „Nächste Runde starten" ist dann sofort wieder möglich. |

**Wann eine Änderung wirkt:**

- **Spielbahn** gilt sofort für die aktuelle Runde und jede weitere; frühere Runden bleiben unverändert. Die Bahnen der aktuellen Runde werden nur neu vergeben, wenn sich die Einstellung tatsächlich ändert. Wer nur eine andere Option speichert, behält also die bisherigen Bahnen, auch bei **Zufällig vergeben**. Beim Wechsel auf **Leer** bleiben schon vergebene Bahnen stehen, sodass du sie nur noch korrigierst.
- **Freilos-Punkte** gelten rückwirkend auch für bereits gespielte Runden, die Rangliste wird neu berechnet.
- **Buchholz-Wertung des Freiloses** wirkt sofort auf die Rangliste und auf die Reihenfolge der nächsten Auslosung.
- **Team-Anzeige** wirkt sofort in der Durchführung, auf der [Turnierseite](#turnierseite-und-ankündigung) und in der [Live-Ansicht](Live-Ansicht). Die Live-Ansicht zeigt die Teamnummer ohnehin als Kästchen vor jedem Team; bei **Teamnummer** bleibt dort deshalb der Name daneben stehen, damit Spieler am Handy ihren Gegner erkennen.
- **Turnierbaum** und **Mêlée-Teams** wirken erst bei der nächsten Auslosung.

Wechselst du in der Turnierauswahl zu einem anderen Turnier, verfallen nicht gespeicherte Änderungen; der Kasten zeigt dann die Optionen des neu gewählten Turniers.

## Live-Ansicht und Ergebnismeldung

Unter den Turnieroptionen steht der aufklappbare Kasten **Live-Ansicht und Ergebnismeldung**. Er ist schon vor dem Turnierstart da; die Live-Ansicht lässt sich also auch erst am Turniertag freischalten, der persönliche Link steht ohnehin in der Anmeldebestätigung. Gespeichert wird mit **Speichern** („Einstellungen gespeichert.").

| Option | Wirkung |
|---|---|
| **Live-Ansicht freischalten** | Gemeldete Spieler sehen über ihren persönlichen Link Paarungen, Ergebnisse und Rangliste in der [Live-Ansicht](Live-Ansicht). Bei neuen Turnieren ausgeschaltet (Schnellstart: eingeschaltet). |
| **Spieler dürfen Ergebnisse ihrer laufenden Partie in der Live-Ansicht melden** | Nur mit freigeschalteter Live-Ansicht wählbar, nicht bei Trip-Tête. Schaltest du die Live-Ansicht aus, wird die Ergebnismeldung mit ausgeschaltet. |
| **Ergebnisse müssen von der Turnierleitung geprüft werden** | Nur bei eingeschalteter Ergebnismeldung. Eingeschaltet erscheinen gemeldete Ergebnisse erst öffentlich, wenn die Turnierleitung sie bestätigt hat. Standard aus: Meldungen sind sofort öffentlich. |

Ist das Turnier mit einem Turnierdokument verbunden, ist das Dokument maßgeblich: Der Kasten zeigt den Stand nur an, eingestellt wird in der Turnier-Konfiguration des Dokuments (siehe [Desktop-Integration und API](Desktop-Integration-und-API)). Ob gemeldete Ergebnisse übernommen werden, entscheidet die Turnierleitung dann im Dokument.

### Warum beim Freilos-Buchholz „Null“ der Standard ist

Ein Freilos ist ein geschenkter Sieg – gegen einen typischen Gegner im Schnitt rund 0,6 Siege wert. Das Freilos-Team landet dadurch in einer höheren Sieggruppe, als es erspielt hat. **Null** setzt es dort ans Ende und gleicht den geschenkten Sieg so weitgehend aus. **Neutral** nimmt diesen Ausgleich weg und bevorzugt Freilos-Teams.

Eine Simulation mit der Auslosung von PTM-Online und Teams bekannter Spielstärke (5 Runden, je 600–3000 Turniere) zeigt, wie viele Plätze ein Freilos-Team besser landet als ein gleich starkes Team ohne Freilos (Freilos in Runde 1 / Freilos ab Runde 2):

| Teilnehmerfeld | Null | Neutral |
|---|---|---|
| 15 Teams | −0,8 / −0,5 | +0,2 / +0,1 |
| 25 Teams | ±0 / +0,4 | +1,8 / +1,3 |
| 57 Teams | +2,2 / +2,3 | +6,6 / +4,7 |

Zum Vergleich: Die Regel „Freilos zählt wie der Buchholz des schlechtesten Teams“ (Pétanque-Verband NRW) bevorzugt Freilos-Teams noch stärker (+2 bis +12 Plätze). Wer **Neutral** wählt, sollte das in der Ausschreibung nennen. Buchholz und Feinbuchholz sind in beiden Fällen ganze Zahlen – halbe Buchholz-Punkte gibt es im Pétanque nicht.

### Teamnummern

Bei Formée-Turnieren, die online durchgeführt werden, bekommt jede **bestätigte Meldung** schon bei der Anmeldung eine feste **Teamnummer** – wie die Nr. der Meldeliste im LibreOffice-Hauptprogramm. Die Nummer steht in der [Anmeldungsverwaltung](Anmeldungen-und-Warteliste), in der Meldeliste, in den Runden, in der Rangliste und in der [Live-Ansicht](Live-Ansicht).

- Die Nummern werden in der Reihenfolge der Anmeldung vergeben. Neue Meldungen füllen zuerst die Lücken stornierter Meldungen.
- Ein Team, das schon gespielt hat, behält seine Nummer auch nach einer Stornierung.
- Jede Nummer gibt es im Turnier nur einmal, auch wenn mehrere Meldungen gleichzeitig bestätigt werden.
- Bei Mêlée ist die Teamnummer die Reihenfolge der ausgelosten Teams; nachträglich ausgeloste Teams bekommen die nächsten Nummern.
- Ist das Turnier mit einem LibreOffice-Turnierdokument verbunden, vergibt das Dokument die Nummern; online vergebene Nummern gelten dann nicht mehr.

## Checkliste vor jeder neuen Runde

- Sind alle Ergebnisse der aktuellen Runde gespeichert?
- Stimmen die aktiven Teilnehmer mit den tatsächlich anwesenden Spielern überein?
- Sind Nachrücker oder neue Teilnehmer ergänzt und aktive Kontrollkästchen korrekt gesetzt?
- Erfüllt die aktive Spielerzahl die Anforderungen von System und Formation?
- Passen bei Mêlée die ausgelosten Teams (vor Runde 1 notfalls **Teams neu auslosen**)?

Während des Turniers zeigt die [Turnierseite](#turnierseite-und-ankündigung) die Runden und den aktuellen Stand; gemeldete Spieler sehen ihre Partien in der [Live-Ansicht](Live-Ansicht), sofern sie in der Turnierverwaltung freigeschaltet ist. Nach dem Turnier ersetzt die veröffentlichte Endrangliste den Spielplan auf der Turnierseite.
