# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:

<img width="1600" height="1504" alt="image" src="https://github.com/user-attachments/assets/ffb46599-8c1a-4ab5-8d5c-f16f2437b73f" />

<img width="1068" height="1280" alt="image" src="https://github.com/user-attachments/assets/dd15567d-dc27-42fd-8385-f126d5d99bdb" />

# OUTPUT GRAPH :

<img width="848" height="1279" alt="image" src="https://github.com/user-attachments/assets/4e2fdf29-6885-4213-a452-1b4cdc54e9e4" />

# RESULT:

<img width="1296" height="490" alt="image" src="https://github.com/user-attachments/assets/f95c80f0-7ed5-411b-b530-6538c29a6e85" />


