# Docker backups

This stack archives the Compose projects under `COMPOSE_ROOT` and the Docker
Engine's local named-volume data to the NAS. Archives are encrypted with age,
created nightly at 2:00 AM Toronto time, and pruned after 30 days.

## Setup

1. Mount the NAS share on the Docker host and create its backup directory.
   While the share is mounted, create a marker file in that directory:

   ```sh
   touch /mnt/nas/docker-backups/.nas-mounted
   ```

   Compose requires this file to exist before starting, preventing an
   accidental start against an empty local mountpoint.
2. Copy `.env.example` to `.env` and set:
   - `COMPOSE_ROOT` to the directory containing the deployed Compose projects.
   - `DOCKER_VOLUMES_PATH` to `<DockerRootDir>/volumes`. Check the root with
     `docker info --format '{{.DockerRootDir}}'`; the default assumes
     `/var/lib/docker`.
   - `NAS_BACKUP_PATH` to the mounted NAS backup directory.
3. Install `age` on a trusted machine and run `age-keygen`. Keep the private
   key somewhere separate from both the Docker host and NAS. Put only the
   generated `age1...` recipient (public key) in `AGE_PUBLIC_KEY`.
4. Add the `docker-volume-backup.stop-during-backup=true` label to every
   service whose files or volumes are included and may be written while
   running. Several included stateful services already have this label; check
   any additional or local Compose projects. Recreate affected containers with
   `docker compose up -d` so Docker applies the labels. The backup container
   uses the Docker socket to stop and restart labeled containers for a
   consistent archive; expect brief service downtime during each scheduled run.
5. Validate and start the stack:

   ```sh
   docker compose config
   docker compose up -d
   ```

The first scheduled run is at 2:00 AM. To run a backup immediately, use
`docker exec docker-volume-backup backup`. Check its logs after the run:

```sh
docker logs docker-volume-backup
```

## Restore

Install `age` and decrypt an archive with the private key, then restore the
needed project files and volume contents while the corresponding services are
stopped. Recreate named volumes and copy each archived volume's `_data`
contents into the matching volume before starting the Compose projects. Keep
the archive and private key separate, and periodically test a restore.

This backs up all local Docker named volumes under `DOCKER_VOLUMES_PATH`, not
only volumes created by this repository. It does not include remote/plugin
volumes or data stored outside `COMPOSE_ROOT` and the Docker volume directory.
