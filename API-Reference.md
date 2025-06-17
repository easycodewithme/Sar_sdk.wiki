# API Reference

This page provides detailed documentation for all classes and methods available in the SAR SDK. Use this reference to understand the capabilities of the SDK and how to implement various functionalities in your projects.

## SARModule Class

The main class for controlling SAR grippers. This class provides methods to open and close the gripper, monitor its status, and configure its parameters.

### Constructor

```python
SARModule(esp_ip="10.42.0.53", esp_port=4196)
```

**Parameters:**
- `esp_ip` (string): IP address of the SAR gripper's ESP controller. Default: "10.42.0.53"
- `esp_port` (int): TCP port of the SAR gripper's ESP controller. Default: 4196

**Returns:**
- An instance of the SARModule class.

### Methods

#### grip_close

```python
grip_close(velocity=50, strokeMin=0, strokeMax=100, maxContactForce=50)
```

Closes the gripper with the specified parameters.

**Parameters:**
- `velocity` (int): Speed of the gripper movement, from 0 to 100. Default: 50
- `strokeMin` (int): Minimum stroke position, from 0 to 100. Default: 0
- `strokeMax` (int): Maximum stroke position, from 0 to 100. Default: 100
- `maxContactForce` (int): Maximum force to apply, from 0 to 100. Default: 50

**Returns:**
- None

**Example:**
```python
sar = SARModule()
sar.grip_close(velocity=75, strokeMin=20, strokeMax=80, maxContactForce=60)
```

#### grip_open

```python
grip_open(velocity=50, strokeMin=0, strokeMax=100, maxContactForce=50)
```

Opens the gripper with the specified parameters.

**Parameters:**
- `velocity` (int): Speed of the gripper movement, from 0 to 100. Default: 50
- `strokeMin` (int): Minimum stroke position, from 0 to 100. Default: 0
- `strokeMax` (int): Maximum stroke position, from 0 to 100. Default: 100
- `maxContactForce` (int): Maximum force to apply, from 0 to 100. Default: 50

**Returns:**
- None

**Example:**
```python
sar = SARModule()
sar.grip_open(velocity=75, strokeMin=20, strokeMax=80, maxContactForce=60)
```

#### get_status

```python
get_status()
```

Retrieves the current status of the gripper.

**Parameters:**
- None

**Returns:**
- A dictionary containing the current status of the gripper, including:
  - `currentStroke`: Current position of the gripper
  - Other status information returned by the gripper

**Example:**
```python
sar = SARModule()
status = sar.get_status()
print(status)
```

#### is_grasp_attempt_complete

```python
is_grasp_attempt_complete(tolerance=2)
```

Checks if a grasp attempt has completed by comparing the current stroke position to the target position.

**Parameters:**
- `tolerance` (int): The acceptable difference between current and target stroke positions. Default: 2

**Returns:**
- `bool`: True if the grasp attempt is complete, False otherwise

**Example:**
```python
sar = SARModule()
if sar.is_grasp_attempt_complete(tolerance=1):
    print("Grasp attempt is complete")
```

#### is_open_attempt_complete

```python
is_open_attempt_complete(threshold=None)
```

Checks if the gripper has fully opened by comparing the current stroke position to the minimum stroke position.

**Parameters:**
- `threshold` (int, optional): The threshold value to consider the gripper fully open. If None, uses the internal stroke_min value. Default: None

**Returns:**
- `bool`: True if the open attempt is complete, False otherwise

**Example:**
```python
sar = SARModule()
if sar.is_open_attempt_complete(threshold=10):
    print("Open attempt is complete")
```

#### wait_until

```python
wait_until(condition_func, timeout=10, interval=0.5)
```

Waits until a specified condition function returns True or until a timeout occurs.

**Parameters:**
- `condition_func` (callable): A function that returns True when the condition is met
- `timeout` (float): Maximum time to wait in seconds. Default: 10
- `interval` (float): Time between condition checks in seconds. Default: 0.5

**Returns:**
- `bool`: True if the condition was met within the timeout, False otherwise

**Example:**
```python
def is_gripper_open(sar):
    return sar.get_status()["currentStroke"] == 100

sar = SARModule()
if sar.wait_until(is_gripper_open, timeout=5):
    print("Gripper is open")
```

#### exit

```python
exit()
```

Cleans up resources and prepares the module for shutdown.

**Parameters:**
- None

**Returns:**
- None

**Example:**
```python
sar = SARModule()
sar.exit()
```

### Internal Methods

These methods are used internally by the SDK and are not typically called directly by users:

#### _send_command

```python
_send_command(command)
```

Sends a command to the gripper over TCP.

**Parameters:**
- `command` (dict): The command to send to the gripper

**Returns:**
- None

## Error Handling

The SDK includes basic error handling for network and communication issues. When an error occurs during command execution, the status dictionary will contain an "error" key with a description of the error.

Example of checking for errors:

```python
sar = SARModule()
sar.grip_close()
status = sar.get_status()

if "error" in status:
    print(f"An error occurred: {status['error']}")
