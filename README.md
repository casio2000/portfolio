# Embedded Systems Engineer

Designing end-to-end embedded hardware and bare-metal firmware—taking products from **3D CAD and schematic capture** through **PCB layout, low-level C/Assembly firmware, and industrial commissioning**.

## Featured Engineering Projects

| Project | Architecture & MCU | Key Engineering Highlights |
| :--- | :--- | :--- |
| **1. Multi-Axis CNC Cutting & Slitting Controller** | Dual-MCU (PIC18F458 + PIC16F88P), 3-Board System | End-to-end CAD-to-machine build; 2-axis stepper motion, 8 opto-inputs, 8 power relays, Schmitt-triggered DB15 bus. |
| **2. USB Modbus Kiosk & Vending Controller** | PIC18F4550 (48 MHz USB CDC), Inline Adapter PCB | Custom Modbus ASCII stack with LRC checking, 4x 52kHz buck rails with ADC fault shutdown, 3x DS18B20. |
| **3. Dual-Board Medical CPR Assistance Unit** | PIC18F2550 + L-Shaped HMI Board, BU9450 MP3 Decoder | Context-saving assembly ISR (80-180 BPM), priority audio FIFO over I2C, 16-digit MAX7219 LED display. |
| **4. 10-Channel Opto-Isolated Data Logger** | PIC24EP256GP202 (16-bit MCU), DS1302 RTC, SD Card | 10-channel galvanic isolation (LTV-817B), cascaded 74HC165/74HC595 shift registers, SPI SD logging. |
| **5. Industrial 4-20mA Loop Meter & Modbus Transmitter** | PIC16F883P, MCP3425 (16-bit ADC), MAX481CPA RS485 | 62.5uV resolution acquisition, open-loop fault detection, isolated 220VAC mains, break-away 1-layer PCB. |
| **06. Prototype 5 kW Grid-Tied Inverter with Anti-Islanding** | TMS320F241, PIC16F676, PWM, IGBT DRIVER, Isolated Power Gate Driver, Anti-Islanding | integrated PWM with Dead-Time Insertion generation, zero-crossing detection, High-Speed IGBT Gate Driver, IGBT fault protection, Pure sinusoidal output |
