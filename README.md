# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/af1f3ff2-7c80-4bf3-92a4-da87308ee352" />


# CALCULATION
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/443476f4-948d-48fb-8012-18c8edfdea93" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/3e51ec0d-e374-4653-b584-dcfb807a5973" />


# MODEL GRAPH
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/21ecfc8e-3fed-43fe-82c3-0fed1c11d5bf" />

# RESULT
thus the Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
