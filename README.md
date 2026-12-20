# Minecraft Totem Maker

A browser-based generator for custom **Minecraft Bedrock Edition** Totem of Undying resource packs.

![Minecraft Totem Maker screenshot](https://github.com/user-attachments/assets/498f8bb4-ebd5-419d-85b2-d0940e2cf417)

## Features

- **2D totem mode:** Turn any image into a totem texture.
- **3D player-skin mode:** Create a 3D totem from a standard Minecraft player skin.
- **Skin size support:** Accepts 64 x 64 and 128 x 128 player skins.
- **Arm styles:** Choose between normal and slim arms in 3D mode.
- **Image cropping:** Crop uploaded images with an interactive square crop tool.
- **Custom pack details:** Set the resource pack name, description, and icon.
- **Automatic conversion:** Converts supported uploaded images to PNG.
- **Automatic manifest UUIDs:** Generates a separate UUID for each downloaded pack.
- **支持中文:** 自适应语言切换。
- **No backend:** Everything runs locally in the browser and produces a `.mcpack` file.

## Try It

Open the GitHub Pages deployment:

**https://xilillusion.github.io/Minecraft-Totem-Maker/**

or the Cloudflare Pages:

**https://minecraft-totem-maker.pages.dev/**

You can also run the static site locally.

## Usage

### 2D image mode

1. Select **2D Image**.
2. Upload a totem image.
3. Optionally upload and crop a pack icon.
4. Optionally set the pack name and description.
5. Select **Download** to save the `.mcpack` file.

### 3D player-skin mode

1. Select **3D Player Skin**.
2. Upload a 64 x 64 or 128 x 128 Minecraft skin.
3. Choose the **Normal** or **Slim** arm style.
4. Optionally upload a pack icon. If no icon is supplied, the generator uses a player-head view from the skin.
5. Optionally set the pack name and description.
6. Select **Download** to save the `.mcpack` file.

### Import into Minecraft Bedrock Edition

1. Open the downloaded `.mcpack` file.
2. Minecraft should import the resource pack automatically.
3. Enable the pack from **Settings > Storage > Resource Packs** or the resource-pack selection screen.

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

## Contributing

Contributions are welcome. For changes or bug reports, open an issue or submit a pull request.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

## References

- [JSZip](https://stuk.github.io/jszip/)
- [3D Totem Generator by Asaki Yuki](https://github.com/AsakiYuki/3d-totem-generator)