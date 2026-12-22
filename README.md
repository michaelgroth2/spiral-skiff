# SPIRAL — Firmware für den M-VAVE FM-1

SPIRAL ist eine eigene Firmware für den M-VAVE FM-1 im Stil von Nine Inch Nails.
Sie baut auf **Skiff 2.8** auf (Fork von [illuminus5/skiff](https://github.com/illuminus5/skiff), GPL-3.0-only),
das wiederum von [Felucca](https://github.com/hugelton/Felucca) von Leo Kuroshita (@kurogedelic) abstammt.
Alle Sounds der Band sind hier **rein synthetisch nachgebaut**: Die Firmware enthält keine Aufnahmen.

| | |
| --- | --- |
| **Version** | v2.9 (Basis: Skiff 2.8) |
| **Paket** | [dist/spiral-2.9.fwsc](dist/spiral-2.9.fwsc) (Identity `FM-1_729`) |
| **Installieren** | [Installer-Seite](https://michaelgroth2.github.io/spiral-skiff/) öffnen (Chrome oder Edge) |
| **Anleitung** | [Benutzerführung (deutsch)](docs/GUIDE.md) |
| **Englische Basis-Doku** | [SKIFF.md](SKIFF.md) (Handbuch zu Skiff 2.8) |
| **Editor** | [Web-Editor](https://michaelgroth2.github.io/spiral-skiff/webapp/editor/) (im Browser, USB-MIDI) |
| **Ausprobieren** | [Emulator im Browser](https://michaelgroth2.github.io/spiral-skiff/try/) |

## Was SPIRAL kann

Die ganze Technik kommt von Skiff 2.8:

- 6 Spuren, jede mit eigener Engine, eigenem Sound, eigener Sequenz und eigenem Mix
- 14 Engines: ANALOG, FM6, PHASE, LOFI, SAMPLE, VOICE, TRIO, WHEEL, GRAIN, PHYS, NOISE, SLICE, DRUM, DRUM-X
- 64 Schritte pro Spur, Akkorde, Wahrscheinlichkeit, Ratchets, Conditions, Automation und Parameter-Locks
- 64 Patterns, Song-Listen mit 16 Einträgen je Spur, 16 Szenen und PERFORM
- FX-Ebene (Repeat, Reverse, Filter-Sweeps, Tape Stop, Freeze usw.), DIST, INSERT, Chorus, Delay, Reverb, Duck
- 4 Projekte, 32 eigene Sounds, Web-Editor, USB-MIDI, MIDI-Sync, Emulator

Dazu kommt in SPIRAL:

- 16 neue Presets mit dem Präfix **NIN** in acht Engines (ANALOG, FM6, LOFI, NOISE, TRIO, WHEEL, DRUM, DRUM-X)
- Ein DRUM-X-Kit mehr: die Presets `NIN CLANK` und `NIN SLAG` laden die Kits INDUSTRIAL und GLITCH
- Neues Branding (Startbild, About, Installer, Paketname `spiral-2.9.fwsc`)
- Installer-Seite mit Deutsch als dritter Sprache und eigener Startseite
- Diese deutsche Anleitung

### Die NIN-Sounds

| Preset | Engine | Typ | Charakter |
| --- | --- | --- | --- |
| NIN RUST | ANALOG | BASS | fetter Sägezahn-Bass, Fuzz, offener Filter, etwas Dreck |
| NIN PIG | ANALOG | LEAD | harter Sync-Lead mit Wavefolder |
| NIN GHOST | ANALOG | PAD | dunkle Fläche mit langem Anschlag und langem Hall |
| NIN WRECK | ANALOG | LEAD | verstimmter Sägezahn-Lead, Chorus, Delay, Hall |
| NIN CLOSER | FM6 | BASS | trockener FM-Bass mit Fuzz |
| NIN DIRGE | FM6 | PAD | tiefer dunkler FM-Pad mit langem Nachklang |
| NIN TINE | FM6 | KEYS | brüchiges E-Piano mit Bit-Crush und Delay |
| NIN ORGAN | WHEEL | KEYS | verzerrte Zugregister-Orgel mit spitzen Obertönen |
| NIN RIFF | TRIO | LEAD | gitarrenartiger Lead mit Wavefolder und Chorus |
| NIN STATIC | LOFI | LEAD | bitzerfressener Chip-Lead mit Arpeggio |
| NIN STEAM | NOISE | FX | metallisches Zischen, langes Ausklingen |
| NIN GRIND | NOISE | FX | raue Maschinen-Störung mit Fuzz |
| NIN KIT | DRUM | DRUM | harte, trockene Industrial-Drums (Kit 80 / INDUSTRIAL) |
| NIN TRASH | DRUM | DRUM | Lo-Fi-Trash-Kit mit Bit-Crush und Verzerrung |
| NIN CLANK | DRUM-X | DRUM | klappernde FM-Metall-Percussion (Kit INDUSTRIAL) |
| NIN SLAG | DRUM-X | DRUM | glitchiger, gefalteter Kit (Kit GLITCH) |

Laden wie jeden anderen Sound: **SAVE** › **PRESETS**, dann mit **PRESETS** oder **KNOB 1** bis `NIN …` drehen.
Die Liste **LIST** (`KNOB 4`) filtert nach Typ. Die Sounds sind Startpunkte: Regler drehen und mit
**SAVE** › **USER** in einem der 32 eigenen Plätze speichern.

## Installation

1. FM-1 mit einem USB-Datenkabel direkt an den Computer anschließen (kein Hub).
2. [Installer-Seite](https://michaelgroth2.github.io/spiral-skiff/) in Chrome oder Edge öffnen.
3. **Installieren** drücken und MIDI-Zugriff erlauben.
4. Warten, bis **Fertig** steht; das Gerät startet neu.

Ohne Browser: `python3 tools/fm1_install.py spiral-2.9.fwsc` (braucht `mido` und `python-rtmidi`).
Die vollständigen Hinweise zu Backup, Rückweg zur Werksfirmware und Fehlersuche stehen in der
[Benutzerführung](docs/GUIDE.md) und auf der Installer-Seite.

## Aus dem Quelltext bauen

```sh
./build.sh --release 2.9     # Paket: build/spiral-2.9.fwsc, Ablage: build/release-2.9/
sh tests/run_tests.sh        # Gasttests, Bildvergleich, Budgets; braucht zuerst ./build.sh
```

Die Werkzeugkette (JieLi AC7916-Toolchain, AC79-SDK, Python mit Pillow/fontTools/numpy, libraqm) und alle
Schritte stehen in [BUILDING.md](BUILDING.md) und [.github/workflows/spiral.yml](.github/workflows/spiral.yml).
Für die Web-Tests braucht es Node und emsdk (`web/conv/build.sh`, `web/emu/build.sh`); die Schritte stehen im Workflow.

## Danksagung und Lizenz

- **Skiff** v2.8 von [illuminus5](https://github.com/illuminus5/skiff) — die Basis dieser Firmware
- **Felucca** von Leo Kuroshita ([@kurogedelic](https://github.com/hugelton/Felucca), Hügelton Instruments) — Skiffs Grundlage
- Dexed (FM6), CrispyZebra (PHASE), M-VAVE (FM-1) und weitere Bausteine; die Lizenztexte liegen in
  `firmware/LICENSES/` und werden mit dem Paket ausgeliefert

Lizenz: **GPL-3.0-only**, ohne Gewähr. „Nine Inch Nails“, „M-VAVE“, „FM-1“ und „SMK-37“ sind Namen bzw.
Marken ihrer Inhaber; dieses Projekt hängt nicht mit der Band oder M-VAVE zusammen.
