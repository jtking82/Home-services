# Immich Validation Notes

## Completed checks

| Check | Result | Notes |
|---|---|---|
| Compose configuration | Passed | `docker compose config --quiet` completed without errors |
| Compose service discovery | Passed | Immich server, machine-learning, database, and Redis-compatible services were listed |
| Container deployment | Passed | Stack was started with Docker Compose |
| Web interface | Passed | Initial Immich web setup completed |
| Server Tailscale enrollment | Passed | Debian VM authenticated to the private tailnet |
| Android Tailscale enrollment | Passed | Android device connected to the same private tailnet |
| Android Immich client | Passed | App connected to the Immich server |
| Manual media upload | Passed | Test photos uploaded and appeared in the Immich library |
| Automatic phone backup | Not configured | Intentionally deferred because the new phone currently has few photos |
| NAS storage | Not integrated | Planned after dedicated NAS hardware is available |
| Backup and restore | Not yet tested | Must be implemented and validated before relying on this as the only copy |

## Recommended follow-up tests

### 1. Verify remote access away from the home Wi-Fi

This test has not yet been confirmed.

1. Leave Tailscale enabled on the server and Android device.
2. Turn off Wi-Fi on the Android device so it uses mobile data.
3. Confirm the Tailscale app reports the device as connected.
4. Open Immich and verify the library loads.
5. Upload a small non-sensitive test image if desired.
6. Reconnect to Wi-Fi after testing.

A successful connection on the home Wi-Fi alone does not prove off-site connectivity.

### 2. Verify service recovery after a VM restart

After confirming the current data is safe:

1. Restart the Debian VM through the normal Proxmox controls.
2. Reconnect to the VM after boot.
3. Check container state:

   ```bash
   docker compose ps
   ```

4. Confirm the Immich web interface loads.
5. Confirm existing test media remains visible.

### 3. Validate NAS migration

When NAS storage is ready:

- Confirm the NAS share is mounted persistently on the VM.
- Confirm ownership and permissions allow Immich to read and write media.
- Migrate a small test set before moving the full library.
- Restart the VM and confirm the mount is available before Immich starts using it.
- Verify media remains accessible through the Immich interface.

### 4. Implement and test backups

A complete backup plan should cover both:

- Original media files in the Immich library.
- The Immich database and required application configuration.

A backup is not considered validated until a restore test has been completed and the restored application and media have been checked.

## Public documentation hygiene

Before publishing logs, screenshots, or configuration examples, remove:

- LAN and Tailscale IP addresses
- Device names that identify the private network
- Usernames, email addresses, and account identifiers
- Passwords, tokens, keys, and the contents of `.env`
- Personal photos or metadata

Use generic placeholders such as `<server-ip>` or `<tailscale-ip>` in examples.
