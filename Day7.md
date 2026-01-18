# IMU

## Step-by-Step Instructions

Check for your i2c connection
```
sudo i2cdetect -y 1
```
Create a storage directory for im logs
```
mkdir -p imu_logs
cd ..
```
Create a virtual environment
```
python3 -m venv ~/imu_env
source ~/imu_env/bin/activate
```
Update libraries
```
pip install --upgrade pip
pip install smbus2 BMI160-i2c
pip install numpy ahrs
pip install pandas
pip install matplotlib --prefer-binary
```

Data Collection
Place your codes in the imu_logs directory
```
cd imu_logs/
python bmi160_screen_fusion.py
```

Installing OpenBLAS on Linux: A library optimized for high-performance mathematical computing, including matrix and vector operations.
```
sudo apt update
sudo apt install -y libopenblas0
```

Record the data
- Press Enter for recording the data
- Press Enter again to stop recording
- Type q to quit data collection

Perform data analysis
```
python analyzebmi160.py ~/imu_logs/bmi160_20260113_150737.csv
```

close the virtual environment
```
deactivate
```

## Analysis of BMI160 Sensor Data

<img width="947" height="621" alt="KakaoTalk_20260115_233330062" src="https://github.com/user-attachments/assets/d067aeae-71d1-4c30-826f-23e014cca274" />


## 1. Overall Motion Status Analysis
The most prominent data points are found in the Motion Distribution pie chart and the Motion state time-series graph.

* Primary State: 90.1% of the total recorded time is classified as "fast" motion.

* Motion Flow: Persistent fast movement is observed from approximately 0 to 48 seconds.

* Transition: Toward the end of the session, the state transitions into "slow" (9.4%) and "unknown" (0.5%) before stopping.

## 2. Physical Intensity (Acceleration & Gyroscope)
* Acceleration (Acc mag): During active periods, the acceleration magnitude peaks between 30 and 35 m/s^2

* Dynamic Range: Compared to the baseline gravity (9.81m/s^2), the data shows highly dynamic acceleration and deceleration cycles.

* Rotation Speed (Gyro mag): The gyroscope frequently records values exceeding 400 deg/s.

* Interpretation: These high values indicate that the sensor was not just moving linearly but was being rotated or shaken very rapidly.

## 3. Orientation and Attitude (Euler & Quaternion)
* Euler Angles:

> * Yaw (Purple): Significant directional changes occur, starting from 0° and reaching approximately 150°.

> * Roll (Red) & Pitch (Green): These oscillate irregularly between -150° and +50°, showing constant changes in the sensor's tilt.

* Quaternion:

> * Mathematical Representation: This graph provides a stable representation of complex 3D rotations.

> * Activity Peak: The components (qw,qx,qy,qz) intersect and fluctuate most violently between the 20 and 40-second marks, indicating the most complex rotational movements occurred during this window.

## 4. Conclusion
This data appears to be collected during a hands-on session using the RPI Zero W2. The patterns suggest the sensor was being held and moved through rapid, intentional gestures or vigorous rotations. A particularly sharp shift in Yaw around the 30-second mark points to a major change in orientation at that specific moment.






# Audio Acquisition and Analysis
This report documents the practical implementation of audio data collection and signal processing using the Raspberry Pi Zero W2 and M5Core2, as part of the Day 7 Hands-On session.

<img width="2000" height="1200" alt="image" src="https://github.com/user-attachments/assets/8c047169-d354-4f15-bc8d-7745f6c90cde" />


## 1. Project Objective
The primary goal was to interface microphone hardware with an embedded Linux environment, capture real-time audio signals, and perform frequency-domain analysis. This serves as the foundational step for feature extraction in Embedded Machine Learning.



## 2. System Configuration & Setup
### 2.1 Hardware Interface
The Raspberry Pi configuration was updated via /boot/firmware/config.txt to enable the necessary I2S and I2C protocols for the audio HAT. The onboard default audio was disabled to prevent driver conflicts.

```
dtparam=i2c_arm=on
dtparam=i2s=on
dtparam=spi=on
dtparam=audio=off
dtoverlay=googlevoicehat-soundcard
```

### 2.2 Software Environment
A dedicated Python virtual environment was utilized to manage dependencies for audio processing and visualization.

* Key Libraries: pyaudio (for I/O), scipy (for signal processing), and matplotlib (for visualization).

* Environment: Python 3.x on Raspberry Pi OS.



## 3. Implementation Results
### 3.1 Audio Recording
Using the record.py script, audio was sampled and saved in .wav format. The process involved testing the sensitivity and gain of the microphones integrated into the RPi Zero W2 and M5Core2.

### 3.2 Signal Analysis
The captured audio was analyzed through the following visualizations:

* Waveform Analysis: The time-domain plot displays the amplitude of the recorded signal over a 5-second duration. This helps in identifying signal clipping or background noise levels.

* Spectrogram Generation: The frequency-domain analysis shows the intensity of frequencies up to 20kHz. As seen in the results, the dominant energy is concentrated in the lower frequency bands, which is characteristic of human speech or ambient environmental sounds.



## 4. Key Findings & Conclusion
* Hardware Integration: The I2S interface was successfully established, allowing the RPi Zero W2 to function as a digital audio recorder.

* Feature Extraction Readiness: By generating the spectrogram, we have verified that the raw data is clean and ready for MFCC (Mel-frequency cepstral coefficients) extraction. MFCCs will serve as the primary features for training subsequent neural network models.

* X11 Forwarding: To view the plots directly from the headless Raspberry Pi, X11 forwarding was utilized as an alternative to the plt.show() command.