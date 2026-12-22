# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :

<img width="1177" height="765" alt="image" src="https://github.com/user-attachments/assets/f85c92e8-e487-445c-ab1a-b4b6733de98f" />

<img width="829" height="1280" alt="image" src="https://github.com/user-attachments/assets/8d284e86-e085-4618-b75b-27ce07ff579c" />

<img width="1168" height="1280" alt="image" src="https://github.com/user-attachments/assets/14b0af1f-9cea-4761-b7ef-2e2d7b2bba38" />

# OUTPUT GRAPH :

<img width="931" height="1280" alt="image" src="https://github.com/user-attachments/assets/cf137dcb-51e7-4678-8660-44fe37cacb37" />

# RESULT :

<img width="1296" height="616" alt="image" src="https://github.com/user-attachments/assets/d2105546-b322-431f-9ff7-a47bfa3848f3" />
