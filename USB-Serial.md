In this part of the app you have the USB connections functionalities. [Here](https://github.com/mik3y/usb-serial-for-android) you can find the library used for the usb serial communication.

There are 3 USB related features:
* Receiving tile data over an [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator).
* Printing to a real Game Boy Printer.
* Extracting a save file from a camera using a [GBxCart](https://www.gbxcart.com/).*

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/bda8a4c4-d24b-490a-90a2-8a1d0e2e83f9)\
**IMPORTANT**: you must open the app from the popup when connecting the usb device to your phone to create the connection.

## Arduino Printer Emulator
The [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) is probably the cheapest way of extracting images from a camera, and many other games, and fairly easy project to make and well documented (it was my first ever experience with an Arduino project, and my main way of extracting GB Camera images for a long time). As the name says it emulates being a Game Boy Printer, receiving the images data that you can decode later. 
### Usage
Connect your arduino board to your phone using an OTG USB cable. Open the app from the popup and go to the USB Serial tab. Select _Arduino Printer Emulator_. A _//Connected_ message should appear. If you get some error toasts reconnect and make sure you open it from the popup. You can go to your Game Boy and start printing, and you should reveive the image data on screen.\
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/68864ed2-4e4d-4587-88d3-7803f9563b60" width="250"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/dfe511f5-0bf6-46be-9cbc-267fb7eae070" width="250"/>

You have different buttons:
* Delete: deletes the text.
* Save: saves the text to a .txt file with the current date into _Download/GBCamera Manager/Arduino Printer Hex_. That file can be imported in the [Import](Import) tab, onto the [web app](https://herrzatacke.github.io/gb-printer-web/#/import) or paste the content in [Mofosyne's RAW decoder](https://mofosyne.github.io/arduino-gameboy-printer-emulator/GameBoyPrinterDecoderJS/gameboy_printer_js_raw_decoder.html)
* Decode: decodes the current text and converts it to images. After decoding the _Add images_ button will show up.
   * Add images: adds the decoded images to the gallery.
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/434dd961-c4e7-4fa5-8538-ffee7986397a" width="250"/>


## Print to Arduino - GBP
You can print any image to the real hardware, a Game Boy Printer. The functions in this tab are just for printing a test banner. 

### Usage
You need an Arduino board flashed with the v3.3.0 or superior version of the [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) same as before, or you can also use the standalone [Printer interface](https://github.com/Raphael-Boichot/PC-to-Game-Boy-Printer-interface/blob/main/Arduino_interface/Arduino_interface.ino) by [Raphael Boichot](https://github.com/Raphael-Boichot). The link cable setup is the same for both.

Connect your arduino board to your phone using an OTG USB cable, open the app from the popup and go to the USB Serial tab. Select _Print to Arduino - GBP_.
If your board is flashed with the [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) the Game Boy Printer must be connected to the Arduino board with the link cable and the printer must be turned **ON** so the board detects it and is put in _Printing interface_ mode. If the printer is _OFF_ it won't print as the board will be in _Printer emulator_ mode. If you forgot to turn the printer ON you can just do it and reconnect the board, or just reset the arduino board.
As previously stated, you can only print a test banner here. Go to the [Gallery](Gallery) to print your images.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/be8eca44-7457-4941-b4dd-25fa205657f1" width="400"/>

## GBxCart
If you own a [GBxCart](https://www.gbxcart.com/) device you can use this app to extract the camera cart RAM and get a .sav file containing the camera images. That save file will be stored in _Download/GBCamera Manager/Save dumps_. 

### Usage 

Connect your GBxCart to the phone using an USB OTG cable. Open the app from the popup, go to _USB Serial_ and select _GBxCart_.\
The app automatically reads the cartridge's name. It will say something like GAMEBOYCAMERA. If it detects that the ROM is [Photo!](https://github.com/untoxa/gb-photo) a new button will appear to dump the full 1MB and extract the [save banks](https://github.com/untoxa/gb-photo#flash-storage).\
You can manually read the ROM name by pressing the **Read ROM Name** button. This will help in cases that the cartridge is badly connected and you can't see the name or it's corrupted, so it's recommended that there is an adequate name read before reading the RAM (corrupted name means corrupted extracted save file almost certainly).

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/4e9419d8-9a2c-4b8a-8711-6fe81ae05ec2" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/008bc9ee-8548-4a1b-b94b-824a36cf236d" width="300"/>

#### Reading and saving the RAM/ROM and getting the images.
Press the **Read and Save RAM** button. The RAM extraction will begin and you will see a percentage. When it gets to 100% the save file is created and the app will extract all images from it, showing the actual images from the camera gallery. You can also use the checkboxes to show the **_Last seen_** image from the sensor, which is also stored in the RAM, and the **_Deleted images_**, as the camera doesn't actually delete images until you overwrite them with another. Learn more about that [here](https://github.com/Raphael-Boichot/Inject-pictures-in-your-Game-Boy-Camera-saves#part-1-injecting-custom-pictures-into-the-save).\
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/6a39b194-f876-4b62-9307-243dea088439" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/64a951cd-0ff5-414d-83cb-d860be1ae3f7" width="300"/>

You can now add the images to the app's gallery using the green **Add images** button, or delete the save file using the red **Delete sav** button (in case it's corrupted or you just don't want to keep the file after adding the images to the gallery).

Also if you own a custom camera flashcart with [Photo!](https://github.com/untoxa/gb-photo) ROM flashed into it you can extract the full 1MB ROM containing the 7 save banks using the **Dump full Photo! ROM** button (takes about 1 min or less). The files will be stored in _Download/GBCamera Manager/Photo ROM dumps/..._, creating a folder for each dump that contains the full 1MB file, and that file divided in the rom itself (first 128KB) and the valid save banks.\
After the dump is finished the app will extract all images contained in the available save banks, and you can add the images to the gallery using the green **Add images** button or delete the whole dump folder if you want (like in case it's corrupted) using the red **Delete folder** button. You can also use the checkboxes here to show/hide the _Last seen_ or _Deleted_ images.
\
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/a4959482-2380-48c9-855c-dc2f5786eb99" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/af7f069b-d96d-4c99-96cf-6d0b0e0d2ee7" width="300"/>

As always, if any image already exists in the app's gallery (checked by its identifier hash), it will appear with a red name and won't be added again to the gallery.\
If you experience any problem with this please open an Issue or come discuss it on the [Discord](http://gameboy.camera/), not every combination of Android phone/Android version/GBxCart version has been tested.

*There is a problem more likely to appear on newer/faster phones, getting some corruption in the extracted data. Working on fixing that.