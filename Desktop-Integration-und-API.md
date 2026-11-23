# Desktop-Integration und API

Der Pétanque Turnier Manager Online kann eigenständig genutzt und mit berechtigten Turnierprogrammen verbunden werden. Dafür sind API-Zugänge vorgesehen. Das wichtigste Beispiel ist der [Pétanque-Turnier-Manager für LibreOffice Calc](https://github.com/michaelmassee/Petanque-Turnier-Manager), das Desktop-Programm, das alle Turniersysteme beherrscht (siehe [Turnier starten](Turnier-starten) für die Online-Einschränkungen). Grundsätzlich kann aber jede autorisierte Software denselben API-Zugang nutzen.

## API-Zugänge

Turnierleiter beantragen ihren Zugang im Bereich „API-Zugänge". Ein Zugang ist erst verwendbar, nachdem er von einem Administrator freigegeben wurde. Der geheime Schlüssel wird nur einmal angezeigt und muss sicher abgelegt werden.

Ein API-Zugang ist auf die Turniere seines Besitzers beschränkt. Er gewährt keinen Zugriff auf die Benutzerverwaltung oder fremde Turniere.

## Synchronisierung

Autorisierte Programme können Turnierdaten, Anmeldungen und Ergebnisse übertragen bzw. abgleichen. Vor einer produktiven Synchronisierung sollte immer mit einem einzelnen Testturnier geprüft werden, welche Datenquelle für die jeweiligen Felder maßgeblich ist.

## Verbundenes Turnierdokument ist führend

Sobald ein Online-Turnier mit einem LibreOffice-Turnierdokument verbunden ist – nicht erst, wenn das Dokument das Turnier startet –, ist das Dokument die maßgebliche Quelle:

- Online-Start, Auslosung und Ergebniseingabe unter [Turnier starten](Turnier-starten) sind gesperrt.
- Formation, Schweizer Ranglistenmodus, das Spiel um Platz 3 und **Teamname abfragen** werden aus dem Dokument übernommen (siehe [Teamnamen](#teamnamen)), ebenso **Live-Ansicht** und **Ergebnismeldung durch Spieler** (Turnier-Konfiguration „PTM-Online Live-Ansicht“ und „PTM-Online Ergebnismeldung durch Spieler“). Dort gibt es „Ja“, „Nein“ und „Wie in PTM-Online“ (Standard): Nur Ja oder Nein wird übertragen, sonst bleibt der online eingestellte Stand. Online sind die beiden Schalter dann nur zur Anzeige.
- Die vom Dokument übertragene Rangliste gilt auch dann, wenn der Online-Start zurückgesetzt wird.
- Die öffentliche Turnierseite zeigt den Spielplan verbundener Turniere mit Bahn, Stufe, Rangliste und Datenstand – auch für Systeme, die online nicht selbst ausgelost werden können, etwa Poule A/B, Kaskaden-KO, Maastrichter und Trip-Tête.
- Die [Live-Ansicht](Live-Ansicht) zeigt dieselben Inhalte wie bei einem Online-Turnier, einschließlich Bahn unter „Meine Partien".

Liegen bereits Anmeldungen vor, kann auch das Dokument die Formation nicht mehr ändern.

Mit **Vom Turnierdokument trennen** in der Turnierverwaltung wird die Verbindung gelöst. Meldeliste, Runden und Rangliste werden danach online geführt; bisher übertragene Runden bleiben erhalten.

## Teamnamen

Turnierdokument und PTM Online führen Teamnamen in denselben drei Modi. Das Dokument bestimmt den Modus und überträgt ihn beim Verbinden und bei jeder Änderung:

| Meldeliste im Dokument | PTM Online |
|---|---|
| Kein Teamname | **Teamname abfragen** aus |
| Teamname zusätzlich zu den Spielern | **Teamname abfragen** an, Angabe freiwillig |
| Formation „Nur Teamname“ | Formation **Andere**, Teamname Pflicht |

Die Teamnamen der einzelnen Anmeldungen werden in beide Richtungen abgeglichen. Was nur online geändert wurde, übernimmt das Dokument. Was nur im Dokument geändert wurde, geht nach PTM Online. Wurde der Teamname auf beiden Seiten verschieden geändert, entscheidet die Turnierleitung im Dokument in der Konfliktliste.

Bei „Nur Teamname“ ist der Teamname die Meldung selbst. Die Kontaktperson einer Online-Anmeldung kommt im Dokument nicht vor und bleibt bei Änderungen aus dem Dokument unverändert. Im Dokument erfasste Teams legt PTM Online ohne Kontaktperson an; über das Anmeldeformular ist die Kontaktperson weiterhin Pflicht.

## Ergebnismeldungen von Spielern

Ist die Ergebnismeldung durch Spieler eingeschaltet, können Spieler auch bei verbundenem Dokument in der Live-Ansicht ein Ergebnis melden. Die Meldung wird als offene Meldung gespeichert – je Partie höchstens eine. Das Dokument ruft offene Meldungen ab. Standardmäßig trägt es eine Meldung direkt in die Spielrunde ein, wenn die Partie dort noch kein Ergebnis hat; steht dort schon ein anderes, kommt sie in die Konfliktliste. Ist in der Turnier-Konfiguration des Dokuments **Ergebnisse müssen von der Turnierleitung geprüft werden** eingeschaltet, landet jede Meldung in der Konfliktliste, und die Turnierleitung nimmt sie an oder verwirft sie. Überträgt das Dokument ein Ergebnis für die Partie oder wird die Runde gelöscht, ist die offene Meldung erledigt.

## Zuordnung von Anmeldungen

Das Turnierdokument kann für jede Online-Anmeldung seine lokale Meldungs-ID beim Server hinterlegen, ohne dabei Anmeldedaten zu ändern. So kennt der Server die Zuordnung auch bei importierten Anmeldungen, und das Dokument kann sie wiederherstellen, wenn eine lokale Zeile gelöscht wurde. Eine ID, die bereits einer anderen Anmeldung zugeordnet ist, bleibt dort und wird als Konflikt gemeldet.

API-Schlüssel gehören nicht in öffentliche Dokumente, Screenshots, E-Mails oder Quellcode. Bei einem Verdacht auf Verlust sollte der Zugang widerrufen und neu beantragt werden.
