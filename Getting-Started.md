# Getting Started

Follow these steps to use the SAR SDK.

## Prerequisites
- SAR SDK installed ([see Installation](Installation))
- SAR gripper hardware powered on
- Gripper and computer on the same network
- Default gripper IP: `10.42.0.53`

## Connect to the Gripper
```python
from sar_sdk import SARModule
sar = SARModule()  # Uses default IP/port
```
# Use your gripper's IP if different:
# sar = SARModule(esp_ip="192.168.1.100", esp_port=4196)

## Check Connection
```python
print(sar.get_status())
```

## Basic Operations

### Close the Gripper
```python
sar.grip_close()  # Default parameters
```

### Open the Gripper
```python
sar.grip_open()  # Default parameters
```
# Custom example:
# sar.grip_close(velocity=80, strokeMin=10, strokeMax=90, maxContactForce=60)

## Wait for Completion
```python
sar.wait_until(sar.is_grasp_attempt_complete, timeout=10)
# Use is_open_attempt_complete for opening
```

## Get Gripper Status
```python
status = sar.get_status()
print(status)
```
# Check for errors:
# if "error" in status:
#     print("Error:", status["error"])

## Clean Up
```python
sar.exit()
```
Always call `exit()` when done.

## Full Example
```python
from sar_sdk import SARModule
sar = SARModule()
sar.grip_close()
sar.wait_until(sar.is_grasp_attempt_complete)
sar.grip_open()
sar.wait_until(sar.is_open_attempt_complete)
sar.exit()
```
