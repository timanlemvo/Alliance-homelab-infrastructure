# Tradeoffs: DFIR Lab

## Two VMs instead of four

I built Kali, Ubuntu with SIFT, Tsurugi, and Arch with ArchStrike. Kali is aimed at offensive work, and Tsurugi already covered what SIFT was used for, so both were deleted.

**Gain:** About 180GB back, and half the upkeep.
**Cost:** Memory forensics and timeline tools have to be installed again if a case needs them.

## Tsurugi's upgrade limit

It ships its own patched version of a forensic library, so a full distribution upgrade breaks Autopsy. Normal package updates are fine. The cost is staying on the version it ships with.

## ArchStrike on current Arch

Old installer images failed against current repositories. Adding the security repositories to a fresh Arch install worked. The cost is more manual setup.

## Strict isolation

**Gain:** A mistake or a hostile file stays on that segment.
**Cost:** Everything a VM needs has to be allowed one by one.

## One evidence store

A single external drive holds the case files. It is simple, and it is one copy. A second copy with checksums is still to do.
