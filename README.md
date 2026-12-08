# Only your own devices get in: client certificates (mTLS) for Home Assistant Link

<!-- readme-only -->
**Easier to read on the website: [skarvall.github.io/ha-link-mtls-guide](https://skarvall.github.io/ha-link-mtls-guide/)** (with a macOS/Linux switch and copy buttons).
<!-- /readme-only -->

From Home Assistant 2026.12, you can require a certificate for remote access through Home Assistant Link (Nabu Casa).

- Only devices with a unique certificate get to see the login page.
- Everyone else, including the bots that scan the internet all day, is blocked.
- Built into Home Assistant: no VPN, Tailscale, Cloudflare Tunnel, or reverse proxy needed.
- You make the certificates on a Mac or Linux computer, then install them on your iPhone, iPad, Mac, or Linux computer.
- About 30 minutes, step by step.
- **Don't need remote access, don't use Home Assistant Link, or happy with VPN access only? Then you don't need this.**

> Tested with Home Assistant 2026.12, the Home Assistant app on iPhone, Mac, and Apple Watch, Safari, Chrome, and Firefox. Windows isn't covered here; Android only from readers' reports (step 5).

<!-- -->

> **Notice on AI assistance**  
> I set this up myself first, step by step, on my own Home Assistant and devices. Along the way I found a bug in the Home Assistant app, reported it, and it got fixed. Then I wrote this guide with help from AI (Claude). Spotted a mistake? Return the favor and [open an issue](https://github.com/skarvall/ha-link-mtls-guide/issues).

---

## Why do this?

Your Home Assistant Link address (the Nabu Casa URL used for remote access) isn't secret. It shows up in public certificate logs, and scanners watch those logs. Anyone who finds it can (and sometimes will) access your login page.

Your password (and hopefully two-factor authentication) keeps them out. However, bots will still knock, over and over, probe the page, and sometimes try to log in. Each failed login lands as a notification.

With client certificates (mTLS), only devices you've installed one of your unique certificates on get to see the login page. No certificate, no login page: nothing to probe, no failed-login notifications, and one more (important) layer of security.

You don't need any external service for this, no Cloudflare and no reverse proxy. You make the certificates yourself, and your own Home Assistant checks them. Home Assistant Link only passes the connection through:

<!-- diagram:why -->
<p align="center"><img src="diagrams/why.svg" alt="How the certificate check works: devices without a certificate are blocked, your device gets the login page, and the local address works as before" width="760"></p>
<!-- /diagram -->

> **At home:** `http://homeassistant.local` (your local address) works as before. No certificate is checked there, so even a device without one can always get in, given the correct login credentials.

---

## What you'll make

You'll be your own CA (certificate authority): the one who signs certificates. That gives you three kinds of files, and each goes to a different place:

| File | What it is | Where it goes |
| --- | --- | --- |
| `ca.key` | Your CA's secret key. It signs the device certificates. | Stays on the computer where you made it, protected with a passphrase. Keep a copy somewhere safe. |
| `ca.crt` | Your CA's public certificate | Home Assistant |
| `phone.p12`, `laptop.p12`, … | One per device: its certificate and key, protected with a strong password | On device. Keep its password somewhere safe. |

Think of a king's wax seal stamp. Only the king has the stamp (`ca.key`). Every letter he stamps with it (each device's `.p12`) carries his wax seal, and nobody can forge it without the stamp. The guard at the gate doesn't need the stamp, only a reference of the seal (`ca.crt`) to check each letter's wax seal against. Home Assistant is the guard with the reference seal.

<!-- diagram:ca-tree -->
<p align="center"><img src="diagrams/ca-tree.svg" alt="The wax seal stamp ca.key stamps each device's .p12; the reference seal ca.crt goes to Home Assistant" width="760"></p>
<!-- /diagram -->

<!-- diagram:story -->
<p align="center"><img src="diagrams/story.svg" alt="Home Assistant, the guard, lets in only a letter with the right seal; a wrong seal or no seal is blocked" width="760"></p>
<!-- /diagram -->

> **Remember**
>
> - At home you come in through the side door (your local address): there's no guard there, so no certificate is needed (you still log in as usual).
> - Keep `ca.key` safe. Anyone who has it can make certificates that Home Assistant accepts.

---

## Important: key type

> **Use RSA 8192 or P-384.**  
> In December 2026 the [NSA](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (and [others](https://words.filippo.io/nsa-advisory/), such as [Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)) advised moving away from smaller elliptic curves, including P-256, which this guide used before. Nothing is confirmed broken.
>
> For now, use **RSA 8192** (this guide's default) or **P-384**.
>
> Post-quantum certificates (ML-DSA) would be better. Home Assistant already supports them, but iPhone, iPad, and Mac don't yet. This guide will be updated when they do.
>
> The connection between each device and Home Assistant over Link is already post-quantum on iOS and macOS 26 or newer.

**What works with what** (tested December 2026: Home Assistant 2026.12, iOS 27.3, macOS 27.3 RC, watchOS 27.3 RC):

| Key type | iPhone | Mac | Apple Watch | Use it? |
| --- | --- | --- | --- | --- |
| ML-DSA (post-quantum) | Not supported | Not supported | Not supported | Not yet |
| RSA 10240 or larger | Won't import | – | – | No |
| P-521 | Won't connect | – | – | No |
| **RSA 8192** | Works | Works | Works | **Recommended** |
| P-384 | Works | – | – | Alternative |
| P-256 | Works | – | – | No |

*iPhone: Home Assistant app and Safari. Mac: Home Assistant app, Safari, Chrome, and Firefox. Home Assistant itself accepts all of these, including ML-DSA. – means not tested. Linux and Android: not tested with these key types.*

> **Does RSA 8192 cost battery?**  
> Not noticeably. An RSA 8192 signature takes about 35 milliseconds on a Mac, and a device only makes one when it opens a new connection. Over a week, the iPhone's battery screen showed the Home Assistant app at 3–5% a day, with no certificate, with P-256 and with RSA 8192 alike.

> **Set this up before December 2026, with P-256?**  
> It still works. To switch: make a new CA (step 1) and new certificates (step 2), replace `ca.crt` in Home Assistant (step 3), and import the new certificates (step 5). The old ones stop working as soon as the new `ca.crt` is in place, so do it at home, where no certificate is needed.

---

## 1. Make your CA (the wax seal stamp)

This guide uses RSA 8192 (see [Important: key type](#important-key-type)).

> **Create a passphrase before you start.**  
> Your CA's secret key (`ca.key`) is protected with a passphrase. Generate a strong one in your password manager and save it there right away. Name the entry something like "HA certificate – CA passphrase".

Install and check OpenSSL:

<!-- tabs -->

**macOS**

> **First, install Homebrew.**  
> Get it from [brew.sh](https://brew.sh) (one command in Terminal).  
> Then run the commands it shows under **"Next steps"**.

Check that Homebrew works:

```bash
brew --version
```

It should show a version number.

<details markdown="1">
<summary>It says "command not found"</summary>

Terminal doesn't know about Homebrew yet. Run these two lines, then try `brew --version` again:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

</details>

Install OpenSSL 3:

```bash
brew install openssl
```

Check which one Terminal uses:

```bash
openssl version
```

It should say **OpenSSL 3** or newer.

<details markdown="1">
<summary>It says "LibreSSL"</summary>

That's an older toolkit built into macOS, and this guide needs OpenSSL 3. Run this in the same window, then check again. It only lasts for that window, so run it again if you open a new one:

```bash
export PATH="$(brew --prefix openssl)/bin:$PATH"
```

</details>

**Linux**

Check that OpenSSL is installed:

```bash
openssl version
```

It should say **OpenSSL 3** or newer.

<details markdown="1">
<summary>It says "command not found"</summary>

Install it:

- Ubuntu, Debian: `sudo apt install openssl`
- Fedora: `sudo dnf install openssl`

</details>

<!-- /tabs -->

Make a folder in your home folder and create the CA there:

```bash
cd ~ && mkdir -p ha-certs && cd ha-certs

openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:8192 \
  -aes-256-cbc -out ca.key

openssl req -x509 -new -key ca.key -days 1825 \
  -subj "/CN=My Home Assistant CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out ca.crt
```

Making the key can take up to a minute, and Terminal may show nothing while it works. When asked, paste your CA passphrase: twice for the first command, once for the second.

What this did:

- Your wax seal stamp: the first command made the secret key `ca.key`, locked with your passphrase.

- The reference seal for the guard: the second command made the public certificate `ca.crt`, valid for 5 years.

Both files are now in the `ha-certs` folder in your home folder.

To see them:

<!-- tabs -->

**macOS**

```bash
open ~/ha-certs
```

This opens the folder in Finder.

**Linux**

```bash
xdg-open ~/ha-certs
```

This opens the folder in your file manager.

<!-- /tabs -->

<details>
<summary>Prefer P-384 instead of RSA 8192?</summary>

Use the same key type for the CA and all devices. In step 1, make `ca.key` with:

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 \
  -aes-256-cbc -out ca.key
```

In step 2, make each device key with:

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out "$NAME.key"
```

Everything else stays the same. Don't use P-521 or RSA larger than 8192: iPhone rejects them.

</details>

---

## 2. Make a certificate for each device (the wax-stamped letters)

Follow these steps for **each** device: phone, laptop, tablet, etc.

> **Create a password before you start.**  
> Each device's certificate file is protected with a unique password. Generate a strong one in your password manager and save it there right away. Name the entry something like "HA certificate – My Phone".

Name the device (change the two values for each device):

```bash
cd ~/ha-certs
NAME="phone"
LABEL="My Phone"
```

`NAME` becomes the file name, here `phone.p12`.  
`LABEL` is what you see when a browser asks which certificate to use.

Make the certificate in the same Terminal window (it uses `NAME` and `LABEL` from above):

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:8192 -out "$NAME.key"

openssl req -new -key "$NAME.key" -subj "/CN=$LABEL" -out "$NAME.csr"

openssl x509 -req -in "$NAME.csr" -CA ca.crt -CAkey ca.key -days 730 \
  -extfile <(printf "basicConstraints=CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=clientAuth") \
  -out "$NAME.crt"

openssl pkcs12 -export -in "$NAME.crt" -inkey "$NAME.key" -name "$LABEL" \
  -out "$NAME.p12"
```

The third command asks for your CA passphrase from step 1. The last command asks for the device's password twice. Each time, paste it from your password manager and press Enter. Passwords stay invisible while you paste, which is normal.

> **iPhone or iPad on iOS 17 or older, or a Mac on macOS 14 or older?**  
> Add `-certpbe PBE-SHA1-3DES -keypbe PBE-SHA1-3DES -macalg sha1` to the last command. Those versions only read that older format and otherwise report a wrong password even when it's right.

What this did:

- A wax-stamped letter: `phone.p12`, this device's certificate and key in one password-protected file, valid for 2 years. It's the only file the device needs.

For the next device, change `NAME` and `LABEL` (for example `"laptop"` and `"My Laptop"`) and run both blocks again.

<details>
<summary>What the options mean</summary>

- `-days 730`: valid for 2 years.
- `CA:FALSE`: this certificate can't sign other certificates.
- `digitalSignature`, `clientAuth`: it can only be used to log in, not as a website's certificate.
- `-name "$LABEL"`: the name shown in Keychain and in certificate pickers.
- `rsa_keygen_bits:8192`: an RSA key of 8192 bits, the largest iPhone accepts.
- The .p12 uses OpenSSL 3's standard encryption (AES-256). Older Apple systems need the older format (see the box above).
- Importing on a Mac with `security import` in Terminal can report a wrong password with this format. Double-click the .p12 instead.

</details>

---

## 3. Copy ca.crt to Home Assistant (the reference seal)

You do this in the browser, in Home Assistant itself.

**Install the File editor** (if you don't have it yet):  
Settings → Apps → **Install app** (bottom right) → search for "File editor" → **Install**. Then click **Start** and turn on **Show in sidebar**.

**Create a folder:**  
Open File editor in the sidebar and click the folder icon (top left). In the panel that opens, click **New Folder** (the folder with a plus) and name it `mtls`.

**Upload ca.crt:**  
Click the `mtls` folder to open it. Then click **Upload File** (the arrow pointing up), go to the `ha-certs` folder in your home folder and select `ca.crt`.

What this did:

- The reference seal is now with the guard, at `/config/mtls/ca.crt`.

You'll need that path in step 4.

> The File editor shows `/config` as `/homeassistant`. It's the same folder. If you use the Samba app instead, the folder is called `config`.

> **Home Assistant Container (Docker)?**  
> There are no apps, so no File editor. Copy `ca.crt` into an `mtls` folder inside the folder you mount as `/config`, for example with `cp`. The path in step 4 stays `/config/mtls/ca.crt`.

---

## 4. Switch it on

> **Do this at home, on your local address.**  
> Open Home Assistant at your local address, not your remote address. No certificate is needed there, so you can't lock yourself out. If something goes wrong, Home Assistant reverts to the old setting after 5 minutes.

**Open the settings:**  
Settings → System → Network. Scroll down to **HTTP server** and open **SSL/TLS**.

<!-- mock:ha-settings -->

> **SSL certificate set in Home Assistant itself?**  
> Then Home Assistant asks for a certificate at your local address too, as soon as you save the path. Install the certificate in this computer's browser first (step 5), or you can't confirm. https through a proxy like the NGINX app doesn't count.

**Add the reference seal:**  
In **SSL peer certificate path**, enter `/config/mtls/ca.crt` and click **Save**. Home Assistant restarts (about a minute) and then asks you to confirm the new setting. Confirm it.

**Turn on the check:**  
Turn on **Require client certificates for remote access** and click **Save**. Again, wait for the restart and confirm.

After each save, Home Assistant asks you to confirm the new setting within 5 minutes. It's a safety net in case something goes wrong.

<!-- diagram:safety -->
<p align="center"><img src="diagrams/safety.svg" alt="After saving, Home Assistant restarts and asks you to confirm within 5 minutes, otherwise the old setting comes back" width="760"></p>
<!-- /diagram -->

---

## 5. Install the certificate on your devices

Each device gets its own .p12 from step 2. The Home Assistant app and the browser on the same device each need their own import.

<!-- os-switch -->

**Home Assistant app on iPhone or iPad:**

- **macOS:** Right-click `phone.p12` → **Compress**, then AirDrop the zip to the phone.
- **Linux:** Run `cd ~/ha-certs && zip phone.zip phone.p12` (no zip? `sudo apt install zip`), then e-mail the zip to yourself or put it in a cloud drive.
- On the phone, save the zip in **Files** and tap it to unzip. (The zip only makes sure the file lands in Files; a bare .p12 opens as a profile instead.)
- In the app: **Settings → Companion app → your server → Client Certificate → Import**.
- Pick `phone.p12` and paste its password.

<!-- mock:phone-app -->

**Apple Watch:**

- Nothing to import. The watch uses the certificate you imported in the iPhone app.
- It also works on its own: with the iPhone out of range and the watch on another Wi-Fi network, it connects through Home Assistant Link with the certificate. Tested: controlling entities (lights) and location updates from the watch.
- Complications and widgets may stop updating away from home. Apple doesn't allow client certificates in background updates.

**Safari on iPhone or iPad:**

- **macOS:** AirDrop `phone.p12` to the phone (this time not zipped).
- **Linux:** E-mail `phone.p12` to yourself and open it in Mail on the phone.
- Open **Settings → Profile Downloaded → Install**. "Not Signed" is normal for your own certificate.
- Enter your phone's passcode, then the .p12 password.

<!-- mock:phone-safari -->

**Home Assistant app on Mac:**

- In the app: **Settings → Companion app → your server → Client Certificate → Import**.
- Pick `laptop.p12` in the `ha-certs` folder and paste its password.

**Browsers on Mac (Safari, Chrome, Firefox):**

- Double-click `laptop.p12`. Keychain Access opens. If it asks for a keychain, keep **login** and click **Add**. Then paste its password and click **OK**.
- Open your remote address. The browser shows a list of certificates: pick **My Laptop**. In Firefox, also tick **Remember this decision**.
- macOS then asks for your Mac password. Type it and click **Always Allow** (not **Allow**). It won't ask again for that browser.
- **Safari** keeps asking? Open **Keychain Access** → **login** → **My Certificates** → select **My Laptop** → **File → New Identity Preference** → enter your remote address → **Add**.
- **Firefox** list empty? **Settings → Privacy & Security → Certificates → View Certificates → Your Certificates → Import**.

**Android (reported by readers, not tested by me):**

- Install the .p12 in Android's settings, e.g. **Security and privacy → More security settings → Install from device storage → VPN and app user certificate**. Menu names vary by phone. Chrome then uses it.
- The Home Assistant app only offers the certificate when you add a server. If your server is already in the app, remove it and add it again (one reader had to reinstall the app).

**Browsers on Linux (Firefox, Chrome):**

- **Firefox:** **Settings → Privacy & Security → Certificates → View Certificates → Your Certificates → Import**, pick `laptop.p12`, paste its password.
- **Chrome:** Chrome's certificate screen changes between versions, so use Terminal: `cd ~/ha-certs && pk12util -d sql:$HOME/.local/share/pki/nssdb -i laptop.p12`, paste the password, and restart Chrome. If you have a `~/.pki/nssdb` folder (older setups), use `sql:$HOME/.pki/nssdb` instead. No pk12util? `sudo apt install libnss3-tools`.

<!-- /steps -->

---

## 6. Test it

Test **on mobile data**, not on your home Wi-Fi. At home, the app switches to your local address, where no certificate is checked.

| Test | What you should see |
| --- | --- |
| Remote address, device **without** certificate | Error page or "connection closed". No login page. |
| Remote address, device **with** certificate | The browser may ask which certificate to use. Then the normal login page. |
| Home Assistant app away from home | Works as before, once the certificate is imported in the app. |
| Local address, no certificate | Works as before. |

<!-- mock:browsers -->

If you see the login page without a certificate, the setting is not active. Check step 4.

---

## Clean up

Once all your devices work:

- **Keep safe:** `ca.key` (with a copy somewhere safe), its passphrase (in your password manager), and `ca.crt`. You need them for new devices and renewals.
- **Device files:** delete `phone.key`, `phone.csr`, and `phone.crt` (and the same for your other devices). Either delete `phone.p12` too, or attach it to its password entry in your password manager. Also delete the copies you sent: the zip and the .p12 in Files on the phone, and any e-mail to yourself.

---

## Good to know

**Adding a new server in the app while away from home.** Older app versions showed a blank window when only the remote address needed a certificate. A fix has been merged and comes with an upcoming app update. Until then, add the server while you're at home, then import the certificate (yes, I made this mistake).

**Just installed the certificate in Safari and it still fails?** Safari keeps the old connection. Force-quit Safari, then try again.

**Notification images and videos.** Images or camera clips attached to notifications can fail to load with client certificates on iOS. Plain notifications work.

**When certificates expire.** The device certificates above last 2 years, the CA 5 years. When a certificate runs out, that device is locked out remotely with no clear error, so set a reminder now: in your calendar, or in Home Assistant with a Date helper holding the expiry date and an automation that notifies you 60 and 14 days before. To renew, repeat step 2 for each device and import the new .p12. When the CA runs out, start again from step 1.

**A lost or stolen device.** You can't block a single certificate. Make a new CA (step 1), new certificates for the devices you still have (step 2), replace `ca.crt` on Home Assistant (step 3), restart Home Assistant (Settings → System → power icon, top right), and import the new ones. All old certificates stop working at once.

**Turning it off.** Switch off "Require client certificates for remote access" in step 4. Everything works as before. SSL certificate set in Home Assistant itself? Also empty **SSL peer certificate path**.

---

## License

This guide is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copy, share, and adapt as much as you like, also commercially. Just credit the source with a link to https://github.com/skarvall/ha-link-mtls-guide.
