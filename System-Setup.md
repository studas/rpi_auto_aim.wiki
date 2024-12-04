<h2>Overview</h2>
<p>This section provides step-by-step guidance for assembling the hardware components of the <strong>Auto-Aiming System</strong> and setting up the necessary software. Follow these instructions to ensure proper system configuration and functionality.</p>
<hr>
<h2>1. Components List</h2>
<p>The project requires the following components:</p>
<h3>Hardware</h3>
<ul>
<li><strong>Raspberry Pi 4</strong>: Main processing unit for image acquisition and target segmentation.</li>
<li><strong>Raspberry Pi Camera V2</strong>: High-definition camera for real-time video capture.</li>
<li><strong>ESP32-WROOM</strong>: Microcontroller responsible for PID control and servo actuation.</li>
<li><strong>Pan-Tilt Mechanism</strong>: A 3D-printed structure designed to mount and control the Raspberry Pi Camera.</li>
<li><strong>9G Servo Motors (x2)</strong>: Control pan (Z-axis) and tilt (X-axis) movements.</li>
<li><strong>I2C Interface</strong>: Communication bridge between Raspberry Pi and ESP32.</li>
<li>Additional items:
<ul>
<li>Breadboard and jumper wires</li>
<li>Power supply for Raspberry Pi and ESP32</li>
<li>Screwdrivers and assembly tools</li>
</ul>
</li>
</ul>
<h3>Software Dependencies</h3>
<ul>
<li><strong>OpenCV 2</strong> (for C++): For image processing.</li>
<li><strong>GStreamer</strong>: For the video streaming pipeline between the Raspberry Pi and the Raspberry Pi Camera V2.</li>
</ul>
<hr>
<h2>2. Pan-Tilt Mechanism Assembly</h2>
<h3>Download the 3D Model</h3>
<p>We used the <strong>Servo Pan Tilt - Raspberry Pi Camera</strong> model available on <a href="https://www.thingiverse.com/thing:4710301">Thingiverse</a>. This model is licensed under <strong>Creative Commons - Attribution - Share Alike (CC BY-SA)</strong>.</p>
<h3>3D Printing Components</h3>
<ol>
<li><strong>Download</strong> the STL files from Thingiverse.</li>
<li>Use a standard 3D printer to print the components:
<ul>
<li>Recommended material: PLA or ABS.</li>
<li>Layer height: 0.2 mm.</li>
<li>Infill: 20% for a balance between strength and print time.</li>
</ul>
</li>
</ol>
<h3>Assembly Instructions</h3>
<ol>
<li><strong>Attach the Servos</strong>:
<ul>
<li>Fix the first servo to the base to control the rotation along the Z-axis (pan).</li>
<li>Mount the second servo to the tilt arm to control the X-axis rotation.</li>
</ul>
</li>
<li><strong>Install the Camera</strong>:
<ul>
<li>Secure the Raspberry Pi Camera V2 to the designated slot on the tilt arm.</li>
<li>Ensure proper alignment for stable image capture.</li>
</ul>
</li>
</ol>
<hr>
<h2>3. Wiring Connections</h2>
<h3>Raspberry Pi to ESP32 (I2C Interface):</h3>

Pin (Raspberry Pi) | Pin (ESP32)
-- | --
GPIO 2 (SDA) | GPIO 21
GPIO 3 (SCL) | GPIO 22
GND | GND


<h3>Camera Connection:</h3>
<ul>
<li>Connect the Raspberry Pi Camera V2 to the <strong>CSI port</strong> on the Raspberry Pi.</li>
</ul>
<hr>
<h2>4. Software Setup</h2>
<h3>Raspberry Pi: Install OpenCV 2 (C++)</h3>
<ol>
<li>Update the system:
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt upgrade
</code></pre>
</li>
<li>Install OpenCV development libraries:
<pre><code class="language-bash">sudo apt install libopencv-dev
</code></pre>
</li>
<li>Test OpenCV with a sample C++ program:
<pre><code class="language-cpp">#include &lt;opencv2/opencv.hpp&gt;
#include &lt;iostream&gt;

int main() {
    cv::Mat img = cv::imread("test_image.jpg");
    if (img.empty()) {
        std::cout &lt;&lt; "Image not found!" &lt;&lt; std::endl;
        return -1;
    }
    cv::imshow("Test Image", img);
    cv::waitKey(0);
    return 0;
}
</code></pre>
Compile the program using:
<pre><code class="language-bash">g++ -o test_opencv test_opencv.cpp `pkg-config --cflags --libs opencv4`
</code></pre>
</li>
</ol>
<h3>Raspberry Pi: Install GStreamer</h3>
<ol>
<li>Install GStreamer and related plugins:
<pre><code class="language-bash">sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
</code></pre>
</li>
<li>Test the pipeline with the Raspberry Pi Camera:
<pre><code class="language-bash">libcamera-vid --inline --width 640 --height 480 --timeout 0 -o - | gst-launch-1.0 fdsrc ! decodebin ! videoconvert ! appsink
</code></pre>
</li>
</ol>
<hr>
<h2>5. Power Setup</h2>
<ul>
<li>Use a reliable <strong>5V, 2.5A</strong> power supply for the Raspberry Pi.</li>
<li>Power the ESP32 using either:
<ul>
<li>A 5V USB connection.</li>
<li>The <strong>5V and GND pins</strong> on the ESP32 board.</li>
</ul>
</li>
</ul>
<hr>
<h2>6. Final Assembly and Testing</h2>
<ol>
<li>Secure all components to ensure stability.</li>
<li>Verify wiring connections.</li>
<li>Power on the system and manually test the pan-tilt mechanism by sending test signals to the servos.</li>
</ol>
<hr>
<p>With the hardware and software setup complete, proceed to the <strong><a href="https://github.com/studas/rpi_auto_aim/wiki/Image-Processing">Image Processing</a></strong> section for details on the image processing pipeline.</p>
<hr>
<p>Se precisar de mais algum ajuste ou sugestão, é só avisar! 😊</p></body></html>Obrigado pela correção! Aqui está a versão revisada para refletir o uso de OpenCV em **C++**, juntamente com a pipeline correta para teste:

---

# System Setup

## Overview

This section provides step-by-step guidance for assembling the hardware components of the **Auto-Aiming System** and setting up the necessary software. Follow these instructions to ensure proper system configuration and functionality.

---

## 1. Components List

The project requires the following components:

### Hardware
- **Raspberry Pi 4**: Main processing unit for image acquisition and target segmentation.
- **Raspberry Pi Camera V2**: High-definition camera for real-time video capture.
- **ESP32-WROOM**: Microcontroller responsible for PID control and servo actuation.
- **Pan-Tilt Mechanism**: A 3D-printed structure designed to mount and control the Raspberry Pi Camera.
- **9G Servo Motors (x2)**: Control pan (Z-axis) and tilt (X-axis) movements.
- **I2C Interface**: Communication bridge between Raspberry Pi and ESP32.
- Additional items:
  - Breadboard and jumper wires
  - Power supply for Raspberry Pi and ESP32
  - Screwdrivers and assembly tools

### Software Dependencies
- **OpenCV 2** (for C++): For image processing.
- **GStreamer**: For the video streaming pipeline between the Raspberry Pi and the Raspberry Pi Camera V2.

---

## 2. Pan-Tilt Mechanism Assembly

### Download the 3D Model
We used the **Servo Pan Tilt - Raspberry Pi Camera** model available on [[Thingiverse](https://www.thingiverse.com/thing:4710301)](https://www.thingiverse.com/thing:4710301). This model is licensed under **Creative Commons - Attribution - Share Alike (CC BY-SA)**.

### 3D Printing Components
1. **Download** the STL files from Thingiverse.
2. Use a standard 3D printer to print the components:
   - Recommended material: PLA or ABS.
   - Layer height: 0.2 mm.
   - Infill: 20% for a balance between strength and print time.

### Assembly Instructions
1. **Attach the Servos**:
   - Fix the first servo to the base to control the rotation along the Z-axis (pan).
   - Mount the second servo to the tilt arm to control the X-axis rotation.
2. **Install the Camera**:
   - Secure the Raspberry Pi Camera V2 to the designated slot on the tilt arm.
   - Ensure proper alignment for stable image capture.

---

## 3. Wiring Connections

### Raspberry Pi to ESP32 (I2C Interface):
| Pin (Raspberry Pi) | Pin (ESP32) |
|---------------------|-------------|
| GPIO 2 (SDA)        | GPIO 21     |
| GPIO 3 (SCL)        | GPIO 22     |
| GND                 | GND         |

### Servo Motors to ESP32:
| Servo Pin | ESP32 Pin |
|-----------|-----------|
| Pan Servo | GPIO 15   |
| Tilt Servo| GPIO 14   |
| Power (VCC) | 5V      |
| Ground (GND) | GND    |

### Camera Connection:
- Connect the Raspberry Pi Camera V2 to the **CSI port** on the Raspberry Pi.

---

## 4. Software Setup

### Raspberry Pi: Install OpenCV 2 (C++)
1. Update the system:
   ```bash
   sudo apt update && sudo apt upgrade
   ```
2. Install OpenCV development libraries:
   ```bash
   sudo apt install libopencv-dev
   ```
3. Test OpenCV with a sample C++ program:
   ```cpp
   #include <opencv2/opencv.hpp>
   #include <iostream>

   int main() {
       cv::Mat img = cv::imread("test_image.jpg");
       if (img.empty()) {
           std::cout << "Image not found!" << std::endl;
           return -1;
       }
       cv::imshow("Test Image", img);
       cv::waitKey(0);
       return 0;
   }
   ```
   Compile the program using:
   ```bash
   g++ -o test_opencv test_opencv.cpp `pkg-config --cflags --libs opencv4`
   ```

### Raspberry Pi: Install GStreamer
1. Install GStreamer and related plugins:
   ```bash
   sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
   ```
2. Test the pipeline with the Raspberry Pi Camera:
   ```bash
   libcamera-vid --inline --width 640 --height 480 --timeout 0 -o - | gst-launch-1.0 fdsrc ! decodebin ! videoconvert ! appsink
   ```

---

## 5. Power Setup

- Use a reliable **5V, 2.5A** power supply for the Raspberry Pi.
- Power the ESP32 using either:
  - A 5V USB connection.
  - The **5V and GND pins** on the ESP32 board.

---

## 6. Final Assembly and Testing

1. Secure all components to ensure stability.
2. Verify wiring connections.
3. Power on the system and manually test the pan-tilt mechanism by sending test signals to the servos.

---

With the hardware and software setup complete, proceed to the **[[Image Processing](https://github.com/studas/rpi_auto_aim/wiki/Image-Processing)](https://github.com/studas/rpi_auto_aim/wiki/Image-Processing)** section for details on the image processing pipeline.