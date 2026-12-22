# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :

<img width="1599" height="1412" alt="image" src="https://github.com/user-attachments/assets/62d45d15-5d6d-4ba1-96f4-e1e8729a75aa" />

<img width="815" height="1280" alt="image" src="https://github.com/user-attachments/assets/c8d54c80-29f6-4989-9bb1-3271cb571f29" />

# OUTPUT GRAPH :

<img width="1087" height="1280" alt="image" src="https://github.com/user-attachments/assets/5389458b-cab8-456a-bed9-d1d701eb78c6" />

# RESULT :

<img width="1264" height="825" alt="image" src="https://github.com/user-attachments/assets/bf4712fc-78e3-4622-8813-e291f67d8fb4" />
