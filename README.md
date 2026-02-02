# Resistor Color Code Calculator

A C++ console application that calculates the resistance value of a resistor based on its color bands. It supports 3, 4, 5, and 6-band resistors.

## Features
- **Multi-band Support**: Calculate resistance for 3, 4, 5, or 6-band resistors.
- **Tolerance Calculation**: Includes tolerance percentage for 4, 5, and 6-band resistors.
- **PPM Support**: Displays temperature coefficient (PPM) for 6-band resistors.
- **Interactive Interface**: Simple command-line interface to input band details.

## Getting Started

### Prerequisites
- A C++ Compiler (e.g., G++, MinGW, or Visual Studio).
- Windows OS (The code uses `<windows.h>` for console coloring).

### Compilation
To compile the program, use a C++ compiler. For example, using G++:

```bash
g++ myfirstprojectt.cpp -o resistor_calculator.exe
```

### Usage
1. **Run the executable**:
   ```bash
   ./resistor_calculator.exe
   ```
2. **Select Band Count**: Enter the number of bands (3, 4, 5, or 6) when prompted.
3. **Enter Color Codes**: Input the corresponding number for each color band *separated by spaces*.

### Color Code Reference
Use the following numbers to represent colors when prompted by the application:

| ID | Color   |
|----|---------|
| 0  | Black   |
| 1  | Brown   |
| 2  | Red     |
| 3  | Orange  |
| 4  | Yellow  |
| 5  | Green   |
| 6  | Blue    |
| 7  | Violet  |
| 8  | Grey    |
| 9  | White   |
| 10 | Gold    |
| 11 | Silver  |
| 12 | Pink    |

### Example
**Scenario**: Calculating a 4-band resistor (Red, Red, Brown, Gold).
1. Run the app.
2. Enter `4` for the number of bands.
3. Enter `2 2 1 10` (Red Red Brown Gold).
4. The program will output the resistance value and tolerance.

## Notes
- The application uses `windows.h` features like `Sleep()` and `SetConsoleTextAttribute`, so it is designed to run natively on Windows.
