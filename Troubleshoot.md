# Troubleshooting

If you have trouble using the SAR SDK, try these quick steps:

## 1. Connection Problems
- **Check IP and port:** Default is `10.42.0.53:4196`. Make sure your computer and the gripper are on the same network.
- **Test network:** Try `ping 10.42.0.53` in your terminal.
- **Firewall:** Temporarily disable firewall if you can't connect.
- **Restart:** Power cycle the gripper and try again.

## 2. Gripper Not Responding
- **Check status:** `print(sar.get_status())` to see if there are errors.
- **Reset connection:** Call `sar.exit()` and then create a new `SARModule()`.
- **Use default parameters:** Try basic commands first (e.g., `sar.grip_close()`).

## 3. Command or Timeout Issues
- **Increase timeout:** `sar.wait_until(sar.is_grasp_attempt_complete, timeout=20)`
- **Check parameters:** Make sure all values are between 0 and 100.

## 4. Common Errors
- **Connection refused:** Check if the gripper is powered on and IP/port are correct.
- **Socket timeout:** Network may be unstable; try again or increase the timeout.
- **JSON decode error:** Gripper may be sending invalid data; restart the gripper.

## 5. Need More Help?
- **Update SDK:** `pip install --upgrade sar_sdk`
- **Contact support:** [dexsentrobotics@gmail.com](mailto:dexsentrobotics@gmail.com)
- **Check issues:** [GitHub Issues](https://github.com/dexsent/sar_sdk/issues)

Keep your troubleshooting steps simple. Most problems are solved by checking the network, restarting the gripper, or using the correct parameters.
