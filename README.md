# VuMeter
I developed a 10 LED VU-meter designed to visualize audio semnals in a logarithmic scale. The circuit processes an analog audio input and provides a real-time visual feedback with adjustable sensitivity.
Project blocks:
1. An peak detector using a Schottky diode, capacitor and potentiometer
2. Voltage divider with adjustable sensitivity and logarithmic resistor values. This ensures every LED has a specific dB value
3. 10 comparators that triggers each LED independently by comparing the signal from the peak detector with the logarithmic reference ladder.
