# Benutzerkonto und Profil

Ein Benutzerkonto wird benötigt, um eigene Turniere zu verwalten, Anmeldungen im geschützten Bereich zu bearbeiten, die Postbox zu nutzen oder eigene Vereinsdaten und Mitspielgesuche im Boule-Treff zu pflegen.

## Konto anlegen

1. „Anmelden" öffnen und „Neu registrieren" wählen.
2. Name, E-Mail-Adresse und sicheres Passwort eintragen.
3. Den Bestätigungslink aus der E-Mail öffnen.
4. Anschließend anmelden.

Falls die E-Mail nicht ankommt, kann ein neuer Bestätigungslink angefordert werden. Über „Passwort vergessen" lässt sich ein neuer Passwort-Link anfordern.

## Profil

Im Profil können die persönlichen Daten und die bevorzugte Sprache angepasst werden. Dazu gehören:

- **Verein:** Beim Tippen werden bekannte Vereine vorgeschlagen. Ein Verein aus dem Verzeichnis ist im Profil mit seiner Vereinsseite verlinkt.
- **Mobilnummer (optional):** Sie wird beim Anlegen eines Turniers oder beim Melden eines Kalendereintrags als Kontakt-Telefon vorbelegt und ist sonst nicht öffentlich.

## Eigenes E-Mail-Gateway

Turnierleitungen können im Menü unter **API & E-Mail-Versand** (direkt unter **Mein Profil**) im Bereich **Eigenes E-Mail-Gateway** optional einen eigenen Mailserver hinterlegen. Der Menüpunkt erscheint nur bei freigeschalteten Konten; dort stehen auch die [API-Zugänge](Desktop-Integration-und-API). Ohne diese Einstellung verschickt PTM Online die Mails wie bisher.

- **Anbieter:** ein **SMTP-Server** (z. B. der Mailserver des Vereins, Strato, GMX, Gmail mit App-Passwort) oder ein eigenes **Resend**-Konto mit API-Key.
- **Absenderadresse, Absendername, Antwortadresse:** So erscheinen die Mails bei den Teilnehmern. Damit sie nicht im Spam landen, muss die Absenderadresse zum Mailserver passen (SPF/DKIM der Absenderdomain).
- **Passwort bzw. API-Key** werden verschlüsselt gespeichert und nie wieder angezeigt. Bleibt das Feld beim erneuten Speichern leer, gilt das gespeicherte weiter.
- Nach dem Speichern mit **Test-Mail senden** prüfen: Die Test-Mail geht an die eigene Konto-Adresse, ein Fehler des Mailservers erscheint direkt in der Maske.

Ist das Gateway aktiv, gehen **alle Turnier-Mails an Teilnehmer** (Anmeldebestätigung und -eingang, Absage, Warteliste, Abmeldung, Erinnerung, Live-Link, Rundmail, Nachricht an ein Team, Endrangliste) **ausschließlich** darüber. Schlägt der Versand fehl, springen die Mailserver von PTM Online nicht ein: Die Mails gehen dann nicht raus, die Maske **API & E-Mail-Versand** zeigt den Fehler, und es kommt eine Nachricht ins Postfach. Konto-Mails (Bestätigungslink, Passwort vergessen) verschickt weiterhin PTM Online.

Auch Konten, für die ein Admin den E-Mail-Versand nicht freigeschaltet hat, können mit einem eigenen Gateway Turnier-Mails verschicken.

## Benutzername

Jedes Konto hat einen eindeutigen Benutzernamen, zum Beispiel **@mara.linden**. Er unterscheidet gleichnamige Personen, etwa bei der Auswahl von Postbox-Empfängern, Turnier-Bearbeitern oder Mitspielern in der Anmeldung. Nach der Registrierung schlägt die Anwendung einen Benutzernamen vor; mit **Passt so** wird er übernommen, mit **Ändern** lässt er sich im Profil anpassen. Beim Eintippen prüft das Feld sofort, ob der Name noch frei ist.

Beleidigende, rassistische oder anstößige Benutzernamen können mit **Benutzername melden** an die Administratoren gemeldet werden. Ein Admin prüft die Meldung.

Die Sitzung wird geschützt über ein Browser-Cookie geführt; bei Ablauf ist eine erneute Anmeldung erforderlich.

Für die Installation als App wird kein separates Konto benötigt: Auf Mobilgeräten oder Desktop-Browsern kann die Anwendung über die jeweilige Browser-Funktion „App installieren" bzw. „Zum Startbildschirm" abgelegt werden.
