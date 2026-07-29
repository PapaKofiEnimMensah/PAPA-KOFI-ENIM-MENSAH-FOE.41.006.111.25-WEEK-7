# ABSTRACTION-Automation-System

## Project Overview
This project is a case study on **Object-Oriented Programming (OOP)** using abstraction, inheritance, and polymorphism.  
It models UMaT’s new auditorium automation system, where different subsystems (air conditioning, lighting, security, fire alarm) share common operations but behave differently.

## Requirements Implemented
- Created an abstract class **BuildingSystem** with abstract methods:
  - `start()`
  - `stop()`
  - `status()`
- Implemented child classes:
  - **AirConditioningSystem**
  - **LightingSystem**
  - **SecuritySystem**
  - **FireAlarmSystem** (added without modifying the main loop)
- Demonstrated **polymorphism** by storing all objects in a list and calling their methods in a loop.

##  How It Works
1. Each system can be started, stopped, and queried for its status.
2. The systems are stored in a list, and the same loop is used to control them.
3. Adding new systems (like FireAlarmSystem) does not require changing the loop — showing extensibility.
