# Immich Deployment Notes

## Scope

This document records the initial Immich deployment on the dedicated `home-services` Debian VM in the Proxmox environment. It describes the completed test deployment, not the future NAS design.

## Platform

- Hypervisor: Proxmox VE
- Guest OS: Debian 13
- Container runtime: Docker Engine
- Deployment method: Docker Compose
- Application: Immich
- Client: Immich for Android
- Private connectivity: Tailscale

The Immich stack includes the Immich server, machine-learning service, PostgreSQL database, and Valkey service.

## Preparation

1. Provisioned a dedicated Debian VM for household services.
2. Confirmed the VM had a working VirtIO network adapter and LAN connectivity.
3. Installed Docker Engine and the Docker Compose plugin.
4. Created the Immich working directory under the administrative user's home directory.
5. Obtained the official Immich Compose definition and example environment file.
6. Created the media-library and database directories.
7. Generated a unique database password locally and stored it in the environment file.
8. Restricted the environment file so it is not readable by other local users.

The environment file contains secrets and local storage configuration. It is intentionally excluded from this repository. Never paste its contents into an issue, public commit, screenshot, or support request.

## Configuration

The deployment uses the official Immich Compose stack. The local environment file sets the media-library path, database path, and image version.

The configuration was checked before deployment:

```bash
docker compose config --quiet
```

The command completed without reporting a configuration error.

The resolved Compose services were checked with:

```bash
docker compose config --services
```

The stack includes:

- `immich-server`
- `immich-machine-learning`
- `database`
- `redis` (the Redis-compatible Valkey service in the official stack)

## Deployment

From the Immich project directory:

```bash
docker compose up -d
```

Container startup was checked with:

```bash
docker compose ps
```

The Immich web interface was then opened on the LAN using the service's default web port, and the initial administrator setup was completed.

## Private remote access

Tailscale was installed on the Debian VM and the server was enrolled in the user's private tailnet. The Android device was also enrolled in the same tailnet.

The Immich Android app was configured to use the server's private Tailscale address and application port. This avoids the need to publish Immich directly through router port forwarding.

Private addresses, tailnet device names, account identifiers, and authentication details are deliberately omitted from this public document.

## Mobile setup decision

The Android app connected successfully and manual test photo uploads completed.

Automatic photo backup was intentionally left disabled. The phone is new and currently has a small photo library, so enabling automatic backup was not necessary for this initial proof of concept.

## Current storage design

The media library and database are currently stored on VM-attached storage for initial testing. This is not the final storage arrangement.

When dedicated NAS storage is available, the intended next step is to migrate the media library to NAS-backed storage, then validate permissions, mount persistence, application access, and recovery. Database placement will be evaluated separately; it should not be moved casually because database performance and reliability matter.

## Operational commands

Run these commands from the project directory.

```bash
# Show container state
docker compose ps

# Validate Compose configuration
docker compose config --quiet

# View recent logs
docker compose logs --tail=100

# Follow Immich server logs
docker compose logs -f immich-server

# Start or recreate services
docker compose up -d
```

Do not remove the media-library or database directories as a routine troubleshooting step. Those directories contain persistent application data.
