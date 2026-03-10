A solar-powered IoT sensor sitting quietly in a farm field is a beautiful little piece of engineering. It’s basically a tiny environmental scientist that never sleeps—measuring temperature and humidity while sipping energy from the sun. That’s the spirit behind your project.

Below is a **clean, professional README** suitable for GitHub or project submission.

---

# 🌱 Solar Powered IoT Temperature & Humidity Monitoring System for Agriculture

## 📌 Project Overview

This project is an **IoT-based solar-powered temperature and humidity monitoring system** designed for agricultural environments.
It uses a **NodeMCU (ESP8266)** microcontroller and a **DHT11 sensor** to measure environmental conditions in farmland.

The system continuously reads **temperature and humidity** from the surroundings and outputs the data via the **serial monitor**. Because the system can be powered using a **solar panel and battery**, it is suitable for **remote agricultural fields where electrical infrastructure is limited**.

Monitoring environmental parameters helps farmers make better decisions regarding:

* Irrigation scheduling
* Crop health monitoring
* Disease prevention
* Microclimate analysis

---

# ⚙️ Hardware Components

| Component            | Description                          |
| -------------------- | ------------------------------------ |
| NodeMCU (ESP8266)    | Microcontroller with WiFi capability |
| DHT11 Sensor         | Measures temperature and humidity    |
| Solar Panel          | Provides renewable power             |
| Rechargeable Battery | Stores solar energy                  |
| Charge Controller    | Manages solar charging               |
| Jumper Wires         | Electrical connections               |
| Breadboard / PCB     | Circuit assembly                     |

---

# 🔌 Circuit Connections

| DHT11 Pin | NodeMCU Pin |
| --------- | ----------- |
| VCC       | 3.3V        |
| GND       | GND         |
| Data      | D2          |

The **D2 pin** on the NodeMCU is used to read the sensor data.

---

# 💻 Software Requirements

* Arduino IDE
* ESP8266 Board Package
* DHT Sensor Library

### Install Libraries

1. Open **Arduino IDE**
2. Go to **Sketch → Include Library → Manage Libraries**
3. Install:

* **DHT sensor library by Adafruit**
* **Adafruit Unified Sensor**

---

# 🧠 Working Principle

The system operates in the following steps:

1. The **NodeMCU initializes the DHT11 sensor**.
2. The sensor measures:

   * Temperature in **Celsius**
   * Temperature in **Fahrenheit**
   * **Relative Humidity**
3. Data is processed by the **ESP8266 microcontroller**.
4. The values are printed to the **serial monitor every 2 seconds**.
5. The system is powered through a **solar energy setup**, allowing continuous field operation.

---

# 📜 Code Explanation

### Library Initialization

The program uses the **DHT library** to communicate with the sensor.

```cpp
#include <DHT.h>
```

---

### Sensor Configuration

The sensor type and pin are defined.

```cpp
#define DHTPIN D2
#define DHTTYPE DHT11
```

* **DHTPIN** → NodeMCU pin connected to the sensor
* **DHTTYPE** → Specifies the sensor model

---

### Setup Function

```cpp
void setup() {
  Serial.begin(9600);
  dht.begin();
}
```

This initializes:

* Serial communication
* DHT sensor

---

### Loop Function

The system repeatedly reads environmental data.

```cpp
float tc = dht.readTemperature();
float tf = dht.readTemperature(true);
float hu = dht.readHumidity();
```

If the sensor fails to respond:

```cpp
if (isnan(tc) || isnan(tf) || isnan(hu))
```

an error message is printed.

Otherwise, temperature and humidity values are displayed.

---

# 📊 Example Output

Serial Monitor Output:

```
Temperature: 29.00 °C | 84.20 °F | Humidity: 65.00 %
Temperature: 29.10 °C | 84.38 °F | Humidity: 64.80 %
Temperature: 29.20 °C | 84.56 °F | Humidity: 64.70 %
```

Data updates every **2 seconds**.

---

# ☀️ Solar Power System

The device is powered using a **small solar energy setup**.

System flow:

```
Solar Panel → Charge Controller → Battery → NodeMCU System
```

Advantages:

* Works in remote fields
* Low maintenance
* Environmentally sustainable
* Continuous monitoring

---

# 🌾 Agricultural Applications

This system can be used for:

* **Greenhouse monitoring**
* **Crop microclimate analysis**
* **Smart irrigation systems**
* **Disease risk detection**
* **Weather monitoring stations**

Farmers can use this data to optimize **water usage and crop yield**.

---

# 🚀 Future Improvements

Possible upgrades include:

* Cloud integration using **ThingSpeak / Firebase**
* Mobile app monitoring
* SMS alerts for extreme conditions
* Soil moisture sensors
* Weather prediction analytics
* Automated irrigation control

---

# 📚 Conclusion

This project demonstrates how **IoT and renewable energy** can be combined to create a **low-cost smart agriculture monitoring system**. By continuously monitoring environmental parameters, farmers can make **data-driven decisions** that improve crop productivity and resource efficiency.
