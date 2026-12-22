This page collects the most common problems on a QiTech Control setup and the checks that solve them.

Almost every check starts with the backend log ([Logging](Logging#useful-messages)):

```bash
journalctl -u qitech-control-server -f
```

## EtherCAT shows no terminals

**Setup → EtherCat** lists every terminal the backend found. If it's empty:

1. **Cable and port.** The cable must go from the panel's EtherCAT port to **IN** (X1) of the first EK1100. With several couplers: **OUT** (X2) of one to **IN** of the next. EtherCAT is a line: one wrong or loose connection stops everything.
2. **Power.** The coupler and terminals need their 24 V supply. Check the coupler's power and link LEDs.
3. **Interface.** If the log repeats `no interface found, retrying`, no wired port with a link answers EtherCAT frames. Check the link LED on the panel's port and make sure no other program (for example a second backend) uses the port.
4. **State change failed.** An ERROR with a transition report names the failed step and lists each terminal's AL status; the terminal with an error status is the one to check.
5. **Defective terminal.** One broken terminal can stop the bus. Switch off, remove terminals one by one from the end of the rail, and restart the backend after each step (**Setup → Troubleshoot → Restart Backend Process**). When terminals appear, the last one you removed is the faulty one.
6. **Corrupt EEPROM.** Over-voltage or a short can corrupt a terminal's EEPROM, so it reports a wrong identity or none. Restoring it needs TwinCAT, see [Beckhoff's guide](https://infosys.beckhoff.com/english.php?content=../content/1033/ethercatsystem/402909835.html&id=).

## The runtime stopped

If EtherCAT fails to start or the bus dies while running, the runtime stops but the backend process keeps running. The log shows `EtherCAT lost: Runtime disconnected, please refresh the page to reconnect` after the actual error, and the EtherCat page shows no terminals. Refreshing the page doesn't bring the runtime back: fix the cause, then restart the backend (**Setup → Troubleshoot → Restart Backend Process** or `sudo systemctl restart qitech-control-server`).

## A machine doesn't appear

**Setup → Machines** lists every machine the backend built. A machine whose build failed is listed with the error, for example `expected an EtherCAT device with role 3`:

- **Missing role.** A machine is only built when all its required roles are present with the same serial number. Check that no terminal is missing and that every terminal of the machine carries the same serial.
- **Identification not written.** Terminals without a machine identification don't belong to any machine. Assign them on the EtherCat page, see [Identification](Identification#ethercat-terminals). Changes take effect after a backend restart.
- **Unknown machine.** A machine ID that this version doesn't support ([QiTech machines](QiTech-Machines)) is skipped without a message.

## A machine disappears

A machine that reports an unrecoverable error is removed until the backend restarts. In 4.0 only the laser (Laser V1) does this: after a serial I/O error (for example the USB adapter was unplugged) or after 3 failed requests in a row. The log shows `laser request failed` warnings before; the removal itself isn't logged. Fix the connection, then restart the backend.

## Extruder motor doesn't start

- **Extrude is refused:** a heated zone is below the minimum extrusion temperature (default 150 °C, settings page). The refusal names the cold zones. A zone showing 0 °C usually has an unplugged thermocouple. Details: [Extruder](Extruder#screw-speed-and-pressure).
- **Extrude mode is on but the screw doesn't turn:** usually the inverter's serial settings (baud rate, parity, station number) don't match. The required parameters are on [Mitsubishi inverter](Mitsubishi-Inverter).
- **The motor switches off while running (fault code H31 or H30):** the motor or the inverter was overloaded. Fix the cause and let the motor cool down before pressing **Reset Inverter**. Steps: [Mitsubishi inverter](Mitsubishi-Inverter#after-an-overload-trip).

## Laser shows no values

- Check the USB–RS485 adapter and that the laser has power.
- In **Setup → Modbus**, assign the adapter's port to the laser machine with the right slave ID ([Identification](Identification#modbus-devices)). The backend reads assignments only at startup; the dialog offers to save and restart.
- The runtime builds Modbus machines only after it found an EtherCAT bus. On a panel without EtherCAT hardware, start the backend with EtherCAT switched off (until the next reboot):

  ```bash
  sudo systemctl set-environment ETHERCAT_ENABLED=false
  sudo systemctl restart qitech-control-server
  ```

- Device details: [Laser](Laser).

## The panel freezes or crashes

Test the RAM with [MemTest86](https://www.memtest86.com/download.htm):

1. Flash the `.img` from the download to a USB drive of at least 2 GB.
2. Start the panel and press **Del** on an external keyboard to enter the BIOS.
3. Select the MemTest86 USB drive as boot device, save and exit.
4. MemTest86 starts on its own:

   ![MemTest86 running](assets/Memtest86_v83p.png)

5. Let it run one pass (about 20 minutes), then shut down and remove the drive.

If it freezes, the hardware is unstable. If it reports errors, replace the RAM and test again.

## An update broke something

Boot the previous version, see [Installation and updates](Installation-and-Updates#roll-back).

## The Troubleshoot page

**Setup → Troubleshoot** offers four actions:

| Button | What it does |
|---|---|
| Reboot HMI Panel | `sudo reboot` |
| Restart Backend Process | Clears `QITECH_MODE` from the systemd environment and restarts `qitech-control-server` |
| Restart Backend Process Into Preop | Sets `QITECH_MODE=preop` in the systemd environment and restarts the service. The backend doesn't read this variable, so the bus starts in OP as after a normal restart. |
| Export Backend Service Logs | Saves `journalctl -xb` (the journal of the current boot, all services) to a file you choose |

Both restarts interrupt running machines.
