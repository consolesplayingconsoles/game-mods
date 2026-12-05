# Crazy Taxi (Europe) (En,Ja): Walking Tour

A walking mod for the Dreamcast game *Crazy Taxi* (Sega, 2000): get out of the cab and walk, run
and jump around the city, take over any traffic car or cable car, and hail your taxi if you lost
it, with no time limit.

![Title screen](walking_tour_title.png) ![Walking Tour](walking_tour_1.png) ![Walking Tour](walking_tour_2.png) ![Walking Tour](walking_tour_3.png) ![Walking Tour](walking_tour_4.png)

## Download

**Latest release:** [Walking Tour v1.0](https://github.com/consolesplayingconsoles/game-mods/releases/tag/crazy-taxi-europe-walking-tour-v1.0)

* [`Crazy Taxi (Europe) (En,Ja) [Walking Tour by cpc v1.0].dcp`](https://github.com/consolesplayingconsoles/game-mods/releases/download/crazy-taxi-europe-walking-tour-v1.0/Crazy.Taxi.Europe.Walking.Tour.by.cpc.v1.0.dcp)

Releases in this monorepo are namespaced per game, so the tag carries the game name
(`crazy-taxi-europe-...`), not just a version.

## What it does

* Step out of the cab and walk, run and jump.
* Hail your taxi if you lost it.
* Take over any traffic car.
* Ride the cable cars and turn them on the turntable at the end of a line.
* No time limit: a NO TIME LIMIT entry on the rules screen, next to 3, 5 and 10 minutes.

## Controls

| Button | On foot | In a car or cable car |
|---|---|---|
| Stick | walk | steer, turntable |
| R | | accelerate |
| L | look around | brake |
| A | jump | reverse |
| B | run | drive |
| X | hail your taxi | |
| Y | get in | get out |

## Applying the patch

Use [Universal Dreamcast Patcher](https://github.com/DerekPascarella/UniversalDreamcastPatcher).
It rebuilds a disc image from your own copy of the game, so GDI, CUE+BIN and CHD all work, and
it can output a GDI for a GDEMU.

You need **Crazy Taxi (Europe) (En,Ja)**, MK-51035, **V1.000** (the 2000-01-20 pressing).

```
Crazy Taxi (Europe) (En,Ja).gdi   CRC32 49DE84A6   MD5 C57F2B6FF86B20A034F70427ADB6F124
ct01.bin                          CRC32 2D2F377E   MD5 FCD2335EC5163D11FCEAFF69D70EFF9A
ct02.raw                          CRC32 49E43706   MD5 9CCA4624E62F04DC398AED22B5370A34
ct03.bin                          CRC32 0F6CF69C   MD5 1190F8DEB8C6343CA6B101A430F71506
```

1. Open the **Apply Patch** tab.
2. Select your source disc image.
3. Choose the `.dcp` file.
4. Pick an output folder and format (GDI if you are going to a GDEMU).
5. Apply.

Runs on a real Dreamcast (tested through a GDEMU) and in Flycast.

## How it was made

Built by rebuilding the game from the
[Crazy Taxi decompilation](https://github.com/consolesplayingconsoles/crazy-taxi-decomp) rather
than patching bytes. Source, build script and the mod's tunables live in its
[examples/walking-tour](https://github.com/consolesplayingconsoles/crazy-taxi-decomp/tree/main/examples/walking-tour).

## Feedback

Found a bug or have an idea for what the mod should do next?
[Open an issue](https://github.com/consolesplayingconsoles/game-mods/issues/new).
