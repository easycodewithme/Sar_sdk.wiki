# Installation Guide

This guide will walk you through the process of installing the SAR SDK for controlling SAR grippers.

## Prerequisites

Before installing the SAR SDK, please ensure you have the following:

### Required

- **Python 3.7 or higher** - The SDK is built on Python and requires at least version 3.7
- **Network connectivity** to the SAR gripper device - The gripper must be accessible via TCP/IP
- **SAR gripper hardware** with TCP/IP connectivity - The physical gripper device that this SDK will control
- **pip** (Python package installer) - Usually comes with Python, but ensure it's updated

### Optional but Recommended

- **Virtual environment** - For isolating the SDK dependencies from other Python projects
- **Basic knowledge of Python** - Understanding of Python syntax will help with customizing the SDK usage
- **Basic networking knowledge** - Understanding IP addresses and TCP connections can help with troubleshooting

## Installation Methods

### Using pip (Recommended)

The simplest way to install the SAR SDK is using pip. This method automatically handles all dependencies and installs the latest stable version.

#### For Windows:

```bash
python -m pip install sar_sdk
```

#### For macOS/Linux:

```bash
pip3 install sar_sdk
```

#### Using a Virtual Environment (Recommended)

It's best practice to use a virtual environment to avoid conflicts with other Python packages:

```bash
# Create a virtual environment
python -m venv sar_env

# Activate the virtual environment
# On Windows
sar_env\Scripts\activate

# On macOS/Linux
source sar_env/bin/activate

# Install SAR SDK in the virtual environment
pip install sar_sdk
```

### Installing from Source

If you need the latest development version or want to modify the SDK, you can install from source. This method is recommended for developers who want to contribute to the SDK or need features that haven't been released yet.

#### Prerequisites for Source Installation

- **Git** - Version control system to clone the repository
- **Development tools** - Your system should have the necessary tools to build Python packages

#### Step-by-Step Instructions

1. **Clone the repository**:
   
   This downloads the source code to your local machine.
   ```bash
   git clone https://github.com/dexsent/sar_sdk.git
   ```

2. **Navigate to the project directory**:
   
   Change to the directory containing the SDK code.
   ```bash
   cd sar_sdk
   ```

3. **Install the package in development mode**:
   
   This installs the package while allowing you to modify the source code without reinstalling.
   ```bash
   # On Windows
   python -m pip install -e .
   
   # On macOS/Linux
   pip3 install -e .
   ```
   
   The `-e` flag stands for "editable" mode, which means changes to the source code will be reflected immediately without requiring reinstallation.

## Verifying Installation

### Method 1: Check Using Python

To verify that the SAR SDK is installed correctly, you can run the following Python code:

```python
# Save this as verify_installation.py
try:
    from sar_sdk import SARModule
    print("SAR SDK installed successfully!")
    print(f"You are using SAR SDK version: {SARModule.__version__ if hasattr(SARModule, '__version__') else 'Unknown'}")
except ImportError as e:
    print(f"SAR SDK installation failed: {e}")
```

Run this script using:

```bash
# On Windows
python verify_installation.py

# On macOS/Linux
python3 verify_installation.py
```

### Method 2: Check Using pip

You can also verify the installation using pip:

```bash
# On Windows
python -m pip list | findstr sar_sdk

# On macOS/Linux
pip3 list | grep sar_sdk
```

This should display the installed version of SAR SDK.

## Troubleshooting Installation

If you encounter issues during installation, try these solutions:

### Common Issues

#### 1. Permission Errors

If you see permission errors during installation:

```bash
# On Windows (run Command Prompt as Administrator)
python -m pip install --user sar_sdk

# On macOS/Linux
pip3 install --user sar_sdk
```

#### 2. Dependency Conflicts

If you have dependency conflicts, use a virtual environment as described above.

#### 3. Outdated pip

If pip is outdated:

```bash
# On Windows
python -m pip install --upgrade pip

# On macOS/Linux
pip3 install --upgrade pip
```

#### 4. Network Issues

If you're behind a corporate firewall or proxy:

```bash
# Using a proxy
pip install sar_sdk --proxy=http://user:password@proxyserver:port
```

### Getting Help

If you continue to experience installation issues:

1. Check our [GitHub Issues](https://github.com/dexsent/sar_sdk/issues) for similar problems
2. Contact support at [dexsentrobotics@gmail.com](mailto:dexsentrobotics@gmail.com) with details about your system and the error messages

## Next Steps

Once you have installed the SAR SDK successfully, proceed to the [Getting Started](Getting-Started) guide to learn how to connect to and control your SAR gripper.
