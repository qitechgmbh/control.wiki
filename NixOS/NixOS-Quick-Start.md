## Managing the System

### Service Management

```bash
# View service logs
journalctl -u qitech-control-server

# Real-time log viewing
journalctl -u qitech-control-server -f

# Check service status
systemctl status qitech-control-server

# Restart service
sudo systemctl restart qitech-control-server
```

### Application Management

```bash
# Manually start QiTech electron app
qitech-control-electron

# Kill running instances
pkill -f qitech-control-electron
```

### System Rollback

```bash
# Roll back to previous configuration
sudo nixos-rebuild switch --flake .#nixos --rollback

# Or select previous generation from boot menu
```

## Environment Variables

The system uses special environment variables:

- `QITECH_OS`: Set to "true" for NixOS deployments
