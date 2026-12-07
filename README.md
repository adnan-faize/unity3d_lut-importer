# Unity3D LUT Importer

A lightweight Unity Editor tool written in C# that lets you import, preview, and convert `.cube` Look-Up Table (LUT) files of any resolution directly into native `Texture2D` or `Texture3D` assets.

Also available as a ready-to-import `.unitypackage` on [itch.io](https://nandeee-753.itch.io/lut-importer-for-unity3d).

---

## Features

- **Native `.cube` Support:** Drag and drop standard `.cube` LUT files directly into your Unity `Assets` folder.
- **Any LUT Size:** Supports arbitrary LUT dimensions (e.g., 16x16x16, 32x32x32, 64x64x64).
- **2D & 3D Texture Generation:** Export the imported LUT as either a `Texture2D` strip (ideal for URP Color Lookup) or a `Texture3D` asset.
- **Inspector Preview:** Preview imported LUT textures directly inside the Unity Inspector.
- **URP Ready:** Seamless integration with Unity's Universal Render Pipeline (URP) Post-Processing `Color Lookup` volume override.

---

## Installation

### Option 1 — Via `.unitypackage` (Recommended)
1. Download `LUT Importer v.1.0.unitypackage` from the [itch.io release page](https://nandeee-753.itch.io/lut-importer-for-unity3d).
2. In Unity, go to **Assets > Import Package > Custom Package...** and select the downloaded file.

### Option 2 — Via Git / Manual Copy
Clone this repository or copy the `Editor` scripts directly into your project's `Assets/` folder:
```bash
git clone [https://github.com/adnan-faize/unity3d_lut-importer.git](https://github.com/adnan-faize/unity3d_lut-importer.git)
```

## Usage

### General Import Workflow
1. Drag and drop your .cube file into your Unity Assets folder.
2. Select the imported .cube asset to open its custom Inspector settings.
3. Choose whether to generate a 2D Texture or 3D Texture and click Apply.

### Using with URP Volume Profile (Color Lookup)
1. Drag and drop your .cube file into your Unity Assets folder.
2. Ensure the dimension of your .cube file matches the Grading Mode / LUT Size configured in your URP Asset settings (e.g., 32).
3. In the .cube asset Inspector, select Generate 2D Texture and apply the changes.
4. Select your Volume Profile, add or open the Color Lookup override, and assign your imported LUT asset to the Lookup Texture field.
