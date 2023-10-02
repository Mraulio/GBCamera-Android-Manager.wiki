This is the main part of the app, where you can see, edit, save, share, print... your images.
First time you open the app you will see this on screen:

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/caa9f3d0-200b-49e7-89f7-cbb1af62d779)

To add images you may go to the [Import](Import) or [USB Serial](USB-Serial) tabs.

## Navigation
Depending on the number of images you have in the gallery and the _Images per page_ [setting](Settings#select-images-per-page) you will see the current page and total number of pages at the bottom of the gallery screen.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/22e0289a-635c-4ed3-bbb7-cb2c6a9a620b)

### Moving one page
Using these buttons you can move to the **Next** or **Previous** pages on the gallery.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/f4d114ef-19b9-4ae7-8235-d926935961b1)

### Moving to First/Last page
Using these buttons you can move to the **First** or **Last** pages on the gallery.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/82d7a2db-d47c-4415-9bfa-94f44d378373)

### Free navigation
Touching the pagination numbers opens a **Page selector**. Move it and press the page number where you want to go.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/c23ba17e-1891-4d38-8b8f-4f9bda728f15)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/c6f35bdc-9b46-40c8-9911-8b2c00114de8)

## Editing an image
When touching an image a dialog will open, showing different options. Some buttons are not active by default, go to [Settings](Settings) to activate them.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/ee5650a4-62fb-4ca7-bb4e-3cb5d918e067)

**1. Save.** Saves the image in the [selected format and size](Settings#export-as-txtpng), _.png_ (_Pictures/GBCamera Manager_) or _.txt_ (_Download/GBCamera Manager/Hex images_).

**2. Share.** Shares the image in _.png_, in the selected export size.

**3. Crop frame.** Select it to remove the frame on a _.png_ save/share.

**4. Show frames/palettes.** Changes between the Palette or Frame selector below.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/00732e7e-e642-46bc-ac70-fea4e84c6b41" width="350"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/dd55aa0f-21d6-42de-8db4-3142120ff19c" width="350"/>

**5. Frame palette edit mode.** Activate it to edit the _Frame_ palette colors and invert settings. While it's active the palette of the actual image and the frame can be different. If not active the image palette will be the one showing.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/32a6af37-1987-495d-a051-9425eefe0576)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/2f02ab16-6b4e-4f72-9e0c-911b96737c83)

* Tip: The selected palette has a border of different color:

  *  _Grey_: image palette.
  *  _Light Brown_: frame palette.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/ecf7ae06-6360-4f94-8cad-c4b824cc6a58)
  * If both image and frame use the same palette, a _Dark Brown_ color will be shown:

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/6505c36b-e362-415f-808a-cd4336169fd6)

**6. Invert palette.** Inverts the order of the palette colors.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/603faacb-5d7b-427a-af5b-78df92c5171b)


**7. Rotate.** Rotates the image 90ª clockwise (0º, 90º, 180º, 270º, and back to 0º).

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/49b83095-ab99-41ec-a67b-add72c1574a7)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/183afdba-17e0-44dd-87e7-df78948717f6)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/1897d63f-17dc-4a42-b850-8bb80b3cdeb0)

**8. Print.** Prints to a real Game Boy Printer. See below.

**9. Paperize.** Simulates a Game Boy Printer paper print. See below.

**10. Palettes/Frames selector.** Area that shows the _Palettes_ or _Frames_ to select from.

**11. Image.** Shows the image and has 2 functions:
 * _Single tap_: Opens the image in a bigger window, showing also the image's name.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/1d46888c-d22f-4cdb-bc2a-a102c12ba4d6)

 * _Double tap_: Adds/Removes the **Favourite** tag. See below.

## Selection Mode.
You can select multiple images by performing a _long press_ on any image. A _Dark Blue_ border will surround the selected images and the **Back floating button** will show up. Once you are in selection mode you can tap any image to select/unselect it. You can also do a _long press_ on another image and every image between the first and that one will be selected. The text on top will tell you the number of images selected.

Press the **Back floating button** to exit selection mode.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/aa3203ef-af0f-40c7-ad50-108b894e28d0)

This mode is needed for other features like **Deleting**, making **HDR** or **GIF**, exporting a **JSON Backup** or editing multiple images at once.

## Menu.
You can access the _Menu_ with the 3 dots on the to right of the Gallery. There are several options you can access from there.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/c58a254d-82f7-4295-b424-ea60241561c3)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/a53ce747-54c5-43b3-bcad-b9c047efa323)

## Editing and sharing multiple images.
If there are 2 or more images selected you can go to the _Menu_ and select **Edit selected**. The window will open as before, but showing the list of selected images below the image.

You can change the showing image by selecting the desired image. The selected palettes, frames or other settings will change accordingly to the selected image.

Any change you do in this mode will apply to all the selected images. You can also download, share or print all images at once with the respective buttons.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/bf13964d-74f0-4315-a0f6-4fee1a6e2791" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/b26ddc43-fb2e-4d49-bd32-c380a72372ce" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/7b47de1a-02a9-4c4b-b9e3-3cd183b2fe7f" width="300"/>

## Deleting images.
You can delete images by selecting them, going to the _Menu_ and selecting **DELETE**. A window will appear, showing the selected images as a security measure before confirming.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/ba117609-3f94-4eb5-909e-667391a3c837)

## Tags.
Tags are still WIP, and only one is available, the **Favourite** tag. If you [import](import) a json file from the gallery web app the imported tags will still be stored internally, but right now you can't access them.

### Adding/removing the Favourite tag.
Open an image (also works on multi selection) and double tap it. A _pink_ frame will show that the image has the tag active. Double tap again to remove the tag.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/e03a5f33-5716-46f3-b280-107092da7c95)

## Filtering images.
On the _Menu_ there is an option to **Filter favorites**. If active you can remove the filter on the same place.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/73d4d749-37fa-4ee4-b54e-264615722e8c)

## Printing to Game Boy Printer.
You can print any image to a real Game Boy Printer. Go to the USB Serial [wiki](https://github.com/Mraulio/GBCamera-Android-Manager/wiki/USB-Serial#print-to-arduino---gbp) to learn how to connect it. Once the Arduino board and the printer are properly connected, you can use the **Print** button to send the data to the printer. Multi printing is also available.

A window will appear showing some debug messages like the number of images to print and prints needed. Also the GB Printer response bytes will be written on the screen. If everything is fine you will see a similar output to this one (with 81, 00...). If not check below for the possible errors and how to fix them.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/258b5fde-a71f-4671-a8dc-2922051358cd" width="350"/>

![print_gif_git](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/9e3e6a9d-5a51-471c-8494-04ec1e7eceb4)

### Possible errors.
If the printer response bytes are not the previous ones then you may have different problems:

* Arduino board not in Printer interface mode. A message similar to this one means that if you are using the _Printer Emulator_ code in your Arduino, it is not in the _Printer interface mode_ needed for this feature. check that your GB Printer is ON and reset your Arduino board or reconnect it.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/73c286ae-1175-487b-af01-173af5f140bc" width="350"/>

* Printer is not well connected/other. If you receive _FF_ as response bytes your printer may not be properly connected, or busy. Check your link cable and try again.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/00014fc0-9779-4fab-803f-641227e7e12e" width="350"/>

## Paperizing.
This feature implements the [Gameboy Printer Paper simulator by Raphaël Boichot](https://github.com/Raphael-Boichot/GameboyPrinterPaperSimulation). 

Use the **Paperize** button and a new window will appear. You will see 6 default colors, a _Custom Paper color_ image (if selected you can tap on it again to open a color selector). Press the **Process/Print** button (translation depends on the app's version) and after some loading time the processed image will show with an animation. You can then save it to _Pictures/GBCamera Manager_. This feature is not available on multi selection right now as it's very slow.

By default the paper simulator shows as a real Game Boy Printer print, with the serrated borders. If you only want the image check the **Only image** checkbox.

<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/4f54baae-b93f-4533-af22-4da14ce39cd5" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/17ca55e2-0189-4635-aa54-54376c7891ed" width="300"/>
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/3b1167fc-274a-4578-9146-ea4866f91763" width="300"/>

![ezgif com-resize](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/b736c120-2356-4c3f-8794-96e899de6f5c)

## Average (HDR)!
This feature combines does an average of the color on every pixel of the selected images.
Select the images you want to average, go to the _Menu_ and select **Average**. All selected images must have the same size for this to work, or else a toast with an error will appear.

![average_gif_git](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/1ba70428-4c9e-44d4-be32-3f6e6ce4fe9e)
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/b3a56a35-4ec1-4616-aef0-b0956042fbc9" width="500"/>

You can then save it to _Pictures/GBCamera Manager_. You can crop the frame out when saving by checking the **Crop** checkbox.

## Animate (GIF)!
You can do animations with the selected images, that will be saved as a _.gif_ file into _Pictures/GBCamera Manager_.
Select the images you want to animate, go to _Menu_ and press **Animate**.

A new window will appear after loading the animation. You will see it and reprocess it. You have different options, like **Loop** and a scrollbar with the desired **FPS** (from 1 to 30 fps). Press the **Reload** button to reprocess the animation, or the **Save** button to save it.

![gif_git_](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/da646099-3b16-4b01-9c1d-68e0fdc930de)
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/db162230-25e7-43c4-b31e-9df646e4d115" width="500"/>

## JSON Backup.

You can make a **Json Backup** selecting that option on the _Menu_ when you have one or more images selected.
It will create a .json file inside _Download/GBCamera Manager/Images json/_, which contains all the images data (palette, frame, rotation, tag...) and you can import in the [Import](Import) tab or into the [gallery web app[(https://herrzatacke.github.io/gb-printer-web/#/gallery/).