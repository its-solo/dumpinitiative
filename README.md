# Dump Initiative

**Archived · Clean · No Modifications**

Dump Initiative is a preservation-focused arcade collection dedicated to keeping original game dumps as clean, complete, and unaltered as possible. Keep your patches, cracks and grubby hands away from the original files.

## Preservation Standard

The goal is to preserve games exactly as they were originally supplied.

No patches, cracks, modifications, injected files or unnecessary third-party additions. Original game files remain intact, without silently changing their contents or repackaging them into modified releases. Decrypted exe is an exception to this.

The intention is simple: preserve the source material as much as possible, not improve, modify or customise it. That should be done by the loader instead! The dumps contains a .loaderfile (which is a textfile) this is a pointer towards the exe files within the dumps so that your pgoram easily can find and launch the exe.

## Image Format

All titles are packaged as read-only **SquashFS** images using:

- **Compression:** Zstandard (ZSTD)
- **Compression level:** 15
- **Block size:** 128 KiB
- **Format:** Read-only SquashFS

This provides efficient storage while preserving the original directory structure and file contents, accessible without extracting the entire image.

## Compatibility

Anyone who has a loader/emulator etc can be added here, but then make sure you support the games of this project. We do not exclude anyone!

[OpenArcadeLoader](https://arcadeloader.com) supports SquashFS images and work out of the box usually.

Other loaders and launchers can also use these dumps by unpacking so it does not lock you into any loader, but they will need to implement support for the dumps themselves if they don't already support the existing. The images are supplied in their intended format and will not be modified or repackaged to accommodate individual launcher requirements.

## Collection

**DAT file coming soon.**

Additional versions and titles will be added over time. The aim is to index and preserve as much of the available material as possible.

### Archived Titles

| # | Title | Version |
|---:|---|---|
| 01 | Battle Gear 4 (Japan) | v2.03 |
| 02 | Battle Gear 4 Tuned (Japan) | v2.08 |
| 03 | Block King Ball Shooter (Japan) | v1.05 |
| 04 | Chaos Breaker (Japan) | v2.02 |
| 05 | GigaWing Generations (Japan) | v2.02 |
| 06 | Half-Life 2 - Survivor (Japan) | v2.0 |
| 07 | Harikiri Professional Baseball (Japan) | v2.07 |
| 08 | Homura (Japan) | v2.04 |
| 09 | K-On! After School Rhythm Selection (Japan) | v2.0 |
| 10 | KOF Sky Stage (Japan) | v1.00 |
| 11 | Mobile Suit Gundam Spirits of Zeon - Memory of Soldiers (Japan) | v1.01 |
| 12 | New Super Mario Bros Wii Coin World (Japan) | v1.00 |
| 13 | Raiden III (Japan) | v2.01 |
| 14 | Raiden IV (Japan) | v1.00 |
| 15 | Shikigami no Shiro III (Japan) | v2.06 |
| 16 | Spica Adventure (Japan) | v2.03 |
| 17 | Taisen Hot Gimmick 5 - Mirai Eigou (Japan) | v2.04 |
| 18 | Tetris The Grand Master 3 - Terror-Instinct (Japan) | v2.01 |
| 19 | The King of Fighters '98 - Ultimate Match (Japan) | v1.00 |
| 20 | Trouble Witches (Japan) | v1.00 |
| 21 | Usagi - Yasei no Toupai Online (Japan) | v2.04 |
| 22 | Valve Limit R (Japan) | v1.34 |
| 23 | Won!Tertainment Music Channel (Japan) | v1.00 |

---

**Free for everyone.**

*Preserve the original. Leave the modifications out.*

*We do not distribute copyrighted material, nor do we know where to find it.*
