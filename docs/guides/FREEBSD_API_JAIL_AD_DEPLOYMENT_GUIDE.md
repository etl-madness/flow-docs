# Running `go-flowAPI` in a FreeBSD Jails Environment with Kerberos (`kinit SVC_FLOW_API@EXAMPLE.COM`)

**NOTE:** Limited testing of this procedure has been performed. Use at your own risk and verify each step in a controlled environment before deploying to production.

This guide adapts the bare-metal FreeBSD deployment of **`go-flowAPI`** for a **FreeBSD Jail** (tested on FreeBSD 15.x), covering jail network isolation, DNS/time synchronization, MIT Kerberos + OpenLDAP GSSAPI setup, and running `go_flow_api` as a background `rc.d` service.

**Placeholders to replace:**
- `EXAMPLE` / `EXAMPLE.COM` — Your Active Directory NetBIOS domain and Kerberos realm.
- `SVC_FLOW_API` — Your Active Directory service account.
- `DC1.EXAMPLE.com` — Your Active Directory Domain Controller hostname.
- `DB.EXAMPLE.COM` / `EXAMPLEDB` — Your SQL Server host and database name.
- `flowapi` / `10.10.10.50` — Your jail name and IPv4 address.

---

## 1. Host Prerequisites & Jail Configuration

Running Kerberos inside a FreeBSD jail has three strict requirements that differ from a bare-metal host:

1. **Clock Synchronization (Host-Managed):** Jails cannot set the system clock (`adjtime`/`settimeofday` are blocked in jails). Kerberos will fail with `Clock skew too great` if the host clock drifts more than 5 minutes from `DC1.EXAMPLE.com`. Ensure `ntpd` is enabled on the **FreeBSD host**:
   ```sh
   # On the FreeBSD HOST:
   sudo sysrc ntpd_enable="YES"
   sudo sysrc ntpd_sync_on_start="YES"
   sudo service ntpd start
   ```
2. **Outbound Network Access to AD & SQL Server:** The jail must be able to reach:
   - `DC1.EXAMPLE.com` on **UDP/TCP `88`** (Kerberos), **TCP/UDP `389`** (LDAP), and **TCP/UDP `53`** (DNS, if using AD DNS).
   - `DB.EXAMPLE.COM` on **TCP `1433`** (SQL Server).
   - Inbound **TCP `5180`** (or reverse-proxy port) if FlowUI or external clients connect to `go-flowAPI`.
3. **DNS Resolution Inside the Jail:** Kerberos relies on forward/reverse DNS and SRV records (`dns_lookup_kdc = true`). Ensure `/etc/resolv.conf` inside the jail points to your AD DNS server (or an internal resolver that forwards `EXAMPLE.COM`).

### Example `/etc/jail.conf.d/flowapi.conf` (Standard Alias IP Jail)

```ini
flowapi {
    host.hostname = "flowapi.EXAMPLE.com";
    path = "/usr/local/jails/flowapi";

    # Network (adjust interface and IP to match your host)
    interface = "vtnet0";
    ip4.addr = "10.10.10.50/24";

    # Required if running PowerShell (pwsh) or .NET workloads inside the jail:
    allow.mlock;
    mount.devfs;
    mount.fdescfs;
    exec.clean;
    exec.start = "/bin/sh /etc/rc";
    exec.stop = "/bin/sh /etc/rc.shutdown";
}
```

> **Tip for `pwsh` / .NET inside a Jail:** If your `go-flowAPI` pipelines execute PowerShell (`pwsh`) or `dotnet` `<script>` nodes, include `allow.mlock;` and `mount.fdescfs;` in your jail configuration; otherwise `.NET` runtime initialization can fail with memory-locking or `/dev/fd` errors.

Start the jail and enter it:

```sh
# On the FreeBSD HOST:
sudo service jail start flowapi
sudo jexec flowapi /bin/sh
```

---

## 2. Install Packages Inside the Jail

Inside the jail, install MIT Kerberos (`krb5`), OpenLDAP SASL/GSSAPI (`openldap26-client`, `cyrus-sasl-gssapi`), and `ca_root_nss`:

```sh
# Inside the jail:
pkg install -y krb5 openldap26-client cyrus-sasl-gssapi ca_root_nss
```

> **Why MIT `krb5` instead of base `/usr/bin/kinit`?** FreeBSD includes Heimdal Kerberos in `/usr/bin/kinit`, whereas `go-flow-api-krb5-refresh.sh` and `ldapsearch -Y GSSAPI` expect MIT Kerberos tools at `/usr/local/bin/kinit` and `/usr/local/bin/klist`. Always invoke `/usr/local/bin/kinit` or place `/usr/local/bin` before `/usr/bin` in `PATH`.

---

## 3. Configure DNS & `/etc/krb5.conf` Inside the Jail

1. **Verify `/etc/resolv.conf` inside the jail:**
   ```ini
   search EXAMPLE.com
   nameserver 10.10.10.10
   ```
   *(Replace `10.10.10.10` with your Active Directory DNS server IP).*

2. **Create `/etc/krb5.conf` inside the jail:**
   ```ini
   [libdefaults]
       default_realm = EXAMPLE.COM
       dns_lookup_realm = false
       dns_lookup_kdc = true
       ticket_lifetime = 24h
       renew_lifetime = 7d
       forwardable = true
       rdns = false

   [realms]
       EXAMPLE.COM = {
           kdc = DC1.EXAMPLE.com
           admin_server = DC1.EXAMPLE.com
           default_domain = EXAMPLE.com
       }
       EXAMPLE = {
           kdc = DC1.EXAMPLE.com
           admin_server = DC1.EXAMPLE.com
       }

   [domain_realm]
       .EXAMPLE.com = EXAMPLE.COM
       EXAMPLE.com = EXAMPLE.COM
       dc1 = EXAMPLE.COM
       dc1.EXAMPLE.com = EXAMPLE.COM
       DB = EXAMPLE.COM
       DB.EXAMPLE.com = EXAMPLE.COM
       DB.EXAMPLE.COM = EXAMPLE.COM
   ```
   *(Note: Setting `rdns = false` is especially important in jails using NAT or private alias IPs so Kerberos does not fail on mismatched reverse PTR lookups).*

---

## 4. Install `go-flowAPI` & Configure `go-flow-api.env`

1. **Install the FreeBSD package inside the jail** (either copy the `.pkg` into `/usr/local/jails/flowapi/tmp/` from the host or install from your internal pkg repo):
   ```sh
   pkg add /tmp/go-flow-api-*-freebsd-amd64.pkg
   ```

2. **Edit `/usr/local/etc/go-flow-api/go-flow-api.env`:**
   ```dotenv
   FLOW_API_ADDR=":5180"
   FLOW_API_DSN="sqlserver://DB.EXAMPLE.COM:1433?database=EXAMPLEDB&integrated+security=true&authenticator=krb5&trustServerCertificate=true&app+name=goflow-api-connector"
   FLOW_API_DATA_DIR="/var/db/go-flow-api/jobs"

   PATH="/usr/local/bin:$PATH"

   AD_DOMAIN="EXAMPLE"
   AD_REALM="EXAMPLE.COM"
   AD_USER="SVC_FLOW_API"
   AD_DC_HOST="dc1.EXAMPLE.com"
   AD_LDAP_BASE_DN="DC=EXAMPLE,DC=com"

   KRB5_CONFIG="/etc/krb5.conf"
   KRB5CCNAME="/var/db/go-flow-api/krb5cc"
   FLOW_WINDOWS_USER="EXAMPLE\SVC_FLOW_API"
   FLOW_WINDOWS_GROUPS_FILE="/var/db/go-flow-api/ad-groups.txt"
   HOST_USERDOMAIN="EXAMPLE"
   HOST_USERNAME="SVC_FLOW_API"

   # Optional: shared secret & __AUTO_HOST__ allowlist when FlowUI runs outside this jail
   # FLOW_WINDOWS_PROXY_SECRET="<SHARED_PROXY_SECRET>"
   # FLOW_AUTO_HOST_ALLOWED_HOSTS="10.10.10.0/24,flowui.EXAMPLE.com"
   ```

   **Strict `go-flow-api.env` Rules (`config.go`):**
   - Keep `FLOW_API_DSN` on a **single line**.
   - Do **not** use shell expressions like `$(id -u)`—Go parses this file directly without `/bin/sh`.
   - Do **not** repeat keys—the first occurrence wins and duplicates are ignored.
   - **Omit `KRB5_KTNAME`** from `go-flow-api.env` so `go-mssqldb` uses the `KRB5CCNAME` ticket cache rather than preferring a keytab.

3. **Set ownership and permissions:**
   ```sh
   chown root:flowapi /usr/local/etc/go-flow-api/go-flow-api.env
   chmod 0640 /usr/local/etc/go-flow-api/go-flow-api.env
   ```

---

## 5. Provision Keytab & Ticket Cache Inside the Jail

1. **Generate the keytab** (inside the jail via MIT `ktutil`, or copy a pre-generated keytab from the host into `/usr/local/jails/flowapi/usr/local/etc/go-flow-api/flowapi.keytab`):
   ```sh
   /usr/local/bin/ktutil
   ```
   At the `ktutil:` prompt:
   ```text
   addent -password -p SVC_FLOW_API@EXAMPLE.COM -k 1 -f
   addent -password -p SVC_FLOW_API@EXAMPLE.COM -k 1 -e rc4-hmac
   wkt /usr/local/etc/go-flow-api/flowapi.keytab
   quit
   ```
   *(Using `-f` fetches the exact case-sensitive AES salt from `DC1.EXAMPLE.com`; the `rc4-hmac` entry acts as a fallback if AES256 is not enabled on the AD account).*

2. **Lock down the keytab permissions:**
   ```sh
   chown root:flowapi /usr/local/etc/go-flow-api/flowapi.keytab
   chmod 0640 /usr/local/etc/go-flow-api/flowapi.keytab
   ```

3. **Acquire the initial ticket cache and sync nested AD groups:**
   ```sh
   su -m flowapi -c 'PATH="/usr/local/bin:$PATH" \
     KRB5_KTNAME="/usr/local/etc/go-flow-api/flowapi.keytab" \
     GO_FLOW_API_ENV_FILE=/usr/local/etc/go-flow-api/go-flow-api.env \
     /opt/flow-api/share/services/kerberos/go-flow-api-krb5-refresh.sh --once'
   ```

---

## 6. Configure Cron Renewal & Start `go_flow_api` in the Jail

1. **Schedule automatic 4-hour ticket renewal** (jails run their own `cron` daemon and scan `/etc/cron.d` out of the box):
   ```sh
   mkdir -p /var/log/go-flow-api
   chown flowapi:flowapi /var/log/go-flow-api

   cat <<'EOF' > /etc/cron.d/go-flow-api-krb5
   PATH=/usr/local/bin:/usr/bin:/bin
   0 */4 * * * flowapi GO_FLOW_API_ENV_FILE=/usr/local/etc/go-flow-api/go-flow-api.env /opt/flow-api/share/services/kerberos/go-flow-api-krb5-refresh.sh --once >/var/log/go-flow-api/krb5-refresh.log 2>&1
   EOF

   chmod 0644 /etc/cron.d/go-flow-api-krb5
   ```

2. **Enable and start the `go_flow_api` service inside the jail:**
   ```sh
   sysrc go_flow_api_enable="YES"
   sysrc go_flow_api_env="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
   service go_flow_api start
   service go_flow_api status
   ```

---

## 7. Verification & Jail-Specific Troubleshooting

### Verify Inside the Jail
```sh
# 1. Confirm valid Kerberos TGT for the flowapi user
su -m flowapi -c 'KRB5CCNAME="FILE:/var/db/go-flow-api/krb5cc" /usr/local/bin/klist -f'

# 2. Confirm SQL Server SPN resolution from inside the jail
/usr/local/bin/kvno MSSQLSvc/DB.EXAMPLE.COM:1433

# 3. Verify API health and SQL Server authenticated identity (db_user: "EXAMPLE\\SVC_FLOW_API")
fetch -qo - http://127.0.0.1:5180/api/v1/health
```

### Common Jail-Specific Issues

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| **`Clock skew too great` on `kinit`** | The FreeBSD host clock drifted from `DC1.EXAMPLE.com`. | Enable and sync `ntpd` on the **host** (`service ntpd restart`); jails inherit the host clock automatically. |
| **`Cannot contact any KDC for realm`** | Jail firewall/NAT blocks UDP/TCP `88` or `/etc/resolv.conf` points to a public DNS server instead of AD DNS. | Point `/etc/resolv.conf` inside the jail to your AD DNS IP and allow outbound `88`, `389`, and `1433` in host `pf.conf`. |
| **`No credentials cache found` in `go-flowAPI`** | `KRB5CCNAME` is unset in `go-flow-api.env` or `KRB5_KTNAME` was left in `go-flow-api.env`. | Ensure `KRB5CCNAME="/var/db/go-flow-api/krb5cc"` is set and `KRB5_KTNAME` is omitted from `go-flow-api.env`. |
| **`pwsh` or `dotnet` crashes inside jail** | Missing `mlock` or `fdescfs` permissions in jail config. | Add `allow.mlock;` and `mount.fdescfs;` to `/etc/jail.conf.d/flowapi.conf` and restart the jail. |
| **Other jails/host cannot reach `:5180`** | `FLOW_API_ADDR` bound only to loopback or host `pf` blocks jail IP. | Keep `FLOW_API_ADDR=":5180"` (all interfaces) and allow TCP `5180` to `10.10.10.50` in host `pf.conf`. |