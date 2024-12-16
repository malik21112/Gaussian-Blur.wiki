# Gaussian Blur Image Processing on Cyclone V FPGA

## **Problem Description**
This project implements a real-time Gaussian blur effect using a Cyclone V SoC FPGA programmed in Verilog. The system processes an image stored in **Memory Initialization File (.mif)** format with dimensions of **120 (height) x 160 (width)** pixels. The image undergoes processing through a **3x3 Gaussian kernel**, and the result is displayed on a **VGA display** with a resolution of **640x480**. The implementation focuses on maintaining proper timing and synchronization between memory access, image processing, and VGA display.

---

## **Background**
### **Input Image Processing**
The system works with a **160x120 resolution image** that is:
1. Converted to a **Memory Initialization File (.mif)** format.
2. Loaded into the FPGA's memory during programming.
3. Processed through the **Gaussian blur filter**.
4. Scaled up for **640x480 VGA display output**, requiring precise timing for horizontal and vertical sync signals using a **50MHz pixel clock**.

**Key Techniques:**
- **Double buffering**: Prevents display of visual artifacts or anomalies during processing.

---

## **Gaussian Blur**
A Gaussian blur is a widely used image processing effect that smooths an image by averaging each pixel with its neighbors using a weighted kernel.

### **3x3 Gaussian Kernel:**
```
| 1 2 1 |
| 2 4 2 | / 16
| 1 2 1 |
```
### **Blur Process:**
- Each pixel is processed using its **8 surrounding neighbors**.
- **Weight Distribution:**
  - Center pixel: **4/16 = 25%** (highest weight).
  - Adjacent pixels (top, right, bottom, left): **2/16 = 12.5%**.
  - Corner pixels: **1/16 = 6.25%**.
- All weights sum to **1 (16/16)** to maintain image brightness.

## Eventhough a 5x5 Gaussian Blur was not implemented the concept is very similar: 
### 5x5 Gaussian Kernel:
```
| 1 2 2 2 1 |
| 2 4 4 4 2 |
| 2 4 12 4 2 | / 76
| 2 4 4 4 2 |
| 1 2 2 2 1 |
```
### Blur Process:
* Each pixel processed using **24 surrounding neighbors**
* **Weight Distribution:**
  * Center pixel: **12/76** (highest weight)
  * Inner ring: **4/76**
  * Edge pixels: **2/76**
  * Corner pixels: **1/76**
* All weights sum to **1 (76/76)** for brightness preservation


### **Comparison: 3x3 vs 5x5 Gaussian Blur**
| Feature             | 3x3 Gaussian Blur          | 5x5 Gaussian Blur          |
|---------------------|----------------------------|----------------------------|
| Pixels Used         | 9 pixels                  | 25 pixels                 |
| Processing Time     | Faster                    | Slower due to more multiplication operations                   |
| Memory Requirement  | Lower                     | Higher                     |
| Blur Effect         | Subtle                    | Stronger                  |
| Border Handling     | 1 pixel border           | 2 pixel border                  |
| Use Case            | Real-time applications    | Heavy noise reduction     |

**Decision:** A **3x3 blur** was chosen to balance processing efficiency and real-time performance while achieving effective blur results.

---

## **Memory Organization**
- **Original Image Storage:** Stored as a Memory Initialization File (.mif).
- **Frame Buffer:** 160x120 pixels (scaled down from 640x480 resolution).
- **Pixel Representation:** Each pixel is stored as **24 bits** (8 bits each for R, G, and B channels).

---

## **Processing Pipeline**
1. **Initial State:** The display shows the unblurred image loaded from the `.mif` file.
2. **Processing Trigger:** When `KEY[3]` is pressed:
   - The system begins Gaussian blur processing.
   - A **3x3 pixel window** is read from memory.
   - Gaussian blur weights are applied to each color channel (R, G, and B).
   - The result is written back to memory.
   - **Processing Time:** ~50ms (with debouncing), with a **frame update rate of 60Hz**.
3. **Continual Blurring:** Press `KEY[0]` followed by `KEY[3] until desired blur is achieved`.

## **Demo Video** going through the step-by-step implementation process of continuous Gaussian Blur filter on FPGA:
[![Watch the Video](https://img.youtube.com/vi/fJu5szOOmhQ/0.jpg)](https://youtube.com/watch/fJu5szOOmhQ?si=awg3yDo16bxwaMke))

---

## **Key Features**
- **Real-time processing capability**.
- **Double buffering** to prevent display artifacts.
- **Debounced button input** for stable operation.
- **Proper border handling** for edge pixels.

---

## **Visual Results**
### **Original vs Blurred Image**
- **Original Image:** Clear pixel boundaries.
- **Blurred Image:** Smooth transitions between pixels.
- **Color Balance:** Maintained across all RGB channels.

---
# Detailed Implementation

## Gaussian Blur Process for a 3x3 Blur

### 1. Kernel Parameters and Window Setup

```verilog
// Gaussian blur kernel weights```
parameter [3:0] CENTER_WEIGHT = 4;    // Center pixel gets weight of 4```
parameter [3:0] ADJACENT_WEIGHT = 2;  // Direct neighbors get weight of 2```
parameter [3:0] CORNER_WEIGHT = 1;    // Corner pixels get weight of 1```
parameter [4:0] TOTAL_WEIGHT = 16;    // Sum of all weights```
// Window storage for 3x3 matrix
reg [23:0] window [8:0];  // Stores 9 pixels (3x3)
```
* These parameters define the weights used in the Gaussian blur kernel and set up storage for the 3x3 window of pixels.

### 2. Pixel Reading Process
```verilog
case (pixel_count)`
    0: process_address <= calc_address(x_pos-1, y_pos-1);  // Top-left`
    1: process_address <= calc_address(x_pos, y_pos-1);    // Top-center`
    2: process_address <= calc_address(x_pos+1, y_pos-1);  // Top-right`
//....done similarly for the rest of the 9 pixels
endcase 
```
* This code reads each pixel position in the 3x3 window using relative addressing from the center position.

### 3. Blur Calculation Process for Center Pixel Calculation
```verilog
// Center pixel (weight 4)
r_sum = window[4][23:16] * CENTER_WEIGHT;
g_sum = window[4][15:8] * CENTER_WEIGHT;
b_sum = window[4][7:0] * CENTER_WEIGHT;
```
* Applies a weight of 4 to the center pixel for each color channel.

### Adjacent Pixels Calculation
```verilog
/ Adjacent pixels (weight 2)
r_sum = r_sum + (window[1][23:16] + window[3][23:16] + 
                 window[5][23:16] + window[7][23:16]) * ADJACENT_WEIGHT;
g_sum = g_sum + (window[1][15:8] + window[3][15:8] + 
                 window[5][15:8] + window[7][15:8]) * ADJACENT_WEIGHT;
b_sum = b_sum + (window[1][7:0] + window[3][7:0] + 
                 window[5][7:0] + window[7][7:0]) * ADJACENT_WEIGHT;
```
* Applies a weight of 2 to the adjacent pixels (top, right, bottom, left) for each color channel.

### Corner Pixels Calculation
```verilog
// Corner pixels (weight 1)
r_sum = r_sum + (window[0][23:16] + window[2][23:16] + 
                 window[6][23:16] + window[8][23:16]) * CORNER_WEIGHT;
g_sum = g_sum + (window[0][15:8] + window[2][15:8] + 
                 window[6][15:8] + window[8][15:8]) * CORNER_WEIGHT;
b_sum = b_sum + (window[0][7:0] + window[2][7:0] + 
                 window[6][7:0] + window[8][7:0]) * CORNER_WEIGHT;
```
* Applies a weight of 1 to the corner pixels for each color channel.

### Normalization
```verilog
// Normalize results by shifting right 4 bits (equivalent to dividing by 16)
processed_data <= {
    r_sum[11:4],    // Take bits 11:4 of the red sum (divide by 16)
    g_sum[11:4],    // Take bits 11:4 of the green sum (divide by 16)
    b_sum[11:4]     // Take bits 11:4 of the blue sum (divide by 16)
};
```
* This shifts each sum right by 4 bits, effectively dividing by 16 (TOTAL_WEIGHT) to normalize the result.

---

## **Project Developmental Stages**
There were several key stages to show the progression of this project, documented below: 
* FIRST MIF FILE GENERATED VIA MATLAB showing overlapping of the image
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2428.jpeg)
* Resolved overlapping issue but with image rotated in horizontal orientation:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2418.jpeg)
* Resolved overlapping issues and correct image orientation
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2430.jpeg)
* Gaussian Blur generated with a 3x3 Gaussian Kernel via Matlab and displayed on VGA
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2433.jpeg)
* Another form of Image overlapping issue due to changes made in the VGA_frame_driver:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/FullSizeRender.jpeg)
* Result image when KEY 3 was pressed but unable to see the Gaussian Blur:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/Imagenew%20(1).jpg)
* Switched back to Switched to a Rick image with a lighter background to better observe any blurring effect:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2441.jpeg)
* Persistent issues with the VGA_Driver causing overlapping and displaying some visual artifacts:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2449.jpeg)
Resolved VGA_Driver issues, enabling image display, however strong green visual artifacts:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2458.jpeg)
* The output is predominantly green and blue: 
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2455.jpeg)
* Slightly more clarity but the converted output still had green and blue visual artifacts:
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2457.jpeg)
* Final Version with corrected gaussian blur effect, worked on both images: 
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2463.jpeg)
![](https://github.com/malik21112/Gaussian-Blur/blob/malik21112-documentedimages-1/IMG_2481.jpeg)

---

## **Implementation Challenges and Solutions**
### **Challenge 1: Memory Access**
- **Problem:** Memory read/write conflicts during processing.
- **Solution:** Implemented **memory arbitration logic** and **double buffering**.

### **Challenge 2: Timing Synchronization**
- **Problem:** Display artifacts during processing.
- **Solution:** Synchronized memory access with **VGA timing**.

### **Challenge 3: Border Pixels**
- **Problem:** Edge artifacts in blur processing.
- **Solution:** Implemented proper **boundary checking and handling**.

---


## **Conclusion**
This project successfully demonstrates real-time image processing on an FPGA platform, implementing a Gaussian blur effect while maintaining precise VGA timing and synchronization.
Key Achievements:
1. Successfully implemented modular architecture for scalable image processing
2. Developed efficient memory management using double buffering technique
3. Established robust timing synchronization between processing and VGA display
4. Created reliable pixel window processing for 3x3 Gaussian kernel operations
5. Implemented precise VGA signal generation and display control
6. Achieved real-time processing performance 
7. Developed effective border handling for edge pixels
8. Created a flexible memory-controlled system for coordinated access through the matrix

The project's success in managing real-time constraints while maintaining image quality demonstrates the viability of FPGA platforms for sophisticated image processing tasks. Furthermore, the documented challenges and solutions provide valuable insights for future implementations of more advanced image processing systems on FPGA platforms. Building upon this foundation, the system could be expanded to implement more sophisticated techniques such as:

* Image enhancement through contrast adjustment and brightness optimization
* Advanced image restoration for noise reduction and artifact removal
* Edge detection and feature extraction capabilities
* Real-time image segmentation for object identification
* Multi-level thresholding for complex scene analysis
* Image compression algorithms for efficient storage
* Morphological operations for shape analysis and processing
* Color space transformations and processing

---

## **Future Improvements to current design **
1. Support for **larger image resolutions**.
2. Addition of **other image processing effects**.
3. Configurable **blur kernel size**.
4. **Real-time kernel weight adjustment** for dynamic blur intensity.
5. Implement a 5x5 Gaussian Blur

---
# Project Files Reference

## Core Processing Files

### `image_processing_system.v`
- **Purpose:** Top-level module
- **Responsibilities:**
  - Coordinates memory access, image processing, and VGA display via instantiations
  - Handles button debouncing and process control
  - Contains memory arbitration logic
  - Central system controller and coordinator

### `image_processor.v`
- **Purpose:** Implements 3x3 Gaussian blur algorithm
- **Responsibilities:**
  - Contains pixel window processing logic
  - Manages blur weight calculations
  - Handles pixel address calculations for image processing

---

## VGA Control Files

### `vga_driver.v`
- **Purpose:** Controls VGA timing signals
- **Responsibilities:**
  - Manages display synchronization
  - Generates horizontal and vertical sync signals
  - Outputs pixel coordinates

### `vga_frame_driver.v`
- **Purpose:** Handles frame buffer management
- **Responsibilities:**
  - Controls memory read/write operations
  - Manages VGA output signals
  - Coordinates display timing

---

## Memory Files

### `vga_frame.v`
- **Purpose:** Implements frame buffer memory
- **Details:**
  - Generated using Quartus RAM template
  - Single-port RAM configuration
  - 24-bit color depth
  - Used to provide necessary image data storage 


### `image.mif`
- **Purpose:** Memory initialization file
- **Details:**
  - Contains initial image data
  - 160x120 resolution
  - 24-bit RGB color format


---

## Support Files

### `debounce.v`
- **Purpose:** Button debouncing module
- **Details:**
  - Prevents multiple triggers
  - Implements state machine logic
  - Used for KEY[3] processing control


## Memory Map

- **Frame Buffer:**
  - **Size:** 19,200 words (160 x 120)
  - **Word Size:** 24 bits
  - **Total Memory:** 460,800 bits
  - **Address Range:** `0x0000` to `0x4B00`

---

## **Citation and References**
1. VGA_frame_drkver design and implementation adapted from:
* Dr. Peter Jamieson : http://www.drpeterjamieson.com/teaching.html
2. Double Buffering for Gaussian Blur inspired by:
* https://fpgalover.com/index.php/boards/40-de2-115/100-three-line-buffers-for-image-processing-de2-115
3. Overall Finite State Machine Design inspired by:
* G. Akkad, R. Ayoubi and A. Abche, "Constant Time Hardware Architecture for a Gaussian Smoothing Filter," 2018 International Conference on Signal Processing and Information Security (ICSPIS), DUBAI, United Arab Emirates, 2018, pp. 1-4, doi: 10.1109/CSPIS.2018.8642751. keywords: {Filtering algorithms;Computer architecture;Field programmable gate arrays;Hardware;Signal processing algorithms;Smoothing methods;Information filtering;spatial filter;constant time;gaussian blur;bit-serial;image processing;SIMD;MIMD;FPGA.},

