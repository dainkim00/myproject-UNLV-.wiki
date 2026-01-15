# IMU

## Step-by-Step Instructions

### Check for your i2c connection
```
sudo i2cdetect -y 1
```
### Create a storage directory for im logs
```
mkdir -p imu_logs
cd ..
```
### Create a virtual environment
```
python3 -m venv ~/imu_env
source ~/imu_env/bin/activate
```
### Update libraries
```
pip install --upgrade pip
pip install smbus2 BMI160-i2c
pip install numpy ahrs
pip install pandas
pip install matplotlib --prefer-binary
```

### Data Collection
Place your codes in the imu_logs directory
```
cd imu_logs/
python bmi160_screen_fusion.py
```

### Installing OpenBLAS on Linux: A library optimized for high-performance mathematical computing, including matrix and vector operations.
```
sudo apt update
sudo apt install -y libopenblas0
```

### Record the data
- Press Enter for recording the data
- Press Enter again to stop recording
- Type q to quit data collection

### Perform data analysis
```
python analyzebmi160.py ~/imu_logs/bmi160_20260113_150737.csv
```

### close the virtual environment
```
deactivate
```

## Analysis of BMI160 Sensor Data

![alt](https://github.com/dainkim00/myproject-UNLV-/blob/main/bmi160_fusion_20260114_150311_analysis.png)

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


# Microphone
```
sudo apt install vim
```
```
sudo vim /boot/firmware/config.txt
```
### This is how the /boot/firmware/config.txt should look

```
# Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c_arm=on
dtparam=i2s=on
dtparam=spi=on

# Enable audio (loads snd_bcm2835)
dtparam=audio=off
dtoverlay=googlevoicehat-soundcard
```
### Create a new virtual environment
```
python3 -m venv ~/audio_proj
source ~/audio_proj/bin/activate
```

### Install dependency 
```
pip install --upgrade pip setuptools wheel
pip install numpy
pip install sshkeyboard==2.3.1
pip install scipy
pip install --no-cache-dir --force-reinstall pyaudio==0.2.14
pip install matplotlib --prefer-binary
```

### Install System Dependencies
```
sudo apt install git 
sudo apt install htop -y
sudo ldconfig 
```
### Check library install
```
python -c "import pyaudio; print(pyaudio.__version__)"
chmod +x record.py
python record.py
python analyze_audio.py rec_key_1768431585_lp.wav
deactivate
ctrl+c
python visualize_audio.py rec_key_1768431585_lp.wav
```