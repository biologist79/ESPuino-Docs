# 5 · Wiring it up

The good news first: assembling the [Complete](complete.md) is manageable. The board arrives
**fully populated** from the manufacturer – all the SMD soldering of the tiny components is already
done. What's left is straightforward: set the solder bridges, solder a few wires, connect the rotary
encoder, and put everything into the enclosure. No SMD, no special skills required.

For guidance while building, the detailed
[assembly tutorial in the forum (#3863)](https://forum.espuino.de/t/tutorial-aufbau-complete-platine-samt-inbetriebnahme-und-tipps/3863)
(German-language) is a good companion, along with the threads on the
[Complete (#3817)](https://forum.espuino.de/t/espuino-complete/3817) and the
[rotary encoder (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414).

!!! danger "Two things can destroy your board – please take these seriously"
    - **Check the battery's polarity.** LFP batteries (including some from Eremit) have, at times,
      shipped with **swapped polarity**. Never blindly assume that plus and minus are where you
      expect them to be – before connecting for the first time, **always** compare the connector
      against the labels printed on the board.
    - **Never rely on wire colors.** Wire colors on connecting cables aren't standardized; what
      counts is always the printed label on the board. This is especially critical for the
      **Neopixel**: swap the polarity here, and you get a short circuit that can, in the worst
      case, destroy the entire board.

## What's populated

Already populated are, among other things, the ESP32-WROVER, the amplifier, the charge controller,
the voltage monitoring, the port expander, and the SD slot.

The **I²C** connector deserves a special mention: it's in the bill of materials and gets populated
unless you change that. That's only advisable, though, if you actually want to connect an I²C device
such as a display – and ESPuino doesn't currently support that. The populated socket itself does no
harm. But the I²C connector has the same **five pins** as the one for the rotary encoder, and there's
a real risk of mixing them up: the encoder plug also fits the I²C socket. Leave the socket out, and
that can't happen in the first place. How to deselect it when ordering is described in
[chapter 3 → Having it made yourself](complete.md#selbst-fertigen-lassen).

## The solder bridges { #die-lotbrucken }

Several solder bridges (jumpers) on the back set fundamental properties of the board – above all
the battery type, the gain, and the RFID power supply.

From the manufacturer, all solder bridges except JP4 arrive **open**, and you **must** set them
yourself before switching the board on for the first time. For a normal build that means:

- **JP6** to the battery type: 1+2 for LFP, 2+3 for LiPo,
- **JP5** closed only for LiPo, left open for LFP,
- **JP8** at 2+3 (default),
- **JP2** closed (+3 dB, recommended).

Without JP6 and JP8 the Complete doesn't work. If you want to change something later – switching
battery type, say – here's what each jumper means. But the most important thing first:

![The back of the Complete with the labeled solder bridges JP1–JP8 and the Ext.conn1 pinout; next to it, for comparison, the front with the connectors](../assets/CompleteLoetbruecken.jpeg)

!!! danger "Read first, solder second"
    - **Only set JP5 for LiPo – never for LFP!** JP5 sets the charge cutoff voltage: set = **4.2 V**
      (LiPo), open = **3.6 V** (LFP). If you set JP5 while an **LFP battery** is connected, it will
      be overcharged – **fire risk!**
    - **JP6 must match the battery type.** JP6 selects the undervoltage threshold: **LFP
      (~2.75 V)** or **LiPo (~3.15 V)**. If JP6 is set to **LFP** while a **LiPo** is connected, the
      cutoff only triggers at 2.75 V – the LiPo is then **discharged too deeply** and can be
      damaged. The cutoff must therefore always match the battery chemistry in use.
    - **The undervoltage cutoff (JP6) and the RFID power supply (JP8) must be set** – otherwise the
      Complete, or the card reader, won't work at all.

| Jumper | Function | Positions |
| --- | --- | --- |
| **JP2 / JP3** | Base gain of the audio amplifier | **Never both at once!**<br>JP2 = +3 dB<br>JP3 = +15 dB<br>neither = +9 dB<br>**Recommended: JP2 (+3 dB)** – loud enough, and finer volume steps in software. |
| **JP4** | Internal charge LED | Closes the circuit for the **on-board LED** that indicates charging (blinking/on/off – see [chapter 3 → Charging & the charge LED](complete.md#laden-lade-led)). Already closed in the layout from rev. 5.1 onward (no soldering needed); before that, activate with 1+2. |
| **JP5** | Charge cutoff voltage | set = 4.2 V (**LiPo**), open = 3.6 V (**LFP**) – ⚠️ see warning above. |
| **JP6** | Undervoltage cutoff | 1+2 = **LFP** (~2.75 V), 2+3 = **LiPo** (~3.15 V). One of the two **must** be set and **must match the battery type** – ⚠️ see warning above. |
| **JP8** | RFID power supply / LPCD | 2+3 = default (recommended), 1+2 = LPCD mode. **Must** be set. |
| **JP1** | LPCD for the PN5180 | 1+2 = LPCD active (IRQ on GPIO 32, then occupies Ext connector 1), open = no LPCD. Only useful together with JP8 (1+2). |

!!! note "Switching battery type later"
    The battery type lives in **JP5** (charge voltage) and **JP6** (undervoltage cutoff) – those
    are the one or two bridges you move to switch between LiPo and LFP afterwards. Remember to
    also adjust the battery voltage thresholds in the web interface afterward (see
    [fine-tuning](#nach-dem-zusammenbau-die-feinjustierung)), so the charge level is signaled
    correctly via the **LED ring**.

## Soldering the wires

Now come the connections you make yourself. They run through JST-PH connectors (2 mm), and – as
noted in the warning above – you **always** go by the **labels printed on the board**, never by
wire color. What needs connecting:

- the **RFID reader**: the RC522 doesn't need all the wires; wrap the unused ones with insulating
  tape to be safe. The PN5180, on the other hand, uses every connection. Which wire goes where is
  covered in the [pinout below](#rfid-steckerbelegung).
- the **speaker** (two-pin).
- the **Neopixel** – whether a ring, a strip, or a single LED – via three wires (GND, 5 V, data).
  On rings, the data line is usually labeled **DI** (Data In) and **DO** (Data Out); you connect to
  **DI**. Once again, polarity matters especially here: **reversed polarity on LEDs is
  particularly risky**, because it behaves like a **short circuit**.
- the **buttons** (each two-pin).
- the **rotary encoder**: goes into the five-pin connector. With the ESPuino adapter board, it's just
  **plugged in**; with a different encoder, you solder the wires yourself (more on that just
  below).
- optionally the **headphone board**, which you plug into the six-pin connector.

![The headphone board with the ready-made six-pin connecting cable](../assets/KopfhoererplatineKabel.jpeg)

You can also screw the headphone board straight onto the case – that works, but it isn't a pretty
solution. A **3D-printable holder** for the board to sit on is the nicer way:
[holder for the headphone board (#3792)](https://forum.espuino.de/t/traeger-fuer-kopfhoererplatine/3792).
What else to keep in mind when fitting it is covered in
[chapter 6 → What to keep in mind for the enclosure](gehaeuse.md#gehaeuse-hinweise).

<div class="grid" markdown>

![All the parts side by side: the 3D-printed base plate, the headphone board, two brass inserts and the spacers](../assets/KopfhoererplatineTraegerTeile.jpeg)

![The same parts assembled: the headphone board sits on the spacers above the base plate, jack socket facing forward](../assets/KopfhoererplatineTraeger.jpeg)

</div>

### RFID connector pinout { #rfid-steckerbelegung }

The [Complete](complete.md)'s RFID connector is a **10-pin connector**. The pinout is based on the
PN5180, which uses every line; the RC522 needs fewer. **The firmware detects automatically** which
reader is connected – the pinout is purely a hardware matter. In the table below, "–" marks what
the RC522 doesn't need.

| Connector (Complete) | PN5180 | RC522 | Meaning |
| --- | --- | --- | --- |
| **5 V** | +5 V | – | Only supplies 3.3 V, but still powers the PN5180 |
| **3.3 V** | +3.3 V | 3.3 V | Power supply |
| **RST** | RST | – | Reset (PN5180 only) |
| **CS** | NSS | SDA | SPI: chip/slave select |
| **MOSI** | MOSI | MOSI | SPI: master out, slave in |
| **MISO** | MISO | MISO | SPI: master in, slave out |
| **SCK** | SCK | SCK | SPI: clock |
| **BUSY** | BUSY | – | Busy (PN5180 only) |
| **IRQ** | IRQ | – | Interrupt (PN5180 only) |
| **GND** | GND | GND | Ground |

For the **RC522**, only the SPI lines (CS/MOSI/MISO/SCK) plus **3.3 V** and **GND** are needed;
RST, BUSY, and IRQ are left unconnected (they do nothing there). Source:
[forum → ESPuino Complete (#3817)](https://forum.espuino.de/t/espuino-complete/3817) (German).

## The rotary encoder

The ESPuino board has a **five-pin, reverse-polarity-safe JST-PH connector** for the rotary
encoder. How the encoder gets connected to it depends on what you choose:

- If you use a **ready-made encoder module** or **any other rotary encoder**, you only need a
  five-pin **JST-PH connecting cable**: its connector goes into the ESPuino board, and you **solder
  the loose wires at the other end yourself** onto your encoder.

    !!! warning "Own encoder: don't forget the pull-up resistors"
        If you use your own rotary encoder, make sure its board has **pull-up resistors** populated.
        Ready-made encoder modules normally have this, but it's still worth a quick check: if they're
        missing, you get **"ghost touches"** – ESPuino registers rotation that never actually happened.
        The ESPuino adapter board already provides them, so you don't need to worry about it there.

- With the **ESPuino adapter board**, **nothing needs soldering as far as the wiring goes**: the
  small board carries the rotary encoder, the three pull-up resistors and a JST-PH socket. It's
  connected with a cable with **connectors on both ends** – one side goes into the ESPuino board, the
  other into the adapter board. Only the adapter board itself needs soldering, see just below.

The manufacturing files of the adapter board are in the firmware repository under
[Hardware/Rotary encoder baseplate](https://github.com/biologist79/ESPuino/tree/master/Hardware/Rotary%20encoder%20baseplate). To build it, you'll need:

- the **adapter board** itself – if you have it made at JLCPCB, the manufacturer only assembles the
  three pull-up resistors,
- a **rotary encoder with push button** (which type fits exactly is in the
  [forum (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414), German),
- a five-pin, vertical **JST-PH socket** (B5B-PH-K), and
- a five-pin **JST-PH cable with connectors on both ends**.

![The parts side by side: the JST socket, the adapter board, the rotary encoder with its nut in a bag, and the connecting cable with plugs at both ends](../assets/EncoderBausatzTeile.jpeg)

You solder the rotary encoder and the JST socket onto the adapter board yourself – on **opposite
sides**.

!!! danger "Solder onto the correct side!"
    The **rotary encoder** is inserted from the side that has the **rectangle printed on it**; the
    **JST socket** goes on the **other side**. To check: the printed marking (the rectangle or
    number) must end up **covered** by the respective component. Solder it the wrong way around,
    and it won't fit together cleanly, and the encoder won't work.

Which side is which is told by the printing on the bare board. One side has a **rectangle with a
number** marking the spot for the rotary encoder, the other has the **outline of the JST socket**
printed on it:

![The bare adapter board from both sides: on the left the rectangle with the number where the rotary encoder goes, next to it the pinout 1: GND through 5: DT; on the right the printed outline of the JST socket and the note rev 1.0](../assets/EncoderPlatineBeideSeiten.jpeg)

Soldered up, it looks like this – the encoder side on the left, the socket side on the right. In
both cases the printing ends up covered by the component:

<div class="grid" markdown>

![The encoder side: the body of the rotary encoder sits over the rectangle and covers it; the five contacts for the socket next to it are still bare and numbered 5 through 1](../assets/EncoderMitDrehencoder.jpeg)

![The opposite side with the JST socket soldered over its outline; above it the three pull-up resistors already populated at SW, CLK and DT](../assets/EncoderMitJstBuchse.jpeg)

</div>

There are more pictures in the
[encoder thread (#2414)](https://forum.espuino.de/t/drehencoder-by-espuino/2414) (German).

If it later turns out that "louder" and "quieter" are swapped, that's no reason to re-solder
anything: the rotation direction can be reversed in the web interface
([chapter 8 → Rotary encoder & buttons](../bedienung/webinterface.md#drehencoder-taster)).

Once everything is connected, continue with [fitting it into the enclosure](gehaeuse.md) and the
fine-tuning below.

## After assembly: fine-tuning { #nach-dem-zusammenbau-die-feinjustierung }

Once everything is built, the [first start](../inbetriebnahme/erststart.md) follows. There are a
few settings you should adjust once to match your specific hardware – most conveniently right in
the web interface.

The most important ones are the **battery voltage thresholds**, since they depend on the battery
type. Important to understand: **ESPuino has no way of knowing whether an LFP or a LiPo battery is
connected** – the firmware can't detect that. That's exactly why you need to set the matching
voltage thresholds yourself; otherwise ESPuino might mistake a full LFP battery for half-empty, or
the other way around. **The thresholds for LFP are set by default** – if you use a LiPo, adjust
them accordingly. As a guideline:

| Battery | Warning from | first LED from | all LEDs from |
| --- | --- | --- | --- |
| **LFP** (default) | 3.0 V | 2.9 V | 3.25 V |
| **LiPo** | 3.2 V | 3.1 V | 4.2 V |

The ESP32 measures the battery voltage via its built-in **ADC** (analog-to-digital converter) – the
component that translates an analog voltage into a numeric value the firmware can work with.
However, this ADC is **no precision instrument**: the reading isn't accurate down to the last
millivolt, but in practice it's still **fairly good**.

If the displayed voltage still doesn't match reality – say, a freshly charged battery is reported
as "not quite full" – the measurement can be **calibrated**: compare the ESPuino reading with a
multimeter measurement, and enter the difference as a **correction value** in the web interface's
battery settings. The value takes effect immediately after saving.

!!! info "In the web interface since September 2026"
    This correction value (`offsetVoltage`) can be set **directly in the web interface since
    September 2026**. In older firmware, this was only possible via `offsetVoltage` in
    `settings-complete.h`.

Otherwise, now is the right moment to correct the **Neopixel rotation direction** and the **rotary
encoder direction** if needed, adjust the **button mapping**, and teach the first **RFID cards**.
