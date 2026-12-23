# Anleitung (Deutsch)

[Zur englischen Anleitung](Guide-English) | [Start](Home)

Mit **Urlaubseinstellungen** legst du einmal fest, was im Urlaub passieren soll. Danach genügt ein Schalter.

- **Heizkörper** werden auf eine feste Temperatur gestellt (pro Gerät einstellbar). Ändert jemand die Temperatur, setzt die Integration sie sofort zurück.
- **Steckdosen** werden in einem festen Zustand gehalten (ein oder aus).
- **Automationen** werden deaktiviert. Am Ende werden nur die wieder aktiviert, die vorher aktiv waren.

Für jede dieser drei Gruppen gibt es ein eigenes **Ende**. Am Ende einer Gruppe wird der ursprüngliche Zustand wiederhergestellt.

## 1. Installation

1. HACS öffnen, oben rechts die drei Punkte, dann **Benutzerdefinierte Repositories**.
2. Als Repository `https://github.com/nachio-rp/vacation_settings` eintragen, Typ **Integration** wählen und hinzufügen.
3. „Urlaubseinstellungen“ in HACS installieren und Home Assistant neu starten.
4. Einstellungen → Geräte & Dienste → **Integration hinzufügen** → „Urlaubseinstellungen“ wählen.

Danach erscheint die Integration in der Liste:

![Integration in Geräte & Dienste](images/01-integration.jpg)

## 2. Geräte auswählen

Klicke auf das **Zahnrad** (Konfigurieren). Es öffnet sich das Menü:

![Menü der Optionen](images/02-options-menu.jpg)

Wähle nacheinander die drei Gruppen. Am Ende wählst du **Speichern und beenden**. Erst dann gelten deine Änderungen.

### Heizkörper

Wähle alle Heizkörper (`climate`-Geräte), die im Urlaub eine feste Temperatur bekommen sollen, und bestätige mit **OK**.

![Heizkörper auswählen](images/03-heaters.jpg)

Danach fragt die Integration für **jeden** Heizkörper die Urlaubstemperatur ab. Die Eingabe ist mit dem bisher gespeicherten Wert vorbelegt, du kannst sie also später jederzeit hier ansehen und ändern. Der erlaubte Bereich richtet sich nach dem Gerät.

![Urlaubstemperatur](images/04-heater-temperature.jpg)

### Steckdosen

Wähle die Steckdosen (Schalter oder Lampen).

![Steckdosen auswählen](images/05-sockets.jpg)

Lege für jede Steckdose fest, ob sie im Urlaub **an** oder **aus** sein soll.

![Zustand der Steckdose](images/06-socket-state.jpg)

### Automationen

Wähle die Automationen, die im Urlaub deaktiviert werden sollen. Am Ende werden nur die wieder eingeschaltet, die vorher aktiv waren.

![Automationen auswählen](images/07-automations.jpg)

## 3. Den Urlaub planen und starten

Öffne in Geräte & Dienste das Gerät **Urlaubseinstellungen**. Dort stehen alle Bedienelemente:

![Geräteseite](images/08-device-page.jpg)

| Element | Funktion |
|---|---|
| **Urlaubsmodus** (Schalter) | Ein = der Urlaub gilt. Aus = **Abbruch**, alles wird wie nach einem regulären Ende wiederhergestellt. |
| **Start** | Gemeinsamer Beginn (Datum und Uhrzeit). Leer = sofort beim Einschalten. |
| **Ende Heizkörper / Steckdosen / Automationen** | Jeweils ein eigenes Ende. Leer = gilt, bis du den Schalter ausschaltest. |
| **Ende … löschen** (Buttons) | Leeren das jeweilige Ende. |
| **Status** (Sensor) | `inactive`, `scheduled`, `active`, `paused` oder `finished`. |
| **Dauer der Unterbrechung** (Regler) | 0,5 bis 20 Stunden in Halbstundenschritten. |
| **Urlaub unterbrechen** (Schalter) | Ein = der Urlaub wird für die eingestellte Dauer unterbrochen. Aus = sofort zurück in den Urlaub. |
| **Unterbrechung bis** (Sensor) | Ende der laufenden Unterbrechung, sonst leer. |

Ablauf:

1. Start und die gewünschten Enden eintragen.
2. **Urlaubsmodus** einschalten. Liegt der Start in der Zukunft, steht der Status auf *geplant* und an den Geräten ändert sich nichts.
3. Zum Start werden die Regeln angewendet. Zum Ende jeder Gruppe stellt die Integration die ursprünglichen Werte wieder her.
4. Zum vorzeitigen Abbruch schaltest du **Urlaubsmodus** aus.

### Datum und Uhrzeit eingeben

Die Datumsauswahl von Home Assistant speichert zuerst das Datum mit 00:00 Uhr. Stelle danach die Uhrzeit in den Feldern **hh** und **mm** ein. Ein Ende sollte nach dem Start liegen. Sonst ist diese Gruppe nicht aktiv, und der Status-Sensor zeigt das im Attribut `invalid_end` an.

### Countdown: Wann geht es los, wie lange noch?

Zwei Sensoren zeigen die Restzeit:

- **Urlaub beginnt in**: Zeit bis zum Start. Leer, wenn nichts geplant ist.
- **Urlaub endet in**: Zeit bis zum **letzten** der drei Enden. Fehlt bei einem ausgewählten Bereich das Ende, steht dort *bis auf Widerruf*.

![Countdown auf der Geräteseite](images/11-countdown.jpg)

Unter **Konfigurieren** → **Countdown-Anzeige** wählst du, ob Tage, Stunden, Minuten und Sekunden angezeigt werden. Danach **Speichern und beenden**. Ohne Sekunden wird die Anzeige alle paar Sekunden geprüft. Mit Sekunden schreibt der Sensor jede Sekunde einen neuen Wert in den Verlauf.

![Einheiten wählen](images/12-countdown-options.jpg)
## 4. Den Urlaub kurz unterbrechen

Du willst zwischendurch Strom, Heizung oder Automationen nutzen, zum Beispiel im Büro? Dann musst du den Urlaub nicht abbrechen:

1. Am Regler **Dauer der Unterbrechung** die Stunden wählen (bis 20).
2. **Urlaub unterbrechen** einschalten.

![Urlaub unterbrechen aus](images/09-pause-off.jpg)

Für die gewählte Zeit gilt dann:

- **Heizkörper** haben wieder ihre ursprüngliche Temperatur und werden nicht zurückgesetzt.
- **Steckdosen** sind eingeschaltet.
- **Automationen**, die vorher aktiv waren, sind wieder aktiviert. Sie werden **nicht nachträglich ausgeführt**, sondern erst beim nächsten echten Auslöser. Ist eine gerade fällig, läuft sie normal.

Der Status zeigt *Unterbrochen*, und der Sensor **Unterbrechung bis** nennt das Ende:

![Urlaub unterbrochen](images/10-paused.jpg)

Nach Ablauf der Zeit gilt wieder der Urlaub. Zum früheren Zurückkehren schaltest du **Urlaub unterbrechen** wieder aus.

Gut zu wissen:

- Die Originalwerte von vor dem Urlaub bleiben erhalten. Das echte Ende des Urlaubs stellt also weiterhin den Zustand von vor dem Urlaub wieder her.
- Die Unterbrechung überlebt einen Neustart von Home Assistant.
- Sie lässt sich nur starten, solange der Urlaub aktiv ist. Schaltest du den **Urlaubsmodus** aus, endet auch die Unterbrechung.
- Änderst du den Regler während einer Unterbrechung, läuft die Dauer ab diesem Moment neu.

### Wie lange gilt die Unterbrechung noch?

Der Sensor **Unterbrechung endet in** zählt die Restzeit herunter, in denselben Einheiten wie die Urlaubs-Countdowns. Läuft keine Unterbrechung, ist er leer (*Unbekannt*).

![Restzeit der Unterbrechung](images/13-pause-countdown.jpg)

## 5. Verhalten im Detail

- Die Originalwerte (Temperatur, Zustand, Automation an/aus) werden gespeichert und überstehen Neustarts.
- Ist ein Gerät beim Start nicht erreichbar, wird die Regel angewendet, sobald es wieder verfügbar ist.
- Ist ein Gerät am Ende nicht erreichbar, versucht die Integration die Wiederherstellung später erneut.
- **Schleifenschutz:** Muss ein Gerät mehr als 5-mal in 5 Minuten korrigiert werden, pausiert die Integration 2 Minuten und schreibt eine Warnung ins Log. Meist ändert dann ein anderes System das Gerät zurück.
- Heizkörper-Temperaturen werden auf den erlaubten Bereich des Geräts begrenzt.
- Entfernst du die Integration, wird alles wiederhergestellt.

## 6. Häufige Fragen

**Kann ich die Temperatur später ändern?** Ja: Konfigurieren → Heizkörper → OK. Die Temperatur ist vorbelegt. Danach **Speichern und beenden**.

**Das Ende wird nicht übernommen.** Prüfe, ob Datum und Uhrzeit gesetzt sind und das Ende nach dem Start liegt (Attribut `invalid_end` des Status-Sensors).

**Ein Gerät schaltet sich nicht zurück.** Schaue ins Log. Ist das Gerät zum Endzeitpunkt nicht erreichbar, versucht die Integration es später erneut.

**Tipp:** Probiere die Integration zuerst mit Testgeräten aus (eine Steckdose, ein Heizkörper, eine harmlose Automation).
