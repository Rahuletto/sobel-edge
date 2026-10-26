# 🏎️ Edge Detection

Sobel edge detection from scratch — no OpenCV, no black boxes. Just raw convolution math applied to Formula 1 photography.

<div align="center">

| Original | Edges |
|:---:|:---:|
| ![Ferrari](images/ferrari.png) | ![Ferrari Edges](images/output/output_1.png) |
| ![Williams FW11](images/F1.jpg) | ![Williams Edges](images/output/output_2.png) |
| ![Mercedes W15](images/petronas.png) | ![Mercedes Edges](images/output/output_3.png) |

</div>

## How It Works

The implementation uses the **Sobel operator** — a pair of 3×3 convolution kernels that approximate the gradient of image intensity in the horizontal and vertical directions.

### Sobel Kernels

```
Horizontal (Gx)          Vertical (Gy)

 ┌────┬────┬────┐       ┌────┬────┬────┐
 │ +1 │  0 │ -1 │       │ +1 │ +2 │ +1 │
 ├────┼────┼────┤       ├────┼────┼────┤
 │ +2 │  0 │ -2 │       │  0 │  0 │  0 │
 ├────┼────┼────┤       ├────┼────┼────┤
 │ +1 │  0 │ -1 │       │ -1 │ -2 │ -1 │
 └────┴────┴────┘       └────┴────┴────┘
```

### Pipeline

```
Image → Grayscale → Convolve Gx → ─┐
                                    ├─→ √(Gx² + Gy²) → Normalize → Edge Map
         Image → Convolve Gy → ────┘
```

1. **Grayscale conversion** — collapse RGB into a single intensity channel
2. **Horizontal convolution** — detects vertical edges (left-right intensity changes)
3. **Vertical convolution** — detects horizontal edges (top-bottom intensity changes)
4. **Gradient magnitude** — combine both via `np.hypot(Gx, Gy)` for the final edge strength
5. **Normalization** — scale to `[0, 255]` for display

## Tech Stack

| Library | Purpose |
|---------|---------|
| **NumPy** | Array ops & gradient math |
| **SciPy** | `convolve2d` for kernel application |
| **Pillow** | Image I/O and grayscale conversion |
| **Matplotlib** | Side-by-side visualization |

## Getting Started

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

### Setup

```bash
# Clone the repo
git clone https://github.com/Rahuletto/edge-detection.git
cd edge-detection

# Install dependencies with uv
uv sync

# Or with pip
pip install numpy scipy pillow matplotlib
```

### Run

Open `math.ipynb` in Jupyter and run all cells. Input images go in `images/`, outputs land in `images/output/`.

To use your own images, just drop them into `images/` and update the `image_urls` list in the notebook.

## Project Structure

```
edge-detection/
├── math.ipynb          # Main notebook — all the magic happens here
├── images/
│   ├── ferrari.png     # Input: Scuderia Ferrari
│   ├── F1.jpg          # Input: Williams FW11
│   ├── petronas.png    # Input: Mercedes W15
│   └── output/         # Generated edge maps
├── pyproject.toml
└── uv.lock
```

## Development tooling

Linting and type checking use [ruff](https://docs.astral.sh/ruff/) and [ty](https://docs.astral.sh/ty/),
declared in the `dev` extra. Install them with `uv sync --extra dev`, then run:

| Command | What it does |
|---------|--------------|
| `make lint` | `ruff check .` |
| `make format` | `ruff format .` |
| `make typecheck` | `ty check` |

You can also run the tools directly through uv, e.g. `uv run ruff format --check .`.

## License

Do whatever you want with it.
