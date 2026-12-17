# Medical QA demo | 3D kidney viewer

**John Paul Aquino · Medical Professional & Software QA Tester**

[Open the interactive demo](https://aysonaquinojp.github.io/medical-qa-demo/)

A right kidney stays a right kidney when the camera turns. Its position on the screen changes. This exercise shows how anatomical laterality can guide a software test.

## Reproduce the labeling error

1. Select **Seeded error**, then choose **Front**. Read the labels from left to right.
2. Choose **Back**. At 180°, the models swap screen positions, but the labels still read R / L.
3. Without changing the angle, select **Corrected**. The labels should now read L / R.
4. Return to **Front** and confirm that the labels read R / L again.

| View | Expected order from screen left to right | Seeded error | Corrected |
| --- | --- | --- | --- |
| Front (0°) | R / L | R / L | R / L |
| Back (180°) | L / R | R / L | L / R |

## Additional checks

- In the corrected version, choose **Back**, **Save angle**, **Front**, then **Restore angle**. Expect 180° and L / R. The saved angle lasts only until the page reloads or closes.
- Move the slider to 90° or 270°. The labels should disappear where the models overlap.

## Run locally

Download `index.html` and open it in a browser. No installation or sign-in is required.

This independent educational simulation uses synthetic geometry and a deliberately introduced defect. It contains no patient data and is intended solely for software QA practice.
