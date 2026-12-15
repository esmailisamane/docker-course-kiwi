# Episode 1 – Install Docker on Windows + your first container

Video (Persian narration): **Kiwi AI Persian** – Docker course, episode 1.
All commands follow the official Docker documentation (checked 2026-12-15).

## 1. Check your system

| What | Needed |
|---|---|
| Windows | Windows 10 22H2 (build 19045) or Windows 11 23H2 (build 22631) or newer |
| CPU | 64-bit with SLAT |
| RAM | 8 GB |
| WSL | version 2.1.5 or newer |
| Virtualization | enabled in BIOS/UEFI |

Windows Home is fine for Linux containers (everything in this course).

**Is virtualization on?** Task Manager → Performance → CPU → `Virtualization: Enabled`.

**Licence:** Docker Desktop is free for personal use, education, non-commercial open source and small businesses
(fewer than 250 employees **and** less than $10 million annual revenue). Larger companies need a paid subscription.

## 2. Install or update WSL

Open PowerShell **as administrator**:

```powershell
wsl --version      # shows the version? then update:
wsl --update
# nothing shown? install first, then update:
wsl --install
wsl --update
```

Restart Windows if you are asked to.

## 3. Install Docker Desktop

1. Download *Docker Desktop Installer.exe* from https://docs.docker.com/desktop/setup/install/windows-install/
2. Double-click it. Installation mode: **Per-user** (default, recommended, no admin rights needed).
3. Configuration: tick **Use WSL 2 instead of Hyper-V**.
4. Finish the wizard → **Close**.
5. Docker Desktop does **not** start by itself: open it from the Start menu.
6. Accept the Docker Subscription Service Agreement. Signing in is optional.
7. Wait until the engine status at the bottom shows that the engine is running.

Command-line alternative (in the download folder):

```powershell
Start-Process 'Docker Desktop Installer.exe' -Wait -ArgumentList 'install', '--user', '--accept-license'
```

## 4. Test it

```powershell
docker --version          # only the CLI version
docker version            # Client (CLI) + Server (Docker Engine)
docker run hello-world    # pulls the image from Docker Hub and runs it
```

If `docker version` shows an error in the **Server** part, Docker Desktop is not running yet.

What `hello-world` tells you:
1. The Docker client contacted the Docker daemon.
2. The daemon pulled the `hello-world` image from Docker Hub.
3. The daemon created a container from that image and ran it.
4. The daemon streamed the output back to your terminal.

## 5. A real Linux in a container

```powershell
docker run -it ubuntu bash
```

Inside the container:

```bash
cat /etc/os-release
exit
```

## 6. Clean up

```powershell
docker ps -a                 # all containers, also stopped ones
docker rm <name-or-id>       # remove one (names are shown in the NAMES column)
```

## Troubleshooting

**"Unexpected WSL error" with `HCS_E_HYPERV_NOT_INSTALLED`** – virtualization is not working.

1. Enable virtualization in BIOS/UEFI (Intel VT-x or AMD SVM, the name depends on your PC).
2. Windows Features: turn on **Virtual Machine Platform** and **Windows Subsystem for Linux**.
3. Still failing? In PowerShell as administrator:
   ```powershell
   bcdedit /set hypervisorlaunchtype auto
   ```
   Then restart Windows.

**Connecting from Iran:** Docker Hub may answer with `403 Forbidden` or refuse the connection because of US sanctions –
it is not a problem with your PC. Registry mirrors and other options are covered in episode 9.

## Mac and Linux (short)

- **Mac:** pick the installer for *Apple silicon* or *Intel chip*, open `Docker.dmg`, drag Docker to Applications, open it, Accept.
  https://docs.docker.com/desktop/setup/install/mac-install/
- **Ubuntu:** install Docker Engine from Docker's apt repository
  (https://docs.docker.com/engine/install/ubuntu/), test with `sudo docker run hello-world`.
  To run without `sudo`: `sudo usermod -aG docker $USER`, then log out and back in.
  ⚠️ The `docker` group grants root-level privileges to the user.

## Checklist

- [ ] WSL installed and updated
- [ ] Docker Desktop installed (Per-user, WSL 2)
- [ ] `docker version` shows Client **and** Server
- [ ] `docker run hello-world` prints "Hello from Docker!"
- [ ] `docker run -it ubuntu bash` → `cat /etc/os-release` → `exit`
- [ ] old containers removed with `docker rm`

## Sources

- https://docs.docker.com/desktop/setup/install/windows-install/
- https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/
- https://docs.docker.com/get-started/docker-overview/
- https://hub.docker.com/_/hello-world
- https://docs.docker.com/reference/cli/docker/version/
