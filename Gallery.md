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

**1. Save.** Saves the image in the [selected format and size](Settings#export-as-txtpng), _.png_ or _.txt_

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

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/10f41fb2-9d7f-46a4-8607-f5e93b43c0b7)


Press the **Back floating button** to exit selection mode.
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/840ac3f1-56e3-4a2e-8065-242e8bee150d)


This mode is needed for other features like **Deleting**, making **HDR** or **GIF**, exporting a **JSON Backup** or editing multiple images at once.

## Menu.
You can access the _Menu_ with the 3 dots on the to right of the Gallery. There are several options you can access from there.

![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/c58a254d-82f7-4295-b424-ea60241561c3)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/a53ce747-54c5-43b3-bcad-b9c047efa323)


## Printing to Game Boy Printer.

## Paperizing.

## Deleting images.
You can delete images by selecting them 
## Tags.
* Favourite

## Filtering images.

## Average (HDR)!

## Animate (GIF)!

## JSON Backup.