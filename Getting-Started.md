# Getting Started with SAR SDK

This guide will help you get started with using the SAR SDK to control your SAR gripper. Whether you're new to robotics or an experienced developer, this guide will walk you through the basics of connecting to and controlling your SAR gripper.

## Prerequisites

Before you begin, ensure you have:

1. **Installed the SAR SDK** - Follow our [Installation Guide](Installation) if you haven't done so
2. **SAR gripper hardware** - Properly set up and powered on
3. **Network connectivity** - Your computer must be on the same network as the gripper
4. **IP address of your gripper** - By default, this is `10.42.0.53`, but your setup may differ

## Connecting to Your SAR Gripper

The SAR SDK communicates with your gripper over TCP (Transmission Control Protocol). This allows your computer to send commands to the gripper and receive status updates.

### Understanding the Connection

By default, the SDK connects to:
- **IP address**: `10.42.0.53` (the network address of your gripper)
- **Port**: `4196` (the specific communication channel)

Think of the IP address as the building address and the port as a specific room number.

### Basic Connection

Create a new Python file (e.g., `gripper_test.py`) and add the following code:

```python
# Import the SARModule class from the sar_sdk package
from sar_sdk import SARModule

# Create a connection to the gripper using default settings
sar = SARModule()
print("Connected to SAR gripper!")

# If your gripper has a different IP address or port, specify them like this:
# sar = SARModule(esp_ip="192.168.1.100", esp_port=4196)
```

### Checking Connection Status

To verify that you're properly connected to the gripper, you can get its status:

```python
# Get the current status of the gripper
status = sar.get_status()
print(f"Gripper status: {status}")
```

If the connection is successful, you'll see the gripper's status information. If there's an error, you'll see an error message in the status dictionary.

## Basic Gripper Operations

### Understanding Gripper Parameters

Before we start controlling the gripper, let's understand the key parameters:

- **velocity**: How fast the gripper moves (0-100, where 100 is fastest)
- **strokeMin**: The minimum position of the gripper (0-100, where 0 is fully open)
- **strokeMax**: The maximum position of the gripper (0-100, where 100 is fully closed)
- **maxContactForce**: The maximum force the gripper will apply (0-100, where higher values mean more force)

### Closing the Gripper

#### Simple Close

To close the gripper with default parameters (medium speed, full range of motion, medium force):

```python
# Import required modules
from sar_sdk import SARModule

# Connect to the gripper
sar = SARModule()

# Close the gripper with default settings
sar.grip_close()
print("Gripper is closing...")
```

#### Advanced Close with Custom Parameters

For more precise control, you can customize the closing parameters:

```python
# Close the gripper with custom settings
sar.grip_close(
    velocity=75,           # 75% of maximum speed - faster than default
    strokeMin=20,          # Start position at 20% of full range
    strokeMax=80,          # End position at 80% of full range
    maxContactForce=60     # 60% of maximum force - slightly stronger than default
)
print("Gripper is closing with custom parameters...")
```

### Opening the Gripper

#### Simple Open

To open the gripper with default parameters:

```python
# Open the gripper with default settings
sar.grip_open()
print("Gripper is opening...")
```

#### Advanced Open with Custom Parameters

Similar to closing, you can customize the opening parameters:

```python
# Open the gripper with custom settings
sar.grip_open(
    velocity=75,           # 75% of maximum speed
    strokeMin=20,          # Minimum position at 20% of full range
    strokeMax=80,          # Maximum position at 80% of full range
    maxContactForce=60     # 60% of maximum force
)
print("Gripper is opening with custom parameters...")
```

### Parameter Selection Guidelines

- **For delicate objects**: Use lower `maxContactForce` (20-40) and moderate `velocity` (30-50)
- **For secure grip**: Use higher `maxContactForce` (60-80) but be careful not to damage the object
- **For precise positioning**: Use narrower stroke range (e.g., `strokeMin=40, strokeMax=60`)
- **For speed**: Increase `velocity` but be aware that very high speeds might cause overshooting

## Waiting for Operations to Complete

### Why Wait for Completion?

Gripper operations take time to complete. If you send commands too quickly, you might interrupt an operation before it finishes. The SDK provides methods to wait until an operation is complete before proceeding.

### Using the wait_until Method

The `wait_until` method pauses your program until a specified condition is met or until a timeout occurs:

```python
# Import required modules
from sar_sdk import SARModule
import time

# Connect to the gripper
sar = SARModule()

# Close the gripper
print("Closing gripper...")
sar.grip_close()

# Wait for the closing operation to complete (with a timeout of 10 seconds)
print("Waiting for close operation to complete...")
success = sar.wait_until(sar.is_grasp_attempt_complete, timeout=10)

if success:
    print("Gripper successfully closed!")
else:
    print("Close operation timed out!")

# Wait a moment while holding the grip
time.sleep(2)

# Open the gripper
print("Opening gripper...")
sar.grip_open()

# Wait for the opening operation to complete
print("Waiting for open operation to complete...")
success = sar.wait_until(sar.is_open_attempt_complete, timeout=10)

if success:
    print("Gripper successfully opened!")
else:
    print("Open operation timed out!")
```

### Understanding the Parameters

- **condition_func**: A function that returns `True` when the condition is met
  - `is_grasp_attempt_complete`: Checks if the gripper has reached the closed position
  - `is_open_attempt_complete`: Checks if the gripper has reached the open position
- **timeout**: Maximum time to wait in seconds (default: 10)
- **interval**: How often to check the condition in seconds (default: 0.5)

### Return Value

The `wait_until` method returns:
- `True` if the condition was met within the timeout period
- `False` if the timeout was reached before the condition was met

## Getting Gripper Status

### Why Monitor Status?

Monitoring the gripper's status allows you to:
- Check if operations completed successfully
- Get the current position of the gripper
- Detect any errors or issues
- Make decisions based on the gripper's state

### Retrieving Status Information

```python
# Import required modules
from sar_sdk import SARModule

# Connect to the gripper
sar = SARModule()

# Get the current status
status = sar.get_status()

# Print the entire status dictionary
print("Full status information:")
print(status)

# Access specific status information
current_position = status.get("currentStroke", 0)
print(f"Current gripper position: {current_position}%")
```

### Understanding Status Information

The status object is a Python dictionary that may contain the following information:

| Key | Description | Value Range |
|-----|-------------|-------------|
| `currentStroke` | Current position of the gripper | 0-100 (0: fully open, 100: fully closed) |
| `targetStroke` | Target position the gripper is moving toward | 0-100 |
| `contactDetected` | Whether the gripper has detected contact | `true` or `false` |
| `error` | Error message if something went wrong | String or not present if no error |

### Handling Status Errors

```python
# Check for errors in the status
status = sar.get_status()
if "error" in status:
    print(f"Error detected: {status['error']}")
    # Handle the error (e.g., reconnect, retry, etc.)
else:
    print("Gripper is operating normally")
```

## Cleaning Up

### Why Clean Up?

Properly closing the connection to the gripper is important to:
- Release network resources
- Ensure the gripper is left in a safe state
- Prevent potential issues in future connections

### Exiting Gracefully

```python
# Import required modules
from sar_sdk import SARModule

try:
    # Connect to the gripper
    sar = SARModule()
    
    # Perform operations with the gripper
    sar.grip_close()
    sar.wait_until(sar.is_grasp_attempt_complete)
    
    # More operations...
    
 finally:
    # Always clean up, even if errors occurred
    print("Cleaning up resources...")
    sar.exit()
    print("Cleanup complete")
```

### Best Practices

- Always call `exit()` when you're done with the gripper
- Use a `try`/`finally` block to ensure cleanup happens even if errors occur
- If you're writing a long-running program, only call `exit()` when you're completely done with the gripper

## Complete Example

Here's a complete example that demonstrates opening and closing the gripper with detailed comments to help you understand each step:

```python
# Import necessary modules
from sar_sdk import SARModule
import time

# Error handling wrapper
def run_gripper_demo():
    try:
        print("Starting SAR gripper demo...")
        
        # Initialize the SAR module (connect to the gripper)
        # You can specify custom IP and port if needed
        print("Connecting to gripper...")
        sar = SARModule()  # Default: IP=10.42.0.53, Port=4196
        
        # Define grip parameters for a controlled grip
        # Using a narrower range (40-60) for more precise control
        stroke_min = 40    # Minimum position (0-100)
        stroke_max = 60    # Maximum position (0-100)
        max_force = 60     # Maximum force (0-100)
        
        # Get initial status
        print("Getting initial gripper status...")
        initial_status = sar.get_status()
        print(f"Initial position: {initial_status.get('currentStroke', 'unknown')}%")
        
        # Close the gripper with custom parameters
        print("Closing gripper...")
        sar.grip_close(
            velocity=100,           # Maximum speed
            strokeMin=stroke_min,   # Start at 40% open
            strokeMax=stroke_max,   # Close to 60% position
            maxContactForce=max_force  # Apply 60% of maximum force
        )
        
        # Wait for the closing operation to complete (with timeout)
        print("Waiting for gripper to close...")
        if sar.wait_until(sar.is_grasp_attempt_complete, timeout=15):
            print("Gripper successfully closed!")
        else:
            print("Warning: Close operation timed out")
        
        # Get status after closing
        status = sar.get_status()
        print(f"Position after closing: {status.get('currentStroke', 'unknown')}%")
        
        # Wait for 2 seconds while holding the grip
        print("Holding grip for 2 seconds...")
        time.sleep(2)
        
        # Open the gripper with the same parameters
        print("Opening gripper...")
        sar.grip_open(
            velocity=100,           # Maximum speed
            strokeMin=stroke_min,   # Open to 40% position
            strokeMax=stroke_max,   # From 60% position
            maxContactForce=max_force  # Apply 60% of maximum force
        )
        
        # Wait for the opening operation to complete
        print("Waiting for gripper to open...")
        if sar.wait_until(sar.is_open_attempt_complete, timeout=15):
            print("Gripper successfully opened!")
        else:
            print("Warning: Open operation timed out")
        
        # Get final status
        final_status = sar.get_status()
        print(f"Final position: {final_status.get('currentStroke', 'unknown')}%")
        
        print("Demo completed successfully!")
        return True
        
    except Exception as e:
        print(f"Error during demo: {e}")
        return False
        
    finally:
        # Always clean up resources
        print("Cleaning up resources...")
        try:
            sar.exit()
            print("Cleanup complete")
        except:
            print("Note: Cleanup failed, but this is likely because the connection failed earlier")

# Run the demo if this file is executed directly
if __name__ == "__main__":
    run_gripper_demo()
```

### How to Run This Example

Save this code to a file (e.g., `gripper_demo.py`) and run it using Python:

```bash
# On Windows
python gripper_demo.py

# On macOS/Linux
python3 gripper_demo.py
```

## Next Steps

Now that you understand the basics of controlling your SAR gripper, you can:

1. Explore the [API Reference](API-Reference) for detailed information on all available methods and parameters
2. Check out more advanced examples in the [Examples](Examples) section
3. Learn how to troubleshoot common issues in the [Troubleshooting](Troubleshooting) guide
4. Integrate the SAR gripper into your own robotics projects!
