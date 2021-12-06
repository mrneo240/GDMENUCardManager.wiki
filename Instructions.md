# How to setup and use **openMenu**

### Notes!
* NTSC-U (USA) & PAL commercially released retail games should all have Boxart or Metadata, 
  * If any NTSC-U (USA) or PAL game is missing Boxart or Metadata please file an issue here: [https://github.com/mrneo240/openmenu/issues](https://github.com/mrneo240/openmenu/issues)
* NTSC-J (Japan) Games are starting to be included with Boxart and Metadata, if your game is missing file an issue here: [https://github.com/mrneo240/openmenu/issues](https://github.com/mrneo240/openmenu/issues)
* Homebrew, Indie & Unreleased games currently are not tracked. Effort is ongoing to include them.

## Instructions
* Convert your gdemu sd card to using the GDMENU GDI [https://gdemu.wordpress.com/links/](https://gdemu.wordpress.com/links/)
  * (optionally backup your 01 folder) Replace 01 folder with the contents of the GDMENU GDI
* Download and extract the current **[Asset Pack](https://www.mediafire.com/folder/ocj3noyzuq5t7/DAT_latest)** into the **tools/menu_data/** folder where you extracted GDMENUCardManager
* Download and extract the current Latest openMenu Release from either **[Github](https://github.com/mrneo240/openmenu/releases/)** OR **[Mediafire](https://www.mediafire.com/folder/r09mjrs31k6nl/releases)** into where you extracted GDMENUCardManager
  * Ensure BOX.DAT, ICON.DAT, META.DAT are in the **tools/menu_data/** folder
* Run GDMENUCardManager
  * Setup your card with GDIs (CDI and anything else are not supported currently, but may work)
  * Save
* Use your GDEMU Dreamcast as normal
