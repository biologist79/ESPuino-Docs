# 5 · Anschließen

Die gute Nachricht zuerst: Der Aufbau der [Complete](complete.md) ist überschaubar. Die Platine kommt **fertig
bestückt** vom Hersteller – das gesamte SMD-Löten der winzigen Bauteile ist bereits erledigt. Was
bleibt, ist übersichtlich: die Lötbrücken setzen, ein paar Drähte anlöten, den Drehencoder
anschließen, alles ins Gehäuse bringen. Kein SMD, keine Spezialkenntnisse.

Als Begleitung beim Aufbau eignet sich das ausführliche
[Aufbau-Tutorial im Forum (#3863)](https://forum.espuino.de/t/tutorial-aufbau-complete-platine-samt-inbetriebnahme-und-tipps/3863),
ergänzend die Threads zur [Complete (#3817)](https://forum.espuino.de/t/espuino-complete/3817) und
zum [Drehencoder (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414).

!!! danger "Zwei Dinge können dein Board zerstören – bitte ernst nehmen"
    - **Prüfe die Polung des Akkus.** Bei LFP-Akkus (unter anderem von Eremit) gab es zwischenzeitlich
      Exemplare mit **vertauschter Polarität**. Verlass dich niemals blind darauf, dass Plus und Minus
      dort liegen, wo du sie erwartest – gleiche die Anschlüsse vor dem ersten Anstecken **unbedingt**
      mit dem Aufdruck auf der Platine ab.
    - **Verlass dich nie auf die Litzenfarben.** Farben von Anschlussleitungen sind nicht genormt;
      maßgeblich ist immer der Aufdruck auf der Platine. Besonders kritisch ist das beim **Neopixel**:
      Vertauschst du hier die Polarität, entsteht ein Kurzschluss, der im schlimmsten Fall die ganze
      Platine zerstört.

## Was bestückt ist

Bereits bestückt sind unter anderem der ESP32-WROVER, der Verstärker, der Laderegler, die
Spannungsüberwachung, der Port-Expander und der SD-Slot.

Eine Ausnahme verdient der Anschluss für **I²C**: Er steht in der Stückliste und wird mitbestückt,
wenn du nichts änderst. Empfehlenswert ist das aber nur, wenn du dort tatsächlich ein I²C-Gerät wie
ein Display anschließen willst – und das unterstützt ESPuino derzeit nicht. Die bestückte Buchse selbst
schadet nicht. Der I²C-Anschluss ist aber genauso **fünfpolig** wie der für den
Drehencoder, und es besteht akute Verwechslungsgefahr: Der Encoder-Stecker passt auch in die
I²C-Buchse. Lässt du die Buchse weg, kann das gar nicht erst passieren. Wie du sie bei der Bestellung
abwählst, steht in [Kapitel 3 → Selbst fertigen lassen](complete.md#selbst-fertigen-lassen).

## Die Lötbrücken { #die-lotbrucken }

Auf der Rückseite sitzen mehrere Lötbrücken (Jumper), über die grundlegende Eigenschaften der Platine
festgelegt werden – vor allem der Akkutyp, die Verstärkung und die RFID-Versorgung.

Vom Hersteller kommen alle Lötbrücken bis auf JP4 **offen** bei dir an, und du **musst** sie selbst
setzen, bevor du die Platine zum ersten Mal einschaltest. Für einen normalen Aufbau heißt das:

- **JP6** auf den Akkutyp: 1+2 für LFP, 2+3 für LiPo,
- **JP5** nur bei LiPo schließen, bei LFP offen lassen,
- **JP8** auf 2+3 (Standard),
- **JP2** schließen (+3 dB, empfohlen).

Ohne JP6 und JP8 funktioniert die Complete nicht. Willst du später etwas ändern – etwa den Akkutyp
wechseln –, findest du unten, was jeder Jumper bedeutet. Vorher aber das Wichtigste:

![Die Rückseite der Complete mit beschrifteten Lötbrücken JP1–JP8 sowie der Belegung von Ext.conn1; rechts daneben zum Vergleich die Vorderseite mit den Steckverbindern](../assets/CompleteLoetbruecken.jpeg)

!!! danger "Erst lesen, dann löten"
    - **JP5 nur bei LiPo setzen – niemals bei LFP!** JP5 stellt die Ladeschluss-Spannung: gesetzt =
      **4,2 V** (LiPo), offen = **3,6 V** (LFP). Setzt du JP5, während ein **LFP-Akku** angeschlossen
      ist, wird dieser überladen – **Brandgefahr!**
    - **JP6 muss zum Akkutyp passen.** JP6 wählt die Unterspannungs-Schwelle: **LFP (~2,75 V)** oder
      **LiPo (~3,15 V)**. Steht JP6 auf **LFP**, obwohl ein **LiPo** angeschlossen ist, schaltet der
      Wächter erst bei 2,75 V ab – der LiPo wird dann **zu tief entladen** und kann Schaden nehmen. Der
      Wächter muss also immer zur eingesetzten Akkuchemie passen.
    - **Der Spannungswächter (JP6) und die RFID-Versorgung (JP8) müssen gesetzt sein** – sonst
      funktioniert die Complete bzw. der Kartenleser überhaupt nicht.

| Jumper | Funktion | Stellungen |
| --- | --- | --- |
| **JP2 / JP3** | Grundverstärkung des Audio-Verstärkers | **Nie beide zugleich!**<br>JP2 = +3 dB<br>JP3 = +15 dB<br>keiner = +9 dB<br>**Empfohlen: JP2 (+3 dB)** – laut genug und feinere Lautstärke-Abstufung per Software. |
| **JP4** | Interne Lade-LED | Schließt den Stromkreis der **On-Board-LED**, die den Ladevorgang anzeigt (blinkt/leuchtet/aus – siehe [Kapitel 3 → Laden & Lade-LED](complete.md#laden-lade-led)). Ab Rev. 5.1 im Layout bereits geschlossen (kein Löten nötig); davor mit 1+2 zu aktivieren. |
| **JP5** | Ladeschluss-Spannung | gesetzt = 4,2 V (**LiPo**), offen = 3,6 V (**LFP**) – ⚠️ siehe Warnung oben. |
| **JP6** | Unterspannungs-Wächter | 1+2 = **LFP** (~2,75 V), 2+3 = **LiPo** (~3,15 V). Einer von beiden **muss** gesetzt sein und **zum Akkutyp passen** – ⚠️ siehe Warnung oben. |
| **JP8** | RFID-Versorgung / LPCD | 2+3 = Standard (empfohlen), 1+2 = LPCD-Modus. **Muss** gesetzt sein. |
| **JP1** | LPCD beim PN5180 | 1+2 = LPCD aktiv (IRQ auf GPIO 32, belegt dann Ext-Connector 1), offen = kein LPCD. Nur zusammen mit JP8 (1+2) sinnvoll. |

!!! note "Akkutyp später wechseln"
    Der Akkutyp steckt in **JP5** (Ladespannung) und **JP6** (Spannungswächter) – das sind die ein bis
    zwei Brücken, mit denen sich LiPo ↔ LFP nachträglich umstellen lässt. Denk danach daran, auch die
    Batterie-Spannungsschwellen im Webinterface anzupassen (siehe
    [Feinjustierung](#nach-dem-zusammenbau-die-feinjustierung)), damit der Füllstand über den
    **LED-Ring** korrekt signalisiert wird.

## Die Drähte anlöten

Jetzt kommen die Verbindungen, die du selbst herstellst. Sie laufen über JST-PH-Steckverbinder (2 mm), und du
orientierst dich – siehe Warnung oben – **immer am Platinenaufdruck**, nie an der Litzenfarbe.
Anzuschließen sind:

- der **RFID-Reader**: Der RC522 braucht nicht alle Adern; ungenutzte wickelst du zur Sicherheit mit
  Isolierband ab. Der PN5180 nutzt dagegen alle Anschlüsse. Welche Ader wohin gehört, steht in der
  [nachfolgenden Steckerbelegung](#rfid-steckerbelegung).
- der **Lautsprecher** (zweipolig).
- der **Neopixel** – ob Ring, Reihe oder einzelne LED – über drei Leitungen (GND, 5 V, Daten). Die
  Datenleitung ist auf den Ringen meist als **DI** (Data In) und **DO** (Data Out) beschriftet;
  angeschlossen wird an **DI**. Hier gilt noch einmal besonders: auf die Polung achten – bei LEDs ist
  eine **Verpolung besonders heikel**, weil sie sich wie ein **Kurzschluss** verhält.
- die **Tasten** (jeweils zweipolig).
- der **Drehencoder**: kommt in den fünfpoligen Anschluss. Mit der ESPuino-Adapterplatine wird er nur
  **gesteckt**, bei einem anderen Encoder lötest du die Leitungen selbst an (mehr dazu gleich unten).
- optional die **Kopfhörerplatine**, die du in den sechspoligen Anschluss steckst.

![Die Kopfhörerplatine mit der fertig konfektionierten sechspoligen Anschlussleitung](../assets/KopfhoererplatineKabel.jpeg)

Die Kopfhörerplatine lässt sich im Gehäuse auch direkt festschrauben – das funktioniert, ist aber
keine schöne Lösung. Angenehmer ist ein **3D-druckbarer Träger**, auf dem die Platine sitzt:
[Träger für die Kopfhörerplatine (#3792)](https://forum.espuino.de/t/traeger-fuer-kopfhoererplatine/3792).
Worauf du beim Einbau sonst noch achten solltest, steht in
[Kapitel 6 → Woran du beim Gehäuse denken solltest](gehaeuse.md#gehaeuse-hinweise).

<div class="grid" markdown>

![Alle Teile nebeneinander: die 3D-gedruckte Trägerplatte, die Kopfhörerplatine, zwei Messingeinsätze und die Abstandshalter](../assets/KopfhoererplatineTraegerTeile.jpeg)

![Dieselben Teile montiert: die Kopfhörerplatine sitzt auf den Abstandshaltern über der Trägerplatte, die Klinkenbuchse zeigt nach vorn](../assets/KopfhoererplatineTraeger.jpeg)

</div>

### RFID-Steckerbelegung { #rfid-steckerbelegung }

Der RFID-Anschluss der [Complete](complete.md) ist ein **10-poliger Stecker**. Die Belegung orientiert
sich am PN5180, der alle Leitungen nutzt; der RC522 kommt mit weniger aus. Welcher Reader steckt,
**erkennt die Firmware automatisch** – die Belegung ist reine Hardware. In der folgenden Tabelle steht
„–" für das, was der RC522 nicht benötigt.

| Anschluss (Complete) | PN5180 | RC522 | Bedeutung |
| --- | --- | --- | --- |
| **5 V** | +5 V | – | Liefert nur 3,3 V, versorgt den PN5180 aber dennoch |
| **3,3 V** | +3,3 V | 3,3 V | Spannungsversorgung |
| **RST** | RST | – | Reset (nur PN5180) |
| **CS** | NSS | SDA | SPI: Chip-/Slave-Select |
| **MOSI** | MOSI | MOSI | SPI: Master Out, Slave In |
| **MISO** | MISO | MISO | SPI: Master In, Slave Out |
| **SCK** | SCK | SCK | SPI: Takt |
| **BUSY** | BUSY | – | Busy (nur PN5180) |
| **IRQ** | IRQ | – | Interrupt (nur PN5180) |
| **GND** | GND | GND | Masse |

Für den **RC522** sind also nur die SPI-Leitungen (CS/MOSI/MISO/SCK) plus **3,3 V** und **GND**
nötig; RST, BUSY und IRQ lässt man weg (sie bewirken dort nichts). Quelle:
[Forum → ESPuino Complete (#3817)](https://forum.espuino.de/t/espuino-complete/3817).

## Der Drehencoder

Für den Drehencoder sitzt auf der ESPuino-Platine ein **fünfpoliger, verpolsicherer JST-PH-Anschluss**.
Wie der Encoder dort hineinkommt, hängt davon ab, wofür du dich entscheidest:

- Nimmst du ein **fertiges Encoder-Modul** oder einen **beliebigen anderen Drehencoder**, brauchst du
  lediglich eine fünfpolige **JST-PH-Anschlussleitung**: Deren Stecker kommt in die ESPuino-Platine,
  die **losen Drähte am anderen Ende lötest du selbst** an deinen Encoder an.

    !!! warning "Eigener Encoder: Pull-up-Widerstände nicht vergessen"
        Setzt du einen eigenen Drehencoder ein, achte darauf, dass auf dessen Platine
        **Pull-up-Widerstände** bestückt sind. Bei fertigen Encoder-Modulen ist das normalerweise der Fall –
        ein kurzer Blick lohnt sich trotzdem: Fehlen sie, kommt es zu **„Ghost-Touches"**, ESPuino
        registriert dann Drehbewegungen, die gar nicht stattgefunden haben. Auf der ESPuino-Adapterplatine
        sind sie bereits vorgesehen, dort musst du dich darum nicht kümmern.

- Mit der **ESPuino-Adapterplatine** wird **an der Verkabelung nichts gelötet**: Auf der kleinen
  Platine sitzen der Drehencoder, die drei Pull-up-Widerstände und eine JST-PH-Buchse. Verbunden wird
  sie über eine Leitung mit **Steckern an beiden Enden** – eine Seite in die ESPuino-Platine, die
  andere in die Adapterplatine. Gelötet wird nur die Adapterplatine selbst, siehe gleich unten.

Die Fertigungsdaten der Adapterplatine liegen im Firmware-Repository unter
[Hardware/Rotary encoder baseplate](https://github.com/biologist79/ESPuino/tree/master/Hardware/Rotary%20encoder%20baseplate). Für den Aufbau besorgst du dir:

- die **Adapterplatine** selbst – lässt du sie bei JLCPCB fertigen, bestückt der Hersteller nur die
  drei Pull-up-Widerstände,
- einen **Drehencoder mit Taster** (welcher Typ genau passt, steht im
  [Forum (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414)),
- eine fünfpolige, stehende **JST-PH-Buchse** (B5B-PH-K) und
- eine fünfpolige **JST-PH-Leitung mit Steckern an beiden Enden**.

![Die Einzelteile nebeneinander: die JST-Buchse, die Adapterplatine, der Drehencoder samt Mutter im Tütchen und die Anschlussleitung mit Steckern an beiden Enden](../assets/EncoderBausatzTeile.jpeg)

Drehencoder und JST-Buchse lötest du selbst auf die Adapterplatine – und zwar auf
**entgegengesetzte Seiten**.

!!! danger "Auf die richtige Seite löten!"
    Der **Drehencoder** wird von der Seite eingesetzt, auf der das **Rechteck aufgedruckt** ist; die
    **JST-Buchse** kommt auf die **andere Seite**. Zur Kontrolle: Der Aufdruck (Rechteck bzw. Nummer)
    muss am Ende vom jeweiligen Bauteil **verdeckt** sein. Lötest du verkehrt herum, passt es nicht
    sauber zusammen und der Encoder funktioniert nicht.

Welche Seite welche ist, verrät der Aufdruck der unbestückten Platine. Auf der einen Seite umrandet
ein **Rechteck mit Nummer** den Platz des Drehencoders, auf der anderen ist der **Umriss der
JST-Buchse** aufgedruckt:

![Die unbestückte Adapterplatine von beiden Seiten: links das Rechteck mit der Nummer, wo der Drehencoder hinkommt, daneben die Belegung 1: GND bis 5: DT; rechts der aufgedruckte Umriss der JST-Buchse und der Vermerk rev 1.0](../assets/EncoderPlatineBeideSeiten.jpeg)

Fertig gelötet sieht es so aus – links die Encoder-Seite, rechts die Buchsen-Seite. Der Aufdruck ist
jeweils vom Bauteil verdeckt:

<div class="grid" markdown>

![Die Encoder-Seite: das Gehäuse des Drehencoders sitzt über dem Rechteck und verdeckt es; die fünf Kontakte für die Buchse daneben sind noch frei und von 5 bis 1 durchnummeriert](../assets/EncoderMitDrehencoder.jpeg)

![Die Gegenseite mit aufgelöteter JST-Buchse über ihrem Umriss; darüber die drei bereits bestückten Pull-up-Widerstände an SW, CLK und DT](../assets/EncoderMitJstBuchse.jpeg)

</div>

Noch mehr Bilder dazu stehen im
[Encoder-Thread (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414).

Falls sich später herausstellt, dass „lauter" und „leiser" vertauscht sind, ist das kein Grund zum
Umlöten: Die Drehrichtung lässt sich im Webinterface umkehren
([Kapitel 8 → Drehencoder & Taster](../bedienung/webinterface.md#drehencoder-taster)).

Ist alles angeschlossen, geht es weiter mit dem [Einbau ins Gehäuse](gehaeuse.md) und der
Feinjustierung unten.

## Nach dem Zusammenbau: die Feinjustierung { #nach-dem-zusammenbau-die-feinjustierung }

Ist alles verbaut, folgt der [erste Start](../inbetriebnahme/erststart.md). Ein paar Einstellungen
solltest du dabei einmalig an deine konkrete Hardware anpassen – am bequemsten gleich im Webinterface.

Am wichtigsten sind die **Batterie-Spannungsschwellen**, denn sie hängen vom Akkutyp ab. Wichtig zu
verstehen: **ESPuino weiß gar nicht, ob ein LFP- oder ein LiPo-Akku angeschlossen ist** – die Firmware
kann das nicht feststellen. Genau deshalb musst du die passenden Spannungsschwellen selbst einstellen,
sonst hält ESPuino womöglich einen vollen LFP-Akku für halb leer oder umgekehrt. **Ab Werk sind die
Schwellen für LFP hinterlegt** – nutzt du einen LiPo, stellst du sie entsprechend um. Als Anhaltspunkt:

| Akku | Warnung ab | erste LED ab | alle LEDs ab |
| --- | --- | --- | --- |
| **LFP** (Standard) | 3,0 V | 2,9 V | 3,25 V |
| **LiPo** | 3,2 V | 3,1 V | 4,2 V |

Die Akkuspannung misst der ESP32 über seinen eingebauten **ADC** (Analog-Digital-Wandler) – den Baustein,
der eine analoge Spannung in einen Zahlenwert übersetzt, mit dem die Firmware rechnen kann. Dieser ADC
ist allerdings **kein Präzisionswunder**: Die Anzeige wird nicht auf das letzte Millivolt genau, in der
Praxis aber durchaus **recht gut**.

Sollte die angezeigte Spannung trotzdem nicht zur Realität passen – etwa wenn ein frisch geladener
Akku als „nicht ganz voll" gemeldet wird –, lässt sich die Messung **kalibrieren**: Vergleiche die
ESPuino-Anzeige mit einer Messung per Multimeter und trage die Differenz als **Korrekturwert** in den
Batterie-Einstellungen des Webinterface ein. Der Wert wird direkt nach dem Speichern übernommen.

!!! info "Seit September 2026 im Webinterface"
    Dieser Korrekturwert (`offsetVoltage`) lässt sich **seit September 2026 direkt im Webinterface**
    setzen. In älterer Firmware ging das nur über `offsetVoltage` in der `settings-complete.h`.

Ansonsten ist jetzt der richtige Moment, um bei Bedarf die **Neopixel-Drehrichtung** und die
**Drehencoder-Richtung** zu korrigieren, die **Tastenbelegung** anzupassen und die ersten
**RFID-Karten** anzulernen.
