# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:

<img width="1296" height="1297" alt="image" src="https://github.com/user-attachments/assets/0277acc4-7ff7-4766-bc5a-c3ce12ef1c6f" />

<img width="1296" height="1255" alt="image" src="https://github.com/user-attachments/assets/f295c66e-2482-4538-8808-d0eb0e9a18b3" />

# OUTPUT GRAPH:

<img width="1152" height="648" alt="image" src="https://github.com/user-attachments/assets/ae04f8cc-ad12-4c83-8276-49a2db5a3955" />

# Result :
<img width="1296" height="705" alt="image" src="https://github.com/user-attachments/assets/0d4dce92-cb50-499c-b68d-c2866a7442a7" />


