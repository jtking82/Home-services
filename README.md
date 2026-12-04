# Home Services

A practical home-lab project focused on deploying useful self-hosted services for household use. The first service in this repository is **Immich**, a private photo and video library accessible from a web browser and an Android device.

## Project goals

- Build and operate a useful household service, not just a demonstration environment.
- Practice Linux administration, virtualization, Docker Compose, networking, and secure remote access.
- Keep the service private without exposing application ports directly to the public internet.
- Establish a foundation for dedicated NAS storage and tested backups in a later phase.

## Current deployment

| Component | Role |
|---|---|
| Proxmox VE | Virtualization host |
| Debian 13 | Guest operating system for the application VM |
| Docker Engine | Container runtime |
| Docker Compose | Service deployment and lifecycle management |
| Immich | Photo and video management |
| PostgreSQL with vector support | Immich database |
| Valkey | Redis-compatible service used by Immich |
| Immich machine learning | Search and other machine-learning features |
| Tailscale | Private connectivity to the server |
| Android Immich app | Mobile access and manual photo uploads |

The Immich deployment runs in a dedicated Debian VM named `home-services`. The VM is separate from the existing network-services VM.

## Architecture

```text
                         Home network
                              |
                         Proxmox VE
                              |
                 Debian VM: home-services
                              |
                       Docker Compose
                              |
             +----------------+----------------+
             |                |                |
        Immich Server    PostgreSQL         Valkey
             |
       Immich ML service

 Android phone ---- Tailscale private network ---- home-services
       |
   Immich app
```

The application is accessed locally through Immich's web interface on port `2283`. Remote access is provided through Tailscale. No public router port forwarding is part of this deployment.

## Deployment summary

1. Created a dedicated Debian VM for household applications.
2. Configured the VM's network interface and a static LAN address.
3. Installed Docker Engine and Docker Compose.
4. Created an Immich project directory and used the official Immich Compose file and example environment file.
5. Validated the Compose configuration with `docker compose config --quiet`.
6. Started the application stack with `docker compose up -d`.
7. Completed the initial Immich web setup.
8. Installed Tailscale on the Debian VM and authenticated it to the private tailnet.
9. Installed Tailscale and Immich on an Android phone and connected to the server using its private Tailscale address.
10. Uploaded test photos from Android and confirmed they appeared in the Immich library.

See [deployment notes](docs/deployment.md) and [validation notes](docs/validation.md) for more detail.

## Storage layout

The initial Immich configuration uses separate paths:

- `library/` — uploaded photo and video library
- `postgres/` — database files

These paths are configured through the local `.env` file. The initial VM disk is a temporary testing location, not the final long-term photo archive.

**Important:** The `.env` file contains deployment settings and database credentials. It must remain local and must not be committed to this repository. Use a sanitized example file if configuration examples are added later.

## Security and privacy

- Remote access uses Tailscale rather than exposing Immich directly to the public internet.
- No actual LAN or Tailscale IP addresses, account identifiers, passwords, authentication keys, or environment files are published here.
- Keep Immich, Debian, Docker images, and Tailscale updated.
- Use strong, unique credentials for Immich accounts.
- Back up the database and original photo/video files before relying on the system as the only copy of important data.
- Restrict tailnet access to trusted devices and users.

## Current status

**Initial deployment and basic mobile testing completed.**

- [x] Dedicated Debian VM prepared
- [x] Docker Compose deployment started
- [x] Immich web interface initialized
- [x] Tailscale connected on the server
- [x] Android connected through Tailscale
- [x] Test photo uploads completed and visible in Immich
- [ ] Automatic mobile backup configuration
- [ ] Dedicated NAS storage integration
- [ ] Backup and restore testing
- [ ] Ongoing monitoring and maintenance documentation

## Planned improvements

1. **NAS integration:** Move the photo/video library to dedicated NAS storage once the NAS is ready. Keep the database and application configuration on reliable VM storage unless the final design calls for otherwise.
2. **Backup strategy:** Define separate backups for the Immich database and original media. Test restoration rather than relying only on successful backup jobs.
3. **Mobile workflow:** Enable automatic Android photo backup when the phone's photo library is large enough to justify it.
4. **Operations:** Document update procedures, health checks, storage monitoring, and recovery steps.

## Learning outcomes

This project provides hands-on practice with:

- Proxmox virtual machine administration
- Debian Linux configuration and troubleshooting
- Docker and Docker Compose deployment
- Application/database service architecture
- LAN addressing and service connectivity
- Tailscale-based private remote access
- Mobile client integration and end-to-end testing
- Storage planning, backup design, and recovery planning

This is an evolving home-lab project. The repository documents what has actually been deployed and tested, while clearly identifying future work that has not yet been completed.
