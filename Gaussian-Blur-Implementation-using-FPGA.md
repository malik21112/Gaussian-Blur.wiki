**Problem Description**

``This project implements a real-time Gaussian blur effect using a Cyclone V SoC FPGA programmed in Verilog. The system processes an image stored in Memory Initialization File (.mif) format with dimensions of 120 height by 160 width pixels. The image undergoes processing through a 3x3 Gaussian kernel, and the result is displayed on a VGA display with a resolution of 640 by 480. The implementation focuses on maintaining proper timing and synchronization between memory access, image processing, and VGA display.
Background
Input Image Processing
The system works with a 160x120 resolution image which is:
Converted to a Memory Initialization File (.mif) format
Loaded into the FPGA's memory during programming
Processed through the Gaussian blur filter
Scaled up for 640x480 VGA display output requiring precise timing for horizontal and vertical sync signals using a 25MHz pixel clock
Double buffering technique to prevent display of any visual artifacts leading to undesired anomalies seen in the image
Gaussian Blur
A Gaussian blur is a widely used image processing effect that smooths an image by averaging each pixel with its neighbors using a weighted kernel. The 3x3 kernel used in this implementation is:
| 1 2 1 |
| 2 4 2 | / 16
| 1 2 1 |
The blur process:

Each pixel is processed using its 8 surrounding neighbors
Center pixel has highest weight (4/16 = 25%)
Adjacent pixels (top, right, bottom, left) have medium weight (2/16 = 12.5%)
Corner pixels have lowest weight (1/16 = 6.25%)
All weights sum to 1 (16/16) to maintain image brightness 
Comparison with 5x5 Gaussian Blur
While this project implements a 3x3 Gaussian blur, a 5x5 blur is another common variant. The key differences are:

3x3 Blur:

Uses 9 pixels for calculation
Faster processing time
Less memory intensive
More subtle blurring effect
Better for real-time applications


5x5 Blur:

Uses 25 pixels for calculation
More intensive processing
Requires larger memory window
Creates stronger blurring effect
Better for heavy noise reduction



The 3x3 implementation was chosen for this project to balance processing efficiency with effective blur results while maintaining real-time performance on the FPGA.
Gaussian Blur Process for a 3x3 Blur
1. Kernel Parameters and Window Setup
`// Gaussian blur kernel weights
parameter [3:0] CENTER_WEIGHT = 4;    // Center pixel gets weight of 4
parameter [3:0] ADJACENT_WEIGHT = 2;  // Direct neighbors get weight of 2
parameter [3:0] CORNER_WEIGHT = 1;    // Corner pixels get weight of 1
parameter [4:0] TOTAL_WEIGHT = 16;    // Sum of all weights

// Window storage for 3x3 matrix
reg [23:0] window [8:0];  // Stores 9 pixels (3x3)`