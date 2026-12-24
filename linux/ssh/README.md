# Generating and Configuring an RSA 4096 SSH Key on macOS (with Keychain & iTerm2)

This guide covers generating a 4096-bit RSA SSH key pair on macOS, saving it to a custom filename, storing the passphrase in the macOS Keychain, and ensuring it works seamlessly in **iTerm2**.

---

## 1. Generate a 4096-bit RSA SSH Key

Open **Terminal** (`Command (⌘) + Space` → type `Terminal` → press **Return**) or **iTerm2**.

### Default Filename (`~/.ssh/id_rsa`)
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

* **`-t rsa`**: Selects the RSA algorithm.
* **`-b 4096`**: Sets the key length to 4096 bits.
* **`-C "..."`**: Adds a comment/label (typically your email) to identify the key.

### Custom Filename (Recommended if you have multiple keys)
Use the `-f` flag to save the key to a different file (replace `id_rsa_work` with your preferred name):
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_work -C "your_email@example.com"
```

When prompted:
1. If you didn't use `-f`, press **Return** to accept the default path or type a custom path.
2. Enter a strong **passphrase** and confirm it.

### Verify the Generated Files
```bash
ls ~/.ssh
```
You will see two files:
* `id_rsa_work` — **Private key** (keep this secret; never share it).
* `id_rsa_work.pub` — **Public key** (copy this to GitHub, GitLab, or your remote server).

> **Note:** If your target server or service supports it, `ssh-keygen -t ed25519` is a newer, faster alternative to RSA 4096 with shorter keys and comparable or stronger security.

---

## 2. Copy Your Public Key

Copy the public key to your clipboard on macOS:
```bash
pbcopy < ~/.ssh/id_rsa_work.pub
```
*(Or replace `id_rsa_work.pub` with `id_rsa.pub` if using the default name.)*

Verify by pasting (`Command (⌘) + V`) into a blank text field. It should be a single line starting with `ssh-rsa` and ending with your email comment.

---

## 3. Add the Key to the macOS Keychain

### Why Use macOS Keychain?
* **No repeated passphrase prompts:** macOS unlocks the key automatically in the background.
* **Persists across reboots:** Unlike plain `ssh-add` (which only lasts for the current session), Keychain remembers the key after restarts.
* **Keeps your key encrypted:** You get the convenience of a passphrase-free workflow without leaving an unencrypted private key on disk.
* **Protected by your login:** The passphrase is stored inside your encrypted macOS Keychain rather than in plain text.

### Start the SSH Agent & Add the Key
```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_rsa_work
```
Enter your passphrase once when prompted. You should see:
```text
Identity added: /Users/<your-name>/.ssh/id_rsa_work
```

*(To remove a key from the agent later, run `ssh-add -d ~/.ssh/id_rsa_work` or delete it from the **Keychain Access** app.)*

---

## 4. Configure `~/.ssh/config`

Because SSH only checks `id_rsa` by default, edit your SSH config file (`nano ~/.ssh/config`) so macOS automatically uses your custom key and Keychain.

### Apply to All Hosts
```text
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa
```

### Apply to a Specific Host (for custom filenames)
```text
Host my-server
  HostName server.example.com
  User your_username
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa_work
```
Save in `nano` with `Control + O` → **Return**, then exit with `Control + X`.

---

## 5. Using the Key in iTerm2

iTerm2 uses the exact same macOS OpenSSH, `~/.ssh/config`, and Keychain as Terminal.

1. **Verify iTerm2 sees your key:**
   ```bash
   ssh-add -l
   ```
   Confirm your key's fingerprint and path appear in the output.

2. **Check for Homebrew OpenSSH conflicts (if Keychain flags fail):**
   ```bash
   which ssh ssh-add
   ```
   If this returns `/opt/homebrew/bin/...` or `/usr/local/bin/...` instead of `/usr/bin/...`, explicitly use Apple's built-in tool:
   ```bash
   /usr/bin/ssh-add --apple-use-keychain ~/.ssh/id_rsa_work
   ```

3. **(Optional) Create a one-click SSH Profile in iTerm2:**
   * Open **Settings** (`Command (⌘) + ,`) → **Profiles** → click **+** to add a new profile.
   * Under the **General** tab, set the **Command** dropdown to **Command** and enter:
     ```text
     /usr/bin/ssh my-server
     ```
     *(Or `/usr/bin/ssh -i ~/.ssh/id_rsa_work user@server.example.com` if you didn't configure `~/.ssh/config`.)*

---

## Quick Verification Commands

* **Test a GitHub connection with verbose output:**
  ```bash
  ssh -vT git@github.com
  ```
* **Check other OS clipboard commands (for reference):**
  * **Linux (X11):** `xclip -selection clipboard < ~/.ssh/id_rsa.pub`
  * **Windows PowerShell:** `Get-Content ~/.ssh/id_rsa.pub | Set-Clipboard`
  * **Any OS (manual copy):** `cat ~/.ssh/id_rsa.pub`
