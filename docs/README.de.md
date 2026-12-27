<h4 align="right"><a href="../README.md">English</a> | <strong>Deutsch</strong></h4>

<p align="center">
  <img src="assets/readme/icon.png" width="112" height="112" alt="App-Symbol von InputGenie">
</p>

<h1 align="center">InputGenie</h1>

<p align="center">
  <strong>Ihre Logitech-Maus und -Tastatur, schön eingerichtet auf dem Mac.</strong><br>
  Nativ, lokal, ohne Konto, ohne Telemetrie.
</p>

<p align="center">
  <a href="https://github.com/artedesigner/InputGenie/releases/latest"><img alt="Für macOS laden" src="https://img.shields.io/badge/F%C3%BCr_macOS_laden-Apple--Chip-2E5E4A?style=for-the-badge&amp;logo=apple&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/artedesigner/InputGenie/releases/latest"><img alt="Neueste Version" src="https://img.shields.io/github/v/release/artedesigner/InputGenie?style=flat-square&amp;color=2E5E4A&amp;label=Version"></a>
  <img alt="macOS 13 oder neuer" src="https://img.shields.io/badge/macOS-13%2B-4E5A53?style=flat-square">
  <img alt="Von Apple notarisiert" src="https://img.shields.io/badge/notarisiert-von_Apple-4E5A53?style=flat-square">
  <a href="#lizenz"><img alt="MIT oder Apache-2.0" src="https://img.shields.io/badge/Lizenz-MIT%20%2F%20Apache--2.0-4E5A53?style=flat-square"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.jpg">
  <img src="assets/readme/hero-light.jpg" width="100%" alt="Eine Maus und eine Tastatur unter einer ruhigen grünen Welle">
</picture>

InputGenie spricht direkt mit Ihren Logitech-Geräten – über einen Logi-Bolt-
oder Unifying-Empfänger, über Bluetooth oder per Kabel – mit Logitechs eigenem
HID++-Protokoll. Tasten belegen, den Zeiger abstimmen, jeder Maus ihr eigenes
Scrollen geben – und alles bleibt auf Ihrem Mac.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/main-dark.png">
  <img src="assets/readme/main-light.png" width="100%" alt="Das Hauptfenster von InputGenie: eine MX Master 4 mit Tasten, Zeiger, SmartShift und Scroll-Einstellungen">
</picture>

## Was es kann

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Jede Taste, wie Sie wollen</h3>
      Tasten mit eingebauten Aktionen oder eigenen Kürzeln belegen, Gesten auf
      die Gestentaste legen und Profile pro App automatisch wechseln.
    </td>
    <td width="33%" valign="top">
      <h3>Scrollen pro Maus</h3>
      Jede Maus bekommt ihre eigene Scrollgeschwindigkeit (25 % bis 400 %),
      Glättung – auch fürs Daumenrad – und Scrollrichtung.
    </td>
    <td width="33%" valign="top">
      <h3>Zeiger und SmartShift</h3>
      DPI-Stufen, die Sie mit einer Taste Ihrer Wahl durchschalten, die
      Empfindlichkeit des SmartShift-Rads und die Auflösung des Mausrads.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Aktionsring</h3>
      Ein Menü, das sich direkt am Mauszeiger öffnet – mit den Aktionen, die
      Sie dafür wählen.
    </td>
    <td width="33%" valign="top">
      <h3>Tastaturen, Kameras, Licht</h3>
      Hintergrund- und RGB-Beleuchtung bei den Tastaturen, die sie haben,
      Bildregler für Webcams, Einstellungen für Litra-Leuchten.
    </td>
    <td width="33%" valign="top">
      <h3>Hell, Schwarz oder wie macOS</h3>
      Zwei ruhige eigene Designs in Grün, Blau, Grafit oder Grau, eine
      Kennfarbe für jedes Gerät, dazu Bedienung per Tastatur und VoiceOver.
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="60%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/editor-dark.png">
        <img src="assets/readme/editor-light.png" alt="Der Tasten-Editor mit den fünf Richtungen der Gestentaste">
      </picture>
      <p align="center"><sub>Taste am Gerät wählen und festlegen, was sie tut.</sub></p>
    </td>
    <td width="40%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/settings-dark.png">
        <img src="assets/readme/settings-light.png" alt="Einstellungen › Darstellung mit den Designs Hell, Schwarz und wie macOS">
      </picture>
      <p align="center"><sub>Hell, Schwarz oder wie macOS.</sub></p>
    </td>
  </tr>
</table>

Die App gibt es in vier Farben – Grün, Blau, Grafit und Grau –, jede in Hell
und in Schwarz: Einstellungen › Darstellung › App-Farbe. Schaltflächen,
Schalter und Auswahl nehmen die Farbe in der App an; in der Akku-Meldung
trägt sie der Punkt neben dem Namen, im Aktionsring das gewählte Feld.
«Verbunden» bleibt grün. Das App-Symbol wechselt mit der Farbe (zu Grün
gehört Salbei); haben Sie das Symbol Kreide oder Nacht gewählt, bleibt es.

Fällt eine Maus oder Tastatur unter 15 % Akku, erscheint unten rechts auf dem
Bildschirm eine kleine Meldung im InputGenie-Design. Unter Einstellungen ›
Allgemein lässt sie sich ausschalten. Die Meldung kommt von InputGenie Agent:
Ohne «Beim Anmelden starten» startet der Agent erst, wenn Sie InputGenie
öffnen, und nach «InputGenie ganz beenden» im Menü des Menüleisten-Symbols
läuft er nicht – dann gibt es keine Akku-Meldung. Mit dem Symbol in der
Menüleiste führt dessen Menü offene Meldungen oben auf, per Tastatur
erreichbar (standardmässig bringt Control-F8 den Fokus zu den Symbolen der
Menüleiste), und die Wahl einer Meldung wirkt wie ein Klick darauf. Ohne
Menüleisten-Symbol gibt es keinen Tastaturweg zur Meldung: Sie ist per Maus
erreichbar, VoiceOver sagt sie beim Erscheinen an, und den Akkustand zeigt die
App beim Gerät.

## Datenschutz von Anfang an

- Kein Konto, keine Telemetrie, keine Auswertung.
- InputGenie liest nicht mit, was Sie tippen: Es fragt macOS nicht nach
  Tastaturereignissen. Normale Tastendrücke wertet InputGenie nie aus,
  speichert und protokolliert sie nie; erreichen sie bei direkt per Bluetooth
  verbundenen Tastaturen den Gerätekanal, werden sie beim Lesen sofort
  verworfen.
- Die Gerätebilder liegen in der App; sie werden nie heruntergeladen.
- Die Update-Prüfung ist **aus, bis Sie zustimmen**. Der erste Start fragt
  einmal. Mit Ihrer Zustimmung prüft InputGenie bei jedem Start und danach
  alle 6 Stunden, ob es eine
  [neuere Version](https://github.com/artedesigner/InputGenie/releases) gibt –
  auch bei geschlossenem Fenster: InputGenie Agent startet die App dann
  unsichtbar, solange der Mac wach und entsperrt ist; sie prüft und schliesst
  sich wieder. Ins Netz geht nur die App, nie der Agent. Ruht der Agent, weil
  Sie InputGenie ganz beendet haben oder weil «Beim Anmelden starten» aus ist
  und Sie InputGenie seit der Anmeldung nicht geöffnet haben, prüft InputGenie
  beim nächsten Öffnen und, solange es offen bleibt, alle 6 Stunden.
- Eine Prüfung liest den Release-Feed von `github.com`. GitHub reicht den
  Feed und den Download eines Updates per HTTPS-Weiterleitung an seinen
  Release-Asset-Host unter `*.githubusercontent.com` weiter. Nur diese Hosts
  kontaktiert InputGenie, und nur für Updates.
- Updates sind von Apple notarisiert und mit InputGenies eigenem Schlüssel
  signiert. Findet eine Prüfung eines, erscheint das Update-Fenster, und Ihr
  Klick installiert es. Ist unter Einstellungen › Updates «Automatisch
  herunterladen und installieren» eingeschaltet, wird es im Hintergrund
  geladen und installiert, sobald das Fenster von InputGenie geschlossen ist.
  InputGenie Agent startet dann einmal neu, und Ihre Belegungen fehlen einige
  Sekunden. Schliessen Sie das Fenster, während das Update noch im Hintergrund
  lädt, bleibt InputGenie dafür im Dock, höchstens eine halbe Stunde.
- «Versionsverlauf» im Update-Fenster und die Links unter Einstellungen › Über
  öffnen github.com in Ihrem Browser.
- Sonst verlässt nichts Ihren Mac.

## Installieren

1. `InputGenie-v<Version>-macos-arm64.dmg` von der
   [neuesten Version](https://github.com/artedesigner/InputGenie/releases/latest)
   laden.
2. Öffnen und **InputGenie** nach **Programme** ziehen.
3. InputGenie dort starten – direkt aus dem geöffneten DMG startet es keinen
   Hintergrunddienst und bittet Sie, es zuerst zu verschieben. **InputGenie
   Agent** unter Systemeinstellungen → Datenschutz & Sicherheit die erbetenen
   Rechte geben: **Bedienungshilfen** (ab macOS 27 **Gerätesteuerung und
   Datenzugriff**) und **Eingabeüberwachung**. Um die **Kamera** bittet die App
   **InputGenie** selbst, nur für die Webcam-Vorschau.

InputGenie läuft auf Macs mit Apple-Chip ab macOS 13. Auf dem Mac laufen drei
Teile: die App mit dem Einstellungsfenster, **InputGenie Agent** im Hintergrund
(er spricht mit den Geräten und zeigt ein Symbol in der Menüleiste) und
**InputGenie Overlay**, das den Aktionsring und die Akku-Meldung zeichnet. Die
App zu beenden (⌘Q) schliesst nur ihr Fenster: Ihre Belegungen wirken weiter,
bis Sie im Menü des Menüleisten-Symbols «InputGenie ganz beenden» wählen.

Sie können InputGenie.app auf demselben Laufwerk verschieben oder umbenennen;
Ihre Belegungen laufen weiter. Schliessen Sie vorher das Fenster von
InputGenie und auch ein offenes Update-Fenster, und öffnen Sie InputGenie
danach einmal am neuen Ort: Erst dann sucht es wieder selbst nach Updates und
startet nach der nächsten Anmeldung sicher wieder. Bestätigte Skript-, Text-
und Workflow-Aktionen ruhen danach, bis Sie den alten Eintrag in der
Schlüsselbundverwaltung löschen und sie neu bestätigen
([Einzelheiten, englisch](CONFIGURATION.md#script-text-and-workflow-actions)).

<details>
<summary><strong>Umstieg von OpenLogi</strong></summary>

Beim ersten Start übernimmt InputGenie Ihre OpenLogi-Einstellungen einmal –
die `config.toml`, ihre Sicherungen und den Schalter `debug-log` aus
`~/.config/openlogi/` nach `~/.config/inputgenie/`. Ihre OpenLogi-Dateien
bleiben unverändert. Kann InputGenie die Einstellungen nicht lesen, etwa weil
sie von einem neueren OpenLogi stammen, übernimmt es nichts und beginnt mit
seinen Grundeinstellungen; was Sie in InputGenie schon eingestellt haben,
ersetzt es nie. Nach der Übernahme ist die Update-Prüfung wieder aus und wartet
auf Ihre Zustimmung.

Beenden und entfernen Sie OpenLogi vor dem Umstieg, damit nicht beide Apps mit
Ihren Geräten sprechen: in OpenLogi «Beim Anmelden starten» ausschalten, den
Agenten über die Menüleiste und die App beenden, dann OpenLogi in den
Papierkorb legen. macOS fragt die Rechte neu ab, weil InputGenie eine andere
App ist.

</details>

<details>
<summary><strong>Einstellungen, Protokolle und Kommandozeile</strong></summary>

- Einstellungen: `~/.config/inputgenie/config.toml`
  ([Referenz, englisch](CONFIGURATION.md)); der Schalter der Akku-Meldung und
  die App-Farbe liegen daneben in `~/.config/inputgenie/settings.toml`. Ein
  Wechsel zurück auf InputGenie 1.2.1 behält alle Einstellungen
  ([Einzelheiten, englisch](CONFIGURATION.md#app-colour-and-app-icon))
- Skript-, Text- und Workflow-Aktionen laufen erst, wenn Sie sie in der App
  bestätigt haben
  ([Einzelheiten, englisch](CONFIGURATION.md#script-text-and-workflow-actions))
- Protokolle: `~/.local/state/inputgenie/` – eine Datei pro Teil und Tag, alle
  10 MB eine neue, höchstens 50 MB pro Teil (die ältesten gehen zuerst). Für
  ausführliche Protokolle Einstellungen › Diagnose › Ausführliches Protokoll
  einschalten; alle Teile folgen innert Sekunden, ohne Neustart (der Schalter
  legt `~/.config/inputgenie/debug-log` an). Nie protokolliert werden
  Tastenanschläge, Tastencodes und was eine Aktion tippt oder ausführt.
- Diagnosepaket: Einstellungen › Diagnose › Diagnosepaket erstellen… (auch im
  Menü Hilfe) speichert eine ZIP-Datei mit den Protokollen der letzten drei
  Tage, dem Geräte- und Berechtigungsstatus und der Konfiguration ohne
  Inhalte; Seriennummern, Kennungen und Namen sind durch Pseudonyme ersetzt,
  und keine der Apps, die Sie benutzen, wird genannt. Es wird nichts
  gesendet – Sie senden die Datei selbst. Ist der Name schon vergeben, ersetzt
  InputGenie nur ein früheres Diagnosepaket, nie eine andere Datei.
- Kommandozeile: `/Applications/InputGenie.app/Contents/MacOS/inputgenie`
  ([Anleitung, englisch](USAGE.md)), zum Beispiel `inputgenie list`. Die Liste
  nennt keine Seriennummern und Gerätekennungen; `--show-ids` zeigt sie –
  entfernen Sie sie dann, bevor Sie die Ausgabe weitergeben.

</details>

## Rückmeldung

Ein Fehler, oder fehlt Ihrem Gerät etwas?
[Melden Sie es als Issue](https://github.com/artedesigner/InputGenie/issues).
Einstellungen › Über › Problem melden führt ebenfalls dorthin, und «Diagnose
kopieren» legt die Angaben in die Zwischenablage, mit dem Modell jedes Geräts
und ohne den Namen, den Sie ihm gegeben haben.

## Lizenz

Der Quellcode von InputGenie steht nach Ihrer Wahl unter der
[MIT-Lizenz](../LICENSE-MIT) oder der [Apache-Lizenz 2.0](../LICENSE-APACHE) –
wie [OpenLogi](https://github.com/AprilNEA/OpenLogi) von AprilNEA, auf dem
InputGenie basiert. Siehe [NOTICE](../NOTICE). Name, Logo und Design-Dateien
von OpenLogi gehören nicht zu InputGenie. Die Oberfläche ist in Figtree gesetzt
(SIL Open Font License 1.1). Die App enthält die Lizenz-, Copyright- und
NOTICE-Texte der Software, die InputGenie mitliefert – InputGenie, die Schrift
Figtree, Sparkle und alle Rust-Crates von Dritten; Einstellungen › Über ›
Lizenzen anzeigen öffnet sie.

Logitech, Logi, MX Master, MX Keys und die übrigen Gerätenamen sind Marken von
Logitech. InputGenie steht in keiner Verbindung zu Logitech und wird nicht von
Logitech unterstützt. Die Titelbilder zeigen kein echtes Produkt.
