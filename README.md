# SwapTube 4D Sine Waves — Google Colab Renderer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HappyCool121/swaptube-4d-sine-colab/blob/main/SwapTube_4D_Sine_Waves.ipynb)

Render seamless looping 4D sine wave videos from 2swap's [**"don't flip, algebra inside"**](https://www.youtube.com/watch?v=-k-Dnw0F3kc) directly on a free Google Colab T4 GPU using [2swap/swaptube](https://github.com/2swap/swaptube) (pinned to commit `0f3cb694f994fd2e7d129f759155d0b00a62870d`, right before `FourDAlgebra` was removed from `master`).

Instead of trying to recreate all voiceovers and media assets for the full narrated video, this notebook generates a self-contained SwapTube project (`FourDSineLoop.cpp`) that uses the exact `FourDAlgebraScene` (`equation = 1`, `four_d_sin`) and `BackgroundScene` CUDA raymarcher driven by periodic $2\pi \cdot \text{macroblock\_fraction}$ 4D rotations so frame $N-1$ loops seamlessly into frame $0$.

---

## Included Variations

| Variation | Description | Preview (Frames 0, 1/3, 2/3, End) |
|---|---|---|
| **Bicomplex** (`MODE="bicomplex"`) | Crystalline rainbow 4D sine waves on deep purple (`0:00` in the video) | ![Bicomplex 4D Sine Loop](previews/bicomplex.png) |
| **Quaternion** (`MODE="quaternion"`) | Circular/pillar quaternion 4D sine waves on deep indigo (`0:15` in the video) | ![Quaternion 4D Sine Loop](previews/quaternion.png) |
| **Wipe Loop** (`MODE="wipe_loop"`) | Smoothly sweeps back and forth between bicomplex and quaternion | ![Wipe Loop 4D Sine](previews/wipe_loop.png) |

Also includes a **`split_screen`** mode (quaternion on the left, bicomplex on the right).

---

## Quick Start

1. Click **Open in Colab** above.
2. Make sure a GPU runtime is active: **Runtime → Change runtime type → T4 GPU**.
3. Run **Cells 1–4** once to install dependencies, clone SwapTube at commit `0f3cb69`, build MicroTeX, and verify the CUDA build with `MandelbrotDemo`.
4. Run **Cells 5–7** to generate, render (`1280x720 @ 30fps`, `10s` = `300` frames, ~6 min on a T4), losslessly remux `Video.mkv` → `.mp4`, preview inline, and download.
5. Optionally run **Cell 8** (Quaternion) and **Cell 9** (Wipe Loop) to render the additional variations directly.

> **Google Drive Backup:** Check `SAVE_TO_DRIVE` in Cell 1 to automatically copy every rendered `.mp4` to `MyDrive/SwapTube_Outputs/`.

---

## Customization

In **Cell 5** (or Cells 8–9), you can adjust:
- `MODE`: `"bicomplex"`, `"quaternion"`, `"split_screen"`, or `"wipe_loop"`
- `WIDTH`, `HEIGHT`, `FPS`, `DURATION_SECONDS` (e.g. `1920x1080 @ 60fps`)
- Other built-in 4D equations in `src/CUDA/four_d_shared.cuh` by changing `{"equation", "1"}` in the generated C++:
  - `1`: $\sin(v)$ (4D sine)
  - `2`: $\sin(0.001v^4 - 0.1v^2 + 1)$
  - `3`: $\exp(5\sin(0.15v))$
  - `10`: $\cos(v)$ (4D cosine)
  - `100`: $\exp(v)$
  - `101`: $\exp(5\sin(0.3v)) - 2$
  - `200`: $\cos(0.06v^2) + \exp(2\sin(0.4v))$ (video thumbnail)

---

## Credits

- **SwapTube & 4D Algebra visuals**: [2swap](https://github.com/2swap/swaptube) & TheGrayCuber ([*"don't flip, algebra inside"*](https://www.youtube.com/watch?v=-k-Dnw0F3kc), released under The Unlicense).
- **MicroTeX**: [NanoMichael/MicroTeX](https://github.com/NanoMichael/MicroTeX).
