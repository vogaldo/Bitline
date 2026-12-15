# Bitline

**1.3.1 · A pixel art theme for KNULLI on small screens**

Ivory outlines, black backgrounds and a mustard selection bar. The default 4 × 4 grid shows 16 systems at once. [Instrucciones en español](LEEME.txt).

The reference device is the original TrimUI Brick at 1024 × 768 running KNULLI Scarab 20260511. Version 1.3.0 was tested on the handheld. The new menu typography has been checked on a computer.

[Project and previews](https://github.com/vogaldo/Bitline) · [Download Bitline 1.3.1](https://github.com/vogaldo/Bitline/raw/refs/heads/main/.github/downloads/Bitline-1.3.1.zip)

## Menu changes in 1.3.1

At 1024 × 768, menu titles and options now use Rubik, a wider font included in KNULLI. Other resolutions keep the previous fonts. Classic, Minimal and the system layouts are unchanged.

For more room on long labels, **enable full-screen menus in KNULLI**. Installing Bitline leaves the system setting untouched.

1. Press **START** and open **System Settings → Frontend Developer Options**.
2. Under **Display Settings**, set **Full Screen Menus** to **YES** and leave **Menu Font Scale** on **AUTO**.
3. Restart the handheld and press **START** to check the menu.

KNULLI applies this setting to every theme. Choose **AUTO** again to restore the default window size.

## Install or update

1. If you already use Bitline, back up its folder and any custom icons on your computer, outside the themes directory. Replace the entire folder to avoid mixing versions.
2. Unzip the download. If you downloaded a source archive, rename the extracted folder to `Bitline`. Copy the single `Bitline` folder into `SHARE/themes/`. Check that `SHARE/themes/Bitline/theme.xml` and `interface.xml` are side by side.
3. Eject the card safely and insert it with the handheld turned off. If you copied over the network, restart EmulationStation after the transfer.
4. Press START, open User Interface Settings and select Bitline as the theme. Back out to apply. To roll back, switch to another theme, shut down and restore your previous folder.

## Choose a view

Open Theme Configuration and change **Game list**. Keep the menu scale and gamelist view style on Auto. If view style is hidden in Minimal, check it in Classic.

- **Bitline Classic** displays 11 rows. Detailed view displays the main game image. KNULLI can use the thumbnail when the main image field is empty. Basic view is text only.
- **Bitline Minimal** displays nine full-width rows with the same type size and selection colour. It hides game artwork and videos in the list and filtered results. The theme's launch transition shows the game title on black. Media, metadata and saves stay on the card. KNULLI controls game options, media viewers and save-state previews separately.

Pause on a long title to read it as it scrolls. A star identifies favourites in system lists. KNULLI can omit the star in Favourites and Recent.

**Systems on screen** offers 4 × 4, 5 × 4, 5 × 5, 3 × 3 and a text list. Try 3 × 3 for narrow displays.

## Search and troubleshooting

- With the default controls, press Y in a game list. Use the D-pad and A to enter letters. Press START or the check mark to apply. Cancel or B preserves the previous filter. Reset or X clears it. Accents can affect matching.
- If buttons crowd together or messages are clipped, set menu scaling to Auto. Manual zoom at 125% leaves little room for long labels.
- If artwork is missing in Classic, check the system's view setting and the image path. If only one system looks different, look for a local `theme.xml` in its ROM folder.
- For a custom system, place a transparent 232 × 144 PNG named after the system identifier in `iconos/`. Keep a backup for future updates.

## Earlier changes in 1.3.0

- Adjusted the clock, status icons, footer and keyboard for other screen shapes. Corrected the Classic scrollbar position in long lists.
- Unknown saved options fall back to Classic or the 4 × 4 grid independently. Existing valid setting keys are unchanged.
- Theme options, counters and collection labels use Spanish for Spanish locales and English otherwise.
- Added artwork for ten collections and distinguished Coleco arcade from ColecoVision. The reviewed catalogue covers 242 systems. Other collections can use the generic icon and their own name.

## Optional boot logo

The folder and handheld splash screen is part of the theme. The first boot logo is separate. [Extras/bootlogo.bmp](Extras/bootlogo.bmp) is a 1024 × 768, 24-bit bitmap for the original TrimUI Brick. Back up the original before replacing it. Read the [installation and recovery guide](Extras/README.txt). You can test Bitline without changing the boot partition.

## Credits and licenses

Bitline Panel is adapted from [Saira ExtraCondensed SemiBold](https://github.com/google/fonts/tree/main/ofl/sairaextracondensed). The uppercase widths and font name were changed. The font is distributed under the [SIL Open Font License 1.1](OFL.txt).

Bitline is an independent community project by [vogaldo](https://github.com/vogaldo), developed with AI assistance. Original XML code is licensed under MIT. Original artwork is licensed under CC BY-NC-SA 4.0. KNULLI branding and other third-party elements retain their own terms. See [licenses and attribution](LICENSE.md).
