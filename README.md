New Moons — Topographic Surface-Analysis Optical Crescent Pen Plotter

An interactive browser-based computer-vision surface analyzer, die-cut sticker generator, and optical crescent pen plotter simulator. Inspired by op-art halftone printmaking and CNC pen plotters (such as the AxiDraw), the application transforms any portrait or photograph into vertical columns of stacked upward-curving crescent arcs (∩) that optically reveal a 3D-shaded subject.

Key Features

1. Multi-Layer Topographic Pixel & Surface Analysis

Perceptual Luminance & Adaptive Percentile Stretching (2%–98%): Converts uploaded images into perceptual luminance ($Y = 0.299R + 0.587G + 0.114B$) and stretches the foreground subject's tonal histogram across the full dynamic range.

Sobel Gradient Magnitude ($\vert{}\nabla I\vert{}$) & Signed Laplacian Curvature ($\Delta I$): Classifies surface geometry into:

Convex "Ups" (Peaks): Raised highlights such as cheekbones, forehead, and nose bridge.

Concave "Downs" (Valleys): Recessed features such as eye sockets, nostrils, and lip parting.

Plain / Flat Parts: Low-gradient smooth planes.

Area-Integrated Cell Pixel Density Sampling: Integrates luminance, edge sharpness, signed curvature, and subject mask alpha over each crescent's exact grid footprint rather than sampling a single point.

2. Automated Foreground Segmentation & Die-Cut Vinyl Sticker Generator

Perimeter Color Modeling & Edge-Aware Flood Fill: Isolates the foreground subject from plain or studio backgrounds automatically.

Die-Cut Sticker Builder: Auto-centers and frames the segmented subject with an adjustable white vinyl die-cut border and glossy specular sheen, ready for one-click transparent PNG export.

Interactive Surface Inspector: Switch live between Die-Cut Sticker, Ups & Downs Relief, and Pixel Density views alongside real-time telemetry (Plain / Flat %, Ups & Downs %, Pixel Density, Dynamic Contrast, and a 24-bin spectrum histogram).

3. Real-Time "New Moons" Optical Crescent Pen Plotter

Topographic Crescent Modulation: Dynamically modulates ink thickness, Sobel ridge sharpness, and 3D Relief Inflection arc lift/dip across configurable vertical columns and crescent rows.

Simulated AxiDraw CNC Gantry: Animates a brushed-aluminum rail and technical pen nib plotting column-by-column in real time, complete with pen-lift motion during column jumps, ink path telemetry (in meters), Squint / Distance optical preview, and Underlay Map inspection.

Multi-Format Export:

Die-Cut Sticker PNG (transparent background)

Plotter PNG (high-resolution archival print render)

Plotter Vector SVG (clean vector paths ready for AxiDraw, Inkscape, or laser/pen plotting)

Project Structure

crescent-plotter/
├── index.html   # Complete self-contained application (HTML5 Canvas, Tailwind CSS, CV & Plotter Engine)
└── README.md    # Project documentation and deployment guide


Because the entire computer-vision and vector-plotting engine runs client-side in HTML5 Canvas and vanilla JavaScript, no build tools, package managers, or backend servers are required.

Quick Start (Local)

Download or clone the repository containing index.html.

Double-click index.html to open it directly in any modern web browser (Chrome, Edge, Firefox, or Safari).

Drag and drop any portrait or image onto the workspace—or select one of the built-in sculpted subjects (Classical Woman, Sculpted Profile, or Botanical Rose)—to run the 3-stage analysis and start plotting.

Deployment

Option A: Netlify Drop (Instant Drag-and-Drop)

Place index.html inside a folder named crescent-plotter.

Visit app.netlify.com/drop and drag the crescent-plotter folder onto the upload zone.

Netlify will immediately publish the app and provide a live https://<site-name>.netlify.app URL.

Option B: GitHub Pages

Create a new public GitHub repository and upload index.html to the root (/) directory.

Go to Settings → Pages → Build and deployment.

Under Source, choose Deploy from a branch, select main and / (root), and click Save.

Your live site will be available at https://<your-username>.github.io/<repository-name>/.

Interactive Controls Overview

Control Group

Parameters & Actions

1. Subject Image & Upload

Drag-and-drop or upload custom images; switch between Classical Woman, Sculpted Profile, and Botanical Rose.

2. Topographic Relief & Mask

Adjust 3D Relief Inflection (Ups/Downs), Sobel Ridge Sharpness, BG Segmentation Threshold, and Die-Cut Vinyl Border.

3. New Moons Crescent Grid

Configure Vertical Columns (16–42), Crescents per Column (48–125), Tonal Contrast Depth, Moon Arch Dome, and Full Field vs. Subject Only.

4. AxiDraw Mechanics & Ink

Adjust Plot Speed Multiplier, toggle AxiDraw Gantry & Pen Lift, switch paper/ink themes (Gallery Ink, Prussian, Nocturne), or enable Squint / Distance preview.
