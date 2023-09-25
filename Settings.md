The settings tabs has several options to choose from, which are persistent between app sessions. The _show button_ options are there because not everyone will use the Print, _Paperize_ or Rotate options, and this helps having a less crammed UI.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/edb72f79-55b9-4efe-ba9b-876b0dc89ef7)

### Export as TXT/PNG
Sets the format in which the image from the gallery will be saved when downloading it.
* **Export as TXT** saves as a .txt file inside _Download/GBCamera Manager/Hex images_ folder, in tile data format.
* **Export as PNG** saves as a .png image at the selected size (see below) inside _Pictures/GBCamera Manager_.

### PNG size
Sets the multiplier factor for a png download, being 1x the stock 160xXXX size (an usual framed image is 160x144, but you may have images with different height).
This selector is disabled if _Export as TXT_ is selected.

### Select images per page
Sets the number of images to show on each Gallery page. Can choose between 6, 9, 12, 15, 18 or 30.

### Language
Sets the app's language, needing a restart to apply. As for now you can choose between (showing translators next to language):
* English (me)
* Spanish (me)
* German (Andreas Hahn ([HerrZatacke](https://github.com/HerrZatacke)) and _Kuddel_ from the [Game Boy Camera Discord](http://gameboy.camera))
* French ([Raphaël Boichot](https://github.com/Raphael-Boichot))
* Brazilian Portuguese ([Rafael Zenaro](https://github.com/zenaro147))

Many thanks to the translators!
You can help having other languages by editing and submitting the [strings.xml](https://github.com/Mraulio/GBCamera-Android-Manager/blob/main/app/src/main/res/values/strings.xml) file.

### Show Print Button
Shows or hides the Print button from the Image dialog. This button prints to a real Game Boy Printer using an arduino board as an interface (more on [Gallery](Gallery)). Also compatible with [Arduino Gameboy Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator#download-via-android-app-and-use-the-arduino-as-a-generic-output-interface-for-the-game-boy-printer-external-project) starting version [V3.3.0](https://github.com/mofosyne/arduino-gameboy-printer-emulator/releases/tag/v3.3.0).

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/b9209ab2-0ab6-4b7c-ab27-0ffa266c832e)

### Show Paperize Button
Shows or hides the Paperize button, which _paperizes_ an image using Raphaël Boichot's [Gameboy Printer Paper Simulation](https://github.com/Raphael-Boichot/GameboyPrinterPaperSimulation#gameboy-printer-paper-simulation) (more on [Gallery](Gallery)).

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/33c32dd3-1c06-49ed-85a9-f70eba3f240d)

### Show Rotation button
Shows or hides the Rotate button, which rotates an image 90º clockwise (more on [Gallery](Gallery)).

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/9b1b740c-4d9f-49ec-9368-88e56aa658cb)

### Check for a valid .sav when importing/extracting
This check for the _Magic_ bytes in a sav file. This is something you usually want, but you can disable it to import corrupted/glitched saves, saves from the development Game Boy Camera cart... 

### Other
At the bottom of the Settings there is a hint telling where the images/files are stored in your phone.