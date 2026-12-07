# Updating Furnace

This guide updates a running Furnace pair (two servers or two Docker hosts) to a new version, without losing data
and without the firewalls noticing. It is complete by itself: follow it from top to bottom.

It is for Furnace **0.11.0 and newer**. Coming from 0.9 or 0.10: see the end of this guide first.

## 1. Before you start

**The order: the follower first, then the leader.**

- The **leader** owns the shared IP. The firewalls download the lists from it and your SOAR sends its changes to it.
- The **follower** only receives copies from the leader.

While you update the follower, the leader keeps serving the firewalls and the SOAR as usual. If something goes wrong
on the follower, the leader still runs the old, working version. Furnace enforces this: on the leader,
`furnace upgrade` stops with a message until the follower has the new version.

The roles can swap after a failover. **Check them every time** instead of assuming that server 1 is the leader:

```bash
sudo furnace status                     # packages
sudo docker exec furnace furnace status      # Docker
```

The line `Role:` says `leader` or `follower`.

**Make your own copy of the database on both servers** (Furnace also makes one by itself before every update):

```bash
sudo furnace backup                     # packages: /var/lib/furnace/backups/
sudo docker exec furnace furnace backup      # Docker: ~/furnace/data/backups/
```

**Read the release notes** of the new version on the releases page:
https://github.com/MahammadRahimov/furnace-releases/releases

## 2. Packages (.deb / .rpm)

### Once: the Furnace package repository

If `sudo furnace upgrade --check` says that the repository is missing, add it once on **both** servers:

```bash
sudo furnace repo add
```

It adds the signed Furnace repository and its key. It never installs anything by itself.

### The update

**On the follower:**

```bash
sudo furnace upgrade --check     # shows the new version; changes nothing
sudo furnace upgrade             # asks once, then updates
sudo furnace status              # the new version, Role: follower, no errors
```

**Then on the leader:** the same three commands.

What `furnace upgrade` does:

- It copies the database first, to `/var/lib/furnace-upgrade/` (the newest 5 copies are kept).
- Only the `furnace` package changes. Your data, tokens, firewall logins and the certificate are kept.
- The API is reloaded without downtime. The shared IP does not move during the update.
- At the end it checks that the API answers with the new version, then shows `furnace status`.
- `--yes` skips the question (for scripts).

### A server without internet

Download the package of the new version from the releases page on another computer, copy it to the server, then:

```bash
sudo furnace upgrade --file furnace_VERSION_all.deb          # Ubuntu, Debian
sudo furnace upgrade --file furnace-VERSION-1.noarch.rpm     # AlmaLinux, Rocky, Oracle, RHEL, Fedora, Amazon
```

Follower first, then the leader, as above.

### If the setup step reports a problem

The new package stays installed. Fix what the message says, then run `sudo furnace setup --upgrade`. The details are
in `/var/log/furnace-setup.log`.

## 3. Docker

Both ways of running Furnace in Docker (keepalived in the container, or keepalived on the host) update the same way.
The file `.env` in the Furnace folder (for example `~/furnace`) has the line `FURNACE_VERSION`.

**On the follower host:**

```bash
cd ~/furnace
sed -i 's/^FURNACE_VERSION=.*/FURNACE_VERSION=VERSION/' .env     # VERSION: the new version, for example 0.12.0
sudo docker compose pull && sudo docker compose up -d
sudo docker exec furnace furnace status                               # the new version, Role: follower
```

Wait until the follower shows the new version and no errors. **Then on the leader host:** the same commands.

What happens:

- The image comes from `ghcr.io/mahammadrahimov/furnace` (public, no login).
- Before the new version starts, the container copies the database to `~/furnace/data/version-backups/` (the newest 5).
- When the leader container stops, it first sends its last changes to the follower, then hands over the shared IP.
  Nothing is lost. The firewalls and the SOAR keep working through the shared IP during the switch.
- **The roles swap, and that is normal.** After the leader host's update, the other host owns the shared IP and is
  the leader; the updated host comes back as the follower. The shared IP does not move back by itself.
- Your data and secrets stay in `~/furnace/config` and `~/furnace/data`.

**A host without internet:** download `furnace-image-VERSION.tar.gz` from the releases page on another computer,
copy it to the host, then:

```bash
sudo docker load -i furnace-image-VERSION.tar.gz
cd ~/furnace
sed -i 's/^FURNACE_VERSION=.*/FURNACE_VERSION=VERSION/' .env
sudo docker compose up -d
```

<!-- 0.12 web interface: begin -->
## 4. From 0.12.0 on: the web interface

Version 0.12.0 adds a web page at `https://SHARED_IP/ui/`. **It stays off after the update**, so nothing changes
for anyone until you turn it on. To turn it on, on the **leader** only:

```bash
sudo furnace web enable                    # packages
sudo docker exec furnace furnace web enable     # Docker
```

It makes the user `admin` and shows a temporary password **once**. Open `https://SHARED_IP/ui/`, sign in, and
choose your own password. The follower gets the switch and the users by itself within 20 seconds.
To turn it off again: `furnace web disable` (the web users are kept).
<!-- 0.12 web interface: end -->

## 5. After the update: check

On **both** servers:

```bash
sudo furnace status                     # Docker: sudo docker exec furnace furnace status
```

- Both servers show the **new version**.
- One server is `leader`, the other `follower`, and the follower's last copy is recent (seconds, not minutes).
- No errors and no warnings.

On the **firewall**: each External Dynamic List still downloads. In Palo Alto: **Objects › External Dynamic
Lists**, open the list, **Test Source URL**. The list addresses and the firewall logins do not change in an update.

From your **SOAR**: block and unblock a test entry, or wait for its next change and see it in
`sudo furnace status` (Docker: `sudo docker exec furnace furnace status`).

## 6. Going back to the version before

If something is wrong after the update, go back **on both servers**, the follower first as always (the data
stays as it is):

```bash
sudo furnace upgrade --rollback                       # packages: takes the old version from the repository
sudo furnace upgrade --rollback --file OLD_PACKAGE    # packages, without internet
```

Docker: put the old version back in `.env` and start it again (a copy of the database is made first, as in every
update):

```bash
cd ~/furnace
sed -i 's/^FURNACE_VERSION=.*/FURNACE_VERSION=OLD_VERSION/' .env
sudo docker compose up -d
```

The database is kept. New versions only add tables and columns, so the older version reads it as before. The copy
from before the update is in `/var/lib/furnace-upgrade/` (packages) or `~/furnace/data/version-backups/` (Docker).

## 7. Coming from 0.9 or 0.10

0.9 and 0.10 do not have `furnace upgrade`. The update to 0.11.0 is the last one by hand; after it, use this guide.
First the server or host **without** the shared IP (the follower), then the other one.

**Packages:**

```bash
# Ubuntu, Debian:
curl -fLO https://github.com/MahammadRahimov/furnace-releases/releases/download/v0.11.0/furnace_0.11.0_all.deb
sudo apt install ./furnace_0.11.0_all.deb
# AlmaLinux, Rocky, Oracle, RHEL, Fedora, Amazon:
curl -fLO https://github.com/MahammadRahimov/furnace-releases/releases/download/v0.11.0/furnace-0.11.0-1.noarch.rpm
sudo dnf install ./furnace-0.11.0-1.noarch.rpm
# then, on both:
sudo furnace repo add
```

**Docker:**

```bash
cd ~/furnace
cp docker-compose.yml docker-compose.yml.0.10
curl -fLO https://github.com/MahammadRahimov/furnace-releases/releases/download/v0.11.0/docker-compose.yml
echo FURNACE_VERSION=0.11.0 >> .env
sudo docker compose pull && sudo docker compose up -d
```

Two things only for this step, because 0.9 and 0.10 do not have them yet:

- **Before you update the server WITH the shared IP**, pause the changes from your SOAR for a minute (or wait
  30 seconds after the last change). 0.9 and 0.10 do not send their last changes before they stop.
- **Going back to 0.10 makes no copy by itself.** Make one first (`sudo docker exec furnace furnace backup`), then put
  `docker-compose.yml.0.10` back as `docker-compose.yml` and run `sudo docker compose up -d`.
