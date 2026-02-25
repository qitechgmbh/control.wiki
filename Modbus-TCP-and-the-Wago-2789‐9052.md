Article in Construction und **NOT** tested yet

## 1. Introduction

The [Wago 2789-9052](https://www.wago.com/global/power-supply-modules/communication-module/p/2789-9052) is an intermediate device that allows communicating with several Wago power supplies (such as the 2787-2144) via [Modbus TCP](https://en.wikipedia.org/wiki/Modbus#Modbus_TCP). The device is attached on top of the power supply and allows connecting up to two Ethernet cables.

This article shows how the currently supplied voltage, current and other values can be read and how how the power supply can be enable/disabled using the 2789-9052 and Modbus TCP.

## 2. Requirements

### Hardware
- **Wago 2789-9052**
- **Wago Power Supply**: This guide will use the 2787-2144. However, any Wago power supply the 2789-9052 can connect to should work
- One or more **Ethernet cables**
- **PC** with a Ethernet Jack (or WIFI, if you use a WIFI capable router)
- A network router (if you don't have one available, see how to DHCP on your PC bellow)

### Software
- Rust tool-chain
- Basic Modbus TCP implementation (see below)

### 3. Hardware Setup

1) Connect the 2789-9052 to your router with a Ethernet cable.
2) Connect your PC with network. Either
    - the other Ethernet port on the 2789-9052,
    - Ethernet port on your router,
    - or via WIFI.

    The 2789-9052 should begin to blink rapidly due to network traffic.
3) In your router's admin interface you should see that both your PC and the 2789-9052 have been assigned an IP address.
From now on <MODBUSIP> stands for the IP address the 2789-9052 has been assigned to.
If the 2789-9052 refused to request an IP, try powering it on with all cables connected.
4) Test the connection on your PC by running:
```
ping <MODBUSIP>
```
5) Additionally, you should be able to open `http://<MODBUSIP>/` in your browser and see the 2789-9052's admin interface.
  <img width="100%" height="auto" src="https://github.com/user-attachments/assets/b980196e-d9fc-49f9-b370-432061e36633" />
  <p align="center">Working admin interface.</p>

From here, you are already able to read values or configure/enable/disable to power supply by hand.
The following shows a few possible connection setups.
Pick whatever fits your use case best.

<div align="center"><img width="auto" height="700px" src="https://github.com/user-attachments/assets/c9dee9ac-8a7a-4bb5-9769-47010836e91f" /></div>
<p align="center">The 2789‐9052 with one Ethernet port connected above the 2787-2144 (but could be also be another power supply).</p>

<img width="100%" height="auto" src="https://github.com/user-attachments/assets/c64c6c14-5465-4111-92e9-2ee5352e0e07" />
<p align="center">Direct connection (requires DHCP, see below).</p>

<img width="100%" height="auto" src="https://github.com/user-attachments/assets/bc22d33f-6d29-4cae-ae33-18dfb26ced26" />
<p align="center">Both the 2787-2144 and the PC connected to the same router (recommended setup).</p>

<img width="100%" height="auto" src="https://github.com/user-attachments/assets/c8236936-1a52-41c1-9815-0325f0d765b0" />
<p align="center">Both the router and the PC connected to the 2787-2144. This can be used when there is only one Ethernet port free on the router.</p>

<div align="center">
  <img src="https://github.com/user-attachments/assets/eeec30eb-71c5-4951-8fcc-20781a3cd52a" />
</div>
<p align="center">A successful connection should look something like this.</p>

## 4. Minimal Controller in Rust

1) Install Rust Toolchain, run
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2) Initialize new cargo project in empty directory, run
```
cargo init && cargo run
```
You should see `Hello, world!` being printed.

3) Install anyhow for error handling, run
```
cargo add anyhow
```

4) Put the following rust code into the file `src/modbus_tcp.rs`:
```rust
use std::fmt::{self, Debug};
use std::net::{SocketAddr, TcpStream};
use std::io::{Read, Write};
use anyhow::{Context, Result, bail};

const PROTOCOL_ID: u16 = 0;
const UNIT_ID: u8 = 0;
const READ_HOLDING_FUNCTION_CODE: u8 = 3;
const WRITE_HOLDING_FUNCTION_CODE: u8 = 16;
const READ_HOLDING_LENGTH: u16 = 6; // Unit ID 00 + Func Code 03 + Start Address XXXX + Quantity XXXX = 6 bytes
const WRITE_HOLDING_LENGTH_WITHOUT_DATA: u16 = 7; // Unit ID 00 + Func Code 16 + Start Address XXXX + Quantity XXXX + Num Data Bytes XX = 7 bytes

struct Packet {
    buf: Vec<u8>,
}

impl Packet {
    pub const fn new() -> Self {
        Self { buf: Vec::new() }
    }

    pub fn add_u8(&mut self, x: u8) {
        self.buf.push(x);
    }

    pub fn add_u16(&mut self, x: u16) {
        let buf = x.to_be_bytes();
        self.buf.push(buf[0]);
        self.buf.push(buf[1]);
    }

    pub fn as_bytes(&self) -> &[u8] {
        &self.buf
    }
}

pub struct ModbusTcpDevice {
    stream: TcpStream,
    transactions: u16,
}

impl Debug for ModbusTcpDevice {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> fmt::Result {
        match self.stream.peer_addr() {
            Ok(addr) => write!(f, "ModbusTcpDevice({:?})", addr),
            Err(_) => Err(fmt::Error),
        }
    }
}

impl ModbusTcpDevice {
    pub fn new(addr: SocketAddr) -> Result<Self> {
        let stream = TcpStream::connect(addr)
            .context("Could not connect to modbus device!")?;

        Ok(Self {
            stream,
            transactions: 0,
        })
    }

    fn read_and_check_responce_header(&mut self, func_code: u8) -> Result<()> {
        if self.read_u16()? != self.transactions {
            bail!("Modbus device sent unexpected transaction id!");
        }

        if self.read_u16()? != PROTOCOL_ID {
            bail!("Modbus device sent unexpected protocol id!");
        }

        let length = self.read_u16()?;
        if length < 2 {
            bail!("Modbus device will send too few bytes to understand the response!");
        }

        if self.read_u8()? != UNIT_ID {
            bail!("Modbus device sent unexpected unit id!");
        }

        let func_code_res = self.read_u8()?;
        if func_code != func_code_res {
            let error_code = self.read_u8()?;
            bail!(
                "Modbus device sent unexpected function code 0x{:x}! It probably encountered an error. Error code: 0x{:x}",
                func_code_res,
                error_code
            );
        }

        Ok(())
    }

    fn send_read_holding_request(&mut self, addr: u16, count: u16) -> Result<u16> {
        let mut packet = Packet::new();

        self.transactions += 1;
        packet.add_u16(self.transactions);
        packet.add_u16(PROTOCOL_ID);
        packet.add_u16(READ_HOLDING_LENGTH);

        packet.add_u8(UNIT_ID);
        packet.add_u8(READ_HOLDING_FUNCTION_CODE);

        packet.add_u16(addr);
        packet.add_u16(count);

        self.send(packet)?;
        self.read_and_check_responce_header(READ_HOLDING_FUNCTION_CODE)
            ?;

        let num_data_bytes = self.read_u8()? as u16;
        if count * 2 != num_data_bytes {
            bail!(
                "Modbus device wants to send only a portion of the requested range - UNIMPLEMENTED!"
            );
        }

        Ok(num_data_bytes)
    }

    pub fn get_holding_registers(&mut self, addr: u16, count: u16) -> Result<Vec<u16>> {
        self.send_read_holding_request(addr, count)?;

        let mut res: Vec<u16> = Vec::new();
        while res.len() < count as usize {
            res.push(self.read_u16()?);
        }

        Ok(res)
    }

    pub fn set_holding_registers(&mut self, addr: u16, values: &[u16]) -> Result<()> {
        let count = values.len();
        let num_bytes = count * 2;
        assert!(
            count <= 128,
            "Cannot send that many bytes to modbus device in one go! Trying to send {} bytes of data.",
            num_bytes
        );

        let mut packet = Packet::new();

        self.transactions += 1;
        packet.add_u16(self.transactions);
        packet.add_u16(PROTOCOL_ID);
        packet.add_u16(WRITE_HOLDING_LENGTH_WITHOUT_DATA + num_bytes as u16);

        packet.add_u8(UNIT_ID);
        packet.add_u8(WRITE_HOLDING_FUNCTION_CODE);

        packet.add_u16(addr);
        packet.add_u16(count as u16);

        packet.add_u8(num_bytes as u8);

        for value in values {
            packet.add_u16(value.to_owned());
        }

        self.send(packet)?;
        self.read_and_check_responce_header(WRITE_HOLDING_FUNCTION_CODE)
            ?;

        if self.read_u16()? != addr {
            bail!("Modbus device wrote to wrong register address!");
        }

        if self.read_u16()? != count as u16 {
            bail!("Modbus device wrote wrong number of registers!");
        }

        Ok(())
    }

    pub fn get_string<const N: usize>(&mut self, addr: u16) -> Result<String> {
        assert!(N % 2 == 0, "Strings are always of even length!");
        assert!(N <= 256, "Cannot read long strings in a single swoop!");
        let count = N / 2;

        self.send_read_holding_request(addr, count as u16)?;
        let buf = self.read_bytes::<N>()?;

        let s = String::from_utf8_lossy(&buf);
        let s = match s.split_once('\0') {
            None => s.to_string(),
            Some((l, _)) => l.to_string(),
        };

        Ok(s)
    }

    pub fn set_string<const N: usize>(&mut self, _addr: u16, s: &str) -> Result<()> {
        assert!(s.len() <= N, "String is too long to fit!");

        todo!()
    }

    pub fn get_u16(&mut self, addr: u16) -> Result<u16> {
        let length = self.send_read_holding_request(addr, 1)?;
        assert_eq!(
            length, 2,
            "Expected modbus device to send exactly 2 bytes of data!"
        );

        self.read_u16()
    }

    pub fn get_u32(&mut self, addr: u16) -> Result<u32> {
        let length = self.send_read_holding_request(addr, 2)?;
        assert_eq!(
            length, 4,
            "Expected modbus device to send exactly 4 bytes of data!"
        );

        let buf = self.read_bytes::<4>()?;
        Ok(u32::from_be_bytes(buf))
    }

    // We have to send the request in a single packet,
    // otherwise the device may fail to respond correctly.
    fn send(&mut self, packet: Packet) -> Result<()> {
        self.stream
            .write_all(packet.as_bytes())
            .context("Could write to modbus device!")
    }

    fn read_u8(&mut self) -> Result<u8> {
        let buf = self.read_bytes::<1>()?;
        Ok(u8::from_be_bytes(buf))
    }

    fn read_u16(&mut self) -> Result<u16> {
        let buf = self.read_bytes::<2>()?;
        Ok(u16::from_be_bytes(buf))
    }

    fn read_bytes<const N: usize>(&mut self) -> Result<[u8; N]> {
        let mut buf = [0; N];
        self.stream
            .read_exact(&mut buf)
            .context("Could not read from modbus device!")?;
        Ok(buf)
    }
}
```
This is a super minimalistic implementation of the Modbus TCP protocol. It supports reading and writing to registers (function codes 3 and 16, see Modbus TCP below).

5) In `src/main.rs`, you should now be able to create a Modbus TPC devices, read registers and write registers.
The following code confirms that we are in fact connected to the 2789‐9052,
turns power on and continually displays the voltage and current being supplied.
```rust
mod modbus_tcp;

use std::{net::SocketAddr, str::FromStr};
use crate::modbus_tcp::ModbusTcpDevice;

fn main() {
     // Change this as needed! 502 is the default port for Modbus TCP.
    let ip = SocketAddr::from_str("192.168.115.248:502").unwrap();

    let mut device = ModbusTcpDevice::new(ip).expect("connect");

    let modul_number = device.get_u32(0xFD02).expect("get");
    println!("Modul number: {:x}", modul_number);

    let power_supply = device.get_u32(0x0002).expect("get");
    println!("Power supply number: {:x}", power_supply);

    let name = device.get_string::<32>(0x0014).expect("get");
    println!("Power supply name: {}", name);

    let target_voltage = 24000;
    let warning_threshold = 5000;
    let delay_ms = 100;
    let control_bits = 1 << 8 | 1; // Turn power supply on with power hiccup control.

    device.set_holding_registers(
        0x0088,
        &[target_voltage, warning_threshold, control_bits, delay_ms],
    )
    .expect("set");
    println!("Power turned on with 24V");

    loop {
        let electric = device.get_holding_registers(0x0500, 2).expect("get");
        let voltage = electric[0];
        let current = electric[1];
        print!("Current: {}mA, Voltage: {}mV\r", current, voltage);
    }
}
```
It should display something like
```
Modul number: 27899052
Power supply: 27872144
Power supply name: Pro 2 | 1-ph | 24VDC | 5A
Power turned on with 24V
Current: 186mA, Voltage: 24020mV
```
when run with `cargo run`.

## 5. Controlling with QiTech

### 5.1 Installation

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

sudo apt update
sudo apt install -y npm nodejs git

git clone git@github.com:qitechgmbh/control.git
cd control/electron
npm install
```

### 5.2 Running the Backend

```
./cargo_run_linux.sh
```

This script:
- Builds the backend
- Starts Modbus communication

Ensure the hardware is connected before running.

### 5.3 Running the Frontend

```
cd electron
npm run start

This launches the QiTech Control Dashboard.
```

### 5.4 Demo

In the vertical navigation bar, WAGO Power should automatically appear.
Click on it:  
<img width="100%" height="auto" src="https://github.com/user-attachments/assets/3fc510cc-c1c1-4ef5-8389-fba25ee079f0" />

You can now turn power on and off:  
<img width="100%" height="auto" src="https://github.com/user-attachments/assets/38f71700-c170-4e67-b73f-bc14941b7f73" />

## 6. Running DHCP manually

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

### 6.1 Using Linux Router

1) Install [Linux Router](https://github.com/garywill/linux-router).

2) Run Linux Router (as root) with the correct interface:
```
lnxrouter -i enp2s0
```
The following line shows that the setup was successful:
```
== Setting up completed, now linux-router should be working ==
```
### 6.2 Using dnsmasq

1) Install [dnsmasq](https://dnsmasq.org/doc.html).

2) Assign IP to your interface. The IP has to match the IP address range defined in step 3.
```
ip addr add 10.10.10.1/24 dev enp2s0
```
3) Create a simple `dnsmasq.conf` file with the following content
```
# Don't serve DNS.
port=0

# Serve only one Interface.
# Otherwise you might cause issues in another networks your connected to (i.e. via WIFI).
interface=enp2s0

# Serve IP addresses via DHCP in the IP range defined in step 2.
dhcp-range=10.10.10.10,10.10.10.250,12h
```

4) Run dnsmasq (as root)
```
dnsmasq --log-facility=- --keep-in-foreground --conf-file=dnsmasq.conf
```

### Successful lease
In both cases, the following line shows that the 2789‐9052 has connected successfully:
```
Feb 22 18:38:13 dnsmasq-dhcp[198273]: DHCPACK(enp2s0) 10.10.10.248 00:30:de:47:33:4b
```
This, for example, means the 2789‐9052 now has the IP address `10.10.10.248`.

## 7. Additional Resources

- [Official Manual from Wago for the 2789-9052](https://www.wago.com/de/d/6955874#accessories)
- [Blog Post explaining the Modbus TCP packet structure](https://modbuskit.com/en/blog/modbus-tcp-basic-tutorial#1-what-is-modbus-tcp)
- [Reference Modbus TCP implementation in C](https://support.labjack.com/docs/c-c-modbus-tcp)
- [Details examination of all Modbus packets](https://www.simplymodbus.ca/FC16.htm) (excluding TCP related data)
- [Official Modbus TCP implementation guidelines](https://www.modbus.org/file/secure/messagingimplementationguide.pdf)