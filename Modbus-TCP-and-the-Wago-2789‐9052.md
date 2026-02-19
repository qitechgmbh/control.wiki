Article in Construction und **NOT** tested yet

## Overview

The [Wago 2789-9052](https://www.wago.com/global/power-supply-modules/communication-module/p/2789-9052) is an intermediate device that allows communicating with several Wago power supplies (such as the 2787-2144) via [Modbus TCP](https://en.wikipedia.org/wiki/Modbus#Modbus_TCP). The device is attached on top of the power supply and allows connecting up to two RJ45 (LAN) connectors.

This article shows how the currently supplied voltage, current and other values can be read and how how the power supply can be enable/disabled using the 2789-9052 and Modbus TCP.

## Requirements

### Hardware
- **Wago 2789-9052**
- **Wago Power Supply**: This guide will use the 2787-2144. However, any Wago power supply the 2789-9052 can connect to should work.
- One or more **LAN cables**.
- **PC** with a LAN Jack (or WIFI, if you use a WIFI capable router)
- A network router (if you don't have one available, see how to DHCP on your PC bellow)

### Software
- Rust tool-chain
- Basic Modbus TCP implementation (see below)

### Connecting the device

1. Connect the 2789-9052 to your router with a LAN cable.
2. Connect your PC with network. Either
    - the other LAN port on the 2789-9052,
    - LAN port on your router,
    - or via WIFI.
3. In your router's admin interface you should see that both your PC and the 2789-9052 have been assigned an IP address. From now on <MODBUSIP> stands for the IP address the 2789-9052 has been assigned to.
4. Test the connection on your PC by running:
```
ping <MODBUSIP>
```
5. Additionally, you should be able to open `http://<MODBUSIP>/` in your browser and see the 2789-9052's admin interface.

From here, you are already able to read values or configure/enable/disable to power supply by hand.

## Running DHCP manually

[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) is the protocol that is used by almost all network devices to request an IP address from an DHCP Server. This section will show you, how you can temporarily turn you PC into an DHCP server.

It is encouraged to use Linux for this step. If you are using windows, please follow the [official Microsoft documentation](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

Finding the correct interface:



### Using dnsmasq



## Additional Resources

- [Official Manual from Wago for the 2789-9052](https://www.wago.com/de/d/6955874#accessories)
- [Blog Post explaining the Modbus TCP packet structure](https://modbuskit.com/en/blog/modbus-tcp-basic-tutorial#1-what-is-modbus-tcp)
- [Reference Modbus TCP implementation in C](https://support.labjack.com/docs/c-c-modbus-tcp)
- [Details examination of all Modbus packets](https://www.simplymodbus.ca/FC16.htm) (excluding TCP related data)
- [Official Modbus TCP implementation guidelines](https://www.modbus.org/file/secure/messagingimplementationguide.pdf)