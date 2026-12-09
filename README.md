# CameraBridge agent

Connect your cameras to StreamGuard from behind NAT or CGNAT, with no public IP, port forward or
VPN. The agent runs on a machine on the same local network as the cameras, pulls each camera's RTSP
stream locally, and sends it over one outbound TLS connection on port 443.

The source repository is private. This repository holds only the audited, secret-free,
cosign-signed agent binaries and installers published by its CI.

**You need:**

- A machine that stays on, on the same network as the cameras (not the NVR itself). Linux with
  systemd, or Windows 10/11 or Server. A laptop works if it never sleeps on mains power.
- Outbound internet on port 443, and the clock set automatically.
- Each camera's RTSP address, username and password.
- Your CameraBridge administrator, who creates the site's Entra application from the certificate
  you make on this machine and binds it to your site.

Setting up a site takes three steps: install, sign the box in, check.

---

## 1. Install

Both installers refuse to install unless the release signature verifies, so install cosign first.

**Linux** (amd64 or arm64):

```sh
curl -fsSL https://github.com/Digital-Dynamics-Corporation/CameraBridge-dist/releases/latest/download/install.sh | sudo sh
```

Get cosign from your package manager or https://docs.sigstore.dev/cosign/system_config/installation/.

**Windows** (amd64), in PowerShell **run as administrator**:

```powershell
winget install sigstore.cosign
```

Close that window, open a new PowerShell as administrator, then:

```powershell
irm https://github.com/Digital-Dynamics-Corporation/CameraBridge-dist/releases/latest/download/install.ps1 | iex
```

The installer prints `Verified OK` and the version. It installs the `camerabridge-agent` service but
does not start it; step 2 does that.

---

## 2. Sign the box in

The box signs in with its own Entra application. The private key is made on this machine and never
leaves it; only the certificate is sent.

1. Make the key and certificate (Linux; on Windows the same two files go under
   `C:\ProgramData\CameraBridge\entra\current`):

   ```sh
   sudo install -d -o camerabridge -g camerabridge -m 0700 /var/lib/camerabridge/entra /var/lib/camerabridge/entra/first
   sudo -u camerabridge openssl req -x509 -newkey rsa:3072 -nodes -days 365 \
     -subj "/CN=camerabridge-site" \
     -keyout /var/lib/camerabridge/entra/first/tls.key -out /var/lib/camerabridge/entra/first/tls.crt
   sudo -u camerabridge ln -sfn first /var/lib/camerabridge/entra/current
   ```

2. Send `tls.crt` (never `tls.key`) to your CameraBridge administrator. They create the site's
   application, bind it to your site and send back the settings for `/etc/camerabridge/agent.env`
   (Windows: `C:\ProgramData\CameraBridge\agent.env`), with each camera as
   `name=rtsp://username:password@address/path`.

3. Check the settings, then start the service:

   ```sh
   sudo camerabridge-agent entra-check -env /etc/camerabridge/agent.env -gateway https://camerabridge-relay-entra.ddycorp.com
   sudo systemctl enable --now camerabridge-agent
   ```

   On Windows: `& "C:\Program Files\CameraBridge\camerabridge-agent.exe" entra-check -env C:\ProgramData\CameraBridge\agent.env -gateway https://camerabridge-relay-entra.ddycorp.com`,
   then `Start-Service camerabridge-agent`.

`entra-check` prints `gateway token: ok`, `relay token: ok` and `gateway self-read: ok` and changes
nothing. Exit 78 names what to fix.

### Replacing the machine at an existing site

Do step 2 on the new machine. Your administrator binds the new certificate's application to the
same site; the old machine stops working the moment the new one is bound.

---

## 3. Check

**Linux:**

```sh
systemctl status camerabridge-agent
journalctl -u camerabridge-agent -f
```

**Windows:**

```powershell
Get-Service camerabridge-agent
Get-WinEvent -ProviderName camerabridge-agent -MaxEvents 30 | Format-List TimeCreated,Message
```

A healthy agent logs `login to server success` and, for each camera, `camera=<name> state=streaming`. If a
camera shows `auth-failed`, its password is wrong: the agent then waits 5 minutes between tries so
the camera does not lock the account.

If the site is revoked, or its settings are wrong, the service stops and stays stopped (exit 78)
instead of retrying. Temporary problems never stop it: if the identity provider, DNS, the network or
the relay is down, or this machine's clock is wrong, the agent keeps running and retries on its own,
logging each attempt as `failed (attempt N), retrying in ...`, and the site comes back by itself once
the problem clears. A crash restarts the service after 10 seconds, at most five times in ten minutes.

---

## Common problems

| You see | Do this |
|---|---|
| `... not installed; run install.sh first` (or `install.ps1`) | Run step 1, then step 2 again. |
| `CLOCK SKEW: this box's clock is ... the issuer's` | Turn on automatic time (`timedatectl set-ntp true` on Linux). The agent recovers by itself once the clock is right. |
| `retrying in ...` with `503`, `no such host` or `connection refused` | Entra, DNS or the network is down. Nothing to do on this machine; the agent recovers by itself. |
| `... is no longer read` | The settings file still has a retired setting; delete that line. |
| The service is stopped with exit code 78 | The site was revoked, its certificate is unknown to Entra, or its settings are wrong; the log line before the exit says which. |
| Windows SmartScreen warns about the exe | It is not Authenticode-signed yet; the installer verified the signature and checksum before clearing the warning. |

To check a settings file: `camerabridge-agent entra-check -h`.

---

## Update

Re-run the installer. It replaces the binary and restarts the service only if it was running. Pin
a version with `sh -s -- --version vX.Y.Z` on Linux, or `$env:CAMERABRIDGE_VERSION = "vX.Y.Z"` before
the `irm ... | iex` line on Windows.

```sh
camerabridge-agent version
```

---

## Verify (supply chain)

Every release ships `SHA256SUMS`, `SHA256SUMS.sig` and `SHA256SUMS.pem` (Sigstore keyless) and a
CycloneDX SBOM. The installers check these for you:

```sh
cosign verify-blob SHA256SUMS --signature SHA256SUMS.sig --certificate SHA256SUMS.pem \
  --certificate-identity-regexp '^https://github\.com/Digital-Dynamics-Corporation/StreamGuard/\.github/workflows/camerabridge-release\.yml@refs/tags/camerabridge-agent-v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
sha256sum -c SHA256SUMS --ignore-missing
```
