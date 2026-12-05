---
title: Verilog Examples
type: docs
weight: 5
sidebar:
  open: true
prev: /docs/getting-started-with-verilog/installing-apio/
next: /docs/verilog-example/servo-sweep/
---

Ready to dive deeper into hardware design? This section is dedicated to hands-on Verilog projects that you can build and run directly on your Soan Papdi.

<br>

{{% steps %}}

### Servo Sweep

Learn how to harness the FPGA's internal clock to generate a precise PWM (Pulse Width Modulation) signal and control a physical servo motor.

{{< cards >}}
  {{< card link="/docs/verilog-example/servo-sweep/" title="1. Servo Sweep" >}}
{{< /cards >}}

### MAX7219 8×8 LED Matrix

Drive an 8×8 LED matrix over SPI using a MAX7219 driver chip — read onboard switches for a live bar graph, display static patterns, or run a moving-dot animation.

{{< cards >}}
  {{< card link="/docs/verilog-example/max7219-led-matrix/" title="2. MAX7219 8×8 LED Matrix" >}}
{{< /cards >}}

### HC-SR04 Ultrasonic Distance Sensor

Read distance from an HC-SR04 ultrasonic sensor and light up the 8 onboard LEDs as a real-time bar-graph distance meter.

{{< cards >}}
  {{< card link="/docs/verilog-example/hc-sr04-sensor/" title="3. HC-SR04 Ultrasonic Distance Sensor" >}}
{{< /cards >}}

### Up/Down Counter & Stopwatch

Turn the Soan Papdi into a 3-digit up/down counter or a 0.1 s-resolution stopwatch, driving a common-cathode 7-segment display with switch-selectable modes.

{{< cards >}}
  {{< card link="/docs/verilog-example/counter/" title="4. Up/Down Counter & Stopwatch" >}}
{{< /cards >}}

### CORDIC Sine & Cosine

Build a pure hardware CORDIC engine that computes sine and cosine using only shifts and adds — no multipliers or floating-point — interfaced with an RP2040 over SPI.

{{< cards >}}
  {{< card link="/docs/verilog-example/cordic/" title="5. CORDIC Sine & Cosine" >}}
{{< /cards >}}

### Canny Edge Detection

Run a full 6-stage Canny edge detection pipeline in pure FPGA hardware, with an RP2040 streaming grayscale pixels and displaying live edges on an ST7789 screen.

{{< cards >}}
  {{< card link="/docs/verilog-example/canny-edge-detection/" title="6. Canny Edge Detection" >}}
{{< /cards >}}

{{% /steps %}}

<!-------------------------------------------------------------------------->

<br>

## More Examples Coming Soon!

We’re working on more Verilog examples for Soan Papdi. Stay tuned!
