<p align="center">
  <img src="preview/Bitline.png" alt="Bitline 1.3.1" width="496">
</p>

<h3 align="center">A pixel art theme for KNULLI on small handhelds</h3>

<p align="center">
  <strong><a href="https://github.com/vogaldo/Bitline/raw/refs/heads/main/.github/downloads/Bitline-1.3.1.zip">Download Bitline 1.3.1</a></strong> ·
  <a href="../LEEME.txt">Instrucciones en español</a> ·
  <a href="../README.md">English guide</a>
</p>

Bitline puts 16 systems on one screen. Each has a pixel art icon and a short label. Ivory outlines stand out against black, and a mustard cursor shows where you are.

<p align="center">
  <a href="preview/01-Systems-4x4.png"><img src="preview/01-Systems-4x4.png" width="700" alt="The default 4 × 4 grid with Game Boy selected"></a>
</p>

These previews simulate **Bitline 1.3.1** on the original **TrimUI Brick** at 1024 × 768 with KNULLI Scarab 20260511. Game titles, library sizes and status indicators are examples. Select any screen to see it at full size.

## Full-screen menus on the TrimUI Brick

At 1024 × 768, Bitline 1.3.1 uses Rubik for menu titles and options. KNULLI includes this wider font. The examples below show the main menu, theme settings and search keyboard with **Full Screen Menus** set to **YES**.

<p align="center">
  <a href="preview/06-Menu.png"><img src="preview/06-Menu.png" width="700" alt="Full-screen main menu with User Interface Settings selected"></a>
</p>

| Theme configuration | Game search |
|:---:|:---:|
| [![Full-screen theme configuration with Bitline Classic and the 4 × 4 grid selected](preview/04-Theme-Configuration.png)](preview/04-Theme-Configuration.png) | [![Full-screen search keyboard with BITLINE entered and the check mark selected](preview/05-Search.png)](preview/05-Search.png) |

**Enable full-screen menus in KNULLI** to give long labels more room. Installing Bitline leaves your system settings untouched.

1. Press **START** and open **System Settings → Frontend Developer Options**.
2. Under **Display Settings**, set **Full Screen Menus** to **YES** and leave **Menu Font Scale** on **AUTO**.
3. Restart the handheld and press **START** to check the menu.

KNULLI applies this setting to every theme. Set **Full Screen Menus** back to **AUTO** to restore the default window size.

To search a game list, press **Y**. Use the D-pad and **A** to enter letters, then press **START** to apply the filter. Press **X** to clear it or **B** to cancel.

## One theme, two game lists

| Classic | Minimal |
|:---:|:---:|
| [![Classic with a gameplay preview](preview/02-Classic.png)](preview/02-Classic.png) | [![Minimal with full-width game titles](preview/03-Minimal.png)](preview/03-Minimal.png) |
| Eleven rows with a game image in Detailed view. | Nine full-width rows with more room for long titles. |

Both views keep the same text size, highlight and favorite stars. Pause on a long game title to let it scroll. Minimal hides the media in the list and the theme's launch transition while leaving your files on the card. Switch back to Classic to see the artwork again.

**Bitline: The Lost ROM** is a fictional adventure made for these previews. A floppy disk with a red scarf has 120 seconds to recover the last cartridge in KNULLI.

## Installation

The new menu typography was checked on a computer. The exact layout may vary with your firmware and menu scale.

1. Download the [installable ZIP](https://github.com/vogaldo/Bitline/raw/refs/heads/main/.github/downloads/Bitline-1.3.1.zip) and unzip it. If updating, back up your previous Bitline folder outside the themes directory.
2. Copy the complete `Bitline` folder to `SHARE/themes/`. The final path must be `SHARE/themes/Bitline/theme.xml`.
3. Restart EmulationStation. Press **START**, open **User Interface Settings** and select **Bitline** as your theme.
4. In **Theme Configuration**, choose **Game list** and **Systems on screen**. Keep the menu scale and gamelist view style on **Automatic**.

## Choose a layout

Bitline includes icon mappings for 242 systems in the reviewed KNULLI catalog. Your device lists the systems available in your setup. Choose a grid or a text list. Theme options and collection labels use Spanish when KNULLI is set to Spanish and English otherwise.

| 3 × 3 | 5 × 4 |
|:---:|:---:|
| [![Nine large icons with PC Engine selected](preview/07-Systems-3x3.png)](preview/07-Systems-3x3.png) | [![Twenty systems and collections with Game Boy Advance selected](preview/08-Systems-5x4.png)](preview/08-Systems-5x4.png) |
| **5 × 5** | **Text list** |
| [![Twenty-five systems and collections with Super Nintendo selected](preview/09-Systems-5x5.png)](preview/09-Systems-5x5.png) | [![Eleven system names with Game Boy selected](preview/10-Systems-Text.png)](preview/10-Systems-Text.png) |

## Startup

The [folder and handheld loading screen](../splash.png) is part of the theme. The optional [boot logo](../Extras/bootlogo.bmp) is a separate 24-bit BMP for the original TrimUI Brick. Back up your existing file and follow the [English](../Extras/README.txt) or [Spanish](../Extras/LEEME.txt) guide if you want to use it.

## Feedback and credits

If something looks wrong, [open an issue](https://github.com/vogaldo/Bitline/issues) with your device, resolution, KNULLI version, language, layout and menu scale. A screenshot helps. Please leave out private information and game files.

An independent community theme by [vogaldo](https://github.com/vogaldo), developed with AI assistance. Bitline Panel is adapted from [Saira ExtraCondensed SemiBold](https://github.com/google/fonts/tree/main/ofl/sairaextracondensed).

The original XML is licensed under MIT, the original artwork under CC BY-NC-SA 4.0, and the font under SIL OFL 1.1. KNULLI branding and third-party marks retain their own terms. See [licenses and attribution](../LICENSE.md).
