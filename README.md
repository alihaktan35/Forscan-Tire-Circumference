# Forscan Tire Circumference

![Tire Circumference Calculator: 215/55 R17 to 225/45 R18 gives 2010 mm](assets/cover.webp)

A small web calculator for the **"Tire Circumference, mm"** setting in a Ford's body control module (BdyCM), as shown in [FORScan](https://forscan.org/). Enter your current tire size, the value stored now, and the new tire size. It gives you the new value to write.

**Live app: [ahsdev.com.tr/ftc](https://ahsdev.com.tr/ftc/)**

It runs in the browser: one HTML file with no build step, dependencies or tracking.

## Features

- Gives the new circumference value from the old and new tire sizes
- Shows how much bigger or smaller the new tire is in %, with a warning above ±3 %
- Draws both tires side by side at their real relative size
- Compares diameter, sidewall height and wheel turns per km
- Writes out the calculation step by step
- Shows how wrong the speedometer would be if you keep the old value
- Copy, swap and reset buttons, plus quick buttons for common sizes
- **English / Türkçe** switch. FORScan's setting names, such as "Tire Circumference, mm" and BdyCM, stay in English in both languages, the way FORScan shows them.
- **Night mode** toggle. By default it follows your system's light or dark setting.
- Remembers your inputs, language and theme in your browser (`localStorage`)
- Works on phones

## How it works

The value stored in the module is the tire's **rolling circumference**: the distance it covers in one turn under the car's weight. That is about 2–4 % less than the circumference worked out from the size on the tire. So the calculator doesn't guess that difference. It scales your current stored value by how much the tire's size changes:

```
diameter      = rim × 25.4 + 2 × width × aspect / 100      (mm)
circumference = π × diameter
new value     = old value × new circumference / old circumference
```

**Example:** going from 215/55 R17 with 2036 mm stored to 225/45 R18:

| | 215/55 R17 | 225/45 R18 |
|---|---:|---:|
| Diameter | 668.3 mm | 659.7 mm |
| Circumference | 2099.5 mm | 2072.5 mm |
| **Stored value** | **2036 mm** | **2010 mm** |

## Usage

Use the live app at **https://ahsdev.com.tr/ftc/**, or open `index.html` in any browser.

1. In FORScan, read the BdyCM configuration and note **Tire Circumference, mm**.
2. Enter your current tire size (for example `215/55 R17`) and that value.
3. Enter the new tire size.
4. Write the new value back to the BdyCM in FORScan.
5. Compare the speedometer with a GPS speed at a steady speed.

Tire sizes can be written as `225/45 R18`, `225/45R18`, `225/45/18`, `P225/45R18` or `LT265/70R17`. You can also paste the full sidewall marking, such as `225/45 ZR18 94W XL`. The load index, speed rating and XL are ignored.

### Hosting your own copy

Upload `index.html` to any web server. For GitHub Pages: in your fork, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder.

## Disclaimer

The results come from the tire's nominal size. Real tires vary a little by brand, model and wear. Changes over about ±3 % can affect ABS, stability control, adaptive cruise control and how accurate the speedometer is, and the tire may not be approved for your car. You change module settings at your own risk. Back up your original configuration in FORScan before writing anything.

This project has no connection to Ford Motor Company or the FORScan developers.

## License

[MIT](LICENSE)
