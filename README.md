# Fl-I Ching

Arduino I Ching divination device - a modern interpretation of the ancient Chinese oracle.

## Overview

This project implements a complete I Ching divination experience on Arduino hardware with an OLED display. The device generates hexagrams using the traditional yarrow stalk probability distribution and displays beautiful animations throughout the reading process.

## Hardware Requirements

- **Microcontroller**: Arduino (Uno, Nano, or compatible)
- **Display**: 128x64 OLED display (SSD1306, I2C)
- **Input**: Push button (connected to pin D2)
- **Output**: Small speaker or piezo buzzer (connected to pin D8)
- **Connections**:
  - OLED: I2C (SDA/SCL)
  - Button: Digital Pin 2 (with internal pullup)
  - Speaker: Digital Pin 8

## Software Requirements

### Arduino Libraries

Install these libraries via the Arduino Library Manager:

1. **Wire** (built-in)
2. **Adafruit GFX Library**
3. **Adafruit SSD1306**

### Installation

1. Clone this repository or download the Arduino sketch
2. Open `arduino/i_ching/i_ching.ino` in Arduino IDE
3. Install required libraries (see above)
4. Select your board type (Tools > Board)
5. Select the correct COM port (Tools > Port)
6. Upload to your Arduino

## Features

### Authentic I Ching Divination

- **Correct Probabilities**: Uses the traditional yarrow stalk method probabilities
  - Old Yin (6): 1/16
  - Young Yang (7): 5/16
  - Young Yin (8): 7/16
  - Old Yang (9): 3/16

- **Changing Lines**: Automatically detects and displays transformed hexagrams when changing lines (Old Yin/Yang) are present

- **Complete Hexagram Set**: All 64 hexagrams with traditional names

### User Experience

- **Guided Experience**: Step-by-step prompts guide you through the divination process
- **Beautiful Animations**: Rotating Yin-Yang symbols and convergent line animations
- **Audio Feedback**: Tones and sounds enhance the mystical experience
- **Interactive**: Button-press advancement through each stage

### States & Flow

1. **Splash Screen**: Introduction
2. **Yin-Yang Animation**: Meditative opening
3. **Contemplation**: Prompt to reflect on your question
4. **Question**: Ask your question
5. **Casting**: Generate six lines with convergent animations
6. **Trigrams**: Display lower and upper trigrams
7. **Reading**: Show primary hexagram with number and element names
8. **Transformation**: If changing lines exist, show the transformed hexagram
9. **Reset**: Yin-Yang animation and return to start

## Usage

1. Power on the device
2. Wait for the splash screen
3. Press the button to begin
4. Think about your question when prompted
5. Press the button to cast each line
6. View your hexagram reading
7. If changing lines are present, the transformed hexagram will display
8. Press button to restart for a new reading

## Technical Details

### Memory Optimization

- Trigram images stored in PROGMEM
- Hexagram names stored in PROGMEM
- Compact bitmap format for animations

### Debouncing

- Robust button debouncing (200ms delay)
- State-based button handling prevents accidental double-presses

### Safety Features

- 60-second timeout on all states prevents system hangs
- Serial debugging output for troubleshooting

## Customization

You can modify various parameters in the code:

- **Animation Speeds**: Adjust frame delays in each state
- **Tone Frequencies**: Change the `playTone()` calls
- **Display Timings**: Modify state duration thresholds
- **Button Debounce**: Adjust `debounceDelay` constant

## Troubleshooting

### Display Issues

- Check I2C address (default: 0x3C)
- Verify I2C connections (SDA/SCL)
- Test with I2C scanner sketch

### Button Not Responding

- Verify button is connected to D2
- Check button wiring (one side to D2, other to GND)
- Monitor Serial output (9600 baud) for button state changes

### No Sound

- Verify speaker/buzzer connection to D8
- Check that speaker polarity is correct
- Try adjusting tone frequencies

## Project Structure

```
FliChing/
├── README.md
└── arduino/
    └── i_ching/
        └── i_ching.ino
```

## License

This project is open source. Feel free to modify and share.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## Credits

Based on the ancient Chinese I Ching (Book of Changes) divination system.

## Version History

- **v3.0**: Complete and working implementation with verified probabilities
  - Correct yarrow stalk probabilities
  - Changing line detection and transformation
  - Smooth animations and user experience
  - Robust button handling
