# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :

<img width="827" height="1280" alt="image" src="https://github.com/user-attachments/assets/993b0e62-df13-4dcb-a25a-26635302f5b0" />

<img width="1123" height="1280" alt="image" src="https://github.com/user-attachments/assets/ce30f17d-d110-49e9-80b8-5ff0e4ec936b" />

# OUTPUT GRAPH :

<img width="972" height="1280" alt="image" src="https://github.com/user-attachments/assets/906dd4d9-913c-4f12-bc3e-c70a5106d23d" />

# RESULT :
<img width="1598" height="716" alt="image" src="https://github.com/user-attachments/assets/f0537ed5-7772-436f-939d-db50100ccb02" />

