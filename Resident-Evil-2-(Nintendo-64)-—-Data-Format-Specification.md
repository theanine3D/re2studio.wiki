This document describes how *Resident Evil 2* for the Nintendo 64 stores, encodes and decodes its
data. It covers everything RE2 Studio can read or edit: backgrounds, foreground masks, textures,
menu screens, inventory icons, 3D models, skeletons and animation, sound effects and music, voice
dialogue, FMV, readable documents and the inventory text. It also covers the containers and codecs
underneath them, and the lookup tables in the game code that tie them together.

Four releases are covered: the two USA builds (Rev 0 and Rev 1), Europe (En,Fr) and Japan
(*Biohazard 2*). They share one engine and one set of formats. The body of the document is written
against USA Rev 1; [section 21](#21-releases-rev-0-rev-1-europe-and-japan) gives what differs in each of the others: header
values, asset numbering, table addresses, the second-language inventory text and Japan's documents.

It is meant to give you enough to write your own parser, converter or editor without reading RE2
Studio's source. Where a fact was settled by reading the game's clean room reverse-engineered code,
the routine is named. Where it was settled only from the data, or by eye, the text says so.

---

## Contents

1. [Conventions](#1-conventions)
2. [The ROM image](#2-the-rom-image)
3. [Boot segment and the overlay table](#3-boot-segment-and-the-overlay-table)
4. [Compression codecs](#4-compression-codecs)
5. [The asset directory and container](#5-the-asset-directory-and-container)
6. [Asset map](#6-asset-map)
7. [Backgrounds](#7-backgrounds)
8. [Foreground masks](#8-foreground-masks)
9. [Textures](#9-textures)
10. [Menu screens](#10-menu-screens)
11. [Inventory icons](#11-inventory-icons)
12. [3D models (meshes)](#12-3d-models-meshes)
13. [Model lookup tables](#13-model-lookup-tables)
14. [Skeletons and animation](#14-skeletons-and-animation)
15. [Sound effects and music](#15-sound-effects-and-music)
16. [Voice dialogue (MORT)](#16-voice-dialogue-mort)
17. [FMV](#17-fmv)
18. [Readable documents](#18-readable-documents)
19. [Inventory text: item names and examine messages](#19-inventory-text-item-names-and-examine-messages)
20. [Rooms, cameras and doors](#20-rooms-cameras-and-doors)
21. [Releases: Rev 0, Rev 1, Europe and Japan](#21-releases-rev-0-rev-1-europe-and-japan)
22. [Rules for writing data back](#22-rules-for-writing-data-back)
23. [What is not yet understood](#23-what-is-not-yet-understood)
24. [Appendix A: RE2 Studio conventions](#appendix-a-re2-studio-conventions)
25. [Appendix B: game routines referenced](#appendix-b-game-routines-referenced)

---

## 1. Conventions

- **Byte order.** Everything is **big-endian** unless stated otherwise. That covers the ROM, every
  table and every asset. Offsets are into the ROM in its native `.z64` (big-endian) order.
- **ROM, RAM and cart addresses.**
  - A *ROM offset* is a byte position in the `.z64` file.
  - A *cart address* is the same position on the console's PI bus, `0xB0000000 + ROM offset`.
    Mask with `0x0FFFFFFF` to get the ROM offset back.
  - A *RAM address* (`0x80xxxxxx`) is where the game code or data sits once loaded.
- **Addresses are Rev 1's.** Every RAM address in this document is correct for **Rev 1**, the
  later USA release. For Rev 0, subtract `0x60` (96) from any address inside overlay 1. Europe and
  Japan move their tables by different amounts in different parts of overlay 1, so there is no
  single offset: [section 21](#21-releases-rev-0-rev-1-europe-and-japan) lists each address for each build.
- **Counts are from the retail Rev 1 cart.** Rev 0 matches them except where section 21 says
  otherwise; Europe's and Japan's counts are given where they differ.
- **Asset ids.** An asset id is an index into the asset directory
  ([section 5](#5-the-asset-directory-and-container)). The game's own code uses these numbers. The ids
  in this document are **Rev 1's**. Rev 0 uses the same numbering. Europe and Japan renumber: section
  21 gives each build's id runs against Rev 1, and its fixed ids.
- **Routine names.** `FUN_800xxxxx` is a routine at that Rev 1 RAM address, named the way Ghidra
  names it.
- **Colour.** `RGBA5551` means a 16-bit word: red in bits 15–11, green in 10–6, blue in 5–1, alpha
  in bit 0. To expand a 5-bit channel to 8 bits, use `(v << 3) | (v >> 2)`, so that 31 maps to 255.
  Alpha is one bit: opaque or invisible.
- **Pseudo-structures** use C types: `u8/u16/u32` unsigned, `s8/s16/s32` signed, all big-endian.

---

## 2. The ROM image

| property | USA Rev 0 | USA Rev 1 | Europe (En,Fr) | Japan |
|---|---|---|---|---|
| size | 64 MiB | 64 MiB | 64 MiB | 64 MiB |
| internal name | `Resident Evil II` | `Resident Evil II` | `Resident Evil II` | `BioHazard II` |
| game code | `NREE` | `NREE` | `NREP` | `NB5J` |
| version byte (header `0x3F`) | `0x00` | `0x01` | `0x00` | `0x00` |
| CIC | 6102 | 6102 | 6102 | 6102 |
| entry point | `0x80000480` | `0x80000480` | `0x80000480` | `0x80000480` |
| header CRC1 | `0x2F493DD0` | `0xAA18B1A5` | `0x9B500E8E` | `0x7EAE2488` |

The game code is media `N`, a two-letter id (`RE`, or `B5` for *Biohazard*), and a region letter:
`E` North America, `P` Europe (PAL), `J` Japan. [Section 21.5](#215-identifying-a-build) says how
to tell the builds apart, edited ROMs included.

### 2.1 Byte orders

Dumps come in three byte orders. Detect them by the first word and normalise to big-endian before
doing anything else.

| first four bytes | order | usual extension |
|---|---|---|
| `80 37 12 40` | big-endian (native) | `.z64` |
| `37 80 40 12` | byte-swapped pairs | `.v64` |
| `40 12 37 80` | little-endian words | `.n64` |

### 2.2 Boot checksum

The standard N64 boot checksum sits at header `0x10` (CRC1) and `0x14` (CRC2). It covers ROM
`0x1000`–`0x101000` and uses the CIC 6102 seed `0xF8CA4DDC`; the algorithm is the one in Parasyte's
`n64crc.c`. **Recompute it after any change below `0x101000`.** That range includes the overlays and
the asset directory, so in practice recompute it after every edit.

### 2.3 Layout

| ROM range | contents |
|---|---|
| `0x0000000`–`0x0000040` | cartridge header |
| `0x0000040`–`0x0001000` | IPL3 boot code (CIC 6102) |
| `0x0001000`–`0x0014420` | **boot segment**: resident game code and data, uncompressed. Includes the overlay table at `0x12CD0` (Europe `0x12CB0`, Japan `0x12D40`; Japan's segment runs to `0x144B0`) |
| `0x0014420`–`0x00B624D` | code overlays 1–38 (zlib, see [section 3](#3-boot-segment-and-the-overlay-table)) |
| `0x00B624D`–`0x00C8624` | overlay entries 39–66, in a format not yet identified |
| `0x00C8624`–`0x3FD0DF6` | **asset region**: the directory, then 7,607 asset blobs (Europe starts at `0x0C606C`, Japan at `0x0C5616`) |
| `0x3FD0DF6`–`0x4000000` | zero fill (about 192 KB free) |

The ranges are Rev 1's; the other builds are laid out the same way with different boundaries.
Of the asset region, the pre-rendered background JPEGs happen to form one contiguous run
(`0x2BDEFB2`–`0x3AF17FE` in retail Rev 1). **Never locate data by these ranges.** Go through the
asset directory: any rebuilt ROM moves them.

---

## 3. Boot segment and the overlay table

### 3.1 Boot segment

IPL3 copies ROM `0x1000` onward to RAM `0x80000480`. So RAM `0x80000000` corresponds to ROM `0xB80`,
and the resident segment runs to ROM `0x14420` (RAM `0x800138A0`; in Japan it runs `0x90` further,
to ROM `0x144B0`). It contains `libultra`, stock zlib
(its error strings, such as `"incorrect data check"` and `"invalid window size"`, are in it), the
asset loader, and the overlay table.

Boot path: `entry` (`0x80000480`) → `FUN_80000520` → `__osInitialize_common` → `FUN_80000598`. That
last routine loads overlay 1, inflates it, clears its bss, and jumps to the main program at
`0x8004D344`.

### 3.2 Overlay table

The overlay table is at **RAM `0x80012150` / ROM `0x12CD0`** in both USA builds. `FUN_80001180(i)`
returns `0x80012150 + i * 16`. Europe's is at ROM `0x12CB0` and Japan's at ROM `0x12D40`, so find it
by its magic rather than assuming a position: it is 16-byte aligned between ROM `0x10000` and the
first overlay.

```
record 0:  char magic[16] = "OVERLAYTABLENUMC"
record i:  u32 cartAddress      // 0xB0000000 + ROM offset of the stored block
           u32 storedSize       // bytes in ROM, including the 2-byte zlib header
           u32 loadAddress      // RAM destination
           u32 endAddress       // loadAddress + decompressed size
```

- Records 1–66 are overlays.
- **Record 67 (`0x43`) is special.** Only its `cartAddress` means anything, and it points at the
  **asset directory** (`0xB00C8624` in Rev 1, `0xB00C606C` in Europe, `0xB00C5616` in Japan). Its
  other fields are `0xCDCDCDCD` filler.
- A reader that walks the table must stop at the first record whose `loadAddress` is outside
  `0x80000000`–`0x80800000`. The filler record's cart word still looks valid, so checking that alone
  is not enough.
- Records with a stored size of 0 are empty slots.

### 3.3 Overlay storage

Overlays 1–38 are stored exactly like compressed assets: **a complete zlib stream**, meaning the
2-byte header `68 DE`, then raw deflate, then a big-endian Adler-32 of the decompressed bytes. See
[section 4.1](#41-zlib-asset-kind-16-and-overlays-138). The table's `storedSize` counts the whole
stream, header and Adler-32 included. The blocks sit end to end, with at most a byte or two of
alignment between them.

Several overlays share a RAM slot and are swapped in and out at runtime:

| load address (Rev 1) | overlays |
|---|---|
| `0x80018A80` | 1: the main program, 1,172,240 bytes (ends `0x80136D90`) |
| `0x8015B030` | 3, 6 |
| `0x80161CF0` | 11–38 |
| `0x8016E880` | 7, and all of 39–66 |
| `0x8017B410` | 2, 4, 5, 8, 9, 10 |

**Overlay 1 holds nearly every table this document refers to**: the model, room, mask and prop
tables, and the inventory text. It stays resident. Europe's is 1,138,304 bytes at the same load
address. Japan's is 1,133,504 bytes and loads at `0x80018B10`, `0x90` higher (the table addresses in
section 21.3 are absolute, so this needs no further adjustment).

Entries 39–66 are exactly as large, decompressed, as their counterparts in the first bank, but they
are not deflate: every fourth byte is `0x00`. Their codec is not known
([section 23](#23-what-is-not-yet-understood)).

---

## 4. Compression codecs

The asset container knows four storage kinds (section 5). Animation clips add a fifth codec on top.

### 4.1 zlib (asset kind 16, and overlays 1–38)

```
u8  cmf = 0x68      // CM = 8 (deflate), CINFO = 6 -> 16 KB window
u8  flg = 0xDE      // valid FCHECK, no dictionary
... raw deflate (RFC 1951) ...
u32 adler32         // big-endian, over the decompressed bytes
```

- **The console checks the Adler-32.** A stream without a correct one is rejected at load time. The
  game then draws an uninitialised buffer, which shows up as a black screen or colour noise, not as
  an error message.
- **The window really is 16 KB, and the console enforces it.** The asset loader calls
  `inflateInit2_` with `windowBits = 14`, so a stream whose header declares a 32 KB window
  (`CINFO = 7`, the .NET and zlib default) is refused with "invalid window size". Any encoder must
  (a) write `68 DE` and (b) never emit a match distance above 16,384, even for data larger than
  16 KB. Every retail asset, including the 172 larger than 16 KB, obeys this.
- Kind 16 is used by 4,852 asset ids (4,726 distinct blobs), 8,167,529 bytes stored → 16,859,727
  decoded.

### 4.2 PackBits over bytes (asset kind 2)

Read a control byte `n`:

- `n == 0x00` — end of stream.
- `0x01 ≤ n ≤ 0x7F` — copy the next `n` bytes literally.
- `0x80 ≤ n ≤ 0xFF` — repeat the next single byte `0x100 − n` times, so 1 to 128 copies.

Used by 256 asset ids (187 blobs).

### 4.3 PackBits over 16-bit units (asset kind 4)

The same scheme with a **signed 16-bit big-endian** control word, over **big-endian halfwords**:

- `c == 0` — end of stream.
- `c > 0` — copy the next `c` halfwords literally.
- `c < 0` — repeat the next halfword `−c` times.

It pays off where data is dominated by long runs of one halfword, such as `FFFF` padding. Used by 10
asset ids (9 blobs).

Worked example, asset 6677, which decodes to 2,096 bytes:
`0001 BE1E | FFFE 0040 | 0003 <3 units> | FFFE 0000 | 0001 294B | FFF1 0001 | FC00 0000`.

### 4.4 The animation bitstream codec

This is a second compression layer inside the animation clip assets
([section 14.4](#144-clip-tables)), applied *after* the container's own codec has been undone. It is
ported from `FUN_80005438`; the reader is set up by `FUN_800053f4`.

**Bit reader.** Prime a 32-bit window with `window = (u16be[1] << 16) | u16be[0]` and set
`available = 32` and `position = 4` (bytes). To read `k` bits:

```
value     = window & ((1 << k) - 1)
window  >>= k
available -= k
if (available < 16) {
    window |= u16be_at(position) << available     // zero past the end
    position += 2
    available += 16
}
```

Several codes below *peek* at the low bits of `window` before deciding how much to read.

**Output.** One array of `u32` words. Both coders below write into the same array.

**Header.**

```
n = Read(8)
repeat n times:
    count  = Read(9)
    offset = Read(15)
    output.append(count | (offset << 16))       // clip table entry
seed = Read(12)
output.append(seed)                             // the FIRST FRAME WORD, not a preamble
maskCursor  = output.length - 1
accumulator = seed << 1
```

**Body loop.** Read a run length:

| peek (low bits of window) | action | run |
|---|---|---|
| bit 0 set | skip 1 | 1 |
| bit 1 set | skip 2 | 2 |
| bit 2 set | skip 3 | 3 |
| bit 3 set | `Read(12) >> 4` | that value |
| bit 4 set | `Read(16) >> 5` | that value |
| none of the above | skip 16 | **escape to the mask coder** |

If not escaping, read a delta:

| peek | action | delta |
|---|---|---|
| bit 0 | skip 1 | 2 |
| bit 1 | skip 2 | 1 |
| bit 2 | skip 3 | 0 |
| bit 3 | `Read(8) >> 4` | that value |
| bit 4 | `Read(14) >> 5` | that value |
| bit 5 | skip 6, then `~Read(2)` | (negative) |
| else | skip 7, then `Read(12) \| 0xFFFFF000` | (negative) |

Then:

```
accumulator &= ~1
repeat run times:
    accumulator += delta            // 32-bit wraparound
    output.append(accumulator >> 1)
```

**Mask coder** (entered on the escape). `index` starts at 0 and carries over between iterations.

```
loop:
    peek: bit 0 -> skip 1, repeat = 1
          bit 1 -> repeat = Read(10) >> 2
          else  -> skip 16, STOP (the whole stream is finished)
    peek: bit 0 -> index = Read(5)  >> 1
          bit 1 -> index = (Read(8)  >> 2) + 0x10
          bit 2 -> index = (Read(13) >> 3) + 0x50
          else  -> index unchanged        (a genuine "same slot" code)
    flags = window; skip 3
    mask = 0
    if (flags & 1) mask  = Read(4) << 12
    if (flags & 2) mask |= Read(8) << 16
    if (flags & 4) mask |= Read(8) << 24
    at = maskCursor + index
    repeat times: output[at] |= mask; at++     // extend output with zeros if needed
    maskCursor = at - 1
```

The delta coder supplies the low 12 bits of each frame word, and the mask coder ORs flag bits 12–31
into words that already exist. **Append delta words to the output as they are produced.** If you
buffer them and append after the mask pass, the masks land on zeros and every frame decodes as
pose 0, and nothing else about the output looks wrong.

**Validation.** Clean termination proves little, because the terminator is only a few bits long.
The real check is that the decoded clip table chains: `offset[i+1] == offset[i] + count[i] * 4`.

No encoder for this codec exists yet ([section 23](#23-what-is-not-yet-understood)).

---

## 5. The asset directory and container

### 5.1 Finding it

```
assetBase = overlayTable[0x43].cartAddress & 0x0FFFFFFF
    // ROM 0xC8624 in Rev 1, 0xC8534 in Rev 0, 0xC606C in Europe, 0xC5616 in Japan
```

The loader's own setup code (`FUN_80004954`) does exactly this.

### 5.2 Layout

```
at assetBase:
    u32  fileCount                 // 8,091 (Europe 8,591, Japan 8,177)
    u32  reserved
    char buildStamp[0x20]          // "Tue Sep 28 02:31:44 1999\n" (Rev 1), NUL/LF padded
at assetBase + 0x28:
    struct { u32 offset; u32 storedSize; } record[fileCount]
at assetBase + 0x28 + fileCount*8:   // == 0xFD00; the first record's offset equals this
    blobs...
```

- `offset` is **relative to `assetBase`**.
- `offset == 0xFFFFFFFF` marks an empty slot. There are 113 of them; 7,978 ids are present.
- Several ids may point at one blob: there are 7,607 distinct blobs for 7,978 ids, and one blob is
  shared by up to 55 ids. Always deduplicate by offset when extracting or rebuilding.

### 5.3 Blob and trailer

Each blob is followed by padding to an even offset and then an 8-byte trailer:

```
u8  data[storedSize]
u8  pad                            // only when storedSize is odd; arbitrary value (see 22)
u16 kind                           // storage codec, a bit flag
u16 zero
u32 size                           // Stored: == storedSize.  Compressed kinds: DECODED size
```

The next blob starts immediately after the trailer, so every blob starts at an even offset.

| `kind` | name | codec | asset ids |
|---|---|---|---|
| `0x0001` | Stored | verbatim | 2,860 |
| `0x0002` | Rle | PackBits over bytes (4.2) | 256 |
| `0x0004` | Rle16 | PackBits over halfwords (4.3) | 10 |
| `0x0010` | Deflate | zlib (4.1) | 4,852 |

Note that the trailer's size means *different things per kind*. That is why a purely structural walk
("find the trailer whose size matches") works across the stored backgrounds but fails on compressed
data.

### 5.4 How the game resolves an asset

`FUN_80004cfc(id)`:

```
rec   = directory[id]
size  = rec.storedSize; if (size & 1) size++
DMA 8 bytes from assetBase + rec.offset + size          // the trailer
dispatch through the 16-entry jump table at 0x80011910, index = kind - 1
```

The offset is read as a signed 32-bit value and only a negative one traps. There is no 64 MB mask.

`FUN_80004930(id)` just returns `assetBase + rec.offset`. The game uses it for the two banks too large
to load into RAM (1979, voice; 1983, sample data) and streams from them directly.

---

## 6. Asset map

Membership is best decided by content, as RE2 Studio does. These are the retail **Rev 1** ranges;
Rev 0 is the same. For Europe and Japan, translate them with the id runs in sections 21.2 and 21.3.
The main differences:

- Europe puts 224 French documents in front (ids 1–224), and its FMV are 2586–2857.
- Japan's documents are 168 picture pages at 2127–2294 (section 21.3), and its FMV are 2306–2577.
- Japan's two inventory font sheets are menu assets 5410 and 5411.

| asset ids | contents | section |
|---|---|---|
| 1177, 654 and others | pose bank chunks (assembled through index assets) | 14 |
| 1756+n, 2634+n, 2759+n, 2884+n, 3007+n, 3130+n, 3255+n, 3379+n, 3504+n | per-room data, n = flat room index 0–129 | 20 |
| 1931–1978 | small models (1–5 parts), not yet placed in any table | 23 |
| 1979 | voice bank (MORT), 8.5 MB, stored | 16 |
| 1980 | `SND_PROJ` sound project: groups and SFX tables | 15.4 |
| 1981 | `SND_POOL` sound pool: macros and layers | 15.4 |
| 1982 | `SND_SMPDIR` sample directory | 15 |
| 1983 | sample data, 9,022,912 bytes, stored | 15 |
| 1984–2126 | a sectioned model container whose geometry is not decoded | 23 |
| 2127–2350 | readable documents (ASCII) | 18 |
| 2362–2478, 2480–2633 | FMV, 271 MPEG-1 streams | 17 |
| 4057–5283 | backgrounds, **background index N = asset 4057 + N** | 7 |
| 5315–5319 | staff-roll text (1-bit rows) | 10 |
| 5320–5340, 5442+ … | menu screens (141 assets) | 10 |
| 5334 | 14 extra inventory icons in one asset | 11 |
| 5336–5441 | inventory icons, one per item id | 11 |
| ~5590–5921 | character and item meshes, animation index/clip assets | 12–14 |
| 5922–6975 | textures (`0xBE1E`) | 9 |
| 6976–7779 | foreground masks | 8 |
| 7875–8083 | scenery prop meshes (mostly one part) | 12 |

In all, 355 assets parse as meshes and 1,054 as textures. One of the textures is stored with the
kind-2 codec, which is why a count by id range comes up one short.

---

## 7. Backgrounds

The pre-rendered room backgrounds are **plain baseline JFIF JPEGs**, stored with kind 1 (verbatim).

- **1,227 images** (Japan the same, Europe 1,230). Most are 320×224; five are 320×240. All are YCbCr
  4:2:0.
- The game decodes them on the CPU with **IJG libjpeg v5** (its string table is in overlay 1). It
  supports **baseline sequential only**: a progressive, arithmetic-coded or 12-bit replacement will
  not display.
- Each image carries its own optimised Huffman tables, and there are about 90 distinct quantisation
  tables across the set. The originals sit at roughly quality 85.
- Find them through the directory: a Stored blob that parses as a complete JFIF (a marker chain from
  `FFD8` through SOS to `FFD9`). Some blobs are shared by several ids, so deduplicate by offset.
  Background *index* N is the N-th such image in ROM order, and in retail it is **asset 4057 + N**.
- Replacements must keep the original dimensions; the room code draws a fixed frame.

**Five images are stored with Cb and Cr swapped** (indices 1222–1226, the ending and "play another
scenario" screens). Decoded literally they look cold and blue. Nothing in their headers
distinguishes them from the others. The console does **not** correct this, so they really are
displayed blue on hardware. An editor should show and write them exactly as stored, with no swap in
either direction.

Which background each camera uses comes from the room table ([section 20.1](#201-room-table-camera--background)).

---

## 8. Foreground masks

Parts of a background that must draw *in front of* the player — a table edge, a doorframe — are cut
out as depth-tagged sprites. The decoder is `FUN_800632d8`.

### 8.1 File layout

```
u16 width        = 320        // the background's dimensions
u16 height       = 224
u16 pieceCount
piece[pieceCount]             // variable length; see below
u16 palette[256]              // RGBA5551; present in retail masks, used only by "own pixel" pieces
u8  trailing[]                // 140 of the 804 retail masks carry extra bytes here; meaning unknown
```

Each piece:

```
u16 flags                     // bit 0x8000 = carries its own pixels; other bits unknown, keep them
u8  xLow
u8  yLow
u16 packed                    // bits 15-14 = x bits 9-8, bit 13 = y bit 8, bits 12-0 = depth
u8  width
u8  height
... pixel data ...
[u8 pad]                      // if the running offset is odd, one byte pads to even
```

```
x     = xLow | ((packed & 0xC000) >> 6)
y     = yLow | ((packed & 0x2000) >> 5)
depth = packed & 0x1FFF
```

**Pixel data:**

- **Own-pixel piece** (flag `0x8000` set): `width × height` bytes of palette indices, all of them
  drawn.
- **Coverage piece** (the usual kind): run-length bytes, row by row. Each byte covers
  `length = b & 0x7F` pixels (never 0) of the current row. Bit `0x80` set means the run is
  **skipped** (transparent); clear means **covered**. A row ends exactly when the runs reach
  `width`. Covered pixels take their colour from the **background itself** at the same screen
  position, which is why a foreground object looks like part of the picture.

Because coverage data has variable length, **pieces cannot be walked at a fixed stride**; decode each
one to find the next. The pad byte is uninitialised memory in retail (usually `0xCD`). Preserve it,
along with the flag word and the trailing bytes, if you want a byte-identical rewrite. Zero-height
pieces exist in retail and are legal.

For own-pixel pieces the game converts the 13-bit depth to a Z value with a perspective formula;
coverage pieces use it as stored.

### 8.2 Which mask each camera uses

A three-level table in overlay 1, the same shape as the room table:

```
maskAssetId = *(u16*)( *(u32*)( *(u32*)(0x801122E4 + stage*4) + room*4 ) + camera*2 )
```

`0xFFFF` (or 0) means the camera has no mask. Room counts are not stored anywhere: a room's camera
list runs to the next list in memory. Retail has 1,308 camera slots, 854 of them with a mask, using
804 distinct mask assets. The decoded mask's pointer ends up at camera record `+0x1C`
([section 20.2](#202-per-room-data-assets)).

---

## 9. Textures

The textures used by 3D models. There are 1,054, found by the magic `0xBE1E`; in retail they are ids
5922–6975.

```
u16 magic = 0xBE1E
u16 width                       // @2
u16 heightA                     // @4  - the real height for most textures
u16 heightB                     // @6  - the real height for the rest; meaning otherwise unknown
u16 format                      // @8  - 1, 2, 5, 6, 7 or 8
u16 paletteCount                // @10 - 0, 16 or 256
u16 reserved[2]                 // @12
u16 palette[paletteCount]       // @16 - RGBA5551, BEFORE the pixels
u8  pixels[]                    // 4 bpp if paletteCount == 16 (high nibble first), else 8 bpp
```

- **Take the height from the data length:** `height = pixelCount / width`, where `pixelCount` is
  `(fileLength − 16 − paletteCount*2)`, times 2 for 4 bpp. The two header fields disagree about which
  one holds the height, so reading either gives the wrong answer for some textures. When writing,
  copy both from the original.
- **The palette comes first.** Both orders give the same file length; the tell is that the bytes
  right after the header form smooth RGBA5551 colour ramps.
- `paletteCount == 0` (formats 5 and 6): each pixel byte is an 8-bit intensity with no palette.

**How the renderer uses the format** (`FUN_800856f0`). The TLUT is uploaded verbatim as
`G_TT_RGBA16`.

| format | texel type | draw pass |
|---|---|---|
| 1 | CI4, 16-entry TLUT | opaque pass |
| 2 | CI8, 256-entry TLUT | opaque pass |
| 5 | I8 | translucent pass |
| 6 | IA (8-bit) | translucent pass |
| 7 | CI4 | translucent pass |
| 8 | CI8 | translucent pass |

The opaque pass (format < 5) uses render mode `0x00552230` with alpha compare off, so **palette
alpha is ignored for formats 1 and 2**. Those palettes never contain an alpha-0 entry. The
translucent pass (format > 4, render mode `0x00404A70`, `FORCE_BL`, `ZMODE_XLU`) really blends;
formats 7 and 8 keep a transparent colour at palette index 0 (`0x0000`).

**UVs clamp in game; they do not wrap.** Out-of-range texture coordinates repeat the edge pixels.
This was confirmed on real hardware / an emulator, not just inferred.

---

## 10. Menu screens

The inventory, status, map and file-viewer screens, the title logo and the menu fonts use a
container with **no magic number**. It comes in two kinds:

```
u32 kind            // 1 = 8-bit indices, 0 = 4-bit indices
u32 width
u32 height
u32 colours         // 256 for kind 1; 16 for kind 0 (one Japanese screen has 32)
u32 paletteCount    // 1, or 4 on the status screens; up to 38 on kind-0 sheets
u8  indices[...]    // kind 1: width*height bytes; kind 0: width*height/2, high nibble first
u16 palette[paletteCount][colours]      // RGBA5551, AFTER the pixels
```

Recognise one by an exact size match: `20 + pixelBytes + paletteCount*colours*2 == length`, with
`kind` 0 or 1 and a plausible width and height (8–1,024).

| | kind 1 (8-bit) | kind 0 (4-bit) |
|---|---|---|
| USA Rev 1 | 141 | 56 |
| Europe | 149 | 81 |
| Japan | 141 | 66 |

RE2 Studio's Menus tab edits kind 1. The kind-0 sheets are mostly fonts and small UI strips. They
include Japan's inventory font sheets, assets 5410 (kana and symbols) and 5411 (kanji), whose layout
section 21.3 describes.

- **A 4-palette screen does not use one palette for the whole image.** Different regions are drawn
  through different palettes over the one index map. For example, the character portraits read
  correctly under palette 2 and the panel behind them under palette 0. There is no single "correct"
  palette for such a screen.
- These are atlases. Assets **5328** (Leon scenario) and **5329** (Claire scenario) are the 256×256
  status screens. Their bottom rows hold three portraits each (Leon/Ada/Hunk and Claire/Sherry/Hunk).
  `FUN_8008b130` loads one of them, and quad tables at `0x80131190` (13 entries) and `0x801311B8` (10)
  give `u8 u, v, w, h` per element. `FUN_80096794` patches the portrait slot's u/v per character.
- Asset **5320** holds the fixed menu words that are drawn as pictures rather than text: CANCEL,
  OK/ATTACK, RUN, STATUS, NO USE. It is also one of the two assets that differ between Rev 0 and
  Rev 1 (section 21).

### Staff roll (5315–5319)

The credits are not a menu image. `FUN_80171540` (overlay 7) runs a fixed 3,752-frame loop. Each
frame it scrolls the framebuffer up one row and draws one new 320-pixel row. The chunk table at
`0x80171CE4` lists nine records `{u32 assetId, u32 frameCount, u32 kind}`:

- kind 0 — 40 bytes (320 1-bit pixels) of text per row, one row per frame. Asset 5315 is
  74,120 bytes = 1,853 rows, which matches its frame count exactly.
- kind 1 — a picture chunk.
- kind 2 — blank rows.

The frame-trigger table at `0x80171D50` holds `{frame, holdFrames}` pairs. RE2 Studio does not edit
the staff roll.

---

## 11. Inventory icons

The small item pictures on the inventory screen.

- **Assets 5336–5441: 106 icons, one per asset.** Each is exactly 1,200 bytes: a **headerless 40×30
  image, one byte per pixel** (palette indices), row-major.
- **Icon n depicts item id n.** Icon 0 is blank ("no item"), 1 is the knife, 38–40 are the
  green/red/blue herbs, 41–46 the mixed herbs and 47 the lighter. This matches the item-name table
  ([section 19](#19-inventory-text-item-names-and-examine-messages)).
- **Asset 5334** is 16,800 bytes: **14 more icons** in the same format, back to back (alternate gun,
  herb and ribbon pictures). It is loaded whole by `addiu a0, zero, 5334; jal 0x80004CFC` at
  `0x8008E774`.
- **No palette is stored with the icons.** They are drawn through **palette 1 of menu screen 5329**,
  the inventory screen. This was established **visually**: it is the only nearby palette that gives
  the navy background, the white spray bottle with its green label and the three herb colours. The
  item-id → asset arithmetic was not found in code either; the mapping rests on the icons matching
  the item names.
- Because the screen shares that palette, a new icon has to be matched into it. Changing the palette
  recolours the inventory screen too. The palette has duplicate colours, so an importer that wants a
  byte-identical round trip should keep the existing index wherever the colour is unchanged.
- Draw them opaque. The palette's alpha bit belongs to the screen, and applying it here punches
  holes the game does not show.
- **Other builds.** The icons are identical everywhere, only renumbered:

  | | USA | Europe | Japan |
  |---|---|---|---|
  | icons | 5336–5441 | 5811–5916 | 5422–5527 |
  | extra-icon bundle | 5334 | 5809 | 5414 |
  | palette screen | 5329 | 5802 | 5408 |

---

## 12. 3D models (meshes)

Characters, items and scenery props all share one mesh format. The geometry is ordinary **F3DEX2**
microcode data. There are 355 mesh assets in retail (101,593 vertices, 83,272 triangles).

### 12.1 Header (0x18 bytes)

```
u16 version = 0x0141
u16 relocated              // 0 in ROM; set to 1 by the game after pointer fix-up (FUN_800824b8)
u32 partCount
u32 partTableOffset
u32 secondaryOffset        // 0 in all retail meshes
u32 pointerArrayOffset     // 0 in all retail meshes
u32 textureCount           // == the model's pair-table record count (section 13.3)
```

All offsets are from the start of the asset. The two RGBA words that often follow at `0x18` are
**not** header; they are the first sub-mesh's material block.

### 12.2 Part table

At `partTableOffset` sit `partCount` records of **16 bytes**, and the table runs **exactly to the end
of the file** (`partTableOffset + partCount*16 == length`). That identity is a good check.

```
u32 subMeshCount
u32 geometryOffset         // primary sub-mesh list
u32 secondaryOffset        // a second list of the same length, or 0
u32 reserved
```

- Parts map **one to one onto skeleton joints**: part *j* is attached to joint *j*
  (`FUN_80088f1c`). A model may have more parts than joints (for example Ada's parts 15–16, a
  handgun); those extras are not animated.
- The secondary list has the same `subMeshCount`; 36 models use it, for 116 sub-meshes in total.
  `FUN_80031b80` shows it feeds a vertex-blend buffer.
- No retail model has an empty part. An imported model with one crashed the game at load, so treat
  "every part has geometry" as a requirement.

### 12.3 Sub-mesh records (16 bytes each)

```
u32 vertexOffset
u32 displayListOffset      // normally vertexOffset + vertexCount*16
u32 materialOffset         // normally vertexOffset - 0x10; ~7% point back at a shared block
u32 vertexCount            // LOW 16 BITS ONLY - the game writes scratch into the high half
```

### 12.4 Material block (16 bytes)

```
u32 colour0                // RGBA8888; retail values like 0xB2B2B2FF, 0x7F7F7FFF
u32 colour1
u32 textureIndex           // index into the model's texture list; 0xFFFFFFFF = untextured
u32 reserved
```

`0xFFFFFFFF` is the game's own sentinel. `FUN_80087868` writes it for any index outside the model's
list, and 40 retail sub-meshes use it. What the two colours are used for has not been traced.

### 12.5 Vertices (F3DEX2 `Vtx_t`, 16 bytes)

```
s16 x, y, z
u16 flag                   // always 0
s16 s, t                   // texture coordinates, see below
u8  r, g, b, a             // lit meshes: r,g,b = signed normal (s8 / 127); a = 255
```

- **Positions** are in model units, with **+Y pointing down** (the head is at negative Y). A standing
  human character is about 1,700–2,850 units tall.
- **UVs are S10.5 over a fixed 0..512 range, not texel coordinates:** `u = s / 16384`,
  `v = t / 16384`. Retail values all lie in `[0, 16383]` whatever the texture's size. The signed
  16-bit field can store roughly −2.0 to +2.0, but in game anything outside 0..1 smears the edge
  texels (section 9).

### 12.6 Display lists

Each sub-mesh's list uses only four commands:

| opcode | command | encoding |
|---|---|---|
| `0x01` | G_VTX | `w0 = 01 nn n0 aa`: count `n = (w0 >> 12) & 0xFF`, `(v0 + n) << 1` in the low 12 bits. `w1 = 0x02000000 + byteOffset` |
| `0x05` | G_TRI1 | `w0` bytes 1–3 = three buffer slots × 2 |
| `0x06` | G_TRI2 | `w0` bytes 1–3 and `w1` bytes 1–3 = two triangles |
| `0xDF` | G_ENDDL | end |

- G_VTX addresses are **segment 2, rebased to the sub-mesh's own vertex block**, so `byteOffset / 16`
  is an index into that block and no segment table is needed.
- **Triangle indices address the 64-slot vertex buffer, not the vertex block.** Divide each index
  byte by 2 to get the slot, then look up what that slot holds. Small sub-meshes load everything at
  `v0 = 0`, and there the two coincide. But 1,001 sub-meshes hold more than 32 vertices (the largest
  holds 855) and issue several loads at varying `v0` to keep earlier vertices resident. For example,
  one 305-vertex sub-mesh loads 64, 63, 62, 62 and 54 vertices at `v0` = 0, 1, 0, 2 and 10. Emulate
  the buffer:

```
slots[64] = { -1 }
G_VTX:  dest = ((w0 & 0xFFF) >> 1) - n
        for k in 0..n-1: slots[dest + k] = (w1 & 0xFFFFFF) / 16 + k
G_TRI:  vertex = slots[indexByte / 2]
```

- The buffer has **64** slots: the largest single G_VTX in the ROM loads exactly 64.
- Retail lists hold **no** texture or render-mode commands. All of that state comes from the
  material block and the renderer (section 9).
- Retail contains degenerate triangles (two corners at the same position); keep them if you want a
  faithful round trip.

---

## 13. Model lookup tables

Nothing in a mesh says which textures or animations belong to it. Tables in overlay 1 do.

### 13.1 Entity tables (characters)

Four variants, selected by scenario: `0x801287B0`, `0x80128A10`, `0x80128C70`, `0x80128ED0`. Each
record is 8 bytes:

```
+0 u16 ?
+2 u16 ?
+4 u16 pairIndex           // into the pair table (13.3); 0xFFFF = unused
+6 u16 assetBase           // u16 index into the character asset table (13.2); 0xFFFF = unused
```

The character loader is `FUN_80031c14`.

Tables 0–2 are read to 128 records, running on into the table after them as the game reads them.
**Table 3 ends at 46 records** (`0x170` bytes): after it comes a table of consecutive asset ids,
whose halfwords would otherwise read as characters with nonsense meshes. This holds in every build:
Rev 1's table 3 would otherwise gain phantom entries 119–121, and Japan's 66–67.

### 13.2 Character asset table (`0x80126C80`)

Eight `u16` asset ids per character, starting at `table + assetBase*2`:

| slot | contents |
|---|---|
| 0 | unused |
| 1, 3, 5 | animation **clip** assets (bitstream-coded, 14.4) |
| 2, 4, 6 | pose-bank **index** assets (14.1) |
| 7 | **mesh** |

So each character has up to three (clip, pose bank) pairs. `0xFFFF` = absent. Character 0's mesh is
asset 5599.

### 13.3 Pair table (`0x801275C0`): texture sets

Packed variable-length records, back to back. A `pairIndex` is an index in **u16 units** from the
table's start, not a record number.

```
u16 count
u16 kind                   // 1, or 2 = two texture sets per slot
u16 ids[count]             // texture asset ids, in the order sub-mesh textureIndex uses
if (kind == 2) u16 alternateIds[count]
```

The loader `FUN_800874d4` loads `count × kind` textures. The record's `count` equals the mesh
header's `textureCount` for nearly every model; that agreement, reached through two independent
paths, is what confirms the layout.

**Some texture sets are shared.** For example, pair 0 is used by both Leon (mesh 5776) and mesh 5599,
and pair 261 by meshes 5766 and 5831. Editing a texture in a shared set changes every model that uses
it.

### 13.4 Item model table (`0x801273B0`)

It fills the gap between the character asset table and the pair table exactly: 66 records of 8
bytes.

```
u16 animation[2]           // (clip asset, pose index asset), 0xFFFF if none
u16 meshAssetId
u16 pairIndex
```

- Slots 0–14 are player-body models (Leon and Claire costumes and states, including 5832–5839, which
  appear only here). Slots **15 onward are the pick-up items**.
- Several slots share one mesh, so the slot number, not the mesh, is the identity. Unused slots point
  at placeholder mesh 5840.
- Most item meshes sit at every third id from 5843 to 5921. Each item uses three consecutive ids: two
  small stored assets, then the mesh.

### 13.5 Scenery props (`0x8012BA84`)

```
root  = *(u32*)(0x8012BA84 + variant*4)         // two variants
stage = *(u32*)(root  + stageIndex*4)
list  = *(u32*)(stage + roomIndex*4)
list:   u8 ?; u8 count; struct { u16 meshAssetId; u16 pairIndex; } entry[count]
```

- An entry `≥ 0xFFF0` is empty.
- A fixed list at `0x8012BA8C` (count 9) is loaded for every room.
- The room loader is `FUN_800635b0`. The second field is a **pair index**, not a texture id.
- No array stores its length. Walk defensively: accept a list only if every mesh id is a real mesh
  and every pair index resolves.

---

## 14. Skeletons and animation

Models are **rigid-part hierarchies**, with no skinning: each part is attached to one joint. A
character animation is a sequence of **poses**, each giving a root translation and one Euler rotation
per joint.

Several structures below store data with the bytes of each 32-bit word reversed (the game reads them
with `^1` on halfword indices and `^3` on byte indices). That is the game's own convention, not a
quirk of this document.

### 14.1 Pose-bank index asset → assembled bank

The asset in slots 2/4/6 is an *index*. `FUN_8000521c` builds the real bank from it:

```
index asset:
    u16 h0, h1, h2, h3         // become header words 0 and 1
    u16 entryCount
    u16 entry[entryCount]      // assetId = e & 0x0FFF; repeat = (e >> 12) + 1

assembled buffer:
    bytes 0..3 = h1, h0        // each halfword pair swapped
    bytes 4..7 = h3, h2
    for each entry:
        if assetId == 0: append repeat * bytesPerPose zero bytes
        else:            append the decoded asset, repeat times
```

`bytesPerPose` is read from offset 4 of the assembled buffer, which is `h3` of the index. For
example, character 0's index asset 5594 assembles assets 1177 (168 bytes) and 654 (18,720 bytes,
= 234 poses of 80 bytes).

### 14.2 Assembled pose bank

```
u16 poseDataOffset                  // @0
u16 hierarchyOffset                 // @2, use (value & 0xFFFC)
u16 bytesPerPose                    // @4
u16 partCount                       // @6 (joints)
s16 rest[partCount*3]               // @8: halfword h is at byte 8 + (h ^ 1)*2
u32 hierarchy[partCount]            // @hierarchyOffset: childCount | (childListOffset << 16)
u8  childLists[]                    // child c of joint j: byte (hierarchyOffset + childListOffset + c) ^ 3
... poses at poseDataOffset, bytesPerPose each
```

- `rest[j*3 .. j*3+2]` is joint *j*'s **offset from its parent** (x, y, z) in model units. This *is*
  the rest pose: every joint unrotated. There is no separate reference pose.
- The root is the joint nobody lists as a child; it is 0 in all retail data.
- For example, character 0's 15-joint rig: pelvis at (0, −2067, 0), with torso, legs, head and arms
  below it. It is symmetric in Z, and +Y points down.

### 14.3 Pose encoding

```
at = poseDataOffset + poseIndex * bytesPerPose
root translation: three s16 at halfword indices 0,1,2 with ^1  (x = bytes 2-3, y = 0-1, z = 6-7)
                  the root block is 12 bytes in total
angles:           from at + 12, a bitstream of 12-bit fields, three per joint (x, y, z):
                  read BIG-ENDIAN u32 words and take fields from the LOW end (LSB-first)
```

- `bytesPerPose = ceil((12 + partCount * 4.5) / 4) * 4`: 80 bytes for a 15-joint rig.
- An angle is 12 bits, **4,096 units per full turn**. Values wrap, so signedness does not matter.
- Reading the angle words as little-endian gives poses that still hang together at the joints but
  are contorted. It is a deceptive failure.
- **Rotation order: apply X, then Y, then Z** (column-vector `R = Rz · Ry · Rx`). This was determined
  empirically: only XYZ gives an upright figure.
- Joint world transform = `parent × translate(rest[j]) × R(angles[j])`.
- The applier is `FUN_80089dc8`. It interpolates between the previous and current pose, and skips
  rebuilding a joint's rotation when bit `0x200` of the runtime joint flags is set (gameplay code
  sets that bit; no asset does).
- RE2 Studio reads and writes the root translation but does not apply it when displaying.

### 14.4 Clip tables

The odd slots (1/3/5) hold a clip asset. Undo the container codec first, then decode with the
bitstream codec ([section 4.4](#44-the-animation-bitstream-codec)). The resulting `u32` array starts
with the clip table:

```
word  = table[clip]
count = word & 0xFFFF             // frames
off   = word >> 16                // BYTE offset of the frame list within the decoded array
frame f of the clip = array[off/4 + f]
poseIndex = frameWord & 0x0FFF    // bits 12-31 are renderer flags
```

`FUN_80089d54` does this lookup. Poses are shared freely: character 0 has 8 clips (65, 44, 54, 54,
60, 41, 55 and 38 frames) using 234 poses.

**Consequence for editing:** changing how a motion *looks* means rewriting poses, which is easy.
Changing a clip's *timing or length* means re-encoding the bitstream, and no encoder exists yet. A
pose referenced by two frames is one piece of storage, so conflicting edits to it cannot both be
kept.

---

## 15. Sound effects and music

Audio initialisation (`FUN_800759d8`) names the sound assets through debug strings.

| asset | name | contents |
|---|---|---|
| 1979 | — | **voice bank**, see [section 16](#16-voice-dialogue-mort) (despite where it sits in this list) |
| 1980 | `SND_PROJ` | sound project, ~102 KB decoded: groups and their SFX tables (15.4) |
| 1981 | `SND_POOL` | sound pool, ~167 KB: macros and layers (15.4) |
| 1982 | `SND_SMPDIR` | sample directory |
| 1983 | — | sample data, 9,022,912 bytes, stored verbatim |

In Europe these are assets 2203 (voice) and 2204–2207; Japan keeps Rev 1's 1979–1983. The sample
bank is byte-identical in all four releases, so every sample keeps its number everywhere.

The mixer runs at 22,050 Hz. It identifies itself as "N64 RSP mixer V1.1" (Angel Studios), and
sample decoding runs on the RSP, so the codec below was recovered from the data, not from MIPS code.

### 15.1 Sample directory (1982)

1,192 records of **28 bytes**, followed by a **`0xFFFFFFFF` terminator** (the asset is `28n + 4`
bytes):

```
u32 index << 16
u32 byteOffset                    // into asset 1983
u32 0
u32 (0x3C00 << 16) | sampleRate   // retail rates run 9,800 - 38,000 Hz (16,000 is the most common)
u32 (0x03 << 24) | declaredLength // samples
u32 loopStart
u32 loopEnd                       // looping if loopEnd > loopStart (123 samples)
```

A sample's stored size is the gap to the next record's offset; the last one runs to the end of 1983.
The records tile the blob exactly. Every stored size is `256 + 40k`, and offsets are 8-byte aligned.

### 15.2 ADPCM sample format

```
codebook: 256 bytes = 16 rows x 8 s16 (big-endian)
    predictor p (0..7): a2 = s16 at p*32,  a1 = s16 at p*32 + 16      // Q11
frames: 40 bytes each, 64 samples
    bytes 0-7    four s16: s0, s1 (run A seed), s2, s3 (run B seed)
    byte  8      run A header: high nibble = predictor, low nibble = S (0..12)
    bytes 9-23   30 nibbles, high nibble first
    byte  24     run B header
    bytes 25-39  30 nibbles
```

Each run decodes to 32 samples:

```
prev2 = seed0; prev1 = seed1; output prev2, prev1
for each 4-bit nibble n (sign-extend: n > 7 -> n - 16):
    shift = 12 - S                       // the stored shift is INVERTED
    delta = shift >= 0 ? n << shift : n >> -shift
    y = clamp16((a1*prev1 + a2*prev2 + (delta << 11)) >> 11)
    output y; prev2 = prev1; prev1 = y
```

Two runs give 64 samples per frame. Decode everything, then trim to `declaredLength`.

**Every sample stores a tail past its declared end:** exactly `ceil((declaredLength + 72) / 64)`
frames, so 72–135 samples of slack. In retail the tail is simply more of the recording. **The game
depends on it.** A bank whose replaced samples stopped at the next frame boundary (slack as low
as 6) still played every sound effect, but **every line of voice dialogue went silent**. Padding
those samples to this rule, and changing nothing else, brought the voices back. An all-zero frame
decodes to exact silence, so an existing sample can be padded without re-encoding it.

The failure is easy to misdiagnose, because nothing in the data looks broken: the voice bank
(asset 1979) is untouched, every sample decodes, and the directory is well formed. These were tested
and are **not** the cause:

- moving the voice bank: retail with the bank shifted by 8 or 16 bytes plays its voices;
- recompressing the sample directory (1982): the streams decode correctly within the 16 KB window;
- relocating or compacting the asset region.

To check a bank, compare every sample's stored frames with its declared length:
`(storedSize − 256) / 40 × 64 − declaredLength` must lie in 72–135. Retail passes for all 1,192
samples. Stored sizes stay `256 + 40k` and offsets stay 8-byte aligned whatever the padding, so
those checks alone do not catch a missing tail.

Two traps:

- **The predictor is the high nibble** and the scale the low one. That is the opposite of libultra
  VADPCM.
- An inverted shift sign still produces audio, only quiet and choppy, so a wrong implementation does
  not sound obviously broken.

Because every run restarts from two exact stored samples, errors cannot propagate more than 32
samples. An encoder can choose predictor and shift for each run independently, by trying all 8 × 13
combinations.

### 15.3 Rebuilding the bank

Any sample may change length if you rebuild both 1982 and 1983 together: relay the samples end to
end, rewrite each record's offset, and keep the three constant fields and the terminator. Imported
audio should be resampled to the slot's original rate; rates outside the retail range are untested
on hardware.

Encode each replacement with the tail described in section 15.2.

Because those two assets hold every sample, each replacement must start from the bank as it was
last written. A tool that rebuilds from an older copy (the cart's, or a cached one) silently undoes
the replacements made in between, and only the latest survives.

### 15.4 Sound project and pool (1980, 1981)

These follow the layout of Factor 5's MusyX: sound effects are grouped, and each effect points at a
macro (a short program) or a layer (several macros at once), whose StartSample commands name
samples in the directory above. Only the parts needed to get from an effect to its samples have
been decoded.

**Project (1980)** is a chain of groups:

```
u32 relativeEnd        // bytes to the next group; 0 or 0xFFFFFFFF ends the chain
u16 groupId
u16 type               // 1 = sound-effect group
...
```

A sound-effect group holds an SFX table: `u16 count`, `u16 0`, then `count` records of 12 bytes
whose first field is the effect id (`u16`, consecutive through the table) and whose second is the
object (`u16`). The table's position inside the group was found by that shape, not from a header
field.

An object with **bit 15 set is a layer**; otherwise it is a macro id.

**Pool (1981)** starts with section offsets: word 0 is where the macros start, word 1 where they end,
and word 3 where the layers start.

- A **macro** is `u32 size`, `u16 id`, two more bytes, then 8-byte commands. A command with opcode
  `0x10` in byte 3 is **StartSample**, with the sample id (the number used throughout section 15) in
  bytes 1–2.
- A **layer** is `u32 size`, `u16 id`, and from `+12` a list of 12-byte entries, each starting with
  a macro id; `0xFFFF` ends the list.

### 15.5 Triggering sound effects

Game code requests a sound with `FUN_80077adc(bank << 24 | index << 16 | ...)`. The request is served
by `FUN_8007849c`, which looks the index up in the bank's list of effect ids for the current slot
and starts that effect. The bank decides where the list comes from:

| bank | list | used for |
|---|---|---|
| 0 | per stage | stage-wide sounds |
| 1 | per player model (assets 1595–1612, groups 132–147) | sounds tied to the player's animation frames; samples roughly 844–913 |
| 2 | per room | footsteps (15.6) and other room sounds |
| 3 | per enemy | enemy animation sounds; animation frame bit 27 triggers one, bits 28–31 give the index |

For **bank 2**, the room's effect-id list is the `u16` array at `*(0x80119754[stage])[room]`, and
its MusyX group is `*(0x80119774[stage])[room]` (a `u16`). Asset 1756 + *n* (section 20.2) is
also per room: in 125 of the 130 rooms it is 192 bytes, 48 four-byte records with `0xFFFFFFFF` for
unused ones. Its fields have not been decoded.

### 15.6 Footsteps

A footstep is a flag on an animation frame: in the frame words pointed to by the entity at `+0x214`,
**bit 14** (`0x4000`) requests a step and bit 13 says which foot. The player code then calls
`FUN_80077f30(offset, 4 or 7, entity)`. Of its 22 call sites, 11 pass offset 0 (walking) and 8 pass
1 (running); the other three were not resolved. The per-room lists also define `code + 2`, a third
variant.

`FUN_80077f30` picks the sound from the floor under the entity:

1. `FUN_80074e84(x, z, level)` finds the **surface code** from the room's floor zones (asset
   3007 + *n*, below). With no zone underfoot it returns **29**.
2. Standing in water (entity `+0x1A8`) forces code **26**.
3. The sound index is `code + offset`, played from **bank 2**. Because bank 2 is per room, the same
   surface can sound different in different rooms.

**Floor zones (asset 3007 + *n*):**

```
u16 count
count x 12 bytes:
    +0  8 bytes    rectangle, tested against (x, z) by FUN_80083e14
    +8  u8         ?
    +9  u8         surface code: 23, 26 or 29 in the retail game
    +10 u16        bit 7 = zone disabled; low 7 bits = floor level it applies to
```

The zones are searched from last to first, and the first match wins. Only three codes occur, so a
room has at most three surfaces, each with walk, run and third-variant sounds at `code + 0..2`.

In the retail rooms, the default surface (29) walks on sample 431 in most rooms and runs on 430 or
1114, with 432 as the third variant. 84 distinct samples are used as footsteps across the 130 rooms.

---

## 16. Voice dialogue (MORT)

Cutscene and event speech lives in **asset 1979**, a separate bank from the sound effects. It holds
588 clips, about 53 minutes in all. The game streams it from the ROM rather than loading it.

Europe's bank is asset 2203 and Japan's is 1979. Those two banks are byte-identical to each other,
8,596,860 bytes holding **589** clips: Rev 1's 588 with one more inserted at index 32, so clip *i*
after it is Rev 1's *i* − 1. The format is the same everywhere, and so is the codec. The
decoder entry point moves with each build: `0x800B53F4` in Rev 1, `0x800B5394` in Rev 0, `0x800B2664`
in Europe and `0x800B2084` in Japan.

### 16.1 Bank

```
u32 count                          // 588
u32 entry[count]                   // (rateFlag << 24) | offset; offset from the bank start
... clips ...                      // entry 0's offset is 0x934 == 4 + 588*4
```

The player routine, `FUN_800b3704`, sets the rate from the flag: 0 → 8,000 Hz, anything else →
16,000 Hz. Retail has 23 clips at 8 kHz and 565 at 16 kHz. A clip runs to the next entry's offset.

### 16.2 Clip

```
char magic[4] = "MORT"             // never checked by the code
u16  blockCount                    // 160 samples per block
u16  sampleRate                    // agrees with the rate flag
u32  sizeInWords                   // whole clip / 4, header included
u32  (first bitstream word)        // decoding starts at bit 0x60, i.e. byte 12
... bitstream ...
```

Duration = `blockCount × 160 / sampleRate`.

### 16.3 Bitstream

Bits are read **LSB-first within big-endian 32-bit words**: bit position `p` is bit `p & 31` of the
big-endian word at byte `(p >> 5) × 4`. Reading starts at `p = 0x60`. Past the end, bits read as 0.

The stream is a series of runs:

```
selector = Read(1)
if selector == 1:  silent = Read(4) + 1      // that many silent blocks (up to 16)
else:              normal = Read(7) + 1      // that many normal blocks follow (up to 128)
```

Stop once `blockCount` blocks have been produced. A **silent block** outputs 160 zeros and leaves the
decoder state untouched. A **normal block** is exactly **260 bits**:

```
scale[8]                   6,6,5,5,4,4,3,3 bits     (reflection coefficients)
4 subframes, each:
    lag                    7 bits
    pitchGain              2 bits
    phase                  2 bits
    pulseGain              6 bits
    pulse[13]              3 bits each
```

The bitrate therefore varies only through the silent runs. So a replacement of the same *duration*
can still need more *bytes* than the original.

### 16.4 Decoder

MORT is a **CELP** speech codec. It was reverse-engineered from `FUN_800b53f4` (bitstream),
`FUN_800b62c0` (pulses), `FUN_800b63b4` (adaptive codebook), `FUN_800b4dc0` (dequantisation),
`FUN_800b6788` (interpolation) and `FUN_800b6470` (lattice). The description below is bit-exact
against the cart's own decoder. All arithmetic is 32-bit signed; `R15(x) = (x + 0x4000) >> 15`
(arithmetic shift); shift counts are taken mod 32, as the MIPS variable shifts do.

**State kept between blocks:** `history[160]` (s16 excitation, oldest first), `lattice[8]`,
`deemph`, `current[8]`, `previous[8]`, and `lag` (initially 40). Reset it to zero at the start of
each clip.

**1. Dequantise** the eight scale fields `f[0..7]` into reflection coefficients `current[i]`:

```
current[0] = (s16)(R15((f0 - 0x20) * 0xCCCC00) << 1)
current[1] = (s16)(R15((f1 - 0x20) * 0xCCCC00) << 1)
current[2] = (s16)(R15((f2*0x400 - 0x5000) * 0x3333) << 1)
current[3] = (s16)(R15((f3*0x400 - 0x2C00) * 0x3333) << 1)
current[4] = (s16)(R15((f4*0x400 - 0x20BC) * 0x4B17) << 1)
current[5] = (s16)(R15((f5*0x400 - 0x1200) * 0x4444) << 1)
current[6] = (s16)(R15(((f6 - 4)*0x400 + 0x2AA) * 0x7ADE) << 1)
current[7] = (s16)(R15((f7*0x400 - 0x710) * 0x740C) << 1)
```

**2. For each of the four subframes,** build 40 samples of pulse excitation and then apply the
pitch predictor:

```
// pulse gain -> exponent, mantissa
if pulseGain <= 7:
    packed = (s8){0xC7,0xD7,0xE3,0xE7,0xF1,0xF3,0xF5,0xF7}[pulseGain]
    exp = packed >> 4 (arithmetic); man = packed & 7
else:
    exp = (pulseGain - 8) >> 3;     man = pulseGain & 7
scale = man * 0x800 + 0x47FF
exc[0..39] = 0
for i in 0..12:
    v = R15((pulse[i]*0x2000 - 0x7000) * scale)           // levels -7,-5,...,+7
    v = (v + (1 << (5 - exp))) >> (6 - exp)
    exc[phase + 3*i] = (s16)v

// adaptive codebook
if 40 <= lagField <= 120: lag = lagField                  // otherwise keep the previous lag
g = {0x0CCD, 0x2CCD, 0x5333, 0x7FFF}[pitchGain]
shift history left by 40 (history[i] = history[i+40] for i < 120)
for i in 0..39:
    history[120 + i] = (s16)(R15(history[120 - lag + i] * g) + exc[i])
```

The pitch source is `history[120 − lag + i]`, read **after** the shift. After four subframes,
`history[0..159]` is this block's excitation.

**3. Synthesise** the 160 output samples through an 8th-order lattice. The coefficients are
interpolated from the previous block's in four steps of 13, 14, 13 and 120 samples:

```
interp(c, p, step):  step 0: (c>>2) + (p>>1) + (p>>2)
                     step 1: (c>>1) + (p>>1)
                     step 2: (c>>1) + (c>>2) + (p>>2)
                     step 3: c
compand(v):  x = |v|; y = 2x
             if x >= 0x2B33: y = x + 0x2B33
             if x >= 0x4E66: y = (x >> 2) + 0x6600
             y = min(y, 0x7FFF); return (s16)(sign(v) * y)

for each step:
    k[j] = compand(interp(current[7-j], previous[7-j], step))    for j = 0..7
    for each sample n in the step:
        f = history[n] - R15(lattice[7] * k[0])
        for j in 1..7:
            below = lattice[7 - j]
            f -= R15(below * k[j])
            lattice[8 - j] = R15(k[j] * f) + below
        lattice[0] = f
        deemph = f + R15(0x6E14 * deemph)
        d = deemph * 2
        if (((d >> 15) + 1) >> 1) != 0: d = (that value < 0) ? -0x8000 : 0x7FFF
        out[n] = (s16)(d & 0xFFF8)
previous = current
```

Output is 16-bit mono at the clip's rate.

**Encoding** is analysis by synthesis. The eight coefficients invert by arithmetic (each is an
independent affine map), and the per-subframe pitch and pulse search must run closed-loop against a
copy of the lattice state, because the lattice advances only once per block. Silence can be written
trivially as a selector bit of 1 and a 4-bit run.

---

## 17. FMV

The 271 pre-rendered movies are **standard MPEG-1 video elementary streams**, stored verbatim (kind 1)
in asset ids 2362–2478 and 2480–2633. Asset 2479 is an empty slot. Europe has the same 271 in the
same profile at 2586–2857, and Japan at 2306–2577. Europe's are 30 fps too: they were not
re-encoded for PAL. Recognise one by its opening
sequence-header start code `00 00 01 B3`.

| field | retail value |
|---|---|
| size | 240 × 120 |
| `frame_rate_code` | 5 (30 fps) |
| `aspect_ratio_information` | 2 |
| `bit_rate` | codes 250–1,750 (100–700 kbit/s, in 400 bit/s units) |
| `vbv_buffer_size` | 112 |
| `constrained_parameters_flag` | 0 |
| custom quantiser matrices | none |

- There is **no audio**. Cutscene speech is played from the voice bank (section 16) alongside the
  movie.
- Each stream keeps its authoring filename in an MPEG user-data block (`00 00 01 B2`) after the
  sequence header, for example `annet_hdie35.m2v`, `title_angelwhite.m2v` or `endC1.m2v`. The
  `C`/`L`/`S` suffixes are scenario variants.
- **The game presents them at 15 fps**, holding each stored frame for two. This was measured against
  the running game; MPEG-1 has no 15 fps code. The streams really are 30 fps content: their bit
  rates match their byte counts on a 30 fps timeline.
- In total they hold 15,271 pictures, about 8.5 minutes at 30 fps, and 24.4 MB (38% of the cart).

**Replacing one.** Match the retail profile. PC encoders write `bit_rate = 0x3FFFF` ("variable")
even when given a target. Rewrite the header to a real rate and `vbv_buffer_size = 112` rather than
assume the console tolerates the variable value. When decoding a raw elementary stream with ffmpeg,
pass `-fps_mode passthrough`, or it assumes 25 fps and duplicates frames.

---

## 18. Readable documents

The files, memos and diaries the player reads are **plain ASCII** with **CRLF** line breaks. There
is no character table and there are no control codes; layout is done with literal spaces and blank
lines.

- About 205 assets in the range 2127–2350, bodies and titles alike. The titles are small blobs
  that start with several CRLFs, for example `"\r\n\r\n\r\n\r\n        CHRIS'S DIARY"`. They are
  stored as Deflate, Rle, Rle16 or Stored, which the container handles.
- A practical detector: at least 98% of the bytes are printable ASCII or CR/LF, at least 35% are
  letters, there is some whitespace, and there are no other control bytes.
- Only ASCII can be written, because the font has nothing else. Normalise every newline to CRLF.

The inventory's item names and descriptions are **not** here; see the next section.

**Europe** keeps the English documents and adds French ones in front of them (ids 1–224). The French
documents use **Latin-1** for their accents (`0xE9` é, `0xE0` à, `0xE2` â, `0xE7` ç, `0xC0` À …), so
a reader for Europe must allow bytes `0xC0`–`0xFF` as letters. There are 409 documents in all.

**Japan's** documents are **not text at all**. Every page is a pre-rendered picture of its text,
run-length coded; section 21.3 gives the format. There are 168 pages, ids 2127–2294.

---

## 19. Inventory text: item names and examine messages

These live in **overlay 1**, not in any asset, and are written in the game's own **character
encoding**.

Every build carries **two** sets of tables, and the name lookup picks between them by language:

- **USA:** English, plus an unused Japanese pair (below).
- **Europe:** English and French.
- **Japan:** English and Japanese; the Japanese pair is what the game shows.

Europe's English text is byte-identical to USA's, and so is Japan's. The second language's
addresses, and its glyph page (French accents; Japanese kana and kanji), are in sections 21.2
and 21.3.

### 19.1 Character encoding

| code | character |
|---|---|
| `0x00` | space |
| `0x01` | `.` (full stop — **not** a terminator) |
| `0x09`, `0x0A` | opening and closing double quote |
| `0x0C`–`0x15` | `0`–`9` |
| `0x18` | `,` |
| `0x1A` | `!` |
| `0x1B` | `?` |
| `0x1D`–`0x36` | `A`–`Z` |
| `0x38` | `/` |
| `0x3A` | `'` |
| `0x3B` | `-` |
| `0x3D`–`0x56` | `a`–`z` |
| `0xEE` | prefix: next byte is from a second glyph page (`EE 12`, shown as `<EE>6`, is `&`) |
| `0xF7` | separator between item names |
| `0xF9` | placeholder: substitute the item's name (`FUN_8004BDB0` / `FUN_8004BFB8`) |
| `0xFC` | line break |
| `0xFD` | page break |
| `0xFE` | end of message |

Codes `0xF5`, `0xF8`, `0xFB` and `0x80` appear in the yes/no prompts; their exact meaning is not
established. RE2 Studio shows any unknown byte as `<XX>` and writes it back unchanged.

### 19.2 Item names

The lookup at `0x8004BB70` reads, in effect:

```
table = 0x800FB3F8                       // u16 offsets, 156 entries, ends at 0x800FB530
block = 0x800FACB0                       // names, ends where the table begins
name(id) = block + table[id], read up to the next 0xF7
```

- The block is 1,864 bytes; retail uses 1,629. It opens with `0xF7`, so entry 0 (offset 0) is the
  empty name for "no item". The table's address is compiled into the code, so the block cannot grow.
- Names are free-length, and identical names may share one copy.
- Ids 1–99 are items, 100–103 read "no item", 104–144 are document names ("CHRIS's diary" …),
  145 is "no item", and 146–155 are more keys.
- A Japanese pair also exists (table `0x800FAB98`, names `0x800FA69C`), in a different glyph set.

### 19.3 Examine messages and inventory prompts

```
table = 0x800FDFA0                       // u16 offsets, 116 entries, ends at 0x800FE088
block = 0x800FC900                       // text, 5,792 bytes (retail uses 5,178)
```

- A record runs to the next offset that any record starts at (records may share bytes). Trailing
  zero bytes at the end of the block are padding, not part of the last record.
- A record is often several strings. Weapons carry name / description / `FD` / a second page; plain
  items carry only a description. Most end with `FE`.
- Records **0–15** are inventory prompts ("You can't carry any more items.", "Will you mix the
  herb?"); several say `UNUSED`. Record 16 is empty.
- **Item id → record: `record = id + 16`**, for item ids 1–99 (records 17–115). This is found in the
  inventory code as `addiu a2, s0, -76` at `0x80073C94`, the only call of the message lookup
  `0x8004AC04` with a computed index, and it lines up across the data (three G. Launchers, six Mixed
  Herbs, four Precinct Keys).
- The Japanese messages are at table `0x800FC818`. The short option words (Yes/No/Left/Right) follow
  the English table.

### 19.4 Writing them back

Both blocks are inside overlay 1, so an edit means:

1. decompress overlay 1;
2. rewrite the block and its offset table, clearing the unused tail of the block;
3. recompress to a 16 KB-window zlib stream (section 4.1);
4. check it is **no larger than the overlay's original stored size**;
5. write it in place and update the table's `storedSize`.

Overlay 1 is stored in 385,519 bytes. A good bounded-window deflate with recursive block splitting
recompresses it to about 378,700 bytes, which leaves roughly 6.7 KB of room. A plain .NET/zlib
encoder cannot be used: its 32 KB window violates the console's limit.

---

## 20. Rooms, cameras and doors

The game has **7 stages** with **30, 28, 14, 18, 10, 24 and 6 rooms** (130 in total). Many tables
are indexed by a **flat room index**: the stages' room counts added up, then the room number.

### 20.1 Room table (camera → background)

`FUN_80026aa8`:

```
stagePtrs = 0x8011C3B0
roomPtrs  = *(u32*)(stagePtrs + stage*4)
bgList    = *(u32*)(roomPtrs  + room*4)
assetId   = *(u16*)(bgList    + camera*2)     // 0 ends the list
```

The id is handed to the JPEG decoder `FUN_800310b0`. The global `0x800E8CAC`, next to stage
(`0x800E8CA8`) and room (`0x800E8CAA`), is the **camera** index. The background data ends at
`0x8011C188`, where the room-pointer arrays begin. Room lengths come from the gaps between lists.
In all: 125 of the 130 rooms have backgrounds, with 1,253 camera views. Consecutive rooms take
consecutive runs of backgrounds.

### 20.2 Per-room data assets

Nine tables in overlay 1 each give one asset per flat room *n*; retail ids are contiguous. The ids
below are Rev 1's. In Europe and Japan they shift with the id runs of section 21: the init scripts,
for instance, start at 3839 in Europe and 3560 in Japan. Of these nine tables, only the init-script
base has been confirmed for those two builds.

| table | asset | known contents |
|---|---|---|
| `0x80129144` | 2634 + n | room data: camera records (below) |
| `0x80129264` | 2759 + n | records tagged `01FF` (camera-related, not decoded) |
| `0x80129384` | 2884 + n | — |
| `0x801294A4` | 3007 + n | **floor zones**: surface codes for footsteps (15.6) |
| `0x801295C4` | 3130 + n | — |
| `0x801296E4` | 3255 + n | — |
| `0x80129804` | 3379 + n | **init script** (doors, 20.3) |
| `0x80129924` | 3504 + n | main script |
| `0x80112408` | 1756 + n | room sound records, usually 48 × 4 bytes (15.5) |

**Camera records** are 32 bytes each, starting at room data `+0x24`:

```
+0x00 u16 ?
+0x02 u16 field-of-view-like value (>> 7 feeds FUN_800428e0)
+0x04 s32 position[3]
+0x10 s32 target[3]
+0x1C u32 pointer to the decoded mask at runtime, or -1
```

### 20.3 Doors (script opcode `0x3B`)

Doors are not a table. They are created by an opcode in each room's init script (asset 3379 + n).
The opcode is 32 bytes long:

```
+0x00 u8  0x3B                    // "door_aot_set"
+0x01 u8  AOT slot (0..31)        // pointer array at 0x800DFB60
+0x02 u8  AOT type = 1 (door)     // handler table at 0x80115290; door handler FUN_80073af4
+0x03 u8  shape/anchor flags      // bit 0x80 = quad instead of rectangle
+0x06 s16 x, z, w, d              // trigger rectangle
+0x0E s16 destX, destY, destZ, destAngle
+0x16 u8  destStage, destRoom, destCamera, destFloor
+0x1A u8  door model / animation
+0x1D u8  lock: bit 0x80 = gated on a flag; low 6 bits = which bit of 0x800E8EC0
+0x1E u8  key item id (0xFE, 0xFF special)
```

`FUN_8009ad3c` performs the transition by copying these fields into the player and the room globals.
Those globals are resident RAM variables. Rev 0's are `0x60` below Rev 1's, Europe's `0x3500` below
and Japan's `0x3A80` below; that is what a GameShark code for another build must allow for.
Retail has 279 doors in 123 rooms. **Rooms have no entrance list**: every entry point into a room is
the destination of some door elsewhere.

---

## 21. Releases: Rev 0, Rev 1, Europe and Japan

Four releases exist. All four run the same engine, and every format in sections 4–20 holds in all of
them. What differs is where things are: the overlay table, the asset base, the asset numbering and
the overlay-1 tables. Europe and Japan also carry a second language for the inventory text, and
Japan's documents are pictures rather than text.

| | USA Rev 0 | USA Rev 1 | Europe (En,Fr) | Japan |
|---|---|---|---|---|
| game code | `NREE` | `NREE` | `NREP` | `NB5J` |
| asset directory stamp | Sep 16 1999 | Sep 28 1999 | Nov 18 1999 | Nov 19 1999 |
| overlay table (ROM) | `0x12CD0` | `0x12CD0` | `0x12CB0` | `0x12D40` |
| asset base (ROM) | `0x0C8534` | `0x0C8624` | `0x0C606C` | `0x0C5616` |
| directory slots / present | 8,091 / 7,978 | 8,091 / 7,978 | 8,591 / 8,583 | 8,177 / 8,169 |
| asset numbering | as Rev 1 | reference | renumbered (21.2) | renumbered (21.3) |
| overlay-1 tables | Rev 1 − `0x60` | reference | moved (21.2) | moved (21.3) |
| resident RAM variables | Rev 1 − `0x60` | reference | Rev 1 − `0x3500` | Rev 1 − `0x3A80` |
| second inventory language | (unused Japanese) | (unused Japanese) | French | Japanese |
| documents | ASCII | ASCII | ASCII + Latin-1 French | 4-level pictures |

### 21.1 Rev 0 and Rev 1

Two USA builds exist, twelve days apart. The No-Intro names are "Resident Evil 2 (USA)" and
"Resident Evil 2 (USA) (Rev 1)".

| | Rev 0 | Rev 1 |
|---|---|---|
| header version byte (`0x3F`) | `0x00` | `0x01` |
| CRC1 / CRC2 | `0x2F493DD0` / `0x2E64DFD9` | `0xAA18B1A5` / `0x07DB6AEB` |
| SHA-1 | `93187c4145cad272a255c17657cd9a1011b3fb3a` | `62ec19bead748c12d38f6c5a7ab0831edbd3d44b` |
| build stamp (boot segment, ROM `0x12160`) | `RE.092099.2310` | `RE.093099.1542` |
| asset directory stamp | `Thu Sep 16 01:32:44 1999` | `Tue Sep 28 02:31:44 1999` |
| overlay 1 size (decoded) | 1,172,144 (ends `0x80136D30`) | 1,172,240 (ends `0x80136D90`) |
| asset base (ROM) | `0x0C8534` | `0x0C8624` |
| last used byte | `0x3FD0CED` | `0x3FD0DF5` |

**What is the same:** the internal name, game code, CIC, entry point, ROM size, the overlay table's
ROM position (`0x12CD0`), the directory's size (8,091 slots), and every
format in this document. Of the 7,978 assets, **7,976 are byte-identical**.

**What differs:**

1. **Overlay 1 is 96 (`0x60`) bytes longer in Rev 1.** Every data table in overlay 1 that this
   document gives an address for sits **`0x60` lower in Rev 0**: take the Rev 1 address and subtract
   `0x60`. This has been verified for the entity, character asset, pair, item, room, mask and prop
   tables and for the item names and messages. It applies only to addresses you *start* from.
   Pointers read out of a Rev 0 overlay already point at the right Rev 0 locations and must not be
   adjusted. Using Rev 1 addresses on Rev 0 without the adjustment gives, for example, 23 characters
   instead of 100, with the wrong meshes.
2. **The other overlays load at shifted addresses** and were rebuilt accordingly. All 35 deflate
   overlays differ in content, and some differ in size (3: +32 bytes, 7: +48, 15: +96). The shared
   slots move as follows:

   | Rev 0 | Rev 1 |
   |---|---|
   | `0x8015AFD0` | `0x8015B030` |
   | `0x80161C70` | `0x80161CF0` |
   | `0x8016E800` | `0x8016E880` |
   | `0x8017B390` | `0x8017B410` |

   The overlay table's cart addresses and sizes differ throughout, and 64 bytes of the boot segment
   differ (the constants naming these addresses, plus the build stamp).
3. **The asset directory starts `0xF0` (240) bytes later in Rev 1**, because the overlays before it
   grew.
4. **Two assets differ:**
   - **3553**, the main script of flat room 49 (stage 1, room 19): one byte at decoded offset `0x32`
     changes from `0xE1` to `0xFF`. Stored size 869 → 868.
   - **5320**, the 256×256 menu image of fixed UI words: 1,250 pixels differ inside x 0–92,
     y 64–207, with identical palettes. Stored size 15,802 → 15,827.

   Because those two blobs changed size, the directory offsets of ids 3554–5320 differ by −2 and of
   ids 5321 onward by +24, relative to their asset base.

**Identifying a build:** use CRC1 first. An edited ROM has a recomputed CRC, so fall back to the
header version byte, which edits do not touch, after checking that the game code is `NREE` (Europe's
`NREP` also starts with `NRE`).

A project or patch made against one build should not be applied to the other. The assets match, but
the code and the directory position do not.

Rev 0's MORT block decoder is also `0x60` lower: `0x800B5394`, against Rev 1's `0x800B53F4`.

### 21.2 Europe (En,Fr)

"Resident Evil 2 (Europe) (En,Fr)" is the same engine with the same formats throughout. It carries
English and French side by side. Nothing in sections 4–20 changes except the addresses and asset ids
below.

| | Europe |
|---|---|
| game code | `NREP` |
| CRC1 / CRC2 | `0x9B500E8E` / `0xE90550B3` |
| overlay table (ROM) | `0x12CB0` (RAM `0x80012130`), 32 bytes earlier than the USA builds |
| asset base (ROM) | `0x0C606C` |
| asset directory | 8,591 slots, 8,583 present; stamp `Thu Nov 18 15:29:05 1999` |
| overlay 1 | loads at `0x80018A80`, 1,138,304 bytes (ends `0x8012E900`) |
| backgrounds | 1,230 |

**Asset ids.** Europe prepends 224 French documents (ids 1–224, with the English ones following), so
almost every id is higher than in Rev 1. The content is shared: 7,689 of Europe's assets are
byte-identical to a Rev 1 asset, including every model, texture, icon, door script and the sample
bank. Europe id `e` is Rev 1 id `e + delta` for these runs:

| Europe ids | delta | | Europe ids | delta |
|---|---|---|---|---|
| 225–2646 | −224 | | 5799 | −472 |
| 3094–4168 | −460 | | 5801–5803 | −473 |
| 4169–4186 | −354 | | 5805 | −474 |
| 4188–4275 | −355 | | 5807–6044 | −475 |
| 4382–5781 | −461 | | 6050–6068 | −480 |
| 5783 | −462 | | 6092–8590 | −500 |
| 5785–5786 | −463 | | | |
| 5794–5795 | −469 | | | |

The gaps are Europe's own: the French documents, French text and menu images, and the movies. The
run from 4382 cannot start any earlier: 4276–4381 are Europe's own, although 4342 happens to equal
Rev 1's 3881, a 20-byte asset that 4236 already matches.

Backgrounds 0–1226 are Rev 1's in the same order (only #2 differs in content), and 1227–1229 are
Europe's own. The voice bank inserts one clip at index 32; clips after it are Rev 1's, one index
higher.

The fixed ids the tools use become:

| asset | Rev 1 | Europe |
|---|---|---|
| voice bank | 1979 | 2203 |
| sound project / pool / sample directory / sample data | 1980–1983 | 2204–2207 |
| first room init script | 3379 | 3839 |
| inventory screen (icon palette) | 5329 | 5802 |
| icon bundle / first icon | 5334 / 5336 | 5809 / 5811 |
| scenery models | 7875–8083 | 8375–8583 |

**Overlay-1 tables.** These do not move by one amount. Each was found by following the code that
references it (the `lui`/`addiu` pair) from its Rev 1 position to Europe's:

| table | Rev 1 | Europe |
|---|---|---|
| MORT block decoder | `0x800B53F4` | `0x800B2664` |
| item names (English): text / table / end | `0x800FACB0` / `0x800FB3F8` / `0x800FB530` | `0x800F5A34` / `0x800F617C` / `0x800F62B4` |
| examine messages (English): text / table / end | `0x800FC900` / `0x800FDFA0` / `0x800FE088` | `0x800F1AC0` / `0x800F3160` / `0x800F3248` |
| mask root | `0x801122E4` | `0x80108BE4` |
| room data end / room root | `0x8011C188` / `0x8011C3B0` | `0x80112658` / `0x80112880` |
| character asset table | `0x80126C80` | `0x8011D150` |
| item table | `0x801273B0` | `0x8011D880` |
| pair table | `0x801275C0` | `0x8011DA90` |
| entity tables | `0x801287B0`, `…8A10`, `…8C70`, `…8ED0` | `0x8011EC80`, `…EEE0`, `0x8011F140`, `…F3A0` |
| scenery props: root / global list | `0x8012BA84` / `0x8012BA8C` | `0x80122074` / `0x8012207C` |

The resident RAM variables (stage, room, camera, player position) are `0x3500` lower than Rev 1's.

**French inventory text.** Europe keeps a second pair of name and message tables in the slot the USA
builds give their Japanese pair. The name lookup picks between the two by language:

| | text | table | table end |
|---|---|---|---|
| French item names | `0x800F5038` | `0x800F58FC` | `0x800F5A34` |
| French examine messages | `0x800F38BC` | `0x800F4F50` | `0x800F5038` |

The French text uses a glyph page of its own. The full stop is `0x79` rather than `0x01`, and it adds:

| code | character | | code | character |
|---|---|---|---|---|
| `0x16` | `:` | | `0x6F` | `ù` |
| `0x19` | `"` | | `0x72` | `Ç` |
| `0x5F` | `à` | | `0x73` | `ç` |
| `0x63` | `è` | | `0x78` | `«` (opening quote) |
| `0x65` | `é` | | `0x7F` | `&` |
| `0x67` | `ê` | | `0x87` | `ë` |
| `0x6D` | `ô` | | `0x88` | `°` |

These are read off the retail text. `0x7D`, which appears once (in "Explosif `<7D>` déto."), is
unidentified.

**Documents.** The French documents are Latin-1 (for example `0xE9` = `é`, `0xE0` = `à`, `0xE2` =
`â`, `0xC0` = `À`), not ASCII.

### 21.3 Japan (Biohazard 2)

"Biohazard 2 (Japan)" is the same engine and formats again. It carries the English inventory text
unchanged from Rev 1 and a Japanese copy beside it, which is what the game shows.

| | Japan |
|---|---|
| game code | `NB5J` |
| CRC1 / CRC2 | `0x7EAE2488` / `0x9D40A35A` |
| internal name | `BioHazard II` |
| overlay table (ROM) | `0x12D40` (RAM `0x800121C0`) |
| boot segment | runs to `0x144B0` (overlay 1 starts `0x90` later than in the USA builds) |
| overlay 1 | loads at `0x80018B10`, 1,133,504 bytes (ends `0x8012D6D0`) |
| asset base (ROM) | `0x0C5616` |
| asset directory | 8,177 slots, 8,169 present; stamp `Fri Nov 19 19:24:29 1999` |

**Asset ids** match Rev 1 up to 2126. From there Japan inserts its own documents and menus. Japan id
`j` is Rev 1 id `j + delta` for these runs:

| Japan ids | delta |
|---|---|
| 1–2126 | 0 |
| 2295–2577 | +56 |
| 2815–3889 | −181 |
| 3997–5394 | −76 |
| 5404–5408 | −79 |
| 5412–5415 | −80 |
| 5422–8176 | −86 |

| asset | Rev 1 | Japan |
|---|---|---|
| voice bank, sound assets | 1979–1983 | 1979–1983 |
| first room init script | 3379 | 3560 |
| inventory screen (icon palette) | 5329 | 5408 |
| icon bundle / first icon | 5334 / 5336 | 5414 / 5422 |
| scenery models | 7875–8083 | 7961–8169 |

Backgrounds are Rev 1's, index for index; #2 and #1218 differ in content. The voice bank is Europe's,
with the same clip inserted at index 32.

**Overlay-1 tables.** The data block that holds the model, room and prop tables sits `0xA8D0` lower
than in Rev 1; the rest moves by its own amount:

| table | Japan |
|---|---|
| MORT block decoder | `0x800B2084` |
| item names (English): text / table / end | `0x800F4C74` / `0x800F53BC` / `0x800F54F4` |
| examine messages (English): text / table / end | `0x800F1550` / `0x800F2BF0` / `0x800F2CD8` |
| mask root | `0x80107E24` |
| room data end / room root | `0x801118B8` / `0x80111AE0` |
| character asset / item / pair tables | `0x8011C3B0` / `0x8011CAE0` / `0x8011CCF0` |
| entity tables | `0x8011DEE0`, `…E140`, `…E3A0`, `…E600` |
| scenery props: root / global list | `0x801211B4` / `0x801211BC` |

The resident RAM variables are `0x3A80` lower than Rev 1's.

**Japanese inventory text** is the second pair of tables, in the same slot as Europe's French:

| | text | table | table end |
|---|---|---|---|
| Japanese item names | `0x800F457C` | `0x800F4B3C` | `0x800F4C74` |
| Japanese examine messages | `0x800F31AC` | `0x800F4494` | `0x800F457C` |

**Japanese glyphs.** The renderer (`0x8004AB60`) draws each glyph as a 14×14 cell from a 4-bit
256×256 font sheet, 18 cells to a row: cell `n` is at `(n mod 18) × 14, (n / 18) × 14` plus a
per-page offset. The sheets are menu images of kind 0 (4 bits per pixel, 16 colours), which the
USA builds do not use:

| codes | sheet | cell |
|---|---|---|
| `00`–`ED` (one byte) | kana sheet, asset 5410 | `code`, starting 28 pixels down |
| `EE xx` | kana sheet | `234 + xx` |
| `EF xx` | kanji sheet, asset 5411 | `xx` |
| `F0 xx` | kanji sheet | `252 + xx` |

The one-byte codes keep the English layout for punctuation, digits and Latin letters (`0x0C` is
`0`, `0x1D` is `A`, `0x3D` is `a`). Then come the hiragana from `0x57` and the katakana from `0xA7`,
each in the usual order. `0x3B` is the long-vowel mark `ー`, `0x16` is `:`, `0x17` is `、` and
`0x19` is `"`. The sheet has no hiragana へ or べ: the text uses the katakana ヘ and ベ, and their
cells hold 敗 and 空 instead. `EE 04`–`EE 0D` are the small kana ァィゥェォャュョッ and ヴ.
`EE 12` is `&`. From `EE 14` come a few more kanji and symbols (矢炎△○×□■上右下左使用出弾来事開何銃力社爆小強発製刻大電先).
The kanji sheet holds about 300 kanji, among them the button glyphs and the ligatures `S.`, `T.`,
`A.` and `R.`. RE2 Studio's `ItemText` carries both sheets transcribed cell by cell; every Japanese
item name decodes without an escape.

**Japanese documents** (ids 2127–2294, 168 pages) are not text at all: each page is a pre-rendered
picture of its text in four grey levels, run-length coded. The file viewer loads a page to
`0x80171D70` and decodes it with `0x80090F4C` into a 4-bit texture.

```
u16 width                  // 0x100 on every page
u16 height                 // 0x90 (144) or 0xB0 (176)
bitstream                  // the animation codec's reader (section 4.4), starting at byte 4
```

The body alternates a run length and a 2-bit level:

| bits (read one at a time) | run |
|---|---|
| `0` | 1 |
| `1 0` | 2 |
| `1 1 0` + 3 bits | 3–10 |
| `1 1 1 0` + 8 bits | 11–266 |
| `1 1 1 1 0` + 15 bits | 267 and up |
| `1 1 1 1 1` | end of page |

Each run is followed by `level = Read(2)`, and that many pixels of that level follow in raster order.
The game packs them as 4-bit texels, eight to a word, the first pixel in the top nibble. Level 0 is the
page's background and 3 the brightest ink.

To reproduce the retail bytes, an encoder must do three things:

1. Make every run as long as possible, except that runs are split at 32,267 (the base 267 plus
   32,000). The 15-bit field could hold 32,767.
2. End with sixteen `1` bits, but stop at the end of the current 32-bit unit if that comes first,
   unless the unit has no more than five bits of room.
3. Pad with zeros to a whole 32-bit unit.

RE2 Studio's encoder does this, and all 168 pages re-encode byte for byte.

### 21.4 Mapping ids between builds

Most assets are byte-identical across all four builds, only renumbered. The runs in sections 21.2
and 21.3 were measured by matching every asset's decoded content against Rev 1. Tools can use them
to carry anything keyed by asset id (labels, notes, cross-references) from one build to another. An
id outside every run is that build's own: French text, Japanese text or pictures, and the movies.
Some of the movies differ in content even where their numbering lines up.

Things numbered by something other than the asset id map differently:

| numbered by | Rev 0 | Europe | Japan |
|---|---|---|---|
| asset id | same as Rev 1 | runs in 21.2 | runs in 21.3 |
| sample (section 15) | same | same | same |
| inventory icon (section 11) | same | same | same |
| background index (section 7) | same | 0–1226 same; 1227–1229 its own | same |
| voice clip (section 16) | same | clip 32 its own; later clips are Rev 1's + 1 | as Europe |

When deriving runs like these, require each match to be unique. Tiny assets repeat: Europe's 4342
is a 20-byte asset equal to Rev 1's 3881, which Europe's 4236 already matches, and letting it start
a run gives 40 unrelated assets the same Rev 1 id. Checked this way, every id translates to a
different Rev 1 id of the same kind, and at least 98% of them to identical content. The rest are
localised versions of the same asset.

### 21.5 Identifying a build

1. **CRC1** (header `0x10`) identifies an unedited retail ROM exactly: `0xAA18B1A5` Rev 1,
   `0x2F493DD0` Rev 0, `0x9B500E8E` Europe, `0x7EAE2488` Japan.
2. An **edited** ROM has a recomputed CRC. Fall back to the **game code** (`0x3B`, four bytes):
   `NREP` is Europe and `NB5J` is Japan. For `NREE`, the **version byte** (`0x3F`) separates Rev 1
   (`0x01`) from Rev 0 (`0x00`). Compare the whole game code: Europe's `NREP` also starts with `NRE`.

**Projects and patches do not cross numbering families.** Rev 0 and Rev 1 share a numbering, but a
project or patch from one still should not be built onto the other, because their code differs.
Europe and Japan each have their own numbering. A project extracted from one of them, laid over
another build, would write every file onto the wrong asset.

---

## 22. Rules for writing data back

The following rules were learned the hard way; each one has cost a non-booting or broken ROM at some
point.

1. **Compressed data must be a complete zlib stream** with header `68 DE`, a correct big-endian
   Adler-32, and **no match distance over 16 KB**. This applies to assets of kind 16 and to overlays.
   A lenient PC inflater accepts streams the console rejects.
2. **Blobs are even-aligned**, with an odd-length blob padded by one byte before its 8-byte trailer.
   The retail pad byte is arbitrary (observed 0, 1, 3, 254, 255 …). To reproduce an untouched ROM
   byte for byte, record and restore it.
3. **The trailer's size is the decoded size** for compressed kinds and the stored size for kind 1.
4. **Update the directory record** (offset relative to the asset base, stored size) for every blob
   you move or resize. Keep ids that shared a blob sharing it.
5. **Relocation is safe.** The game finds every asset through the directory, and ROMs with thousands
   of relocated assets boot and play. RE2 Studio still prefers to leave unedited blobs where they
   are and to move only those that grew, which keeps patches small.
6. **Stay within 64 MB.** A larger image is structurally possible (the loader applies no mask, and
   PI domain 1 can address about 252 MB), but common flash carts have 64 MB of SDRAM and the result
   has never been run anywhere.
7. **Overlays cannot grow.** A recompressed overlay must fit its original stored size, its decoded
   size must not change (the code uses absolute addresses), and the table's `storedSize` should be
   updated. Clear the leftover tail of the slot.
8. **Recompute the boot CRC** (section 2.2).
9. **Keep fixed shapes fixed:**
   - texture width, height, format and palette size;
   - menu-screen and background dimensions;
   - mesh part count and part order (parts are joints);
   - pose-bank layout;
   - a voice clip's block count (dialogue is timed to its scene, so pad shorter lines with silence
     and do not let one run long).
10. **Build onto the release you extracted from** (section 21.5). Asset ids and table addresses
    are per build.
11. **Do not re-encode what you did not change.** No encoder reproduces Capcom's compressed bytes
    exactly, so a blanket re-encode can never give a byte-identical ROM, and that property is the
    easiest check that a pipeline is sound.
12. **Give every sound sample its tail** of 72–135 samples past the declared end (section 15.2).
    Without it, voice dialogue goes silent everywhere while sound effects still play, and nothing
    in the data looks wrong.

---

## 23. What is not yet understood

- **Overlay entries 39–66**: a second overlay bank, not deflate, with an unknown codec.
- **Assets 1984–2126**: a four-section model container (`u32 sectionOffset[4]`, first = `0x18`)
  whose section-1 geometry is packed in an undecoded form. These are not the meshes the game draws
  characters with.
- **Assets 1931–1978**: small meshes not referenced by any table decoded so far. There is a
  sequential id table at `0x80132018`.
- **`SND_PROJ` (1980) and `SND_POOL` (1981)** beyond what section 15.4 needs: the group header
  fields, the other macro commands, and music sequencing are not
  documented. Neither are the fields of the per-room sound records (asset 1756 + *n*) or byte `+8`
  of a floor zone.
- **The animation bitstream encoder**: needed to change clip timing or length.
- **Room data assets** other than the camera records and the door opcode; the scripting language in
  general.
- **Europe's glyph `0x7D`** in the French item names, and a few cells of Japan's kanji sheet that no
  retail text uses, whose transcription is unverified.
- **How Japan's document pages group into files.** The page table at `0x801252B0` lists ids in
  zero-separated runs, and a pointer table at `0x801253A8` indexes into it. How the file menu picks an
  entry, and so which title each group belongs to, is not yet traced.
- **Why voice dialogue needs the sample tail** (section 15.2). The voice streamer
  (`FUN_800b4a04`) reads MORT data from the voice bank, not from the sample bank, so the dependency
  must run through the shared mixer. That path has not been traced.
- **The mesh material colours** and the entity-table fields `+0`/`+2`.
- **The root translation** in poses: stored and round-tripped, but its runtime use has not been
  traced.
- **The icon palette** and the **15 fps FMV pacing** were established by observation, not from code.

---

## Appendix A: RE2 Studio conventions

These are choices RE2 Studio makes, not properties of the game. They are listed so that files moving
between tools line up.

- **glTF axes.** `gltf = (game.z, −game.y, game.x)` at scale `0.001` (one metre per 1,000 model
  units). This is a proper rotation (determinant +1), so triangle winding is unchanged. Just negating
  Y would mirror the model. The same map is its own inverse.
- **glTF naming.** Joints are `jointNN` and textures `texNN`; material `texNN` binds texture slot NN,
  and `untextured` maps to `0xFFFFFFFF`. Models are exported as one skinned mesh, with every vertex
  fully weighted to its part's joint. Clips are `clipNN`.
- **Project folder.** Extract writes **decoded** blobs, one file per distinct blob:
  - `backgrounds/bgNNNN.jpg`, `models/meshNNNN.mesh`, `textures/textureNNNN.tex`,
    `menus/menuNNNN.bin`, `icons/iconNNNN.bin`, `text/textNNNN.txt`, `sounds/*.bin`, `other/…`;
  - WAVs of every sample under `sounds/samples/`;
  - the inventory text as `text/item-names.txt` (one name per line) and `text/item-text.txt`
    (records introduced by `#N`; the game has no `#` glyph). Europe and Japan add their second
    language beside them as `item-names-fr.txt`/`item-text-fr.txt` and
    `item-names-ja.txt`/`item-text-ja.txt`;
  - Japan's document pages as `text/pageNNNN.bin`, in their coded form. The editor exports and
    imports them as PNGs, with the four levels as black, dark grey, light grey and white;
  - a `manifest.json` recording each blob's ids, kind, pad byte and SHA-256.

  Build re-encodes only files whose hash changed.
- **Sounds in a project.** The bank is stored twice: as `sample-directory.bin` and `sample-data.bin`,
  and as one WAV per sample. The editor's Import rewrites both bank files and the WAV, and records
  the WAV's new hash so it does not count as a pending edit. A WAV edited by hand does count: Build
  then rebuilds the bank from the cart plus every pending WAV, which is why the next Import folds
  pending WAVs into the bank files and marks them applied. Every rebuild pads each sample to the
  tail of section 15.2. Build also pads edited bank files as it lays them out, which repairs
  projects written before the padding existed. The project files themselves are left untouched.
- **Labels.** One `labels.json`, beside the editor or in its settings folder, serves all four
  releases. Keys are `category:id` in **Rev 1's numbering**, translated as in section 21.4, so a
  label made on one cart shows on the same asset in the others. The categories are `background`,
  `texture`, `model`, `sound`, `voice`, `text`, `movie`, `menu`, `icon` and `asset`. Something
  with no Rev 1 counterpart is keyed `eu-category:id` or `jp-category:id` in its own numbering.
  RE2 Studio 1.1 used region keys for all Europe and Japan backgrounds and voice clips; later
  versions still read those.
- **Patches** are BPS. IPS cannot address past 16 MB, and most of this cart lies beyond that.
- **Default project folders** are per numbering family: `re2-project` (USA), `re2-project-eu` and
  `re2-project-jp`.
- **Inventory text escapes.** A code with no known glyph is written `<XX>`. In Japanese, a two-byte
  glyph with no known character reads as `<EE>`, `<EF>` or `<F0>` followed by its second byte.

## Appendix B: game routines referenced

All addresses are Rev 1 unless marked. Japan-only routines are given at Japan's addresses.

| address | role |
|---|---|
| `0x80000480` | entry |
| `FUN_80000598` | boot loader: loads overlay 1 and jumps to `0x8004D344` |
| `FUN_80001180` | overlay table record address |
| `FUN_80004930` | asset ROM address (no load) |
| `FUN_80004954` | asset directory initialisation |
| `FUN_80004cfc` | asset load and codec dispatch (jump table `0x80011910`) |
| `FUN_800045DC` | zlib wrapper (`inflateInit2_`, windowBits 14) |
| `FUN_80005438` / `FUN_800053f4` | animation bitstream decoder / reader setup |
| `FUN_8000521c` | pose-bank assembler |
| `FUN_80026aa8` | background selection (room table) |
| `FUN_800310b0` | background JPEG decode |
| `FUN_80031c14` | character loader |
| `FUN_8004BB70` | item name lookup |
| `FUN_8004AC04` | examine message lookup |
| `FUN_800632d8` | mask decoder |
| `FUN_800635b0` | room loader (props, masks) |
| `FUN_800736b0` / `FUN_80073af4` | AOT registration / door handler |
| `FUN_80074e84` | floor surface code under a point (floor zones, default 29) |
| `FUN_800759d8` | audio initialisation |
| `FUN_80077adc` | sound request (`bank << 24 \| index << 16 \| …`) |
| `FUN_80077f30` | footstep: surface code + walk/run offset, bank 2 |
| `FUN_8007849c` | sound request consumer: effect id from the bank's list, then start |
| `FUN_80083e14` | point-in-rectangle test (floor zones) |
| `FUN_800824b8` | mesh pointer relocation |
| `FUN_800856f0` | model display-list builder (texture formats) |
| `FUN_8008769c` / `FUN_800874d4` | texture-set loaders (pair table) |
| `FUN_80088f1c` | joint array initialiser (skeleton) |
| `FUN_80089d54` / `FUN_80089dc8` | clip frame lookup / pose applier |
| `FUN_8009ad3c` | door transition |
| `FUN_800b3704` | voice clip player: ROM address = clip entry `& 0xFFFFFF` + bank base (`0x8015AF78`) |
| `FUN_800b3f54` | voice bank setup: bank ROM address from the directory, clip table to `0x8015AF7C` |
| `FUN_800b4a04` | voice streaming: 0x400-byte reads into a per-channel ring, then the MORT decoder |
| `FUN_800b53f4` | MORT block decoder (Rev 0 `0x800B5394`, Europe `0x800B2664`, Japan `0x800B2084`) |
| Japan `0x8004AB60` | inventory glyph renderer: 14×14 cells, 18 per row, `0xEE`/`0xEF`/`0xF0` pages |
| Japan `0x80090DC0`… | file viewer: loads a document page to `0x80171D70` |
| Japan `0x80090F4C` | document page decoder (run-length, 2-bit levels → 4-bit texels) |
