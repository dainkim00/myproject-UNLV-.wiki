**MQTT-Based IoT Data Pipeline and Data Analysis Lab
1. Objective**
The objective of this lab is to demonstrate an end-to-end IoT data pipeline using the MQTT protocol. Participants learn to collect temperature and humidity data from an M5Stack Core2, publish it to a Raspberry Pi Zero W2 broker, and perform advanced data processing, including drift simulation and outlier removal.

**2. System Architecture**
The data follows this pipeline:
• **Data Source**: M5Core2 with AHT20 sensor.

• **Communication**: Wi-Fi via MQTT Protocol.

• **Broker**: Mosquitto running on Raspberry Pi Zero W2.

• **Consumer/Analysis**: Python-based subscriber for logging, visualization, and processing.

**3. Task Implementation & Code Integration**

**Task 1: Real-Time Data Collection and Logging**
This task establishes the primary connection between the hardware and the database.

• **MQTT Broker Setup**: Install Mosquitto on Raspberry Pi7. Modify `/etc/mosquitto/mosquitto.conf` to include `listener 1883` and `allow_anonymous true` to enable remote access.

• **Data Consumer (`mqtt_loc_consumer.py`)**:
    ◦ Subscribes to the `lab/temphum` topic.

    ◦ Parses incoming JSON payloads containing temperature, humidity, and location data.

    ◦ Logs the data into `temphum_log.csv` with precise timestamps for future analysis.

**Task 2: Data Processing and Statistical Averaging**
Once data is flowing, processing techniques are applied to make the data actionable.
• **Moving Average (`mqtt_consumer_avg.py`)**:
    ◦ Processes incoming data streams from a single end-device to calculate average values.

    ◦ Useful for smoothing out sensor noise in real-time environments.
• **Data Preprocessing (`data_processing_comparison.py`)**:
    ◦ Handles missing values using linear interpolation.
    ◦ Removes outliers using Z-score filtering to ensure data integrity.
    ◦ Applies Min-Max Scaling and Standardization to prepare data for machine learning models.
****

**Task 3: Node Extension and Advanced Simulation**
The network is expanded to include multiple nodes and simulate real-world challenges like sensor degradation.
• **Raspberry Pi Local Sensor (`rpi_publisher_pct2075.py`)**:
    ◦ Interfaces a PCT2075 temperature sensor directly to the Raspberry Pi via I2C.

    ◦ Publishes data alongside the M5Core2 to demonstrate a multi-node environment.

    ◦ Includes a null placeholder for humidity to maintain data structure compatibility.

• **Synthetic Data Generation (`generate_synthetic_data_mqtt.py`)**:
    ◦ Generates a synthetic dataset with added noise and anomalies to test the robustness of the pipeline.
• **Drift Simulation (`drift_simulation.py`)**:
    ◦ Simulates Data Drift (loss of sensor accuracy) and Concept Drift (physical environment changes).
    ◦ Visualizes when a model's performance degrades, signaling the need for re-calibration.
**4. Hardware and Software RequirementsComponentSpecificationMicrocontrollers**

M5Stack Core2, Raspberry Pi Zero W2
**Sensors** AHT20 (Temp/Hum), PCT2075 (Temp)
**Broker** Mosquitto MQTT Broker
**Libraries (Python)**
`paho-mqtt`, `pandas`, `matplotlib`, `scikit-learn`, `scipy`
**Libraries (Arduino)**
`M5Core2`, `PubSubClient`, `ArduinoJson`, `Adafruit AHTX0`

**5. Learning Outcomes**
After completing this lab, participants will be able to:
1. Understand the MQTT publish/subscribe communication model.

2. Configure an MQTT broker using Mosquitto on Raspberry Pi.

3. Program the M5Core2 to publish sensor data via Wi-Fi.

4. Develop a Python MQTT subscriber to store and visualize IoT data.

5. Analyze IoT data for anomalies and understand the impact of sensor drift.