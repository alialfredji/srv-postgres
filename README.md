# srv-postgres

Docker Compose setup to run Postgres on a remote Ubuntu server, with its data on a separate disk.

- For anyone running their own Postgres on a cloud VM (written for AWS EC2 with an EBS volume).
- Uses Docker Compose, Make and [humble-cli](https://github.com/marcopeg/humble-cli) (a Docker Compose wrapper).
- Runs the `fetchq/fetchq:10.4-1.3.0` image (Postgres 10.4 with the FetchQ extension).
- Includes backup, import and restore scripts in `scripts/`.

Status: old (2019), not maintained. Versions and install steps are out of date.

Before you start:
- The server needs a static IP.
- Turn on termination protection for the EC2 instance.

## Quick start

1. Prepare the server: Docker, Docker Compose, humble-cli and Make. See [docs/server-setup.md](docs/server-setup.md).
2. Clone the repo:
   ```
   git clone https://github.com/alialfredji/srv-postgres.git
   cd srv-postgres
   ```
3. Create `.env.local` with your passwords (see the commented lines in `.env`).
4. Check if the data disk is initialized:
   ```
   make status
   ```
5. Get more info about the disk. Check that `DISK_PATH` in `scripts/utils.sh` is right, and change it if not:
   ```
   make info
   ```
6. Mount the disk to `/docker-data`:
   ```
   make mount-disk
   ```
7. Start Postgres:
   ```
   make run-pg
   ```

Important: set up automatic snapshots or a backup container so you don't lose data.

## Usage

- `make run-pg`: (re)create the Postgres container and follow the logs.
- `make stop-pg`: stop and remove the Postgres container.
- `make status`, `make info`: show disk info.
- `make mount-disk`, `make unmount-disk`: mount or unmount the data disk.
- `make resize-disk`: grow the filesystem after resizing the volume.

### Restore a backup

1. Copy the backup file to the server (for example with Cyberduck or scp).
2. Move the file into `/docker-data/backup`.
3. Run `humble pg-restore {file-name-no-sql}`.
4. Run `humble up -d` to restart the backups.

### Resize the EBS volume

1. In your cloud console, edit the volume to the new size.
2. When disk initialization is done, log in to the server and run:
   ```
   make info
   make resize-disk
   ```

## Docs

- [docs/server-setup.md](docs/server-setup.md): install Docker and the other tools on Ubuntu.
