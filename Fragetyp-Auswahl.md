# Fragetyp „Auswahl“: eine Antwort pro Spieler

Mit dem Fragetyp **Auswahl (Pflicht)** gibst du mehrere Antworten vor. Bei der Online-Anmeldung wählt jeder Spieler genau einen Eintrag aus einer Auswahlliste. Das eignet sich für Entscheidungen wie die Essensplanung: Schinken-Salami-Pizzabrötchen, vegetarische Pizzabrötchen oder nichts essen.

## Beispiel: Pizzabrötchen für den Turniertag

### Bisher: drei einzelne Ankreuzfragen

![Bisheriges Formular mit getrennten Checkboxen für Schinken-Salami-Pizzabrötchen, vegetarische Pizzabrötchen und nichts essen](images/fragetyp-auswahl-checkboxen.png)

Im gezeigten Formular werden drei Fragen einzeln angeboten:

- Möchtest du die leckeren Schinken-Salami-Pizzabrötchen essen?
- Möchtest du die leckeren vegetarischen Pizzabrötchen essen?
- Möchtest du nichts essen?

Bei unabhängigen Checkboxen kann jemand mehrere Antworten gleichzeitig ankreuzen – zum Beispiel Pizzabrötchen und „nichts essen“. Bleiben alle Kästchen leer, ist unklar, ob die Person nichts möchte oder die Frage übersehen hat. Außerdem wiederholt sich der Dank des Thekendienstes bei jeder Frage.

### Mit Auswahl: eine Frage mit drei Antworten

Lege für diese Entscheidung eine einzige Frage an:

| Feld in der Turnierverwaltung | Eingabe |
|---|---|
| **Frage** | Was möchtest du essen? |
| **Fragetyp** | Auswahl (Pflicht) |
| **Eintrag 1** | Schinken-Salami-Pizzabrötchen |
| **Eintrag 2** | Vegetarische Pizzabrötchen |
| **Eintrag 3** | Ich möchte nichts essen |

Im Anmeldeformular erscheint die Frage als Auswahlliste. Schematisch sieht sie beim Öffnen so aus:

```text
Was möchtest du essen? *
Bitte wählen …
  Schinken-Salami-Pizzabrötchen
  Vegetarische Pizzabrötchen
  Ich möchte nichts essen
```

Die Liste startet mit **Bitte wählen …**, ohne vorausgewählte Antwort. Jeder Spieler entscheidet sich selbst für genau einen Eintrag. Wer nichts essen möchte, wählt ausdrücklich **Ich möchte nichts essen**. So lässt sich diese Antwort von einer noch fehlenden Angabe unterscheiden.

Wenn du den Dank beibehalten möchtest, ergänze ihn einmal im Feld **Frage**, zum Beispiel:

```text
Was möchtest du essen?
Der Thekendienst bedankt sich für deine Antwort.
```

Die drei Antworttexte bleiben dabei kurz und übersichtlich.

## Auswahlfrage einrichten

1. Öffne dein Turnier in der **Turnierverwaltung** zum Bearbeiten.
2. Gehe zu **Zusätzliche Teilnehmerfragen** und wähle **Frage hinzufügen**.
3. Trage unter **Frage** den Text „Was möchtest du essen?“ ein.
4. Stelle den **Fragetyp** auf **Auswahl (Pflicht)**.
5. Fülle die beiden vorhandenen Einträge mit „Schinken-Salami-Pizzabrötchen“ und „Vegetarische Pizzabrötchen“.
6. Klicke auf **Eintrag hinzufügen** und ergänze „Ich möchte nichts essen“.
7. Speichere das Turnier und prüfe anschließend das Anmeldeformular.

Pro Turnier sind insgesamt bis zu **zehn Teilnehmerfragen** möglich. Der Fragetext muss **2 bis 250 Zeichen** lang sein. Eine Auswahlfrage benötigt **2 bis 20 Einträge**, jeweils mit **1 bis 80 Zeichen**. Mit **Eintrag hinzufügen** und **Eintrag entfernen** passt du die Antworten an.

## Jeder Spieler antwortet für sich

Die Antwort gilt pro Spieler, nicht pauschal für das ganze Team. Bei einer Formée-Doublette kann der Hauptspieler beispielsweise „Schinken-Salami-Pizzabrötchen“ und der Partner „Vegetarische Pizzabrötchen“ auswählen. Bei einer Formée-Triplette beantwortet auch der dritte gemeldete Spieler die Frage.

Bei der **Online-Selbstanmeldung** ist für jeden gemeldeten Spieler eine Antwort erforderlich. Ohne vollständige Auswahl kann die Anmeldung nicht abgesendet werden.

Wenn die **Turnierleitung eine Meldung manuell erfasst oder bearbeitet**, darf die Auswahl leer bleiben, etwa wenn die Essenswünsche noch nicht bekannt sind. Eine fehlende Antwort bedeutet dabei nicht „Ich möchte nichts essen“.

## Mengen für den Thekendienst ablesen

Unter **Anmeldungen** wählst du dein Turnier aus. Über der Meldeliste zeigt die Anwendung für jede Auswahlfrage die Anzahl pro Eintrag an.

Ein fiktives Beispiel mit 40 Spielern:

| Antwort | Anzahl Spieler |
|---|---:|
| Schinken-Salami-Pizzabrötchen | 22 |
| Vegetarische Pizzabrötchen | 12 |
| Ich möchte nichts essen | 4 |
| ohne Auswahl | 2 |

Damit liegen 34 Essenswünsche vor; bei zwei Spielern muss die Turnierleitung noch nachfragen. Gezählt werden **Spieler aus offenen und bestätigten Meldungen**. Meldungen auf der Warteliste sowie abgelehnte und stornierte Meldungen zählen nicht mit. Die Zusammenfassung bezieht sich auf diese Meldungen des Turniers und bleibt auch beim Filtern der Liste bestehen. **Ohne Auswahl** erscheint nur, wenn tatsächlich Antworten fehlen.

Die Zahlen geben die Anzahl der Spieler mit der jeweiligen Antwort an. Eine Frage zur Essensart erfasst keine Stückzahl oder Portionsgröße. Lege deshalb bei Bedarf im Fragetext fest, was eine Auswahl bedeutet, etwa eine Portion pro Spieler.

Über **Frage beantwortet** kannst du die Meldeliste auf einen bestimmten Eintrag filtern, beispielsweise „Vegetarische Pizzabrötchen“. Die einzelnen Antworten findest du außerdem in den Meldungsdetails und im **CSV-Export**.

## Wann passt „Ankreuzen“, wann „Auswahl“?

| Bedarf | Passender Fragetyp |
|---|---|
| Freiwillige, unabhängige Zustimmung, etwa „Ich benötige einen Stellplatz“ | **Ankreuzen** |
| Genau eine von mehreren Alternativen, etwa die Essensart | **Auswahl (Pflicht)** |
| Eine ausdrückliche Antwort auch bei Verzicht, etwa „Ich möchte nichts essen“ | **Auswahl (Pflicht)** mit einem passenden Eintrag |

## Bestehende Fragen umstellen

Richte die Auswahlfrage möglichst vor Beginn der Anmeldung ein. Bereits vorhandene Antworten aus mehreren Ankreuzfragen werden nicht automatisch zu einer Auswahlantwort zusammengeführt. Wenn schon Meldungen vorliegen, sichere zunächst die bisherigen Antworten über den CSV-Export und kläre die neue Auswahl für die betroffenen Spieler.

Beim Entfernen einer Frage oder eines Eintrags und anschließenden Speichern werden die dazugehörigen Antworten aus bestehenden Meldungen entfernt. Lösche die bisherigen Fragen deshalb erst, wenn ihre Antworten gesichert und ausgewertet sind.

## Weiterführende Seiten

- [Turnierverwaltung: Zusätzliche Teilnehmerfragen](Turnierverwaltung#zusätzliche-teilnehmerfragen)
- [Online-Anmeldung](Online-Anmeldung)
- [Anmeldungen und Warteliste](Anmeldungen-und-Warteliste)
