# Greenbone OpenVAS Lab

I deployed Greenbone Community Edition on an Ubuntu VM in VirtualBox using Docker Compose. This repository documents the lab setup, feed startup troubleshooting, and an optional daily feed update schedule.

## Start the lab

With Docker Engine and the Docker Compose plugin installed, run these commands from the directory containing `compose.yaml`.

```bash
docker compose -f compose.yaml config -q &&
  docker compose -f compose.yaml up -d
docker compose -f compose.yaml ps -a
```

The initial feed import can take several hours. Open **Administration → Feed Status** in the Greenbone web interface to check whether the feeds have finished loading.

## Troubleshoot feed startup

On my VM, `scap-data` needed more time to copy its files, so I set its health-check `start_period` to `20m`. During startup, `vulnerability-tests` temporarily reported `unhealthy`. The deployment later started with the original `service_healthy` dependency, and I confirmed that the feeds were up to date in **Administration → Feed Status**.

Check the feed containers, their recent logs, and available disk space with these commands.

```bash
docker compose -f compose.yaml ps -a scap-data vulnerability-tests
docker compose -f compose.yaml logs --tail=60 scap-data vulnerability-tests
df -h /
```

## Optional daily feed updates

On the Ubuntu VM, run `sudo crontab -e` to edit root's crontab. Paste the following as **one line**. Replace `/home/lab` with the directory containing your `compose.yaml`.

```cron
30 3 * * * cd /home/lab && { /usr/bin/docker compose -f compose.yaml pull notus-data vulnerability-tests scap-data dfn-cert-data cert-bund-data report-formats data-objects && /usr/bin/docker compose -f compose.yaml up -d notus-data vulnerability-tests scap-data dfn-cert-data cert-bund-data report-formats data-objects; } >> /var/log/greenbone-feed-update.log 2>&1
```

The job runs daily at **03:30 in the VM's timezone** while the VM is on. It pulls the feed images and starts the feed containers. Greenbone imports the new feed data in the background.

Check the cron log for download and startup results.

```bash
sudo tail -n 50 /var/log/greenbone-feed-update.log
```

Open **Administration → Feed Status** to confirm that the import has finished.

## Credits

- [Official Greenbone Compose example](https://github.com/greenbone/docs/blob/main/src/_static/compose.yaml)
- [Greenbone Community Containers workflows](https://greenbone.github.io/docs/latest/22.4/container/workflows.html)
