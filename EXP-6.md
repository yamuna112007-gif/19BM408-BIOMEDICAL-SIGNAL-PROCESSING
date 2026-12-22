# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :

<img width="623" height="1040" alt="image" src="https://github.com/user-attachments/assets/facd70fa-bfa5-4de9-8e2b-6f5bad30b0ee" />

<img width="623" height="1040" alt="image" src="https://github.com/user-attachments/assets/415cab56-3dfd-4166-9068-c5b4400d11b3" />

<img width="1594" height="1206" alt="image" src="https://github.com/user-attachments/assets/1e8e9ff9-61ae-407e-a111-b7c6cd79883e" />

# OUTPUT GRAPH :

<img width="839" height="1280" alt="image" src="https://github.com/user-attachments/assets/e9ad0472-11aa-47a5-8993-cbc1a9e5ca75" />

# RESULT:

<img width="1598" height="716" alt="image" src="https://github.com/user-attachments/assets/f682170f-f432-47ff-a5ad-d2fed6dcc05e" />
