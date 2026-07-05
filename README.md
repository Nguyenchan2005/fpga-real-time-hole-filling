# FPGA Real-Time Image Hole Filling Accelerator

![Platform](https://img.shields.io/badge/platform-Efinix%20Ti180%20J484-blue)
![Hardware](https://img.shields.io/badge/hardware-FPGA-green)
![Target](https://img.shields.io/badge/target-real--time%20vision-orange)
![Language](https://img.shields.io/badge/implementation-Verilog-lightgrey)

This repository accompanies our paper, **"A High-Throughput Streaming Hardware Accelerator for Real-Time Image Hole Filling on FPGA"**.

The project focuses on a streaming FPGA architecture for correcting missing, corrupted, or very low-intensity pixels in real-time image streams. Instead of processing a full frame in software, the design accepts pixels continuously, detects defective pixels, fills them using nearby values, and smooths the corrected result through a compact hardware pipeline.

The paper is included here as [`Holefilling.pdf`](./Holefilling.pdf).

## Motivation

Image hole filling is a useful preprocessing step in embedded vision systems. In practical camera pipelines, images can contain dark points, missing pixels, or local discontinuities caused by sensor noise, unstable lighting, transmission errors, or partial data loss. These defects can reduce image quality and may affect later stages such as filtering, feature extraction, object detection, and image enhancement.

Software-based hole filling can produce good visual results, but many approaches require full-frame memory access, iterative reconstruction, or high CPU usage. That makes them less suitable for high-resolution real-time embedded camera systems. Our goal is to move the correction flow into a streaming FPGA pipeline so that pixels can be processed as they arrive.

## What This Project Does

The proposed accelerator performs four main operations:

1. **Defective pixel detection** using a threshold on the Green channel.
2. **Local interpolation** for defective pixels using the top, bottom, left, and right neighbors.
3. **Median filtering** to suppress isolated abnormal values after interpolation.
4. **Weighted average smoothing** to reduce sharp intensity changes around corrected regions.

The complete flow is designed for FPGA implementation using simple and hardware-friendly operations such as comparators, delay registers, adders, local buffers, and shift-based division.

```mermaid
flowchart LR
    A[Camera Pixel Stream] --> B[Input Synchronization]
    B --> C[Local Buffers and Delay Registers]
    C --> D[Threshold-Based Defect Detection]
    D --> E[Neighbor-Based Interpolation]
    E --> F[Five-Sample Median Filter]
    F --> G[Weighted Average Smoothing]
    G --> H[Output Synchronization]
    H --> I[Corrected Video Output]
```

## Core Algorithm

### 1. Defect Detection

The design checks whether the Green component of the current pixel is below a predefined threshold:

```text
if G(x, y) < TH:
    pixel = defective
else:
    pixel = valid
```

This stage is intentionally simple because it maps well to FPGA logic. It only needs a threshold register, a comparator, and selection logic.

### 2. Neighbor-Based Hole Filling

When a pixel is detected as defective, its Green value is estimated from four neighboring samples:

```text
G_new(x, y) = (G_top + G_bottom + G_left + G_right) / 4
```

Because the divisor is 4, the division can be implemented as a two-bit right shift:

```text
G_new = (G_top + G_bottom + G_left + G_right) >> 2
```

This keeps the interpolation stage lightweight and avoids using a general-purpose divider.

### 3. Median Filtering

After interpolation, a compact five-sample median filter is applied. This helps remove remaining impulse noise and isolated abnormal pixels while preserving local image structure.

### 4. Weighted Average Smoothing

The smoothed output reduces abrupt intensity differences between corrected and uncorrected pixels. This stage improves visual continuity around filled regions without adding heavy computational cost.

## Hardware Architecture

The architecture is built as a multi-stage streaming pipeline. Pixel data and valid/control signals are delayed together through each stage to keep the data path and control path aligned.

Once the pipeline is filled, different pixels can be processed by different stages at the same time. This allows the accelerator to maintain continuous throughput for real-time embedded camera applications.

Target hardware used in the paper:

| Component | Description |
| --- | --- |
| FPGA board | Efinix Ti180 J484 Development Board |
| Camera | Raspberry Pi v2 Camera Module |
| Image sensor | Sony IMX219 |
| Input interface | MIPI CSI-2 RX |
| Output interface | HDMI |
| Processing style | Streaming pixel pipeline |

## Experimental Results

The FPGA implementation was evaluated using visual quality, latency, frame rate, and hardware resource usage. The main image quality metric is SSIM, which measures structural similarity between the restored image and the reference image.

| Platform | Resolution | Latency | FPS | SSIM | Resource / Memory Usage |
| --- | ---: | ---: | ---: | ---: | --- |
| Proposed FPGA on Ti180 J484 | 1080 x 1920 | 41 ms | 30 | 0.9513 | 39,127 LUT4s, 33,789 FFs, 485 RAM10 blocks, 4 DSP48 blocks |
| Python on PC | 640 x 480 | 142.348 ms | 7.03 | 0.9113 | 13.4% CPU usage, 43.09 MB runtime RAM |
| ESP32 embedded platform | 160 x 120 | 2.581 ms | 387.4 | 0.89845 | 18.75 KB RAM for image matrix |

The FPGA design achieved the highest SSIM while operating at full-HD resolution and maintaining real-time throughput. The Python version produced acceptable quality, but it ran as a frame-level software process and reached only 7.03 FPS at 640 x 480. The ESP32 version was fast at a very small resolution, but its visual quality and scalability were lower.

## Why FPGA Is a Good Fit

FPGAs are well suited for this problem because the correction flow is local, regular, and pipeline-friendly. The algorithm does not require complex global optimization. Most operations can be implemented with small buffers and fixed datapaths, which makes the design practical for embedded real-time vision.

Key advantages:

- **Streaming behavior:** pixels are processed continuously instead of waiting for a complete frame.
- **Deterministic timing:** the pipeline has predictable latency and throughput.
- **Parallel hardware stages:** detection, interpolation, filtering, and smoothing can operate simultaneously on different pixels.
- **Low arithmetic complexity:** the design mainly uses comparisons, additions, local buffering, and shift operations.
- **Real-time output:** the implementation supports 1080 x 1920 video at 30 FPS in the reported experiment.

## Repository Status

This repository currently contains the project paper and the public-facing project documentation. The README is prepared so that readers, reviewers, and future contributors can quickly understand the motivation, method, hardware setup, and experimental results.

If the full implementation is released, the recommended repository structure is:

```text
.
|-- README.md
|-- Holefilling.pdf
|-- rtl/
|   |-- hole_filling_top.v
|   |-- threshold_detector.v
|   |-- local_interpolator.v
|   |-- median_filter.v
|   |-- weighted_smoother.v
|   `-- sync_delay.v
|-- tb/
|   |-- testbench files
|   `-- sample input/output vectors
|-- constraints/
|   `-- board and timing constraint files
|-- scripts/
|   |-- synthesis or build scripts
|   `-- evaluation scripts
|-- software/
|   |-- python_reference/
|   `-- esp32_reference/
|-- results/
|   |-- visual outputs
|   |-- resource reports
|   `-- comparison tables
`-- docs/
    `-- additional design notes
```

## How to Read This Repository

For a quick review, start with these parts:

1. Read the project motivation and pipeline overview in this README.
2. Open [`Holefilling.pdf`](./Holefilling.pdf) for the full paper.
3. Check the experimental table above for the main performance comparison.
4. Review the architecture flow to understand why the design is suitable for streaming hardware.

## Main Contributions

This project contributes:

- A streaming FPGA-based hole filling architecture for real-time embedded vision.
- A low-complexity correction pipeline combining threshold detection, local interpolation, median filtering, and weighted average smoothing.
- An implementation and evaluation on the Efinix Ti180 J484 platform.
- A comparison against Python-based and ESP32-based implementations using latency, FPS, SSIM, and resource usage.

## Limitations and Future Work

The current method uses a predefined threshold for defective pixel detection. This keeps the hardware simple, but adaptive thresholding may improve robustness under changing lighting conditions.

Future work includes:

- Adaptive threshold selection.
- More advanced hardware-friendly interpolation methods.
- Evaluation on more diverse image datasets.
- Additional RTL-level validation and testbench coverage.
- Public release of synthesis scripts, constraints, and reference implementations.

## Citation

If you use this work or refer to the project, please cite:

```bibtex
@misc{ngo2026fpga_hole_filling,
  title  = {A High-Throughput Streaming Hardware Accelerator for Real-Time Image Hole Filling on FPGA},
  author = {Ngo, Huy and Le, Vu and Doan, Bao and Ha, Sang and Nguyen, Chan and Pham, Thien},
  year   = {2026},
  note   = {Project paper and FPGA implementation report}
}
```

## Authors

Huy Ngo, Vu Le, Bao Doan, Sang Ha, Chan Nguyen, and Thien Pham  
Faculty of Information Technology, Ho Chi Minh City University of Foreign Languages and Information Technology, Ho Chi Minh City, Vietnam

