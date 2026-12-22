# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :

<img width="1201" height="1135" alt="image" src="https://github.com/user-attachments/assets/f2ec5fe5-0352-451c-84df-e31c992ad071" />

<img width="1164" height="1279" alt="image" src="https://github.com/user-attachments/assets/36bce8d2-0242-4487-ba09-c82be8511484" />

# OUTPUT GRAPH :

<img width="1064" height="1280" alt="image" src="https://github.com/user-attachments/assets/a92dfdb4-4a81-40cc-ac10-4c38279aa388" />

# RESULT :

<img width="1296" height="706" alt="image" src="https://github.com/user-attachments/assets/c9ca2d2f-b377-4e67-9d69-4224c380e2ab" />
