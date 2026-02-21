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

    The 2789-9052 should begin to blink rapidly due to network traffic.
3. In your router's admin interface you should see that both your PC and the 2789-9052 have been assigned an IP address.
From now on <MODBUSIP> stands for the IP address the 2789-9052 has been assigned to.
If the 2789-9052 refused to request an IP, try powering it on after all cables have been set.
4. Test the connection on your PC by running:
```
ping <MODBUSIP>
```
5. Additionally, you should be able to open `http://<MODBUSIP>/` in your browser and see the 2789-9052's admin interface.

From here, you are already able to read values or configure/enable/disable to power supply by hand.

## Running DHCP manually

[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) is the protocol that is used by almost all network devices to request an IP address from an DHCP Server. This section will show you, how you can temporarily turn you PC into an DHCP server.

It is encouraged to use Linux in this step. If you are using windows, please follow the [official Microsoft documentation](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server).

To find the correct interface, run the command `ip link` to see all network interfaces.
```sh
$ ip link
c1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mo
default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 5D:E4:ED:F0:5E:E1 brd ff:ff:ff:ff:ff:ff
    altname enx902e163e35a7
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue st
NT group default qlen 1000
    link/ether B7:B0:5D:9F:F5:F1 brd ff:ff:ff:ff:ff:ff
    altname wlxcc6b1e178f99
```
The correct interface should look something like this `ethXXX` or like this `enpXXX`. Make sure it is connected to the power supply and is in the `UP` state according to the output.

Following are two options to run the DHCP server locally. In both cases, you should be once completed, you should see the 2789‐9052 requesting an IP address in the logs.

### Using Linux Router

1) Install [Linux Router](https://github.com/garywill/linux-router).

2) Run Linux Router with the correct interface
```
sudo lnxrouter -i enp2s0
```
This should already take care of everything.

### Using dnsmasq

1) Install [dnsmasq](https://dnsmasq.org/doc.html).

2) Assign IP to your interface. The IP has to match the IP address range defined in step 3.
```
$ sudo ip addr add 10.10.10.1/24 dev enp2s0
```
3) Create a simple `dnsmasq.conf` file with the following content
```
# Don't serve DNS.
port=0

# Serve only one Interface.
# Otherwise you mought cause trouble of your also connected to another network (i.e. via WIFI).
interface=enp2s0

# Serve IP addresses via DHCP in the IP range defined in step 2.
dhcp-range=10.10.10.10,10.10.10.250,12h
```

4) Run dnsmasq (as root)
```
dnsmasq --conf-file=./dnsmasq.conf
```

## Additional Resources

- [Official Manual from Wago for the 2789-9052](https://www.wago.com/de/d/6955874#accessories)
- [Blog Post explaining the Modbus TCP packet structure](https://modbuskit.com/en/blog/modbus-tcp-basic-tutorial#1-what-is-modbus-tcp)
- [Reference Modbus TCP implementation in C](https://support.labjack.com/docs/c-c-modbus-tcp)
- [Details examination of all Modbus packets](https://www.simplymodbus.ca/FC16.htm) (excluding TCP related data)
- [Official Modbus TCP implementation guidelines](https://www.modbus.org/file/secure/messagingimplementationguide.pdf)