# US Packs for Nuclear Option

Two standalone BepInEx mod packs that add US jets and helicopters to Nuclear Option. Install either one, or both. They share no files, so they won't conflict.

**Latest release: [v9.3](https://github.com/ILA-Logistics/nuclear-option-vehicle-packs/releases/tag/v9.3)**

> **Beta, untested in game.** Back up your `BepInEx/plugins` and `BepInEx/config` folders before installing.

## What's new in v9.3
- **Working control surfaces on all 10 jets**, with paired directions fixed.
- The A-10C, F-16C, F/A-18E, F/A-18F, EA-18G and F-15C had no moving surfaces in v9.1; those are restored. The YF-23 and E-2D have surface-direction fixes. The F-35C and F-35E are unchanged.
- Liveries are identical to v9.1. The F-16C stabilator travel looks small.
- The helicopters pack is unchanged at v8.7.

## Downloads

| File | Size | Contents |
|---|---|---|
| `us-jets-pack-v9.3.zip` | 160.7 MB | 10 jets, install guide, licences |
| `us-helos-pack-v8.7.zip` | 31.0 MB | 6 helicopters, install guide, licences |
| `SHA256SUMS.txt` | 177 B | Checksums for both zips |

## Aircraft

### Jets pack
| Aircraft | Liveries |
|---|---|
| **F-35C Lightning II** | US Navy Low-vis Grey · Arctic Splinter · Wraith · BDU Splinter |
| **F-35E Lightning II** | USAF Low-vis Grey · Thunderbirds · Navy Flight Test · 65th AGRS |
| F-15C Eagle | USAF Mod Eagle · 173rd FW Oregon ANG · 493rd FS Grim Reapers |
| F-16C Fighting Falcon | USAF Hill Gray · Arizona ANG · 555th FS Triple Nickel |
| YF-23 Black Widow II | Prototype · Pale Grey · Production Stealth Charcoal |
| F/A-18E Super Hornet | USMC VMFA-122 Crusaders · VFA-14 Tophatters · VFA-31 Tomcatters |
| F/A-18F Super Hornet | VMFA(AW)-224 Bengals · VMFA(AW)-225 Vikings · VFA-41 Black Aces |
| EA-18G Growler | USMC VMFA(AW)-225 Vikings · VAQ-132 Scorpions · VAQ-136 Gauntlets |
| A-10C Thunderbolt II | USAF Two-Tone Grey · FlightGear Grey (legacy) · 75th FS Tigersharks |
| E-2D Hawkeye | US Navy Grey · VAW-125 Tigertails · VAW-117 Wallbangers |

Every jet now has animated control surfaces. The F-16C stabilator travel looks small.

### Helos pack
| Aircraft | Liveries |
|---|---|
| UH-60M Black Hawk | 7 liveries, ESSS pylons |
| UH-60J Rescue | — |
| MH-60R Seahawk | — |
| CH-46E Sea Knight | — |
| AH-64D Apache Longbow | US Army |
| AH-1Z Viper | USMC Light Grey · Sharkmouth Squadron |

The rotor disc tilts with the cyclic, up to 8 degrees.

## Install
1. Close the game. You need **BepInEx 5** installed.
2. If you had an older version, delete the old `US_*.dll` files from `Nuclear Option/BepInEx/plugins/` and the old `US_*.cfg` files from `Nuclear Option/BepInEx/config/`.
3. Unzip the pack and copy every `.dll` from its `plugins/` folder into `Nuclear Option/BepInEx/plugins/`.
4. Start the game. Everyone in a multiplayer session needs the same DLLs.

Unit details, liveries and settings are in `README.md` inside each zip.

## Changelog
- **v9.3:** Working control surfaces on all 10 jets, with paired directions fixed. Restores moving surfaces on the A-10C, F-16C, F/A-18E, F/A-18F, EA-18G and F-15C, and fixes surface directions on the YF-23 and E-2D. F-35C and F-35E unchanged. Liveries identical to v9.1. Helos unchanged at v8.7.
- **v9.1:** 17 new squadron liveries, so every jet has at least three skins in the hangar picker. Helos unchanged at v8.7.

---

## Credits
Models are open-licensed community models. Each zip includes the licence texts in `licenses/<unit>/`. GPL sources are at the linked repositories.
- **F-35C / F-35E:** FlightGear F-35A Lightning II by VooDoo and the FGUK team, Petar Jedvaj, Detlef Faber, F-GTUX, Paolo Amoroso ([PaoloAmoroso/F-35A](https://github.com/PaoloAmoroso/F-35A)), GPL-2.0
- **F-15C:** Zaretto (Richard Harrison), FlightGear F-15 ([Zaretto/F-15](https://github.com/Zaretto/F-15)), GPL-2.0
- **F-16C:** NikolaiVChr / OPRF, FlightGear F-16 ([NikolaiVChr/f16](https://github.com/NikolaiVChr/f16)), GPL-2.0
- **YF-23:** Lee Elliott, FlightGear YF-23 ([FGMEMBERS/YF-23](https://github.com/FGMEMBERS/YF-23)), GPL-2.0
- **F/A-18E, F/A-18F, EA-18G:** FGUK F/A-18C and F/A-18D Hornet for FlightGear, Mathias Froehlich, StuartC / FGUK ([FGMEMBERS/F-18C](https://github.com/FGMEMBERS/F-18C), [F-18D](https://github.com/FGMEMBERS/F-18D)), GPL-2.0
- **A-10C:** Lee Elliott, Alexis Bory and contributors, FlightGear A-10 ([l0k1/A-10](https://github.com/l0k1/A-10)), GPL-2.0
- **E-2D:** Alexis Bory, FlightGear E-2C Hawkeye (based on Emmanuel Baranger's C-2A), GPL-2.0
- **AH-64D:** FGUK AH-64/WAH-64 Apache for FlightGear ([FGMEMBERS/AH-64_Apache](https://github.com/FGMEMBERS/AH-64_Apache)), GPL-2.0
- **UH-60M:** FGUK Sikorsky UH-60 Black Hawk for FlightGear, GPL-2.0
- **UH-60J, MH-60R:** Uchi craft room / Hitoshi Uchida, FlightGear UH-60J and SH-60J ([Uchi-craft-room](https://github.com/Uchi-craft-room)), GPL-2.0+
- **AH-1Z:** AH-1W SuperCobra, Savage X3D Examples Archive (Naval Postgraduate School / Web3D Consortium), Web3D open-source licence
- **CH-46E:** "CH46e" by William Clapham (Delta3D), free use and distribution
- **Lettering:** Barlow (SIL OFL 1.1)
- **F-35C / F-35E Lightning II FCS and Surfaces** by duythinh2022-ui (https://github.com/duythinh2022-ui), included with the author's permission.
- **Advanced FCS kit** for Nuclear Option fixed-wing aircraft, by duythinh2022-ui: https://github.com/duythinh2022-ui/Advanced-FCS-kit-for-Nuclear-Options-fixed-wings-Aircraft.- Licensed under PolyForm Noncommercial 1.0.0. These packs are free.
  Required Notice: Copyright (c) 2026 duythinh2022-ui (https://github.com/duythinh2022-ui)

*Fan mod. Not affiliated with the US military, any unit shown, Shockfront Studios, or the Nuclear Option developers.*
