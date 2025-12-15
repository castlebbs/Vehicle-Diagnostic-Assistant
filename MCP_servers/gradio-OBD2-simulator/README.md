# Gradio OBD2 Simulator

A web-based ELM327 OBD-II simulator built with Gradio that provides realistic vehicle diagnostic data for testing and development purposes. This simulator emulates an ELM327 adapter connected to a vehicle's OBD-II port with support for the Model Context Protocol (MCP).

## Hackathon

This was created as part of our submission for the Anthropic Gradio MCP's 1st Birthday hackathon: https://huggingface.co/spaces/MCP-1st-Birthday/Vehicle-Diagnostic-Assistant

## Features

### ELM327 Command Support
- Full AT command support (echo, linefeed, headers, spaces, protocol selection)
- Device identification and version information
- Protocol configuration and description
- Voltage reading

### OBD-II Modes
- **Mode 01**: Current vehicle data with 30+ PIDs including:
  - Dynamic PIDs (RPM, speed, coolant temperature, throttle position, MAF rate, fuel level, engine load)
  - Static PIDs (fuel system status, timing advance, O2 sensors, etc.)
- **Mode 03**: Read stored diagnostic trouble codes (DTCs)
- **Mode 04**: Clear diagnostic trouble codes
- **Mode 07**: Read pending diagnostic trouble codes
- **Mode 09**: Vehicle information (VIN, calibration ID, ECU name)

### Dynamic Vehicle State
The simulator maintains realistic vehicle state with:
- Engine running simulation
- RPM variations at idle (800 RPM base with fluctuations)
- Gradual coolant temperature warmup (20°C to 90°C)
- Throttle position and speed variations
- MAF (Mass Air Flow) rate correlated with throttle
- Fuel level tracking

### Diagnostic Trouble Codes (DTCs)
Includes a pool of 15 realistic DTCs such as:
- P0171 - System Too Lean (Bank 1)
- P0300 - Random/Multiple Cylinder Misfire Detected
- P0442 - EVAP Emission Control System Leak Detected
- P0420 - Catalyst System Efficiency Below Threshold
- And more...

### Additional Features
- **System Status**: Get IP address, uptime, memory usage, and WiFi signal strength
- **Historical Data**: Retrieve OBD-II data history with configurable record count
- **MCP Server Support**: Built-in Model Context Protocol server for integration with AI tools

## Installation

### Requirements
- Python 3.7+
- Gradio
- psutil (for system status information)

### Setup

1. Clone or download this repository:
```bash
git clone <repository-url>
cd gradio-OBD2-simulator
```

2. Install dependencies:
```bash
pip install gradio psutil
```

## Usage

### Running the Simulator

Start the Gradio application:
```bash
python app.py
```

The application will launch a web interface with three tabs:

### 1. ELM327 Commands Tab
Send commands directly to the simulated ELM327 adapter.

**Example commands:**
```
ATZ                 # Reset adapter
ATI                 # Get version
01 0C               # Get engine RPM
01 0D               # Get vehicle speed
01 05               # Get coolant temperature
03                  # Read DTCs
04                  # Clear DTCs
09 02               # Get VIN
```

### 2. System Status Tab
Click to retrieve current system information in JSON format:
```json
{
  "ip_address": "192.168.1.100",
  "uptime_seconds": 3600,
  "free_memory_bytes": 8589934592,
  "wifi_rssi_dbm": -55,
  "elm327_status": "Simulated ELM327 on Gradio"
}
```

### 3. History Tab
Retrieve historical OBD-II data. Specify the number of records to retrieve (default: 100).

Returns JSON array with records:
```json
[
  {
    "seq": 0,
    "time": 0,
    "rpm": 850,
    "speed": 0,
    "coolant_temp": 20
  },
  ...
]
```

## MCP Server Support

This simulator includes built-in MCP (Model Context Protocol) server support, enabled by the `mcp_server=True` parameter in the launch configuration. This allows AI tools and agents to interact with the simulator programmatically.

## Supported OBD-II PIDs

### Dynamic PIDs (Updated in Real-Time)
- `04`: Calculated engine load
- `05`: Engine coolant temperature
- `0C`: Engine RPM
- `0D`: Vehicle speed
- `10`: MAF air flow rate
- `11`: Throttle position
- `2F`: Fuel tank level

### Static PIDs
- `00`: PIDs supported (01-20)
- `01`: Monitor status (MIL on, DTC count)
- `03`: Fuel system status
- `06`: Short term fuel trim
- `07`: Long term fuel trim
- `0A`: Fuel pressure
- `0B`: Intake manifold pressure
- `0E`: Timing advance
- `0F`: Intake air temperature
- `13`: O2 sensors present
- `1C`: OBD standard
- `1F`: Run time since engine start
- `20`: PIDs supported (21-40)
- `21`: Distance with MIL on
- `33`: Barometric pressure
- `40`: PIDs supported (41-60)
- `42`: Control module voltage
- `51`: Fuel type

## Technical Details

### Vehicle State Updates
The vehicle state updates automatically with each OBD-II query:
- RPM fluctuates realistically around idle speed
- Coolant temperature gradually increases when engine is running
- Throttle and speed vary periodically
- MAF rate adjusts based on throttle position

### Data Format
All responses follow standard OBD-II formatting:
- Hexadecimal values separated by spaces
- Mode response echoes the mode number + 40 (e.g., Mode 01 responses start with `41`)
- Multi-byte values in big-endian format

## Use Cases

- **Development**: Test OBD-II applications without a physical vehicle
- **Education**: Learn about OBD-II protocols and vehicle diagnostics
- **Debugging**: Troubleshoot diagnostic tools and parsers
- **Integration Testing**: Validate vehicle diagnostic software
- **AI/ML Training**: Generate realistic vehicle data for machine learning models

## Project Structure

```
gradio-OBD2-simulator/
├── app.py              # Main application with simulator logic
├── LICENSE             # MIT License
└── README.md           # This file
```

## License

MIT License - Copyright (c) 2025 David Robert

See [LICENSE](LICENSE) file for full details.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Acknowledgments

This simulator implements the ELM327 command set and OBD-II protocol standards for educational and development purposes.
