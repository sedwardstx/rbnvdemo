# From MOSFETs to Machine Vision: Practical Robotics at Robot Builders Night

*Robot Builders Night Virtual — December 15, 2026*

Robot building spans an unusually wide range of engineering disciplines. A single project may require power electronics to move its motors, embedded computing to interpret sensor data, and a user interface that overlays useful information on the physical world.

That breadth was evident during the December 15 Robot Builders Night Virtual meeting. The conversation moved from correctly crediting a robot’s creator to MOSFET motor drivers, Espressif’s powerful ESP32-P4 processor, and the potential role of augmented reality in robotics.

## Giving Robot Builders Proper Credit

Jim F opened one thread by asking whether Mark D had built the robots featured in an earlier artificial-intelligence presentation by Paul Bouchier. Paul clarified that the robots were built by **Mark R**.

The correction was brief, but attribution matters in a technical community. A working robot represents far more than its visible hardware: mechanical design, wiring, firmware, debugging, testing, and many unsuccessful iterations are all part of the final result. Correctly identifying a project’s builder helps other members find the right person when they want to understand—or reproduce—the design.

## N-Channel or P-Channel? Choosing MOSFETs for Motor Control

Jim F also asked for guidance, schematics, and example code for driving motors with **N-channel and P-channel MOSFETs**. Although the detailed responses were not preserved in the meeting notes, the question raises several important design considerations.

### The simplest option: an N-channel low-side switch

For a brushed DC motor that only needs to turn in one direction, an N-channel MOSFET used as a low-side switch is often the easiest solution:

```text
 Motor supply
     +
     |
   [Motor]
     |
     +------|<|------+
     |   Flyback     |
     |    diode      |
   Drain             |
 [N-MOSFET]          |
   Source------------+---- Ground
     |
    GND

MCU PWM pin --[Gate resistor]--> Gate
                              |
                         [Pull-down]
                              |
                             GND
```

The microcontroller drives the MOSFET gate with a digital or PWM signal. The MOSFET switches the motor’s connection to ground, allowing speed to be controlled through pulse-width modulation.

N-channel devices are generally preferred for this arrangement because they typically offer lower on-resistance than similarly sized P-channel parts. Lower resistance means less voltage drop and less heat.

Important design details include:

- Use a **logic-level MOSFET** whose on-resistance is specified at the microcontroller’s actual gate voltage, such as 3.3 volts.
- Place a resistor between the GPIO and gate to limit peak gate current and reduce ringing.
- Add a gate-to-ground pull-down resistor so the motor stays off while the controller is starting or disconnected.
- Use a flyback path appropriate for the motor and switching strategy.
- Connect the motor supply ground and controller ground when using a non-isolated driver.
- Confirm that the MOSFET’s voltage, current, power, and safe-operating-area ratings are adequate for motor startup and stall current.

A MOSFET advertised with an impressive current rating may still perform poorly if that rating assumes a 10-volt gate drive or an ideal heatsink. The on-resistance listed at the intended gate voltage is usually a more useful starting point.

### When a P-channel MOSFET is useful

A P-channel MOSFET can simplify a **high-side switch**, where the motor is connected or disconnected from the positive supply:

```text
Motor supply ---- Source [P-MOSFET] Drain ---- Motor ---- Ground
                     |
                    Gate
                     |
          Pull up to source for OFF
          Pull lower to turn ON
```

This arrangement can be useful when the load must remain connected to ground. However, controlling the gate becomes more complicated when the motor voltage is higher than the microcontroller voltage. A transistor or dedicated gate-control circuit may be required to protect the GPIO and keep the MOSFET’s gate-to-source voltage within its maximum rating.

P-channel MOSFETs are convenient, but they usually have higher on-resistance than comparable N-channel devices.

### Bidirectional control requires an H-bridge

A single MOSFET can switch or modulate a motor, but it cannot reverse the motor’s polarity. Robots that need forward and reverse motion normally use an **H-bridge**.

An H-bridge may use:

- N-channel MOSFETs on both the high and low sides, plus a gate driver;
- P-channel devices on the high side and N-channel devices on the low side; or
- An integrated motor-driver module.

All-N-channel bridges generally provide the best efficiency, but the high-side transistors require a driver capable of raising their gate voltage above the motor supply rail. Designers must also prevent **shoot-through**, a destructive condition in which both MOSFETs in one half-bridge conduct simultaneously.

For many small robots, a suitable integrated H-bridge is safer and faster to deploy than building a discrete bridge. A custom MOSFET design becomes attractive when current, voltage, efficiency, size, or thermal requirements exceed the capabilities of common modules.

### PWM control in software

The software side can be relatively simple. The following platform-neutral pseudocode illustrates one-direction speed control:

```c
configure_pwm(MOTOR_PWM_PIN, 20000);  // 20 kHz PWM

void set_motor_speed(float command)
{
    command = clamp(command, 0.0, 1.0);
    pwm_write(MOTOR_PWM_PIN, command);
}

void stop_motor(void)
{
    pwm_write(MOTOR_PWM_PIN, 0.0);
}
```

A PWM frequency above the audible range can reduce motor whine, although the best frequency depends on the motor, MOSFET switching losses, gate driver, and control requirements. Directional control adds bridge input signals and should include a short dead time where necessary.

Motor stall current deserves particular attention. It can be several times greater than the normal running current and is often the real factor that determines MOSFET, driver, connector, trace, and power-supply sizing.

## ESP32-P4: More Processing at the Edge

D Steele introduced the **ESP32-P4** as a high-performance embedded computing platform and shared a [video overview of the ESP32-P4](https://youtu.be/KRolCZ0ksPU).

The ESP32-P4 occupies a different niche from the familiar wireless ESP32 boards. Its major features include a dual-core, 32-bit RISC-V processor running at up to 400 MHz, additional low-power processing capability, multimedia interfaces, and hardware intended to accelerate compute-intensive workloads.

According to [Espressif’s ESP32-P4 product information](https://www.espressif.com/en/products/socs/esp32-p4), the device includes capabilities relevant to robotics such as:

- MIPI camera and display interfaces;
- USB 2.0 high-speed support;
- Ethernet connectivity;
- image and video-processing hardware;
- external memory support;
- hardware security features; and
- peripherals for connecting sensors, storage, and other controllers.

One important distinction is that the ESP32-P4 does **not** include native Wi-Fi or Bluetooth. Designs requiring wireless communication can pair it with another Espressif chip—such as an ESP32-C6—or with a separate radio module.

### Where it could fit in a robot

The ESP32-P4 is particularly interesting for robots that need more local processing without moving to a Linux single-board computer. Potential applications include:

- Camera-based navigation and inspection;
- Graphical touchscreen interfaces;
- QR-code or fiducial detection;
- Local audio and image processing;
- Sensor fusion and data logging;
- Machine-vision preprocessing; and
- Communication between a high-level interface and a real-time motor controller.

A useful architecture might assign perception and user-interface tasks to the ESP32-P4 while a smaller real-time microcontroller handles encoders, safety limits, and motor-control loops.

```text
 Camera / Display
        |
        v
  +-------------+
  |  ESP32-P4   |---- Ethernet / USB / external radio
  | Perception  |
  | UI & logic  |
  +-------------+
        |
   SPI / UART / CAN
        |
        v
  +-------------+
  | Motor MCU   |
  | Encoders &  |
  | control     |
  +-------------+
        |
        v
   MOSFET driver
        |
        v
      Motors
```

This separation prevents image processing or interface workloads from disrupting timing-sensitive motion control. The ESP32-P4 remains a processor, not a motor power stage: motors still require appropriately rated drivers, power supplies, protection, and wiring.

Developers evaluating the platform can consult Espressif’s [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/) for device-specific software support and peripheral details.

## Augmented Reality: A Topic Worth Revisiting

Ed Mart briefly raised augmented reality, although the available notes do not preserve a longer discussion.

AR has several promising robotics applications:

- Overlaying planned and actual robot paths;
- Displaying sensor readings above physical components;
- Visualizing lidar scans or camera fields of view;
- Guiding assembly, calibration, and maintenance;
- Marking navigation goals in a shared workspace; and
- Providing an immersive interface for remote operation.

For builders, one practical starting point would be a phone or tablet application that receives robot telemetry and anchors it to a fiducial marker. A more advanced system could combine robot localization with a headset or browser-based WebXR interface.

AR also connects naturally with the ESP32-P4 discussion. A robot could perform local sensor and image processing, then transmit a compact pose, map, or telemetry stream to an AR display rather than sending raw data continuously.

## Closing Thoughts

This meeting touched three layers of a modern robot stack.

At the electrical layer, careful MOSFET selection determines whether a motor controller operates efficiently and survives stall conditions. At the computing layer, the ESP32-P4 offers embedded developers significantly more capability for graphics, vision, and edge processing. At the interface layer, augmented reality could make robot state and sensor data easier to understand.

Just as importantly, the attribution correction reminded the group that robotics is built by people. Recognizing the engineer behind a project—and documenting the circuit, software, and lessons learned—helps transform an individual experiment into knowledge the entire community can use.

## Suggested Visuals

1. **N-channel low-side motor-driver schematic** showing the gate resistor, pull-down resistor, flyback diode, and shared ground.
2. **MOSFET H-bridge diagram** illustrating current flow for forward and reverse motion.
3. **ESP32-P4 robot architecture diagram** connecting cameras, displays, a real-time motor controller, and external wireless hardware.
4. **AR maintenance mockup** with motor current, battery voltage, and sensor status overlaid on a physical robot.
5. **Thermal comparison graphic** showing how MOSFET on-resistance and motor current affect power dissipation.

## References

- [ESP32-P4: The High-Performance Compute Platform — video shared by D Steele](https://youtu.be/KRolCZ0ksPU)
- [Espressif ESP32-P4 product page](https://www.espressif.com/en/products/socs/esp32-p4)
- [ESP-IDF Programming Guide for ESP32-P4](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/)