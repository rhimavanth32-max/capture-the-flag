# mhzc1f CTF Walkthrough

mhzc1f is a boot2root machine built around web enumeration and steganography. The path to root goes through directory brute-forcing, a leaked credentials file on the web server, an SSH foothold, hidden data inside image files, and a straightforward `sudo su` escalation.

**Target:** `192.168.56.104`
**Attacker:** Kali Linux
**Techniques:** Network discovery, directory brute-forcing (`dirb`), credential leakage via web files, SSH access, steganography (`stegseek`), sudo privilege escalation

---

## Step 1: Network Discovery and Scanning

Find the target on the network and identify its IP address:

```bash
sudo netdiscover
```

![netdiscover output](images/01-netdiscover.png)

Scan the target for open ports and services:

```bash
nmap -A 192.168.56.104
```

![nmap scan results](images/02-nmap-scan.png)

The scan shows two open ports:
- **22/tcp** — SSH (OpenSSH 7.6p1 Ubuntu)
- **80/tcp** — HTTP (Apache 2.4.29)

---

## Step 2: Web Enumeration

Browsing to `http://192.168.56.104` just shows the default Apache page, so there's nothing visible on the surface:

![Apache2 Ubuntu default page](images/03-apache-default-page.png)

Brute-force the directory structure to find hidden files:

```bash
dirb http://192.168.56.104/ -X .txt
```

![dirb directory brute-force results](images/04-dirb-bruteforce.png)

`dirb` turns up a hidden file: `notes.txt`.

Visiting it reveals a note left behind by the machine's "owner," pointing to two more files:

![notes.txt content](images/05-notes-txt.png)

The note mentions `remb.txt` and `remb2.txt` as files that should have been deleted. Checking `remb.txt`:

![remb.txt leaked credentials](images/06-remb-txt-credentials.png)

That's a leaked username and password: `first_stage:flagitifyoucan1234`.

---

## Step 3: SSH Foothold

Use the leaked credentials to log in over SSH:

```bash
ssh first_stage@192.168.56.104
# Password: flagitifyoucan1234

ls
cat user.txt
```

![SSH login as first_stage](images/07-ssh-first-stage-login.png)

`user.txt` contains a congratulatory message rather than a flag, hinting there's more to find:

![user.txt hint message](images/08-user-txt-hint.png)

Exploring further:

```bash
cd /home
ls
cd mhz_c1f
ls
cd Paintings
ls
```

The `Paintings` directory holds four JPEG files:

![Paintings directory contents](images/09-paintings-directory.png)

---

## Step 4: Moving Data to the Attacker Machine

Copy the images from the target to Kali using `scp` (secure copy protocol):

```bash
mkdir mhz
cd mhz
scp first_stage@192.168.56.104:/home/mhz_c1f/Paintings/* .
```

---

## Step 5: Steganography

With the images local, extract any hidden data using `stegseek`:

```bash
stegseek "spinning the wool.jpeg"
```

The first attempt fails because the default `rockyou.txt` wordlist is still gzipped:

```bash
gunzip /usr/share/wordlists/rockyou.txt.gz
stegseek "spinning the wool.jpeg"
```

![stegseek extraction](images/10-stegseek-extraction.png)

`stegseek` finds an empty passphrase, recovers the original filename `remb2.txt`, and extracts it to `spinning the wool.jpeg.out`.

```bash
cat "spinning the wool.jpeg.out"
```

![extracted credentials from steganography](images/11-stego-output-credentials.png)

The hidden file contains a second set of credentials: `mhz_c1f:1@ec1f`.

---

## Step 6: Privilege Escalation

Switch to the `mhz_c1f` user with the recovered password, then escalate to root:

```bash
su mhz_c1f
id
sudo su
cd /root
ls -la
cat .root.txt
```

![privilege escalation and root flag](images/12-privesc-root-flag.png)

`sudo su` works with no restrictions for `mhz_c1f`, dropping straight into a root shell. `.root.txt` confirms the win.

---

## Summary

| Stage | Technique |
|---|---|
| Recon | `netdiscover`, `nmap -A` |
| Web enumeration | `dirb` directory brute-force |
| Initial access | Leaked credentials in `remb.txt` on the web server |
| Lateral movement | `scp` to pull image files for analysis |
| Hidden data | `stegseek` steganography extraction |
| Privilege escalation | Unrestricted `sudo su` for `mhz_c1f` |

**Key takeaway:** this box chains two separate credential leaks together, one sitting in plaintext on the web server and one hidden inside an image with steganography, showing how "deleted" files left reachable on a server (or data hidden rather than properly removed) can still fully compromise a system.

---

*Walkthrough performed on Kali Linux against the mhzc1f vulnerable VM.*
