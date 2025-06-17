# Troubleshooting

This guide will help you diagnose and resolve common issues when working with the SAR SDK.

## Connection Issues

### Cannot Connect to Gripper

If you're having trouble connecting to your SAR gripper:

1. **Verify the IP address and port**:
   - Confirm that the IP address and port you're using match the configuration of your SAR gripper
   - Default values are IP: `10.42.0.53` and Port: `4196`

2. **Check network connectivity**:
   - Ensure your computer is on the same network as the gripper
   - Try pinging the gripper's IP address:
     ```bash
     ping 10.42.0.53
     ```
   - Check if the port is open and accessible:
     ```bash
     # On Linux/macOS
     nc -zv 10.42.0.53 4196
     
     # On Windows (PowerShell)
     Test-NetConnection -ComputerName 10.42.0.53 -Port 4196
     ```
   - Ensure both devices are on the same subnet. Check your IP address:
     ```bash
     # On Windows
     ipconfig
     
     # On macOS/Linux
     ifconfig
     ```
   - Ensure the subnet matches between your computer and the gripper.
   - Assign a static IP to your computer within the same range as the gripper:
     ```bash
     # Example for setting a static IP on Windows
     netsh interface ip set address name="Ethernet" static 10.42.0.100 255.255.255.0
     netsh interface ip set dns name="Ethernet" static 10.42.0.1
     netsh interface ip add dns name="Ethernet" 8.8.8.8 index=2
     
     # Example for setting a static IP on Linux
     sudo ifconfig eth0 10.42.0.100 netmask 255.255.255.0
     ```
   - Ensure the IP does not conflict with other devices on the network.

3. **Firewall settings**:
   - Check if your firewall is blocking the connection
   - Temporarily disable the firewall to test if that's the issue

4. **Restart the gripper**:
   - Power cycle the SAR gripper and try connecting again

### Connection Timeouts

If you're experiencing connection timeouts:

1. **Increase timeout value**:
   ```python
   # Example with socket timeout modification
   import socket
   from sar_sdk import SARModule
   
   # Create a custom socket with longer timeout
   socket.setdefaulttimeout(10)  # 10 seconds
   
   # Initialize the SAR module
   sar = SARModule()
   ```

2. **Check network stability**:
   - Ensure you have a stable network connection
   - Consider using a wired connection instead of Wi-Fi if possible

## Command Execution Issues

### Gripper Not Responding to Commands

If the gripper is not responding to commands:

1. **Check the status**:
   ```python
   status = sar.get_status()
   print(status)
   ```

2. **Reset the connection**:
   ```python
   # Close the current connection
   sar.exit()
   
   # Create a new connection
   sar = SARModule()
   ```

3. **Verify command parameters**:
   - Ensure all parameters are within valid ranges (0-100)
   - Try using default parameters first, then customize

### Unexpected Gripper Behavior

If the gripper is behaving unexpectedly:

1. **Debug mode**:
   - The SDK includes debug print statements that can help identify issues
   - Check the console output for any error messages or unexpected values

2. **Step-by-step execution**:
   ```python
   from sar_sdk import SARModule
   
   # Initialize with debug output
   sar = SARModule()
   
   # Get initial status
   print("Initial status:")
   initial_status = sar.get_status()
   print(initial_status)
   
   # Send a simple command
   print("Sending grip_close command...")
   sar.grip_close(velocity=50, strokeMin=0, strokeMax=100, maxContactForce=50)
   
   # Check status after command
   print("Status after command:")
   after_command_status = sar.get_status()
   print(after_command_status)
   ```

## Wait Operation Issues

### wait_until Method Times Out

If the `wait_until` method frequently times out:

1. **Increase the timeout value**:
   ```python
   # Increase timeout to 30 seconds
   sar.wait_until(sar.is_grasp_attempt_complete, timeout=30)
   ```

2. **Adjust the check interval**:
   ```python
   # Check more frequently (every 0.1 seconds)
   sar.wait_until(sar.is_grasp_attempt_complete, timeout=10, interval=0.1)
   ```

3. **Check the condition function**:
   - Ensure the condition function is appropriate for what you're waiting for
   - For grasp operations, use `is_grasp_attempt_complete`
   - For open operations, use `is_open_attempt_complete`

## Performance Issues

### Slow Response Times

If you're experiencing slow response times:

1. **Optimize network conditions**:
   - Use a wired connection if possible
   - Minimize network traffic during critical operations

2. **Adjust operation parameters**:
   - Increase the velocity parameter for faster gripper movement
   ```python
   sar.grip_close(velocity=100)  # Maximum velocity
   ```

3. **Reduce polling frequency**:
   - When using custom waiting loops, reduce the frequency of status checks
   ```python
   import time
   
   # Instead of checking status every 0.1 seconds
   # Check every 0.5 seconds
   while not condition_met:
       status = sar.get_status()
       # Check condition
       time.sleep(0.5)  # Reduced polling frequency
   ```

## Common Error Messages

### "Connection refused"

This error indicates that the TCP connection to the gripper was refused:

1. **Verify the gripper is powered on**
2. **Check IP address and port are correct**
3. **Ensure the gripper's TCP server is running**

### "Socket timeout"

This error occurs when the connection times out:

1. **Check network connectivity**
2. **Verify the gripper is responsive**
3. **Consider increasing the socket timeout**

### "JSON decode error"

This error occurs when the response from the gripper cannot be parsed as JSON:

1. **Check if the gripper firmware is up to date**
2. **Verify the gripper is sending valid JSON responses**
3. **Reset the gripper and try again**

## Getting Additional Help

If you continue to experience issues with the SAR SDK:

1. **Check for SDK updates**:
   ```bash
   pip install --upgrade sar_sdk
   ```

2. **Contact support**:
   - Email: [dexsentrobotics@gmail.com](mailto:dexsentrobotics@gmail.com)
   - Include detailed information about your issue:
     - SDK version
     - Python version
     - Error messages
     - Steps to reproduce the issue

3. **Check GitHub issues**:
   - Visit [https://github.com/dexsent/sar_sdk/issues](https://github.com/dexsent/sar_sdk/issues) to see if others have reported similar problems
