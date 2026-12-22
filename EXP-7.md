# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :

<img width="1600" height="834" alt="image" src="https://github.com/user-attachments/assets/d829f7f0-1bbd-4f68-91f5-e613100ed948" />

<img width="985" height="1280" alt="image" src="https://github.com/user-attachments/assets/60297288-b15f-43da-b943-13b27bff6e90" />

# OUTPUT GRAPH :

<img width="1385" height="1600" alt="image" src="https://github.com/user-attachments/assets/015199cc-29cd-4ca8-8ea8-9e6b09b037e5" />

# RESULT :

<img width="1296" height="531" alt="image" src="https://github.com/user-attachments/assets/1b976576-1b05-4448-8524-3026bd1b9c68" />
