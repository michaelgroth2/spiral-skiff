# SPIRAL — Benutzerführung

SPIRAL ist Firmware für den M-VAVE FM-1. Sie baut auf Skiff 2.8 auf und ergänzt 16 Sounds im Stil von
Nine Inch Nails. Alle Sounds sind rein synthetisch, also ohne Aufnahmen. Diese Führung erklärt die
wichtigsten Handgriffe. Jede Funktion der Basis steht ausführlich in der englischen Anleitung
[SKIFF.md](../SKIFF.md) und auf der Lernseite (Link auf der Installer-Seite).

## 1. Installieren

1. FM-1 mit einem USB-**Datenkabel** direkt an den Computer anschließen, nicht über einen Hub.
2. Die Installer-Seite im **Browser Chrome oder Edge** öffnen.
3. **Installieren** drücken und den MIDI-Zugriff erlauben.
4. Warten, bis **Fertig** erscheint. Das Gerät startet neu.

Wichtig:

- Kabel und Strom während des Schreibens nicht trennen. Bricht die Verbindung ab, bleibt das Gerät im
  Schreibmodus: Kabel wieder anstecken (oder einschalten) und erneut **Installieren** drücken.
- Der Installer sichert vorher deine Musik auf dem Gerät, wenn du das willst. Ein vollständiges Backup
  landet als Datei auf dem Computer.
- Der Installer spricht Deutsch, Englisch und Japanisch und folgt der Sprache des Browsers.
- Vor dem ersten Start die Werksfirmware-Erfahrung beachten: Ein Firmware-Wechsel auf eigene Gefahr.
  Die Werksfirmware des FM-1 liegt bei M-VAVE (V15 oder V16).

## 2. Die ersten Minuten

1. Gerät einschalten. Der Bildschirm zeigt **SPIRAL** mit der Version v2.9.
2. **PLAY** drücken: Der Sequencer läuft.
3. Spur wählen: **ALGORITHM** drehen (1 bis 6).
4. Sound wählen: **SAVE** tippen, bis **PRESETS** steht. Mit **PRESETS** oder **KNOB 1** blättern.
   **KNOB 4 (LIST)** filtert nach Typ: BASS, LEAD, PAD, KEYS, PLUCK, DRUM oder FX.
5. **HOME** zeigt die wichtigsten Regler der Spur. **HOME** gedrückt halten zeigt die Karte, was jeder
   Knopf und jede Taste gerade macht.
6. Tempo ändern: **GLO** halten und an **SELECT** drehen.

### Tasten und Knöpfe in kurzer Form

| Bedienelement | Was es tut |
| --- | --- |
| **HOME** | zurück zur Startseite; gehalten: Karte aller Regler; loslassen: Menü |
| **ALGORITHM** | Spur wählen (1–6) |
| **PRESETS** | Sound wechseln; auf manchen Seiten den Cursor |
| **SELECT** | Seite einer Familie weiterdrehen |
| **EDIT** | Bearbeiten: Noten, Klänge, Effekte der Spur |
| **SEQ** | Sequencer: Noten, Schritte, Song, Automation |
| **ARP** | Arpeggiator und PERFORM-Ebene (gehalten) |
| **GLO** | globale Einstellungen; gehalten: Pegel, Mute, Fill, Tempo |
| **FX** | Effekte; gehalten: 14 Live-Effekte auf den weißen Tasten |
| **SAVE** | Speichern: PRESETS, USER, PATTERNS, PROJECT; gehalten: Undo |
| **REC** | Aufnahme scharf schalten; mit SHIFT: REC-Menü |
| **OCT+ / OCT−** | bestätigen / zurück; auf Notenseiten Oktave |
| **PLAY / STOP** | Sequencer starten und stoppen |

## 3. Die NIN-Sounds

Alle Presets von SPIRAL beginnen mit **NIN**. Sie stehen in der normalen Preset-Liste ihrer Engine und
in der Typliste (BASS, LEAD, DRUM usw.).

| Preset | Engine | Typ | Charakter | Idee zum Weiterdrehen |
| --- | --- | --- | --- | --- |
| NIN RUST | ANALOG | BASS | fetter Sägezahn-Bass mit Fuzz | CUTOFF tiefer für mehr Wumms, RES höher für Säure |
| NIN PIG | ANALOG | LEAD | harter Sync-Lead mit Wavefolder | WAVE auf SYNC lassen, CUTOFF aufreißen |
| NIN GHOST | ANALOG | PAD | dunkle, langsame Fläche | längere Envelope, mehr REVERB |
| NIN WRECK | ANALOG | LEAD | verstimmter Sägezahn-Lead | DETUNE weiter öffnen für Schwebung |
| NIN CLOSER | FM6 | BASS | trockener FM-Bass | SLOT bleibt auf FM BASS, FB leicht anheben |
| NIN DIRGE | FM6 | PAD | tiefer dunkler FM-Pad | MEG und MRAT für mehr Bewegung |
| NIN TINE | FM6 | KEYS | brüchiges E-Piano mit Crush | DIST-Typ CRUSH oder SOFT |
| NIN ORGAN | WHEEL | KEYS | verzerrte Zugregister-Orgel | PERC und CLICK für mehr Kante |
| NIN RIFF | TRIO | LEAD | gitarrenartiger Lead | FOLD und DRIVE für mehr Biss |
| NIN STATIC | LOFI | LEAD | Chip-Lead mit Arpeggio | CRUSH und ARP |
| NIN STEAM | NOISE | FX | metallisches Zischen | FREQ und RES |
| NIN GRIND | NOISE | FX | raue Maschinen-Störung | COL und DENS |
| NIN KIT | DRUM | DRUM | harte Industrial-Drums | KIT 80 (INDUSTRIAL), DRV und ACCENT |
| NIN TRASH | DRUM | DRUM | Lo-Fi-Trash-Kit | KIT 10 (TIGHT) oder DEEP, TONE und DECAY |
| NIN CLANK | DRUM-X | DRUM | Metall-Percussion | MORPH und FM |
| NIN SLAG | DRUM-X | DRUM | glitchiger Kit | FOLD und NOISE |

So lädst du ein Preset und speicherst deine Änderung:

1. Spur mit **ALGORITHM** wählen.
2. **SAVE** › **PRESETS** öffnen und mit **PRESETS** / **KNOB 1** bis `NIN …` drehen.
3. Auf den Klangseiten (**EDIT**, **FX**) drehen, bis es passt.
4. **SAVE** › **USER** öffnen, Platz mit **KNOB 1** wählen, **OCT+** drücken, Namen mit den Tasten
   schreiben, **OCT+** bestätigen. 32 eigene Plätze stehen bereit.

Die Presets sind Startpunkte, keine fertigen Songs. Ein Sound gehört immer zu einer Spur; Noten und
Effekte der Spur bleiben beim Soundwechsel erhalten.

## 4. Sequencer, Patterns und Songs

- **SEQ** öffnet die Sequencer-Seiten: **NOTES** (Klavierrolle oder Drum-Grid), **FEEL** (Tiles für
  Wahrscheinlichkeit, Ratchet, Nudge, Akzent, Slide), **SONG** (Liste je Spur), **AUTOMATION**.
- Schritte eingeben: **REC** scharf schalten und auf den weißen Tasten spielen, oder auf **NOTES** mit
  **EDIT** einen Schritt leeren.
- Länge, Tempo und Swing stehen unter **GLO** und **SEQ**.
- Jede Spur hat eine Liste von 16 Einträgen (A–P) aus dem Pool von 64 Patterns. **SONG** spielt die
  Listen ab; Einträge können mehrfach laufen oder als Kette zu einem langen Pattern verbunden werden.
- **PERFORM** (**ARP** halten) startet Einträge und schaltet Mutings im Takt.
- **SAVE** › **PATTERNS** zeigt den Pool, **SAVE** › **PROJECT** die vier Projekte.
- Gedrückt halten von **SEQ** oder **FX** öffnet die Ebene, **HOME** hält sie fest.

## 5. Effekte und Klang

- **DIST** auf der Klangseite: fünf Typen (SOFT, HARD, FOLD, CRUSH, FUZZ) mit Tonregler.
- **INSERT**: Drive, Bitcrusher, Phaser, Flanger, Chorus oder Filter, mit MIX.
- **FX**-Ebene: Repeat, Reverse, LPF/HPF, Tape Stop, Freeze, Gate, Dub, Flanger, Vinyl, Oktav-Effekte.
  Die schwarzen Tasten schalten die sechs Spuren stumm.
- **CHORUS**, **DELAY** und **REVERB** liegen als Sends auf jeder Spur; **FX** › **DUCK** senkt eine
  Spur unter die Hits einer anderen.
- **MIXER** verteilt die Spuren auf die Ausgänge.

## 6. Computer und MIDI

- Der **Web-Editor** auf der Installer-Seite bearbeitet Sounds, Schritte, Mixer, Song-Listen, Szenen
  und Projekte im Browser; er verbindet sich per USB-MIDI mit dem FM-1.
- **MIDI IN/OUT** über USB oder TRS: Clock, Start/Stop, Noten, CCs, Program Change, MIDI-Learn.
- Ein Projekt lässt sich als Backup exportieren und wieder importieren. Backup-Dateien aus dem
  Installer lassen sich im Editor wiederherstellen.

## 7. Zurück zur Werksfirmware

1. Installer-Seite öffnen und unten **Zurück zur offiziellen Firmware** aufklappen.
2. Die unveränderte Datei von M-VAVE wählen (`FM-1.fwsc` V15 oder V16).
3. Backup-Häkchen setzen, wenn das Backup schon auf dem Computer liegt.
4. **Sichern und zur offiziellen Firmware zurück** drücken.

SPIRAL-Musik lässt sich in der Werksfirmware nicht öffnen. Zum Zurückholen SPIRAL neu installieren und
das Backup im Editor wiederherstellen.

## 8. Wenn etwas nicht klappt

| Problem | Lösung |
| --- | --- |
| Installer findet kein Gerät | Datenkabel prüfen, direkt am Computer anschließen, andere MIDI-Programme schließen, erneut **Installieren** |
| Schreiben bricht ab | Kabel wieder anstecken oder Gerät einschalten; der Installer macht weiter |
| Gerät bleibt im Schreibmodus | Nicht ausschalten, Kabel direkt anstecken, Installer erneut öffnen und **Installieren** drücken |
| Gerät startet nicht mehr | FM-1-transporter und Werksfirmware von M-VAVE verwenden; siehe Installer-Seite |
| Backup vergessen | SPIRAL startet trotzdem; ein vollständiges Backup vorher ist trotzdem empfohlen |
| Kein Ton | Spur nicht stumm? **GLO** prüfen, Lautstärke und Mixer prüfen, **PLAY** gedrückt? |

Weitere Hilfe im Menü (**HOME** loslassen), in [SKIFF.md](../SKIFF.md) und auf der Lernseite der
Installer-Seite.
