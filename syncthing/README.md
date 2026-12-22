# Syncthing

Syncthing continuously synchronizes files directly between your devices. This
stack uses the official Syncthing image and host networking so local device
discovery can work correctly on the Linux Docker host.

## Start

```sh
docker compose up -d
```

The Web GUI listens on the Docker host's loopback address only:
`http://127.0.0.1:8384`. From another computer, open an SSH tunnel first:

```sh
ssh -L 8384:127.0.0.1:8384 user@docker-host
```

Then open `http://127.0.0.1:8384` on that computer. Set a GUI username and
password in **Actions > Settings > GUI** before enabling LAN access to the GUI.
To enable LAN access, change **GUI Listen Address** to `0.0.0.0:8384` in the
Syncthing GUI and restrict TCP port `8384` to your trusted LAN in the host
firewall. The Web GUI is not routed through Traefik.

## Pair devices and sync a folder

1. Install Syncthing on a phone or computer using its official client/app.
2. In the server GUI, choose **Add Remote Device** and enter the device ID
   shown in its Syncthing app (or accept its incoming device request).
3. Share a folder with the paired device. The default data directory inside the
   container is `/var/syncthing`, persisted under this project's `data`
   directory. You can create a folder there and choose **Send Only**,
   **Receive Only**, or **Send & Receive** according to your needs.
4. Accept the folder on the other device and choose a local folder path there.

For same-LAN discovery and device sync, allow TCP and UDP port `22000` and UDP
port `21027` through the host firewall. Do not port-forward these ports from
the internet unless you specifically want direct public connectivity. Syncthing
can also connect over its relay network when direct connections are unavailable.

## Data and backups

All Syncthing configuration and synchronized files are stored in `./data`.
The repository's backup setup includes this project directory and stops
Syncthing briefly while creating a consistent backup. Keep enough space on the
host and NAS for the files you choose to synchronize.


## find your ip 
```bash
docker network inspect proxy -f '{{(index .IPAM.Config 0).Gateway}}'
echo "GUI_IP=172.18.0.1" > .env   # use the IP returned above
```
