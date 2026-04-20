# Point Operations — Brightness, Contrast & Inversion

Classical **pixel-wise intensity transforms** implemented from first
principles in OpenCV + NumPy. No deep learning, no library-level helpers
beyond `np.clip` and the colour-space wrappers — the point is to reason
about the affine map `g(x,y) = α · f(x,y) + β` directly.

![Seven-panel comparison: original, darken, lighten, invert, low-contrast, high-contrast, grayscale](docs/images/result.png)

## Operations

| Operation | Formula | Parameters |
|-----------|---------|------------|
| **Darken** | `g = α·f + β` | α = 1.0, β = −30 |
| **Lighten** | `g = α·f + β` | α = 1.2, β = +30 |
| **Invert** | `g = 255 − f` | `cv2.bitwise_not` |
| **Low contrast** | `g = α·f + β` | α = 0.5, β = +128 (squashes range toward mid-gray) |
| **High contrast** | `g = α·f + β` | α = 1.5, β = −30 (stretches range, dark pixels darker) |
| **Grayscale** | `g = 0.3R + 0.6G + 0.1B` | Weighted luminance projection |

All seven outputs — original, darken, lighten, invert, low-contrast,
high-contrast, grayscale — are rendered in a single matplotlib figure
for side-by-side comparison.

## Run

```bash
pip install -r requirements.txt
# Drop any photograph into the repo root as input.jpg, then:
jupyter notebook point_operations.ipynb
```

The notebook loads `./input.jpg` from the repo root. Any reasonably
exposed colour photograph works — the cached outputs in the notebook
use a cricket stadium photograph.

## Repo layout

```
.
├── point_operations.ipynb     # the whole pipeline, one cell
├── requirements.txt
└── docs/
    └── images/
        └── result.png         # the 7-panel comparison used in the README
```

## License

Apache-2.0.
