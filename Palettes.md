Here you can manage your palettes, creating new ones, deleting or exporting them. By default the app comes with several palettes that you can find [here](https://www.npmjs.com/package/gb-palettes)\
You can see here the id of the palette under each one.\
<img src="https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/a1413a9b-9bf8-4d2f-9d9e-60586dea2470" width="300"/>
## Adding new palettes
There are 2 ways of adding new palettes, showing a dialog:

* Palette from b&w base. Press the _Add palette_ button.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/2848a34f-7877-4ae7-b854-f6f495e8aafe)

* Use existing palette as a base. Press the desired existing palette to use as a base for the new one.
\
When adding a new palette, a dialog will appear, 
You will see:
* An EditText on top, to name the palette. The new palette frame must not exist previously, and it's recommended to use lowercase and no blank spaces. If the name already exists it will turn red as a warning.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/488cebf0-7131-4fea-84e7-ebce21b4413e)
* The preview image, with the colors of the palette you are creating. The preview image will be the last image seen from the gallery (or the first one if you haven't opened an image in this session). If there are no images in the gallery, a default frame will appear.
* The 4 colors of the palette, both in hexadecimal and as a color preview.
* The _Save_ button.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/b62c64bc-7aab-4994-ad5d-6dbaca2dc897)
\
\
**You can change a color in 2 different ways:**
* Manually editing the hexadecimal code. The color will auto update when it's a valid code.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/4b347924-4c50-48b2-a1fd-47d3a9187b2d)
* Touching the color you want to change. That will open a Color Picker (using [this library](https://github.com/QuadFlask/colorpicker)). There you can select the desired color, press _OK_ to save it.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/ebb0cd0c-27ab-4714-9448-64afdbd4a03b)

Remember to change the new palette name, and press _Save_ to add it at the bottom of the list of palettes. Now you can use it on the gallery!\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/96492e56-cedf-4734-a079-a2775bda6b5a)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/60b73586-8c64-46f3-b820-b6b21301b7b0)


If you don't want to save the palette just press outside the dialog or _back_ to close it.

### Exporting the palettes
You can export to _Download/GBCamera Manager/Palettes json_ a json file containing the palettes data. You can share it, import it in the [Import](Import) tab, or import it into the [web app](https://herrzatacke.github.io/gb-printer-web/#/palettes).

### Deleting palettes
You can delete an existing palette by performing a _long press_ on it. A dialog will appear showing a delete message with the selected palette as a security measure. You can't delete default palettes.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/4850d869-7dc1-4944-90e7-d9b04867f10f)
\
If a gallery image is using the deleted palette (either on the image itself or the frame), that image will be changed to the first **bw** palette.\
![ezgif com-optimize](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/932056b1-53c8-4772-b002-88528b0c865a)

