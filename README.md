# KeyboardScrollv3.X

A USB HID keyboard and scroll wheel controller implemented for Microchip PIC microcontrollers. This project provides USB keyboard functionality with additional scroll/volume control via a rotary encoder.

## Overview

This firmware project implements a USB Human Interface Device (HID) that functions as a keyboard with additional scroll wheel capabilities. The device can send standard keyboard key presses and volume/scroll wheel events to a connected computer.

## Features

- **USB HID Keyboard**: Standard keyboard functionality with key press detection
- **Rotary Encoder Support**: Clockwise/counter-clockwise rotation detection for volume or scroll control
- **Button Input**: Multiple button inputs (S2, S3) for additional functionality
- **LED Status Indicators**: USB connection and activity status via LEDs
- **Microchip USB Stack**: Built on Microchip's USB Device Library

## Hardware Requirements

- Microchip PIC microcontroller (with USB support)
- Rotary encoder for scroll/volume control
- Push buttons (S2, S3)
- Status LEDs
- USB connector

## Software Requirements

- **MPLAB X IDE**: Microchip's development environment
- **XC8 Compiler**: C compiler for PIC microcontrollers
- **Microchip Libraries for Applications (MLA)**: USB device framework

## Project Structure

```
KeyboardScrollv3.X/
├── main.c                      # Main application entry point
├── app_device_keyboard.c/.h    # USB HID keyboard application layer
├── encoder.c/.h                # Rotary encoder driver
├── buttons.c/.h                # Button input handling
├── leds.c/.h                   # LED status indicators
├── system.c/.h                 # System initialization and tasks
├── usb_*.c/.h                  # Microchip USB device stack
├── Makefile                    # Build configuration
└── nbproject/                  # MPLAB X project files
```

## Key Components

### USB HID Implementation
- **app_device_keyboard.c**: Main HID keyboard functionality and USB communication
- **usb_descriptors.c**: USB device and HID report descriptors
- **usb_device*.c/.h**: Microchip USB device stack implementation

### Hardware Drivers
- **encoder.c/.h**: Rotary encoder state machine for detecting rotation direction
- **buttons.c/.h**: Debounced button input handling
- **leds.c/.h**: LED control for status indication

### System Framework
- **system.c/.h**: System initialization, configuration, and main task scheduler
- **io_mapping.h**: Pin definitions and hardware abstraction

## Building the Project

1. **Open in MPLAB X IDE**:
   ```bash
   # Open the project directory in MPLAB X IDE
   File -> Open Project -> KeyboardScrollv3.X
   ```

2. **Configure Target Device**:
   - Select your target PIC microcontroller
   - Configure programmer/debugger

3. **Build Project**:
   ```bash
   # In MPLAB X IDE
   Production -> Build Project

   ```

4. **Program Device**:
   ```bash
   # In MPLAB X IDE
   Production -> Make and Program Device
   ```

## Usage

1. **Connect Hardware**: Wire the rotary encoder, buttons, and LEDs according to your pin configuration
2. **Program Device**: Flash the firmware to your PIC microcontroller
3. **USB Connection**: Connect the device to a computer via USB
4. **Device Recognition**: The device should enumerate as a USB HID keyboard
5. **Operation**:
   - Buttons send configured key presses
   - Encoder rotation sends volume/scroll events
   - Status LEDs indicate USB connection state

## Configuration

### Pin Mapping
Modify `io_mapping.h` to match your hardware connections:
- Encoder pins (A/B phases)
- Button inputs
- LED outputs
- USB D+/D- pins

### HID Reports
Customize the HID report descriptor in `usb_descriptors.c` to modify:
- Supported key codes
- Consumer control functions (volume, scroll)
- Report formats

## License

This project is based on Microchip's sample code and is subject to multiple licenses:

- **Apache License 2.0**: Main application code (Copyright 2016 Microchip Technology Inc.)
- **Microchip Software License**: USB stack and hardware abstraction layers

See individual source files for specific license terms.

## Microchip Resources

- [Microchip Libraries for Applications (MLA)](http://www.microchip.com/mla_license)
- [USB Device Library Documentation](https://www.microchip.com)
- [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)

## Contributing

This project is based on Microchip's reference implementation. Modifications and improvements should maintain compatibility with the Microchip USB Device Library framework.

## Support

For technical support with Microchip tools and libraries:
- [Microchip Support](https://www.microchip.com/support)
- [Microchip Developer Community](https://www.microchip.com/forums)

For project-specific issues, please refer to the source code documentation and comments within the individual modules.