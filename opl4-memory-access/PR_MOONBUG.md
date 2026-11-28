# YMF278 (OPL4): sound while memory access mode is on

## The problem

Wave register R#2 bit 0 ("MA") gives the CPU access to the OPL4's sample
memory through R#3–R#6. The Yamaha documentation says of MA = 1: "Sound
generation cannot be performed in this mode." openMSX ignores the bit for
sound: its wave channels keep playing cleanly whatever the CPU does.

So software that writes sample RAM while samples play (streaming PCM into
a looping buffer, for instance) sounds clean in openMSX and broken on a
real card. This is known from msx.org ("Moonsound problem: custom samples
on real machine", 2014–2018: "if it's in memory read/write mode, then
there's no sound production", later "not completely silent", "tiny
click/pop sounds"). `getSample()` had a TODO asking how this behaves.

## Hardware test

Machine: Hotbit (MSX1, 3.58 MHz Z80, NTSC) with a Wozblaster OPL4 card
(YMF278B, 2 MB ROM, 2 MB sample RAM).

The probe MOONBUG (an MSX-DOS .COM) has two parts. Its source, the results
and the recordings are in this directory:

| File | What |
|------|------|
| `moonbug.z80`, `sintab.inc` | the probe (sjasmplus); the header comment describes every test |
| `moonbug_wozblaster.txt` | part 1 on the real card |
| `moonbug_wozblaster.wav` | part 2 on the real card |
| `moonbug_openmsx_before_fix.wav` | part 2 in openMSX before this change |
| `moonbug_openmsx_after_fix.wav` | part 2 in openMSX after it |
| `moonbug_compare.png` | the three recordings on one time axis, and four zooms |

**Part 1** reads results back and saves them as text: uninitialised RAM,
R#6 access with MA = 0, write and read speed, BUSY and LD, and a tone
header load with MA = 1.

**Part 2** plays sounds to be recorded. A 1000 Hz FM beep starts each
test. One wave channel plays 8-bit samples at 44100 Hz:

| Test | What plays |
|------|------------|
| A | a 689 Hz sine; MA on for 1 s, 0.2 s, 50 ms, 16 ms, 5 ms, 1 ms, 0.1 ms, 13 µs, with no memory access |
| B | an FM tone only, with MA pulses |
| C | the sine and the FM tone together |
| D | nothing playing, MA toggled 70 times |
| E | a 1.5 s chirp, so the pitch tells the play position; MA on for 0.3 s and 1 s |
| F, G | key on, and key off, written while MA is on |
| H | the sine, 0.5 s each: MA on and idle; MA on reading RAM, writing RAM, reading ROM; MA off writing R#6, reading R#6 |
| I | the sine looping over an 8 kB ring that is rewritten every frame with the data it already holds, in four ways: 256 bytes with a status wait before each (MA on 13.6 ms per frame), 256 bytes with OTIR (2.0 ms), 64 bytes with OTIR (0.77 ms), 64 bytes each in its own 22 µs MA window |
| J | a 0.25 s sample with loop = end, end + 1, 0 and FFFFh |

The card was recorded with a phone's microphone near the speaker, so the
recording has room echo (a tail of about 100 ms after every stop), a noise
floor about 40 dB under the sine, and the 15.7 kHz whine of the CRT.
Levels below were measured between 250 Hz and 6 kHz.

## What the hardware showed

- **MA on with no access: the wave channel is silent**, down to the noise
  floor (−42 dB), for as long as MA is on (A, C, H).
- **MA on while the CPU reads or writes the memory: loud noise**, 7 to
  9 dB under the sine (H). Reading ROM, reading RAM and writing RAM all
  do it.
- **The noise is the data the CPU passes over.** In test I the bytes
  written are the sine itself. Written at 256 bytes per 13.6 ms, the
  recording has a 294 Hz tone instead of the 689 Hz one: the same sine at
  the CPU's speed. Written with OTIR, it has a burst at 2 kHz every frame.
- **The play position keeps advancing** while MA is on. After 0.3 s and
  after 1 s of MA the chirp resumes at the pitch it would have reached
  (E).
- **Key on and key off are honoured while MA is on** (F, G). A note keyed
  on 0.3 s before MA goes off is 0.3 s into its sample when it is heard.
- **The FM part is not affected** (B, C).
- **MA pulses of 1 ms and 0.1 ms leave a visible glitch**; one of 13 µs
  leaves nothing (A).
- **Toggling MA with nothing playing leaves nothing** above the noise
  floor (D).
- **With MA off, writes and reads of R#6 don't disturb the sound** (H).
- **A tone header loaded while MA is on is wrong.** The tone's AR/D1R byte
  read back as A0h, not the F0h of its header (`HDR MA1=A0`). LD took the
  usual 300 µs.

## The model

While MA is on, the chip does not fetch from the address it asks for. It
gets the byte at the CPU's memory address (R#3–R#5, as advanced by R#6
accesses). Everything else runs on: positions, envelopes, key on and off.

- With no access that byte is constant, so the channel outputs a constant
  value: silence.
- When the CPU reads or writes R#6, the address moves and the channel
  plays the bytes found there.
- A header load reads the same byte twelve times.

## The fix

- `YMF278::readSampleMem(address)`: new. Returns `readMem(memAdr)` while
  `regs[2] & 1`, and `readMem(address)` otherwise.
- `getSample()` and the header load in `writeRegDirect()` use it. This
  resolves the two TODOs there.
- `readReg()` gets a `time` parameter and calls `updateStream(time)`
  before a read of R#6 with MA on moves the address. Writes already did
  this.

No setting, and no change to the savestate format.

## Testing

MOONBUG in openMSX (Sharp HotBit 1.2, Panasonic FS-FD1A, a MoonSound with
2048 kB of sample RAM), before and after the change. Levels are in dB
relative to the plain sine, measured the same way on the three
recordings. "Distortion" is everything between 250 Hz and 6 kHz that
isn't the 689 Hz tone, relative to that tone.

| Measurement | Real card | Before | After |
|-------------|-----------|--------|-------|
| A: MA on, no access | −42.5 (noise floor) | 0.0 | silent |
| C: wave muted, FM left | −7.2 | 0.0 | −7.3 |
| H: MA on, reading ROM | −6.9 | 0.0 | −6.3 |
| H: MA on, reading RAM | −8.7 | 0.0 | silent |
| H: MA on, writing RAM | −9.0 | 0.0 | silent |
| H: MA off, writing R#6 | −0.5 | 0.0 | 0.0 |
| I, 256 bytes with status wait: distortion | +12.0 | −55.1 | +12.7 |
| I, 256 bytes with OTIR: distortion | −5.1 | −55.1 | −5.9 |
| I, 64 bytes with OTIR: distortion | −11.5 | −55.1 | −11.8 |
| I, 64 single-byte windows: distortion | −14.9 | −55.1 | −14.9 |
| I, first case: 294 Hz against 689 Hz | +9.3 | −90.0 | +10.9 |

![The three recordings](moonbug_compare.png)

Two rows of H still differ. That RAM was never written: the real card has
its power-on contents there, openMSX has zeros, so openMSX plays a constant
value. The ROM row, where both hold the same data, matches. The header
test differs for the same reason: `HDR MA1=` is A0 on the card and 00 in
openMSX after the change (F0 before it).

E, F, G and J give the same result before and after, and match the card,
except that with loop = end + 1 the card plays a faint rumble (30 dB down)
after the sample where openMSX is silent.

In the picture the real card's time axis is stretched to line up the
beeps: the Hotbit ran about 0.4% faster than the emulated machine.

Software that only writes sample RAM before playing is not affected: with
MA off nothing changes. Apart from MOONBUG, no other MoonSound software was
run against this change.

## Part 1 results that need no change

| Line | Real card | openMSX |
|------|-----------|---------|
| `MA0 wr mem=55 rd=FF` | a write of R#6 with MA off is ignored, a read gives FFh | same |
| `MA0 inc next=11`, `MA toggle 11 22 33 00` | the address doesn't move with MA off, and survives MA off and on | same |
| `W18T`, `W12T`, `R18T`, `R12T`, `REG` | memory writes, memory reads and register select/data pairs 12 clocks (3.4 µs) apart all work | same |
| `BUSY sel=0000 wr=0000 mem=0000` | BUSY never seen 12 clocks after an access | same |
| `LD 0011 0011 0011 0010` | LD is on for about 300 µs after a tone number write | same |
| `RAM tags A5 A4 A7 A6` | 2 MB | same |

## Not covered by this hardware data

- **12-bit and 16-bit samples, and several channels at once.** Only one
  8-bit channel was measured. Here every fetch returns the byte at the
  CPU's address, so the two bytes of a wider sample are equal.
- **Clicks.** With a microphone recording, anything more than 40 dB under
  the sine is lost. A step to a constant value when MA turns on follows
  from the model, but wasn't measured.
- **What the channel gets during the write itself.** Here it gets the
  byte at the address after the write. The streaming tests match this
  within 1 dB.
- **Uninitialised RAM.** The card powers up with sparse random bytes (about
  90 different values in 256, none FFh); openMSX has zeros. Not changed.
- **Loop point beyond the end** (test J, see above). Not changed.
- **Other cards.** One Wozblaster was measured, no Sunrise MoonSound.
