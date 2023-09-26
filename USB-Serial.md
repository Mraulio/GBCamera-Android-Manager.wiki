In this part of the app you have the USB connections functionalities. [Here](https://github.com/mik3y/usb-serial-for-android) you can find the library used for the usb serial communication.\

There are 3 USB related features:
* Receiving tile data over an [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator).
* Printing to a real Game Boy Printer.
* Extracting a save file from a camera using a [GBxCart](https://www.gbxcart.com/).\

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/bda8a4c4-d24b-490a-90a2-8a1d0e2e83f9)
\

## Arduino Printer Emulator
The [Arduino Printer Emulator](https://github.com/mofosyne/arduino-gameboy-printer-emulator) is probably the cheapest way of extracting images from a camera, and many other games, and fairly easy project to make and well documented (it was my first ever experience with an Arduino project, and my main way of extracting GB Camera images for a long time). As the name says it emulates being a Game Boy Printer, receiving the images data that you can decode later. 


## Print to Arduino - GBP
The functions in this tab are just for printing a test banner. You can print any image directly from the gallery.


## GBxCart
If you own a [GBxCart](https://www.gbxcart.com/) device you can use this app to extract the camera cart RAM and get a .sav file containing the camera images. That save file will be stored in _Download/GBCamera Manager/Save dumps_. After the dump is completed the app will extract all images from the save, showing the actual images from the camera gallery. You can also select using the checkboxes to show the **_Last seen_** image from the sensor, which is also stored in the RAM, and the **_Deleted images_**, as the camera doesn't actually delete images until you overwrite them with another. Learn more about that [here](https://github.com/Raphael-Boichot/Inject-pictures-in-your-Game-Boy-Camera-saves#part-1-injecting-custom-pictures-into-the-save).

Also if you own a custom camera flashcart with [Photo!](https://github.com/untoxa/gb-photo) ROM flashed into it you can extract the full 1MB ROM containing the 7 save banks. The files will be stored in _Download/GBCamera Manager/Photo ROM dumps/..._, creating a folder for each dump that contains the full 1MB file, and that file divided in the rom itself (first 128KB) and the valid save banks.
After the dump is finished the app will extract all images contained in the available save banks, and you can add the images to the gallery or delete the whole dump folder if you want.


**IMPORTANT**: you must open the app from the popup when connecting the usb device to your phone to create the connection.