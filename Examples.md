# Examples

This page provides practical examples of using the SAR SDK in various scenarios. These examples will help you understand how to use the SDK to control SAR grippers effectively.

## Basic Usage Examples

### Simple Open and Close

This example demonstrates the most basic usage of opening and closing the gripper:

```python
from sar_sdk import SARModule

# Initialize the SAR module
sar = SARModule()

# Close the gripper
# This command sends a request to the gripper to close
sar.grip_close()

# Wait for the closing operation to complete
# This function blocks until the gripper has finished closing
sar.wait_until(sar.is_grasp_attempt_complete)

# Open the gripper
# This command sends a request to the gripper to open
sar.grip_open()

# Wait for the opening operation to complete
# This function blocks until the gripper has finished opening
sar.wait_until(sar.is_open_attempt_complete)

# Clean up
# This function releases any system resources used by the SAR module
sar.exit()
```

### Custom Grip Parameters

This example shows how to customize the grip parameters for more precise control:

```python
from sar_sdk import SARModule

# Initialize the SAR module
sar = SARModule()

# Define custom grip parameters
# These parameters control the speed, position, and force of the gripper
sar.grip_close(
    velocity=75,           # 75% of maximum speed
    strokeMin=30,          # Minimum stroke position at 30%
    strokeMax=70,          # Maximum stroke position at 70%
    maxContactForce=40     # 40% of maximum force
)

# Wait for the closing operation to complete
# This function blocks until the gripper has finished closing
sar.wait_until(sar.is_grasp_attempt_complete)

# Open the gripper with custom parameters
# These parameters control the speed, position, and force of the gripper
sar.grip_open(
    velocity=50,           # 50% of maximum speed
    strokeMin=20,          # Minimum stroke position at 20%
    strokeMax=80,          # Maximum stroke position at 80%
    maxContactForce=30     # 30% of maximum force
)

# Wait for the opening operation to complete
# This function blocks until the gripper has finished opening
sar.wait_until(sar.is_open_attempt_complete)

# Clean up
# This function releases any system resources used by the SAR module
sar.exit()
```

## Advanced Usage Examples

### Monitoring Gripper Status

This example demonstrates how to monitor the gripper's status during operations:

```python
from sar_sdk import SARModule
import time

# Initialize the SAR module
sar = SARModule()

# Close the gripper
# This command sends a request to the gripper to close
sar.grip_close()

# Monitor the closing progress
# This loop checks the gripper's status every 0.5 seconds
for _ in range(10):
    status = sar.get_status()
    print(f"Current stroke position: {status.get('currentStroke', 'unknown')}")
    
    # Check if the operation is complete
    if sar.is_grasp_attempt_complete():
        print("Grasp complete!")
        break
        
    time.sleep(0.5)

# Open the gripper
# This command sends a request to the gripper to open
sar.grip_open()

# Clean up
# This function releases any system resources used by the SAR module
sar.exit()
```

### Error Handling

This example shows how to handle potential errors during operations:

```python
from sar_sdk import SARModule

try:
    # Initialize the SAR module
    sar = SARModule()
    
    # Attempt to close the gripper
    # This command sends a request to the gripper to close
    sar.grip_close()
    
    # Check for errors in the status
    status = sar.get_status()
    if "error" in status:
        print(f"Error detected: {status['error']}")
    else:
        print("Gripper closed successfully!")

except Exception as e:
    # Handle any exceptions that occur during the operation
    print(f"An error occurred: {e}")

finally:
    # Clean up
    # This function releases any system resources used by the SAR module
    sar.exit()
```

### Custom Connection Parameters

This example shows how to connect to a SAR gripper with custom IP and port:

```python
from sar_sdk import SARModule

# Connect to a gripper on a custom IP and port
sar = SARModule(esp_ip="192.168.1.100", esp_port=4200)

# Use the gripper as normal
sar.grip_close()
sar.wait_until(sar.is_grasp_attempt_complete)
sar.grip_open()
sar.exit()
```

### Integration with a Robot Control Loop

This example demonstrates how to integrate the SAR gripper into a robot control loop:

```python
from sar_sdk import SARModule
import time

def robot_pick_and_place_demo():
    # Initialize the SAR module
    sar = SARModule()
    
    try:
        # Simulate robot moving to pick position
        print("Moving robot to pick position...")
        time.sleep(2)  # Simulating robot movement
        
        # Open gripper before grasping
        print("Opening gripper...")
        sar.grip_open()
        sar.wait_until(sar.is_open_attempt_complete, timeout=5)
        
        # Simulate robot approaching object
        print("Approaching object...")
        time.sleep(1)  # Simulating robot movement
        
        # Close gripper to grasp object
        print("Grasping object...")
        sar.grip_close(velocity=60, maxContactForce=70)
        success = sar.wait_until(sar.is_grasp_attempt_complete, timeout=5)
        
        if not success:
            print("Failed to grasp object within timeout!")
            return False
            
        # Check if object is grasped by examining status
        status = sar.get_status()
        print(f"Grip status: {status}")
        
        # Simulate robot moving to place position
        print("Moving robot to place position...")
        time.sleep(2)  # Simulating robot movement
        
        # Release object
        print("Releasing object...")
        sar.grip_open()
        sar.wait_until(sar.is_open_attempt_complete, timeout=5)
        
        print("Pick and place operation completed successfully!")
        return True
        
    finally:
        # Always clean up
        sar.exit()

# Run the demo
robot_pick_and_place_demo()
```

## Error Handling Examples

### Handling Connection Errors

This example shows how to handle potential connection errors:

```python
from sar_sdk import SARModule
import time

# Try to connect with error handling
try:
    # Attempt to connect to the gripper
    sar = SARModule(esp_ip="10.42.0.53", esp_port=4196)
    
    # Try to send a command
    sar.grip_close()
    
    # Check if there was an error
    status = sar.get_status()
    if "error" in status:
        print(f"Error during operation: {status['error']}")
        # Implement retry logic or fallback behavior
    else:
        print("Command sent successfully!")
        
except Exception as e:
    print(f"Failed to connect to gripper: {e}")
    # Implement recovery behavior
    
finally:
    # Clean up if connection was established
    try:
        sar.exit()
    except:
        pass
```

### Timeout Handling

This example demonstrates how to handle timeouts during gripper operations:

```python
from sar_sdk import SARModule

# Initialize the SAR module
sar = SARModule()

# Close the gripper
sar.grip_close()

# Wait with a short timeout
success = sar.wait_until(sar.is_grasp_attempt_complete, timeout=2)

if not success:
    print("Grasp operation timed out. Checking status...")
    status = sar.get_status()
    print(f"Current status: {status}")
    
    # Try again with a longer timeout
    print("Retrying with longer timeout...")
    success = sar.wait_until(sar.is_grasp_attempt_complete, timeout=10)
    
    if not success:
        print("Grasp operation failed even with extended timeout.")
    else:
        print("Grasp operation completed successfully with extended timeout.")
else:
    print("Grasp operation completed successfully within initial timeout.")

# Clean up
sar.exit()
