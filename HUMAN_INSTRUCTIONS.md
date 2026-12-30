# HUMAN_INSTRUCTIONS.md — Install Vetro on a Samsung TV, by hand

A step-by-step record of a real manual install, written so a person can do it
with a terminal and no AI assistant. It follows the same path as
[`app/docs/INSTALLATION.md`](app/docs/INSTALLATION.md) (way 3, "Manual"), but it
is written as one continuous checklist with the exact commands and the problems
that actually came up.

> Use only a TV you own or are allowed to manage. Rooting is experimental and a
> later Samsung firmware update can silently remove root. Everything Vetro
> changes on the TV is reversible from *Quick settings → General → Restore the
> TV*, but go slowly with the debloater afterwards.

---

## The worked example (substitute your own values)

This guide was written from an install with these values. Replace them with
yours wherever they appear.

| Thing | Value used here | Where it comes from |
| --- | --- | --- |
| TV model | `QA65Q60DAUXKE` (Q60D, 65") | `sdb devices` after connecting |
| TV Tizen version | `9.0` | `sdb capability` → `platform_version` |
| TV IP (`TV_IP`) | `192.168.100.67` | TV network settings / your router |
| Computer LAN IP (`PC_IP`) | `192.168.100.147` | `ipconfig getifaddr en0` (macOS) |
| Samsung cert profile | `CleanFrameQ60D` | Tizen Certificate Manager |
| Author cert | `~/SamsungCertificate/CleanFrameQ60D/author.p12` | Certificate Manager |
| Distributor cert | `~/SamsungCertificate/CleanFrameQ60D/distributor.p12` | Certificate Manager |
| Vetro version installed | `0.7.5` | `/status` → `app.version` |
| Dashboard port | `8099` (default) | built into the package |

Tool locations on this machine (yours may differ, and may not be on `PATH`):

```sh
SDB=~/tizen-studio/tools/sdb
TIZEN=~/tizen-studio/tools/ide/bin/tizen
```

---

## 0. Prerequisites (do these once)

- **A computer and the TV on the same trusted LAN.** Plain HTTP is used — never
  expose the TV to the internet.
- **Node.js and npm.** Check: `node -v` and `npm -v`.
- **Tizen Studio** with the **TV extension** and **Samsung Certificate
  Extension**. The last Tizen Studio release:
  <https://download.tizen.org/sdk/Installer/tizen-studio_6.1/> (the `web-ide_`
  installer for your platform). This provides `sdb` and the `tizen` CLI.
- **Your own Samsung certificate profile**, created in Certificate Manager and
  bound to your TV's DUID (TV: *Smart Hub Information → Unique Device ID*; menu
  names vary). This produces `author.p12` and `distributor.p12`. **Do not reuse
  anyone else's certificate.**
  - If Certificate Manager fails with `ArrayIndexOutOfBoundsException`, a DNS/ad
    filter may be blocking `svdca.samsungqbe.com`. Allow that domain and retry.
- **The Vetro source checked out.** This guide assumes it is at
  `~/Projects/vetro`.

Confirm the certificate profile exists and note its file paths:

```sh
cat ~/tizen-studio-data/profile/profiles.xml   # shows the active profile + .p12 paths
ls ~/SamsungCertificate/CleanFrameQ60D/        # author.p12, distributor.p12, ...
```

Find your computer's LAN IP (this is `PC_IP`):

```sh
ipconfig getifaddr en0 || ipconfig getifaddr en1   # macOS
# Linux: `ip -4 addr` and read the LAN interface
```

---

## 1. Put the TV into Developer Mode, pointed at your computer

On the TV, with the remote:

1. Open **Apps**.
2. Type **`12345`** on the remote. The Developer Mode panel opens.
3. Turn **Developer Mode** **On**.
4. Set **Host PC IP** to your **computer's** LAN IP (`PC_IP`, e.g.
   `192.168.100.147`). **Not** the TV's own IP.
5. **Restart the TV** — a full restart, not standby. (Hold the remote power
   button until it reboots, or unplug for 30 seconds.) Samsung's SDB daemon only
   reads Host PC IP at boot.

> Two addresses that are easy to confuse:
> - **`PC_IP`** (your computer) — used for Host PC IP *during installation*, and
>   for the SDB connection.
> - **`127.0.0.1`** — used for Host PC IP *after* installation (step 5), so the
>   TV can talk to its own SDB service and root itself.

---

## 2. Build and sign the root-integrated package

The app-only build cannot change anything on the TV. You need the build that
includes the **root integration**, produced by `rooting/build.cjs`.

Install the signing dependencies once (no secrets involved):

```sh
cd ~/Projects/vetro/rooting/on-boot-probe
npm ci
```

Build and sign. Supply your certificate **passwords by typing them** so they are
never stored in shell history or pasted anywhere:

```sh
cd ~/Projects/vetro/rooting

read -rs AUTHOR_PW; export AUTHOR_PW    # type the author password, press Enter
read -rs DIST_PW;  export DIST_PW       # type the distributor password, press Enter

AUTHOR_P12=~/SamsungCertificate/CleanFrameQ60D/author.p12 \
DIST_P12=~/SamsungCertificate/CleanFrameQ60D/distributor.p12 \
OUT=/tmp/vetro.wgt node build.cjs
```

Success ends with a `signed files:` list and `wrote /tmp/vetro.wgt (… bytes)`.
A healthy package is ~1 MB or more:

```sh
ls -la /tmp/vetro.wgt
```

**Port clash (optional).** Vetro listens on `8099`. If another app holds it
(tizen-youtube / TizenTube are common), build with a different port and remember
it for the dashboard URL and later steps:

```sh
VETRO_PORT=9000 OUT=/tmp/vetro.wgt node build.cjs   # then dashboard is http://TV_IP:9000/
```

When done, clear the passwords from the shell: `unset AUTHOR_PW DIST_PW`.

---

## 3. Connect to the TV and install

Connect over SDB (replace the IP):

```sh
SDB=~/tizen-studio/tools/sdb
"$SDB" connect 192.168.100.67:26101
"$SDB" devices
```

You should see the TV listed, e.g.
`192.168.100.67:26101   device   QA65Q60DAUXKE`.

**If `connect` fails but the TV is clearly online** (see Troubleshooting A
below), the usual fix is to restart the *local* SDB server and reconnect:

```sh
"$SDB" kill-server
"$SDB" start-server
"$SDB" connect 192.168.100.67:26101
```

Install the package with the **`tizen` CLI** — **not** `sdb install`, which can
silently do nothing on these TVs:

```sh
TIZEN=~/tizen-studio/tools/ide/bin/tizen
"$TIZEN" install -n /tmp/vetro.wgt -s 192.168.100.67:26101
```

It finishes with `Tizen application is successfully installed.`

Verify it is really registered on the TV:

```sh
"$SDB" shell 0 vd_applist | grep -i vetro
```

You should see `app_id = vetrotvapp.app` and `app_title = Vetro`.

---

## 4. Open Vetro once on the TV

On the TV: **Apps → Vetro**, open it once and leave it a moment. This is
required — it registers the background service to start at boot and lets the
root agent connect for the first time.

---

## 5. Point the TV at itself so it can root itself

Back on the TV: **Apps → `12345`** again.

1. Change **Host PC IP** from your computer's IP to **`127.0.0.1`**.
2. **Restart the TV** (full restart, not standby).

> While Host PC IP is `127.0.0.1`, your computer **cannot** reach the TV over
> SDB — that is expected and correct. To install a new build later, set Host PC
> IP back to your computer's IP, restart, install (steps 2–3), then return it to
> `127.0.0.1` and restart again.

After the restart, **wait up to ~90 seconds (sometimes more)** for the TV to
boot, start the service, and connect the root agent.

---

## 6. Verify root and open the dashboard

From the computer (SDB is not needed for this — it is plain HTTP over the LAN).
Replace the IP (and port if you changed it):

```sh
# Is the service up yet?
nc -z 192.168.100.67 8099 && echo "service port open"

# Full status:
curl -s http://192.168.100.67:8099/status
```

In the JSON, confirm:

- `"mode":"tv-integration"` — the root build is installed (not `app-only`).
- `"agent":{"connected":true, ... "uid":0, "gid":0, ...}` — **root agent
  connected as uid 0**. This is the success signal.
- `"rooting":{ ... "phase":"connected","failure":null}`.

Then open the dashboard in a browser or phone **on the same network**:

```
http://192.168.100.67:8099/
```

The launcher, Quick settings (debloater / privacy), Remapper and Vetro UI are
now available. On first access a browser may need to **pair once** with a
6-digit code shown on the TV — that is normal, not a failure.

---

## Troubleshooting (the problems that actually came up)

### A. `sdb connect` fails even though the TV is online

Symptoms: `error: failed to connect to remote target`, while the TV answers
ping and port `26101` is open.

Check, in order:

```sh
ping -c2 192.168.100.67                 # is the TV on the network?
nc -z 192.168.100.67 26101 && echo open # is the SDB daemon listening?
```

- **Daemon open but connect refused** → Host PC IP on the TV is not your
  computer, or the TV was not restarted after setting it. Redo step 1 (set Host
  PC IP = `PC_IP`, **restart the TV**).
- **Open, Host PC IP correct, still refused** → the *local* SDB server is stale.
  `sdb kill-server && sdb start-server`, then connect again. (This was the fix
  here.)
- **Port closed / no ping** → TV off, on a different network/VLAN, or the IP
  changed (DHCP). Re-check the TV's IP.

### B. The dashboard won't load in the browser

- Use **`http://`** (not https) and **include the port** `:8099`. Many mobile
  browsers silently switch to https or treat `IP:8099` as a search.
- The browsing device must be on the **same Wi-Fi/LAN** as the TV — not a guest
  SSID, not a VLAN with client isolation, and turn off any VPN.
- Confirm the server is actually up from the computer first:
  `curl -s http://TV_IP:8099/status`. If that returns JSON, the problem is the
  browser/network, not the TV.

### C. `/status` shows `"mode":"app-only"`

The package on the TV has no root integration. You installed the wrong build —
rebuild with `node build.cjs` (step 2), reinstall (steps 2–3).

### D. Service up but `"agent":{"connected":false}` after a restart

Normal for the first ~90 s after boot. Watch `rooting.phase` and
`rooting.failure` rather than treating 90 s as a deadline. If `failure` stays
non-null, download a report from **Diagnostics** in the dashboard. A failed
first attempt alone does not prove the firmware is incompatible. Also recheck
that Host PC IP is `127.0.0.1` (step 5).

### E. Tizen 9 note

This TV is Tizen 9.0, which uses the SDB (`sdb-archive`) root path. A few Tizen 9
sets have had service- or root-connection quirks; if the agent will not connect
after several cold boots, capture a diagnostic report before concluding the
model is unsupported.

---

## Uninstalling

1. **Restore the TV first:** dashboard → *Quick settings → General → Restore the
   TV* → *Review what will change* → *Restore everything*.
2. Optional: *Remove Vetro → Remove Vetro's saved data* (offered only once
   nothing is left to restore).
3. **Restart the TV.**
4. Remove the app: TV *Apps* → settings icon → Vetro → *Delete* (menu names
   vary).
5. If you enabled Developer Mode only for Vetro, turn it off (or set Host PC IP
   back) in the same `12345` panel.

See [`app/docs/INSTALLATION.md`](app/docs/INSTALLATION.md#uninstalling) for the
full notes.
