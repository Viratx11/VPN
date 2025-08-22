# Python VPN Server - Setup and Running Guide

## Overview

This is a Python-based VPN server that supports both IKE/IPsec and WireGuard protocols. It provides secure tunneling capabilities for network traffic.

## Prerequisites

- Python 3.6 or higher
- pip (Python package installer)
- Network access to bind to ports 500 and 4500 (for IKE/IPsec)

## Installation

### 1. Clone or Download the Project
```bash
# If you have the project files, navigate to the project directory
cd /path/to/python-vpn
```

### 2. Install Dependencies
Install the required packages using pip:

```bash
# Install the package in development mode with all dependencies
pip3 install -e .
```

This will automatically install:
- `pycryptodome >= 3.7.2` - For cryptographic operations
- `pproxy >= 2.0.0` - For proxy functionality

## Running the Server

### Basic Usage

Start the server with default settings:

```bash
python3 -m pvpn.server
```

**Default Configuration:**
- IKE/IPsec: UDP port 500 (ISAKMP)
- IPsec NAT-T: UDP port 4500 (IPsec NAT-Traversal)
- Password: `test`
- DNS Server: `1.1.1.1` (Cloudflare)

### Advanced Usage

The server supports various command-line options:

```bash
python3 -m pvpn.server [OPTIONS]
```

#### Available Options:

| Option | Description | Default |
|--------|-------------|---------|
| `-wg <port>` | Enable WireGuard VPN on specified port | Disabled |
| `-p <password>` | Set authentication password | `test` |
| `-dns <server>` | Set DNS server IP | `1.1.1.1` |
| `-r <uri>` | Add TCP remote server URI | None |
| `-ur <uri>` | Add UDP remote server URI | None |
| `-s <algorithm>` | Scheduling algorithm (fa/rr/rc/lc) | `fa` |
| `-nc` | Disable DNS caching | Enabled |
| `-v` | Verbose output (can be used multiple times) | Disabled |
| `--version` | Show version information | - |

#### Examples:

**1. Run with custom password:**
```bash
python3 -m pvpn.server -p mysecurepassword
```

**2. Enable WireGuard on port 51820:**
```bash
python3 -m pvpn.server -wg 51820
```

**3. Use custom DNS server:**
```bash
python3 -m pvpn.server -dns 8.8.8.8
```

**4. Run with verbose output:**
```bash
python3 -m pvpn.server -v
```

**5. Combined options:**
```bash
python3 -m pvpn.server -p mypassword -wg 51820 -dns 8.8.8.8 -v
```

## Server Status

### Check if Server is Running

To verify the server is running, check the listening ports:

```bash
# Check IKE/IPsec ports
lsof -i :500 -i :4500

# Or use netstat
netstat -an | grep -E ":(500|4500)"
```

Expected output:
```
COMMAND   PID       USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
Python  [PID] [USER]    7u  IPv4 [ADDRESS]      0t0  UDP *:isakmp
Python  [PID] [USER]    8u  IPv4 [ADDRESS]      0t0  UDP *:ipsec-msft
```

### Stop the Server

To stop the server, use `Ctrl+C` in the terminal where it's running.

## Client Configuration

### IKE/IPsec Clients

Clients can connect using:
- **Server IP**: Your server's public IP address
- **Ports**: 500 (IKE) and 4500 (NAT-T)
- **Password**: The password you set (default: `test`)
- **Protocol**: IKEv1/IPsec

### WireGuard Clients (if enabled)

If you enabled WireGuard with `-wg <port>`:
- **Server IP**: Your server's public IP address
- **Port**: The port you specified with `-wg`
- **Protocol**: WireGuard

## Troubleshooting

### Common Issues

**1. "command not found: python"**
- Use `python3` instead of `python`
- Ensure Python 3.6+ is installed

**2. "ModuleNotFoundError: No module named 'pproxy'"**
- Run `pip3 install -e .` to install dependencies
- Ensure you're in the project directory

**3. "Permission denied" on ports 500/4500**
- These ports may require root privileges on some systems
- Try running with `sudo` (not recommended for production)

**4. Server not starting**
- Check if ports are already in use
- Ensure firewall allows UDP traffic on ports 500 and 4500

### Logs and Debugging

Use verbose mode for detailed logging:
```bash
python3 -m pvpn.server -v -v
```

## Security Considerations

1. **Change Default Password**: Always use `-p` to set a strong password
2. **Firewall Configuration**: Ensure only necessary ports are open
3. **Network Security**: Consider running behind a firewall/NAT
4. **Regular Updates**: Keep dependencies updated

## Performance Tuning

- **Scheduling Algorithms**:
  - `fa` (first_available): Default, good for most use cases
  - `rr` (round_robin): Distributes load evenly
  - `rc` (random_choice): Random server selection
  - `lc` (least_connection): Least loaded server

## Support

- **Project URL**: https://github.com/qwj/python-vpn
- **Version**: 0.2.5
- **License**: MIT

## Quick Start Summary

```bash
# 1. Install dependencies
pip3 install -e .

# 2. Run server with default settings
python3 -m pvpn.server

# 3. Verify it's running
lsof -i :500 -i :4500
```

The server will display "Serving on UDP :500 :4500..." when successfully started.
