In this tab you can import images, palettes and frames.

# Images
## Save file
##

# Palettes
You can import a palettes json file, which you can obtain in the [Palettes](https://github.com/Mraulio/GBCamera-Android-Manager/wiki/Palettes#exporting-the-palettes) tab, or in the [gallery web app](https://herrzatacke.github.io/gb-printer-web/#/import), using the _Export palettes_ button. Select the file and hit the **_Extract file_** button to see the palettes. You can then use the **_Add palettes_** button to add them to the app. They will show on the [Palettes](Palettes) tab.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/c340f9b1-0619-4e0b-8187-d735b5df908a)\
If a palette already exists in the app (checked by the palette name id), it will show with a red rectangle around it, and you won't be able to add it again.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/3645e73e-6553-4479-b92b-2f23ad34f5e7)

# Frames
You can import frames in 2 ways:
* Importing a frames json made with the [gallery web app](https://herrzatacke.github.io/gb-printer-web/#/frames), using the _Export frames_ buttons. Using the **_Add frames_** button will add them to the app. 
\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/e098d3f1-1750-4164-bf86-b610e021bd74)

If a frame already exists (checked by the frame id), it will show with a red rectangle around it, and you won't be able to add it again.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/82ab5cb0-a029-4806-b5de-d9d5fcb9e7f4)


* Importing an image with the correct size (160x144 for regular frames, 160x224 for wild frames; upscaled images also work) and selecting the **_Add as frame_** checkbox, then pressing the **_Add frames_** button. That will show a dialog to set the new frame name.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/2ef32f94-65b6-4dae-a606-d0414d741c01)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/cfe96013-b59d-40b1-bb58-fd438c7a2448)
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/21e2a1ff-abd4-4e15-9bc3-fad8dd18d9bd)

\
You can see that the transparency is created if there was none. If the image had transparent pixels those will be kept. As the frames are applied as an overlay to the image, a transparency mask is created alongside the frame so the app can apply it properly.\
The frame name must be unique as it's used as the frame id. It also must not containt blank spaces. If there is a problem with the name the EditText will turn red and a toast with an error message will appear.\
![imagen](https://github.com/Mraulio/GBCamera-Android-Manager/assets/12874082/baa5905c-c89b-4ad2-89a9-dfc09b04642b)

### To-do
Import a !Photo ROM 1MB dump.