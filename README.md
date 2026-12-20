# Make Your Own 3D Totem
A simple web app to generate custom Minecraft Bedrock Edition Totem of Undying texture packs. Users can upload their own images and (optionally) enter pack information.

**Support both 64\*64 and 128\*128 skin**

  <img width="800" alt="ScreenShot" src="https://github.com/user-attachments/assets/498f8bb4-ebd5-419d-85b2-d0940e2cf417" />

## Introduction 
- **支持中文：** 自动识别+右上角切换中英文 (虽然感觉没有中文应该也能看得懂)

  <img width="500" alt="ScreenShot" src="https://github.com/user-attachments/assets/11144d35-0e3e-4df1-b483-f672714cea0c" />
- **Just a web:** Just run the Python server and open your browser. Also able to put this on your website
- **Compatible:** Each pack has its own UUID --multiple packages can be installed.
- **User-friendly:** Intuitive interface with a simple cropping tool.
- **Brainless:** Is your image in .png format? Does it have a size of 1 by 1? We will handle these with you.

## Usage

1. Visit https://xilillusion.github.io/Minecraft-BE-Totem-Maker/ (RECOMMENDED)

   OR https://minecraft-be-totem-maker.pages.dev/ 
   
   OR Download and run `index.html`
3. Upload your image and (optionally) a pack icon.
4. Download the generated `.mcpack` file and import it into Minecraft Bedrock Edition.

## Run Locally

This project has no build step or package dependencies.

Using Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

You can also open `index.html` directly in a browser, although a local HTTP server is recommended.

## Project Structure

```text
.
├── index.html
├── LICENSE
├── README.md
├── img/
│   └── background images
├── lib/
│   └── jszip.js
└── src/
    ├── 2Dpack.js      2D resource-pack generation
    ├── 3Dpack.js      3D skin-based resource-pack generation
    ├── background.js  Animated/background display
    ├── cropper.js     Interactive image cropping
    ├── fold.js        Pack-information section toggle
    ├── i18n.js        English and Chinese translations
    ├── pack.js        Shared PNG and UUID utilities
    ├── popup.js       Validation popup helper
    ├── preview.js     Uploaded-image previews and skin validation
    └── switch.js      2D/3D mode switching
```

## Browser Privacy

Uploaded images and generated resource packs are processed entirely in the browser. The generator does not upload user files to a server.

## References

- [JSZip](https://stuk.github.io/jszip/)
- [3D Totem Generator by Asaki Yuki](https://github.com/AsakiYuki/3d-totem-generator)
