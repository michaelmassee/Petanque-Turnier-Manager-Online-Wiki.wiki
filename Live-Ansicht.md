# Live-Ansicht

Die Live-Ansicht ist die persönliche Turnierseite eines gemeldeten Spielers am Spieltag. Sie zeigt die aktuelle Partie mit Gegner und Bahn, die eigenen bisherigen Partien und die Rangliste. Je nach Turniereinstellung kann der Spieler dort auch das Ergebnis seiner Partie melden.

## Voraussetzung: Live-Ansicht freigeschaltet

Die Turnierleitung entscheidet unter [Turnier starten → Live-Ansicht und Ergebnismeldung](Turnier-starten#live-ansicht-und-ergebnismeldung) mit der Option **Live-Ansicht freischalten**, ob es für ihr Turnier eine Live-Ansicht gibt – auch erst am Turniertag, denn der persönliche Link steht schon in der Anmeldebestätigung. Bei neuen Turnieren ist die Option ausgeschaltet. Bei einem verbundenen Turnierdokument wird sie im Dokument eingestellt (Turnier-Konfiguration „PTM-Online Live-Ansicht“).

Ist sie ausgeschaltet, öffnet der persönliche Link trotzdem, zeigt aber deutlich **Live-Ansicht nicht aktiviert** statt Runden und Rangliste. Benachrichtigungen bei neuen Runden werden dann nicht verschickt.

## Live-Ansicht öffnen

Es gibt zwei Wege:

- **Persönlicher Live-Link:** Er steht in der Bestätigungsmail der Anmeldung. Ein Konto ist dafür nicht nötig. Der Link wird auf dem Gerät gemerkt (**Auf diesem Gerät gemerkt**) und kann mit **Vergessen** wieder entfernt werden.
- **Mit Benutzerkonto:** Im Menü **Live → Meine Turniere** stehen alle Turniere, in denen das Konto gemeldet ist. Anmeldungen, die sowohl über einen gemerkten Link als auch über das Konto bekannt sind, erscheinen nur einmal.

Der Live-Link ist persönlich. Er sollte nicht öffentlich geteilt werden, weil er die Anmeldung des Spielers öffnet.

## Was die Live-Ansicht zeigt

| Bereich | Inhalt |
|---|---|
| **Meine Anmeldung** | Anmeldestatus, Team und Mitspieler. Bei Mêlée-Turnieren werden auch online ausgeloste Teampartner genannt. |
| **Aktuelle Partie** | Runde, Gegner, Bahn und – falls schon erfasst – das Ergebnis. Ein **Freilos** wird als solches angezeigt. Ist die Meldeliste eines öffentlichen Turniers veröffentlicht, führt **Ganze Runde ansehen** zur Turnierseite mit allen Partien der Runde. |
| **Meine Partien** | Alle bisherigen Partien als Tabelle wie die Spielrunde im PTM Desktop: Runde, ggf. Bahn bzw. Stufe, Mitspieler (Supermêlée), Gegner und Ergebnis. Siege und Niederlagen sind farbig markiert. |
| **Rangliste** | Eigener Platz sowie die vollständige Rangliste mit den Wertungsspalten des Turniersystems, zum Beispiel Siege, Punktedifferenz und Buchholz/Feinbuchholz beim Schweizer System (siehe [Spalten der Rangliste](Turnier-starten#spalten-der-rangliste)). Bei K.-o.-Turnieren entfällt die Rangliste. |

Bei festen Teams steht vor jedem Team seine **Teamnummer**. Ob daneben der Teamname oder die Spielernamen stehen, legt die Turnierleitung mit der Turnieroption **Team-Anzeige in der Spielrunde** fest (siehe [Turnieroptionen](Turnier-starten#turnieroptionen)); bei Formée-Turnieren gilt das auch für das eigene Team oben auf der Seite, bei Mêlée steht dort der eigene Name.

Zusätzlich zeigt die Ansicht Hinweise wie „Das Turnier hat noch nicht begonnen", „Du pausierst gerade. Für neue Runden wirst du nicht ausgelost." oder „Das Turnier ist beendet." Solange die Seite offen ist, aktualisiert sie sich bei jeder Änderung sofort (eingetragene Ergebnisse, neue Runde, Ankündigung, Timer). Läuft ein [Timer](Turnier-starten#timer) der Turnierleitung, steht die Restzeit unter der Ankündigung. Über **Aktualisieren** lässt sich der Stand jederzeit neu laden.

Wird das Turnier von einem verbundenen LibreOffice-Turnierdokument geführt, zeigt die Live-Ansicht dieselben Inhalte, die das Dokument überträgt, einschließlich Bahn und Datenstand („Turnierdaten vom …"). Siehe [Desktop-Integration und API](Desktop-Integration-und-API).

## Benachrichtigung bei neuer Runde

Mit **Benachrichtigungen für neue Runden aktivieren** erhält der Spieler eine Push-Nachricht, sobald eine neue Runde ausgelost ist. Auf dem iPhone muss die App dafür zuerst zum Home-Bildschirm hinzugefügt und der Link dort geöffnet werden. Hat ein Gerät noch kein Push-Abo, schaltet die Live-Ansicht die Rundenbenachrichtigung automatisch ein; wer sie einmal mit **Benachrichtigungen ausschalten** abbestellt hat, bleibt abgemeldet.

## Ergebnis melden

Hat die Turnierleitung zusätzlich **Spieler dürfen Ergebnisse ihrer laufenden Partie in der Live-Ansicht melden** aktiviert, erscheint bei der aktuellen Partie **Ergebnis melden**:

1. **Eigene Punkte** und **Gegnerische Punkte** eintragen. Ein Unentschieden ist nicht möglich.
2. **Ergebnis melden** wählen.

Melden kann nur, wer angemeldet ist und dessen Konto mit der Anmeldung verknüpft ist. Wer die Live-Ansicht über den persönlichen Link oder den Live-QR-Code geöffnet hat, sieht stattdessen **Bitte anmelden, um Ergebnisse zu melden.** mit dem Button **Anmelden** bzw. – schon angemeldet – **Mit meinem Konto öffnen**. Die Meldung erscheint sofort bei der Turnierleitung und ist standardmäßig sofort für alle sichtbar. Hat die Turnierleitung **Gemeldete Ergebnisse erst nach Bestätigung durch die Turnierleitung veröffentlichen** gewählt, sehen die anderen sie erst nach der Bestätigung; bis dahin zeigt die Live-Ansicht beider Teams „Gemeldet: 13:7. Die Turnierleitung bestätigt das Ergebnis." Pro Partie kann nur einmal gemeldet werden; liegt bereits ein Ergebnis vor, ist keine weitere Meldung möglich. Die Turnierleitung erhält eine Push-Nachricht „Ergebnis gemeldet" und sieht im Spielbetrieb, welches Team das Ergebnis gemeldet hat. Sie kann ein falsches Ergebnis jederzeit korrigieren (siehe [Turnier starten](Turnier-starten#4-ergebnisse-eintragen)).

Ist die Ergebnismeldung ausgeschaltet, zeigt die Live-Ansicht den Hinweis, das Ergebnis direkt bei der Turnierleitung zu melden.

**Bei verbundenem Turnierdokument:** Die Meldung wird zunächst als offene Meldung gespeichert („Gemeldet: 13:7. Die Turnierleitung bestätigt das Ergebnis.") und erst übernommen, wenn die Turnierleitung sie im Turnierdokument annimmt. Verwirft die Turnierleitung sie, sieht der Spieler einen Hinweis, das Ergebnis direkt zu klären.

## Häufige Fragen

**Warum sehe ich „Live-Ansicht nicht aktiviert"?**
Die Turnierleitung hat die Live-Ansicht für dieses Turnier nicht freigeschaltet. Paarungen und Ergebnisse erfährst du dann vor Ort.

**Warum kann ich kein Ergebnis melden?**
Entweder ist die Ergebnismeldung für das Turnier ausgeschaltet, für die Partie liegt schon ein Ergebnis vor oder du bist in der aktuellen Runde nicht eingeteilt.

**Ich finde meinen Live-Link nicht mehr.**
Er steht in der Bestätigungsmail der Anmeldung. Mit Benutzerkonto findest du das Turnier außerdem unter **Live → Meine Turniere**.
