# MajorMUD Reset

If you do not understand the difference between these two options and you just know that you want a complete 'MajorMUD reset' then take a full backup of 
your system and choose the second option: full reset.

## Partial Reset

If you wish to reset all of the users on your board while maintaining the current map environment, follow these steps:

```
📌 NOTE
Only choose this option if you *KNOW WHAT YOU ARE DOING* and know that you want it reset in this manner.
```

1) Copy `WCCUSERS.VIR` to `WCCUSERS.DAT`
2) Copy `WCCGANGS.VIR` to `WCCGANGS.DAT`
3) Copy `WCCBANKS.VIR` to `WCCBANKS.DAT`
4) Run the MajorMUD offline utilities and choose `clear plus data` to clear the MajorMUD plus registries and descriptions.
6) Run the BBS and IMMEDIATELY choose `C` for Clear all saved evil points on the sysop menu. NOTE: This must be done prior to anyone creating new characters.
7) Immediately following `C`, choose `CP` to clear all the saved profile information. NOTE: This must also be done prior to anyone creating new characters.
8) Choose `R` to re-index the limited items from the sysop menu.

## Full Reset

If you wish to completely reset and start from scratch, follow these steps:

1)  Before you shutdown your BBS for the last time prior to the reset, choose `C` for Clear all saved evil points on the MajorMUD sysop menu.
2)  Immediately following `C`, choose `CP` to clear all the saved profile information.
3)  Shutdown the BBS.
4)  Run the MajorMUD offline utilities and choose `clear plus data` to clear the MajorMUD plus registries and descriptions.
5)  Keep a backup copy of your WCCADDON.SYS file if you own any MajorMUD addons.
6)  If you created a `WCCMMUD.INI` file, take a backup of this file now.
7)  Write down any custom settings you may have done in your CNF options.
8)  Delete all the WCC files from your BBS directory (DEL WCC*.*)
9)  Re-install the latest version of MajorMUD using the appropriate methods and apply any newer patches.
10) Modify your CNF options as appropriate (refer to what you wrote down in step 7).
11) If you took a backup of your wccaddon.sys file, copy it into your BBS directory now.
12) If you took a backup of your wccmmud.ini file, copy it into your BBS directory now.
13) Run the BBS and IMMEDIATELY choose `C` for Clear all saved evil points on the sysop menu. NOTE: This must be done prior to anyone creating
    new characters.
14) Immediately following `C`, choose `CP` to clear all the saved profile information. NOTE: This must also be done prior to anyone creating new characters.
15) Apply all appropriate database patches.
