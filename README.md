# Running Cat Bitmap Frames

A 7-frame pixel art sequence of a running cat, derived from a reference walk cycle. Each cat is stored as a standalone bitmap; played back in order, the frames form a complete run cycle.

## Frames

| File | Phase |
|---|---|
| `walk_0.bmp` | Extension: body flat and long, legs far apart |
| `walk_1.bmp` | Front legs reach forward, hind legs extended back |
| `walk_2.bmp` | Gathering: front leg tucked under the body |
| `walk_3.bmp` | Legs collected under the body, preparing to leap |
| `walk_4.bmp` | Front legs vertical, ground contact, body high |
| `walk_5.bmp` | Front legs fully extended, hind leg starting to fold |
| `walk_6.bmp` | Push-off: hind legs stretch backward |

## Format

- **Resolution:** 32 × 12 pixels
- **File format:** uncompressed 24-bit BMP (BI_RGB, bottom-up)
- **Colors:** white cat (`#FFFFFF`) on black background (`#000000`), no transparency
- **Orientation:** cat faces left

## Usage

Play the frames `walk_0` through `walk_6` in a loop for a smooth animation. Recommended playback speed: roughly 5–10 frames per second, depending on the desired tempo. Since only two colors are used, the silhouette is easy to recolor for game sprites.

Example (Python, with Pillow):

```python
from PIL import Image
import time

while True:
    for i in range(7):
        img = Image.open(f"sprites/walk_{i}.bmp")
        img.show()  # or: load into your rendering framework
        time.sleep(0.15)
```

## Production

The frames were derived from a 7-frame reference sequence of a running cat: each cat was segmented individually and downscaled to 32 × 12 pixels. The resulting silhouettes are essentially 1-bit (foreground and background only), which makes them a good basis for your own refinements.
