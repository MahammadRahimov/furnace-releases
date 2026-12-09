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

**A SOAR call can get no answer, or an error such as 502, for a few seconds during an update.** While a server restarts or the shared IP
moves, a call can end without an answer (a timeout or a refused connection). Such a call is **not saved**: send it
again. A call that got a success answer (`200` or `201`) is saved and reaches the other server. Sending the same
block twice is harmless.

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
- If an update was cut off (a power-off or a reboot while the package was installed), the next
  `sudo furnace upgrade` sees it and finishes it first, instead of saying "up to date".
- When the API stops (an update that restarts it, `systemctl stop`, a reboot), the leader first sends its last
  changes to the follower: nothing is lost.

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

**First, on both hosts: only one keepalived may run Furnace's shared IP.** Check before every update:

```bash
grep '^FURNACE_KEEPALIVED' ~/furnace/.env     # no line or "builtin": the container runs its own keepalived
systemctl is-active keepalived                # "active": the host runs its own keepalived too
sudo grep -nE 'vrrp_instance|virtual_router_id|SHARED_IP' /etc/keepalived/keepalived.conf   # SHARED_IP: yours
```

It is **wrong** when the container runs its own keepalived (no `FURNACE_KEEPALIVED` line, or `builtin`) **and** the
host's `keepalived.conf` has the Furnace block: `vrrp_instance FURNACE`, Furnace's router ID
(`FURNACE_VRRP_ROUTER_ID`, 51 when it is not set) or the shared IP. Then two keepalived run the same shared IP on
that host, and when the leader container stops, the host's keepalived keeps the shared IP or takes it back: the
other host never takes over. Fix it first, on both hosts, in one of two ways:

- Keep the host's keepalived for Furnace: `FURNACE_KEEPALIVED=external` in `.env`, then `sudo docker compose up -d`.
- Or keep the container's keepalived: remove the Furnace block from the host's `keepalived.conf`, then
  `sudo systemctl restart keepalived` (or stop it, if it runs nothing else).

A host keepalived that runs only other services, with another router ID **and** other IPs, is fine. Newer Furnace
versions (after 0.12.0) find this by themselves: `furnace status` and the web page show a keepalived warning. They
find it only when the second keepalived sends: one that waits quietly as the standby sends nothing, and shows up
only when it takes the shared IP (for example at a failover). So do this check anyway, on both hosts.

**On the follower host:**

```bash
cd ~/furnace
new=$(sed 's/^FURNACE_VERSION=.*/FURNACE_VERSION=VERSION/' .env) && printf '%s\n' "$new" > .env   # VERSION: for example 0.12.1
grep FURNACE_VERSION .env                                             # must show FURNACE_VERSION=VERSION
sudo docker compose pull && sudo docker compose up -d
sudo docker exec furnace furnace status                               # the new version, Role: follower
```

The first line changes `FURNACE_VERSION` in `.env`. It is not `sed -i` on purpose: `sed -i` makes a new file in the
folder and fails with "Operation not permitted" when the folder is locked (for example with `chattr +i`).

**The `grep` line must show the new version.** If it shows nothing, `.env` has no `FURNACE_VERSION` line (0.9 and
0.10 do not have one): the first line then changed nothing **and gave no error**, and the next line would start the
old version again. Stop there and follow section 7 instead.

Wait until the follower shows the new version and no errors. **Then on the leader host:** the same commands.

What happens:

- The image comes from `ghcr.io/mahammadrahimov/furnace` (public, no login).
- Before the new version starts, the container copies the database to `~/furnace/data/version-backups/` (the newest 5).
- When the leader container stops, it first sends its last changes to the follower. Nothing is lost.
- **Who is the leader afterwards depends on where keepalived runs:**
  - **keepalived in the container** (the default, no `FURNACE_KEEPALIVED` line): the other host takes the shared IP
    as soon as the leader container stops, and the firewalls and the SOAR keep working through it. **The roles
    swap, and that is normal:** the updated host comes back as the follower. The shared IP does not move back by
    itself.
  - **keepalived on the host** (`FURNACE_KEEPALIVED=external`): the host's keepalived gives the shared IP away only
    after its health check fails for about 15 seconds. An update is usually back sooner (the new image is pulled
    before the container stops), so **the roles stay as they were**, and the shared IP does not answer for a few
    seconds while the container starts again. The firewalls get the lists at their next download; a SOAR call in
    those seconds fails and should be sent again.
- Your data and secrets stay in `~/furnace/config` and `~/furnace/data`.

**A host without internet:** download `furnace-image-VERSION.tar.gz` from the releases page on another computer,
copy it to the host, then:

```bash
sudo docker load -i furnace-image-VERSION.tar.gz
cd ~/furnace
new=$(sed 's/^FURNACE_VERSION=.*/FURNACE_VERSION=VERSION/' .env) && printf '%s\n' "$new" > .env
grep FURNACE_VERSION .env              # must show FURNACE_VERSION=VERSION (nothing: see section 7)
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
- One server is `leader`, the other `follower`.
- The copies work. On the leader: `Replication: ok ...` (packages: with the time of the last copy). On the
  follower: `Replication: last copy received from the leader N s ago`, under 60 seconds (a copy comes every 20
  seconds; older than 60 seconds shows a warning). (Versions up to 0.12.0 show no time on the follower: check the
  leader's line there.)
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
new=$(sed 's/^FURNACE_VERSION=.*/FURNACE_VERSION=OLD_VERSION/' .env) && printf '%s\n' "$new" > .env
grep FURNACE_VERSION .env              # must show FURNACE_VERSION=OLD_VERSION
sudo docker compose up -d
```

The database is kept. New versions only add tables and columns, so the older version reads it as before. The copy
from before the update is in `/var/lib/furnace-upgrade/` (packages) or `~/furnace/data/version-backups/` (Docker).

### Putting the database copy back

Only if the data itself is wrong (going back to the old version keeps the data as it is). Everything changed after
the copy was made is lost: blocks, whitelist changes, logins and tokens. Both servers end with the copy's data.

1. **Stop Furnace on both servers**, the follower first:

   ```bash
   sudo systemctl stop keepalived furnace-replicate.timer furnace-api      # packages
   cd ~/furnace && sudo docker compose stop                                 # Docker
   ```

2. **On one server** (the one that was the leader), put the copy in place of the database. The copies are named
   with the date and time; take the one from before the update.

   Packages:

   ```bash
   sudo ls -l /var/lib/furnace-upgrade/
   cd /var/lib/furnace
   sudo cp /var/lib/furnace-upgrade/COPY.db furnace.db.restore
   sudo chown --reference=furnace.db furnace.db.restore
   sudo chmod --reference=furnace.db furnace.db.restore
   sudo rm -f furnace.db-wal furnace.db-shm
   sudo mv furnace.db.restore furnace.db
   sudo furnace rebuild
   ```

   Docker:

   ```bash
   cd ~/furnace/data
   sudo ls -l version-backups/
   sudo cp version-backups/COPY.db furnace.db.restore
   sudo chown --reference=furnace.db furnace.db.restore
   sudo chmod --reference=furnace.db furnace.db.restore
   sudo rm -f furnace.db-wal furnace.db-shm
   sudo mv furnace.db.restore furnace.db
   ```

   Remove `furnace.db-wal` and `furnace.db-shm`: they belong to the old database and must not be applied to the copy.

3. **Start this server first** and wait until `Role:` says `leader`:

   ```bash
   sudo systemctl start furnace-api keepalived furnace-replicate.timer      # packages
   sudo furnace status
   cd ~/furnace && sudo docker compose start                                # Docker
   sudo docker exec furnace furnace status
   ```

4. **Then start the other server** (the same start command). Within 20 seconds it gets a copy of the restored data
   from the leader. Do not start it first: the server that starts first becomes the leader, and its data is copied
   to the other one.

5. Check both servers as in section 5. The firewalls download the restored lists at their next refresh.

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
