# Answers to the questions we got for Block 2 in class

## The USB Port: What goes through this single cable?

- Power for the board.
- Data communication between the computer and the board.
- Programs (code) uploaded from the computer to the board.

## The LEDs ON, L, TX, and RX: When does each light up? What do the letters stand for?

- ON: Lights up when the board is powered on.
- L: The built-in LED, which can be controlled by your program. It is often connected to pin 13.
- TX: Stands for Transmit. Lights up when the board sends data.
- RX: Stands for Receive. Lights up when the board receives data.

## The RESET Button: What happens to your program when you press it?

- The program running on the microcontroller restarts from the beginning.
- The program itself is not deleted.

## Unplug the USB cable and plug it back in. Is your program still there? What can you conclude from this?

- Yes, the program is still there.
- This means the program is stored in non-volatile memory (Flash memory).
- The program remains saved even when the power is disconnected.

## There are two chips with many connections on the board. One is the actual microcontroller, and the other handles the USB connection. Which is which?

- On an Arduino Uno R3
  - **ATmega328P**: The main microcontroller. It runs your program.
  - **ATmega16U2**: Handles communication between the computer and the board via USB.

## After clicking Verify, the IDE displays two memory sizes. What is each memory used for?

- **Program Storage (Flash Memory)**: Stores your program (code), even when the board is switched off.
- **Dynamic Memory (SRAM)**: Stores temporary data while the program is running, such as variables and calculations. Its contents are lost when the power is switched off.

## If a program cannot be uploaded, there can be two very different causes. Create two errors: one in the code and one in the connection. Write down the error message (exact wording) and explain how you can tell from the message where the cause of the problem lies. 

- At the time of writing this, there was no Arduino available for testing.
