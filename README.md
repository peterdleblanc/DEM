# DEM - Digital Elevation Model Processing Toolkit

A Python-based toolkit for processing Digital Elevation Model (DEM) data, generating hillshade reliefs, color ramps, and creating visually appealing terrain visualizations using GDAL.

## Overview

This toolkit automates the generation of professional terrain visualizations from DEM GeoTIFF files. It combines hillshade effects with color relief to create visually stunning topographic representations suitable for cartography, GIS applications, and data visualization.

## Features

- **Hillshade Generation** - Create realistic shadow effects based on terrain elevation
- **Color Relief Mapping** - Apply customizable elevation-based color ramps
- **HSV Merging** - Blend hillshade with color relief using HSV color space
- **Transparency Handling** - Properly manage nodata values and transparency
- **Multi-threaded Processing** - Parallel processing for batch operations
- **Earth Tone Presets** - Pre-configured color ramps for natural terrain visualization

## Project Structure

```
DEM/
├── CLAUDE.md          # Claude Code configuration
├── DEMutil.py         # Core image generation utilities
├── hsv_merge.py       # HSV color space merge tool (GDAL)
├── main.py            # Main entry point with threading
├── ramp.txt           # Color ramp definition file
├── output.log         # Processing output log
├── sysout.log         # System output log
└── docs/              # Documentation
    ├── DATABASE.md    # Database selection guide
    └── LANGUAGES.md   # Language selection guide
```

## Technology Stack

- **Language**: Python 3.7+
- **Core Library**: GDAL (Geospatial Data Abstraction Library)
- **Processing**: NumPy for array operations
- **Concurrency**: Python threading for parallel processing

## Prerequisites

### System Dependencies

```bash
# Ubuntu/Debian
sudo apt install gdal-bin python3-gdal

# macOS (Homebrew)
brew install gdal

# Verify GDAL installation
gdalinfo --version
```

### Python Dependencies

```bash
pip install numpy gdal
```

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/DEM.git
cd DEM

# Ensure GDAL Python bindings are available
python3 -c "from osgeo import gdal; print(gdal.__version__)"
```

## Usage

### Basic Usage

```bash
# Process DEM files in a directory
python3 main.py /path/to/dem/files .tif /path/to/output

# Arguments:
#   1. Input directory containing DEM files
#   2. File extension to process (e.g., .tif)
#   3. Output directory for processed files
```

### Using DEMutil Module

```python
from DEMutil import GenerateImage

# Initialize with a DEM file
dem = GenerateImage('elevation.tif', '.tif', '/data/dem')

# Generate hillshade
dem.generateHillShade('/output')

# Generate color relief
dem.generateColorRamp('Earth Tones')
dem.generateColorRelief('/output')

# Merge hillshade and color
dem.mergeGeneratedImages('/output')

# Apply transparency
dem.performTransparancys('/output')
```

### HSV Merge Tool

```bash
# Merge color relief with hillshade
./hsv_merge.py color_relief.tif hillshade.tif output.tif

# Options:
#   -q          Quiet mode (no progress output)
#   -of FORMAT  Output format (default: GTiff)
```

## Processing Pipeline

The toolkit follows a multi-step processing pipeline:

```
DEM Input (.tif)
    │
    ├──► Hillshade Generation (gdaldem hillshade)
    │        └──► hillShade_[filename].tif
    │
    ├──► Color Relief Generation (gdaldem color-relief)
    │        └──► colorRelief_[filename].tif
    │
    ├──► HSV Merge (hsv_merge.py)
    │        └──► merge_[filename].tif
    │
    └──► Transparency Processing (gdalwarp)
             └──► trans_[filename].tif (Final Output)
```

## Color Ramp Configuration

The `ramp.txt` file defines elevation-to-color mappings:

```
# Format: elevation R G B
0 255 255 255      # Sea level - white
1 49 120 181       # Coastal - blue
10 150 131 98      # Lowlands - tan
300 189 208 156    # Hills - light green
1000 64 79 36      # Mountains - dark green
2000 97 51 24      # High peaks - brown
4000 192 212 216   # Snow caps - white/gray
```

### Included Color Ramps

- **Earth Tones** - Natural terrain colors from sea level to high peaks

## Output Files

| File Pattern | Description |
|--------------|-------------|
| `hillShade_*.tif` | Grayscale hillshade relief |
| `colorRelief_*.tif` | Elevation-based color mapping |
| `merge_*.tif` | Combined hillshade + color |
| `trans_*.tif` | Final output with transparency |

## GDAL Commands Used

```bash
# Hillshade generation
gdaldem hillshade input.tif hillshade.tif -z 5 -s 111120

# Color relief generation
gdaldem color-relief input.tif ramp.txt colorrelief.tif

# Apply transparency
gdalwarp -dstalpha -srcnodata 255 -dstnodata 0 input.tif output.tif
```

## Example Workflow

```bash
# 1. Prepare your DEM files
mkdir -p /data/dem/input /data/dem/output
cp *.tif /data/dem/input/

# 2. Process all TIF files
python3 main.py /data/dem/input .tif /data/dem/output

# 3. Check output
ls -la /data/dem/output/
```

## Troubleshooting

### GDAL Not Found

```bash
# Check GDAL installation
which gdaldem

# Install GDAL if missing
sudo apt install gdal-bin python3-gdal
```

### Memory Issues with Large Files

For very large DEM files, process in tiles or increase system memory allocation.

### Color Ramp Issues

Ensure `ramp.txt` is in the working directory when running color relief generation.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add your improvements
4. Submit a pull request

## References

- [GDAL Documentation](https://gdal.org/programs/)
- [gdaldem Hillshade](https://gdal.org/programs/gdaldem.html#hillshade)
- [gdaldem Color Relief](https://gdal.org/programs/gdaldem.html#color-relief)

## License

This project is licensed under the MIT License.

## Contact

**Peter LeBlanc**
Email: cleancomputeNL@outlook.com

---

*Transforming elevation data into beautiful terrain visualizations.*
