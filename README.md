# Real-Time-Demand-Based-Irrigation-Controller
An IoT-enabled irrigation control system designed to operate a solar water pumping system based on actual field water demand
The controller continuously monitors soil moisture using sensors and automatically switches the water pump ON or OFF according to predefined moisture thresholds, ensuring that crops receive only the required amount of water.

The system is built around the ESP32 microcontroller and supports real-time monitoring through a web dashboard. By combining soil moisture sensing with automated pump control, the controller minimizes water wastage, reduces energy consumption, and improves irrigation efficiency compared to conventional timer-based irrigation systems.This is based on established agricultural engineering principles, including the FAO Penman–Monteith method for reference evapotranspiration (ET₀), crop coefficient (Kc) values for crop water requirement (ETc), and hydraulic power calculations for accurate daily crop water requirement.

Key Features:
  Real-time soil moisture monitoring.
  Automatic pump ON/OFF control based on moisture thresholds.
  ESP32-based embedded controller.
  Web dashboard for live monitoring of sensor readings and pump status.
  Reduces water and energy consumption through demand-based irrigation.
  Designed for integration with solar-powered water pumping systems.
  Supports sustainable and precision agriculture practices.

# Crop Water Demand Based Irrigation Controller

An Arduino-based automated irrigation controller that determines crop water demand and controls water delivery accordingly.

## Hardware

- Arduino Uno
- Soil moisture sensor
- Relay module
- Pump controller

## Application

Solar powered irrigation automation.
