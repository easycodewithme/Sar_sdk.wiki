# Getting Started with SAR SDK

Welcome to the official **Getting Started** guide for the **SAR SDK** — a Python-based Software Development Kit designed to communicate with SAR robotic grippers over a TCP/IP network. This guide is intended to help developers, engineers, and beginners integrate and control SAR grippers in their applications with minimal setup.

---

## 📘 Overview

SAR SDK allows you to send commands to SAR grippers over a local network using a TCP socket. The SDK handles communication, command formatting, and status retrieval, making it easy to control the gripper using simple Python functions.

Typical capabilities include:

* Opening and closing the gripper
* Customizing stroke, velocity, and force
* Monitoring the gripper's current state

---

## 🧰 Prerequisites

Before installing and using the SDK, ensure your environment meets the following requirements:

* Python **3.7 or higher**
* pip (Python package manager)
* Network access to the SAR gripper device
* The device's **IP address** and **TCP port** (default: `10.42.0.53:4196`)

---

## 🚀 Installation

You can install the SAR SDK directly using `pip`:

```
pip install sar_sdk
```

### 🔍 What This Does:

* Downloads the latest version of the SAR SDK from [[PyPI](https://pypi.org/project/sar_sdk)](https://pypi.org/project/sar_sdk)
* Installs it along with any required dependencies

This will install the `sar_sdk` package and all its dependencies, if any.

---

## 🧪 Quick Start Example

The following Python script demonstrates how to connect to a SAR gripper and send a close command:

```python
from sar_sdk import SARModule

# Initialize the gripper controller (IP and port can be customized)
sar = SARModule()

# Send command to close the gripper
sar.grip_close()
```

### Notes:

* This example uses the default IP and port (`10.42.0.53:4196`). If your gripper is at a different address, pass it in like:

```python
sar = SARModule(esp_ip="192.168.1.100", esp_port=4196)
```

---

## 🔍 Understanding the Example

* `SARModule()` initializes a connection controller to the gripper.
* `.grip_close()` sends a JSON-formatted TCP command to close the gripper.

Additional common methods include:

* `grip_open()` — Opens the gripper.
* `get_status()` — Returns current gripper data including stroke.
* `wait_until()` — Waits until a condition (e.g., grip completion) is satisfied.

---

## ⚙️ Configuration Options

You can customize each command:

```python
sar.grip_close(
    velocity=100,
    strokeMin=10,
    strokeMax=90,
    maxContactForce=60
)
```

### Parameters:

* `velocity`: Speed of motion (0–100)
* `strokeMin`: Minimum stroke (0 = fully open)
* `strokeMax`: Maximum stroke (100 = fully closed)
* `maxContactForce`: Maximum force applied in the grip

---

## 🧼 Best Practices

* Always validate gripper IP and port configuration.
* Use `get_status()` before and after commands to monitor behavior.
* Catch exceptions for network failures or invalid responses.

Example:

```python
try:
    sar.grip_close()
except Exception as e:
    print("Error communicating with gripper:", e)
```

---



