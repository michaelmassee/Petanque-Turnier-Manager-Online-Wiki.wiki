# VIP-Stufen: Gold, Silber und Bronze

VIP-Stufen geben einer **Meldung** Vorrang bei der Vergabe von Startplätzen und auf der Warteliste. Die Turnierleitung entscheidet, wer welche Stufe erhält, etwa Ehrengäste, Sponsoren oder Titelverteidiger.

> **Vor dem Einsatz im Turnier prüfen:** Teste die neue VIP-Logik zuerst in einem privaten Testturnier mit Testmeldungen und eigenen E-Mail-Adressen. Prüfe insbesondere volle Teilnehmerlisten, Verdrängung, Nachrücken und nachträgliche Stufenänderungen. **Ohne aktivierte Warteliste wird eine verdrängte Meldung storniert.** Änderungen können sofort den Anmeldestatus ändern und E-Mails auslösen.

## Stufen und Geltungsbereich

| Stufe | Vorrang vor |
|---|---|
| **VIP Gold** | Silber, Bronze und Meldungen ohne VIP |
| **VIP Silber** | Bronze und Meldungen ohne VIP |
| **VIP Bronze** | Meldungen ohne VIP |
| **ohne VIP** | keiner VIP-Stufe |

Die Reihenfolge lautet immer **Gold → Silber → Bronze → ohne VIP**. Innerhalb derselben Stufe entscheidet der Meldezeitpunkt über die Reihenfolge der Warteliste; früher gemeldete Meldungen stehen vorn.

- Die Stufe gilt für die **gesamte Meldung**: bei Formée für das Team, bei einer Einzelanmeldung für den einzelnen Spieler. Innerhalb eines Formée-Teams werden keine unterschiedlichen VIP-Stufen pro Spieler vergeben.
- Eine mögliche Vereinsregel für „halbes VIP“ bei einer Doublette: Gold für Teams mit zwei bevorzugten Spielern, Silber oder Bronze für Teams mit nur einem bevorzugten Spieler. Das ist eine **manuelle Zuordnung der Turnierleitung**, keine automatische Berechnung aus den Spielern.
- VIP kann nur die Turnierleitung vergeben; Teilnehmer können bei der Selbstanmeldung keine Stufe wählen.
- Bisherige Meldungen mit dem alten VIP-Kennzeichen wurden bei der Umstellung zu **VIP Gold**.
- Die VIP-Stufe regelt die Anmeldung. Sie ersetzt weder die Bestätigung noch den Anwesenheitscheck und ist keine Setzposition für die Auslosung.

## VIP vergeben und ändern

1. **Anmeldungen** öffnen und das Turnier auswählen.
2. Die gewünschte Meldung suchen.
3. In der Zeile unter **VIP-Stufe** „ohne VIP“, „VIP Bronze“, „VIP Silber“ oder „VIP Gold“ wählen. **Die Auswahl speichert sofort.** Alternativ die Meldung im Bearbeiten-Dialog ändern und speichern.
4. Danach den Anmeldestatus und gegebenenfalls die Warteliste prüfen. Das farbige VIP-Badge zeigt die gespeicherte Stufe.

Das **?** neben der Auswahl öffnet die Kurzhilfe **Was bewirkt VIP?**. Die Filter **Nur VIP**, **Ohne VIP**, **VIP Gold**, **VIP Silber** und **VIP Bronze** helfen bei der Kontrolle. In der öffentlichen Teilnehmerliste erscheint das Badge ebenfalls, sofern die Liste freigegeben ist und die Meldung dort angezeigt wird.

## Freie und belegte Startplätze

Einen Startplatz belegen Meldungen mit Status **Offen** oder **Bestätigt**. Eine offene Meldung hält also bereits vor der Freigabe einen Platz. Warteliste, Storniert und Abgelehnt belegen keinen Startplatz.

Bei einem freien Platz erhält eine neue Meldung unabhängig von ihrer VIP-Stufe den Status:

- **Offen**, wenn die Turnierleitung Anmeldungen vor der Bestätigung prüfen muss;
- **Bestätigt**, wenn keine solche Prüfung erforderlich ist.

Die Schnellaufnahme unter [Turnier starten](Turnier-starten) bestätigt Meldungen unmittelbar. Die allgemeine [Kombinationsmatrix](Anmeldungen-und-Warteliste#kombinationsmatrix) zeigt das Zusammenspiel der Einstellungen.

Bei **Max. Meldungen = 0** gibt es keine feste Startplatzgrenze und damit keine kapazitätsbedingte VIP-Verdrängung. Das Teilnehmer-Limit des Benutzerkontos gilt weiterhin; VIP hebt es nicht auf.

## Verdrängung bei vollem Turnier

Ist die Startplatzgrenze erreicht, kann eine neue VIP-Meldung eine bereits platzierte Meldung verdrängen. Dabei gilt:

1. Es kommen nur Meldungen mit **niedrigerer Stufe** und Status **Offen** oder **Bestätigt** infrage.
2. Zuerst wird die niedrigste vorhandene Stufe gewählt: ohne VIP vor Bronze vor Silber.
3. Gibt es mehrere Meldungen dieser niedrigsten Stufe, wird die **zuletzt gemeldete** verdrängt.
4. Bei aktivierter Warteliste erhält die verdrängte Meldung den Status **Warteliste**. Ohne Warteliste erhält sie den Status **Storniert**. Das betroffene Team wird per E-Mail (sofern das Turnier Mails versenden darf) sowie per Postbox und Push informiert. Wer gespeichert hat, sieht direkt danach eine Warnung, welche Meldung verschoben bzw. storniert wurde. Hat nicht der Besitzer des Turniers gespeichert, erhält er zusätzlich eine Postbox-Nachricht.

| Neue VIP-Stufe | Kann verdrängen | Kann nicht verdrängen |
|---|---|---|
| Gold | ohne VIP, Bronze, Silber | Gold |
| Silber | ohne VIP, Bronze | Silber, Gold |
| Bronze | ohne VIP | Bronze, Silber, Gold |

**Gleiche oder höhere Stufen werden nicht verdrängt.** Gibt es keine niedrigere Stufe mit Startplatz, kommt die neue Meldung auf die Warteliste. Ist die Warteliste ausgeschaltet, wird die Neuanmeldung wegen voller Kapazität abgewiesen. Eine VIP-Stufe garantiert deshalb keinen Startplatz.

### Beispiel: Silber verdrängt zuerst ohne VIP

Ein Turnier hat vier Startplätze. Bestätigt sind:

| Meldung | Stufe | Meldezeit |
|---|---|---|
| Team A | Gold | 09:00 |
| Team B | Bronze | 09:30 |
| Team C | ohne VIP | 10:00 |
| Team D | ohne VIP | 10:30 |

Die Turnierleitung ergänzt Team E als **VIP Silber**. Verdrängt wird **Team D**: zuerst zählt die niedrigste Stufe, innerhalb dieser Stufe die späteste Meldung. Team B behält seinen Platz, selbst wenn es später als Team D gemeldet worden wäre.

Ist die Warteliste aktiv, steht Team D anschließend dort; ist sie ausgeschaltet, wird Team D storniert. Team E bekommt je nach Bestätigungspflicht den Status Offen oder Bestätigt.

## Warteliste und automatisches Nachrücken

Für die Warteliste und das automatische Nachrücken gilt dieselbe Reihenfolge:

1. Gold, danach Silber, danach Bronze, danach ohne VIP.
2. Innerhalb derselben Stufe die früheste Meldung zuerst.

**Beispiel:** Auf der Warteliste stehen ein Team ohne VIP seit 09:00 Uhr, zwei Silber-Teams seit 10:00 und 11:00 Uhr sowie ein Gold-Team seit 12:00 Uhr. Bei einem freien Platz rückt zuerst das Gold-Team nach. Danach folgen Silber 10:00 Uhr, Silber 11:00 Uhr und zuletzt das Team ohne VIP.

Automatisches Nachrücken setzt voraus, dass **Automatisch von der Warteliste nachrücken** eingeschaltet ist, eine feste Startplatzgrenze besteht und das Turnier weder Entwurf noch gestartet oder abgeschlossen ist. Bei Durchführung über das verbundene Turnierdokument erfolgt kein automatisches Online-Nachrücken. Nach Ablauf der Meldefrist kann weiterhin nachgerückt werden, solange diese Voraussetzungen erfüllt sind.

Typische Auslöser sind eine Absage, Stornierung, Ablehnung oder Löschung einer platzierten Meldung, das Erhöhen der maximalen Meldungen oder das Einschalten des automatischen Nachrückens bei freien Plätzen. Setzt die Turnierleitung eine Meldung ausdrücklich auf die Warteliste, löst das kein automatisches Nachrücken aus.

Nachgerückte Meldungen werden je nach Bestätigungspflicht **Offen** oder **Bestätigt**; das Team wird per E-Mail und Postbox informiert. Die einzelnen Voraussetzungen stehen auch unter [Nachrücken von der Warteliste](Anmeldungen-und-Warteliste#nachrücken-von-der-warteliste).

## Nachträgliche Änderungen und erneutes Speichern

| Aktion | Wirkung |
|---|---|
| Einer Wartelisten-Meldung VIP geben oder sie hochstufen | Sie bekommt einen freien Platz oder verdrängt eine niedrigere Stufe. Gibt es weder einen freien Platz noch eine verdrängbare Meldung, bleibt sie auf der Warteliste. |
| Eine bereits platzierte Meldung herabstufen oder VIP ausschalten | Der Startplatz bleibt erhalten. Frühere Verdrängungen werden dadurch nicht rückgängig gemacht. |
| Einer stornierten oder abgelehnten Meldung VIP geben | Der Status bleibt unverändert; VIP allein nimmt die Meldung nicht wieder auf. |

**Bei einer Wartelisten-Meldung zählt die beim Speichern gesetzte VIP-Stufe:** Auch das erneute Speichern mit unveränderter positiver Stufe oder das Herabstufen auf eine weiterhin positive Stufe kann einen freien Platz belegen oder eine noch niedrigere Meldung verdrängen. Das ist nicht auf die erstmalige Vergabe oder das Hochstufen beschränkt. Mit **ohne VIP** wird keine VIP-Platzvergabe ausgelöst.

Die gezielte Platzvergabe beim Speichern einer VIP-Meldung wirkt auch dann, wenn **Automatisch von der Warteliste nachrücken** ausgeschaltet ist. Diese Option steuert das allgemeine automatische Auffüllen freier Plätze; sie verhindert keine VIP-Verdrängung durch eine Bearbeitung.

## Vor dem Turniereinsatz testen

Lege ein **privates Testturnier mit wenigen Startplätzen** an und verwende ausschließlich Testpersonen und E-Mail-Adressen, deren Nachrichten du selbst prüfen kannst. Die Anmeldung darf für diese Tests geöffnet sein; das Turnier sollte noch nicht gestartet werden. Teste jede Situation mit einem passenden Ausgangsbestand, damit frühere Verdrängungen das Ergebnis nicht verfälschen.

| Testfall | Erwartete Kontrolle |
|---|---|
| Freier Platz, mit und ohne Bestätigungspflicht | Neue Meldung wird Offen bzw. Bestätigt. |
| Turnier voll, neue Silber-Meldung, Bronze und ohne VIP vorhanden | Zuerst wird ohne VIP verdrängt; innerhalb dieser Stufe die neueste Meldung. |
| Turnier voll, nur Gold und Silber vorhanden, neue Silber-Meldung | Keine gleiche oder höhere Stufe wird verdrängt. |
| Verdrängung mit aktivierter Warteliste | Betroffene Meldung steht auf der Warteliste; E-Mail kontrollieren. |
| Verdrängung ohne Warteliste | Betroffene Meldung wird storniert; E-Mail kontrollieren. |
| Platz wird frei, automatische Nachrückoption aktiv | Höchste Wartelisten-Stufe rückt nach, innerhalb der Stufe die älteste Meldung. |
| Platz wird frei, automatische Nachrückoption aus | Kein allgemeines automatisches Nachrücken; eine gezielte VIP-Bearbeitung kann trotzdem einen Platz vergeben. |
| Wartelisten-Meldung nachträglich auf Bronze, Silber oder Gold setzen | Status, belegte Plätze und gegebenenfalls verdrängte Meldung prüfen. |
| Wartelisten-Meldung mit unveränderter oder herabgesetzter positiver VIP-Stufe speichern | Ebenfalls mögliche Platzvergabe oder Verdrängung kontrollieren. |
| Platzierte VIP-Meldung auf ohne VIP setzen | Startplatz bleibt bestehen; verdrängte Teams werden nicht automatisch zurückgeholt. |
| Stornierter Meldung VIP geben | Meldung bleibt storniert. |

**Erst nach dieser Prüfung im echten Turnier verwenden.** Kontrolliere vor dem Start außerdem die bestätigten Meldungen und die tatsächliche Anwesenheit unter [Turnier starten](Turnier-starten). Bei unerwarteten Ergebnissen notiere Ausgangsstatus, Stufen, Meldezeiten und Turniereinstellungen und [melde den Fehler](https://github.com/michaelmassee/Petanque-Turnier-Manager-Online/issues).

Weiterführend: [Anmeldungen und Warteliste](Anmeldungen-und-Warteliste), [Turnierverwaltung](Turnierverwaltung#plätze-warteliste-und-anmeldezeitraum) und [Online-Anmeldung](Online-Anmeldung).
