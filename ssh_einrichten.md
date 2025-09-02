# M346 - P1 - Modul 346 Cloud Lösungen konzipieren und realisieren
### Anleitung allgemein SSH einrichten (ohne Keygen)
Um zwei VMs (eine Windows-VM und eine Linux-VM) per **SSH** miteinander zu verbinden, brauchst du im Wesentlichen drei Dinge:

### 1. SSH-Server auf Linux einrichten

* Auf den meisten Linux-Distributionen kannst du den OpenSSH-Server so installieren:

  ```bash
  sudo apt install openssh-server -y   # Ubuntu/Debian
  sudo systemctl enable ssh
  sudo systemctl start ssh
  ```
* Prüfen, ob er läuft:

  ```bash
  systemctl status ssh
  ```

---

### 2. SSH-Client auf Windows

* Windows 10 und 11 haben den OpenSSH-Client schon vorinstalliert (PowerShell oder CMD).
* Test:

  ```powershell
  ssh
  ```

  Wenn eine Hilfe angezeigt wird, ist er installiert.
* Falls nicht, über **Windows-Features → OpenSSH-Client aktivieren**.

---

### 3. Netzwerkverbindung zwischen den VMs

Hier entscheidet die Netzwerkeinstellung im Hypervisor (z. B. VirtualBox, VMware, Hyper-V):

* **NAT**: Standard, aber meist schwerer, direkt zwischen den VMs zu verbinden.
* **Host-Only Adapter oder Internes Netzwerk**: VMs bekommen IPs im gleichen Subnetz und können sich direkt erreichen.
* **Bridged Adapter**: Beide VMs hängen wie echte Rechner im gleichen LAN → sehr einfach.

> Am einfachsten: „Host-Only“ oder „Bridged“ aktivieren, sodass die Windows-VM die Linux-VM über eine interne IP erreichen kann.

---

### 4. Verbindung herstellen

* Finde die IP der Linux-VM heraus:

  ```bash
  ip a   # oder: ifconfig
  ```
* Dann von Windows aus verbinden:

  ```powershell
  ssh nutzername@IP-der-Linux-VM
  ```

  Beispiel:

  ```powershell
  ssh max@192.168.56.101
  ```

Wenn das klappt, bist du per SSH verbunden.

## SSH Keygen

siehe auch: [m346-Gitlab](https://gbssg.gitlab.io/m346/virtual-vm/#ssh)
1. **Schlüsselpaar auf der Windows-VM erzeugen**

   * Öffne PowerShell oder CMD.
   * Befehl eingeben:

     ```
     ssh-keygen -t ed25519 -C "deinname@windows-vm"
     ```
   * `-t ed25519` ist der Schlüsseltyp (empfohlen, moderner und sicherer als RSA).
   * `-C` ist nur ein Kommentar/Label, damit du den Schlüssel wiedererkennst.
   * Du wirst gefragt, wo die Schlüssel gespeichert werden sollen (Standard: `C:\Users\<DeinName>\.ssh\id_ed25519`).
   * Danach kannst du ein Passwort für den Schlüssel vergeben (optional, aber sicherer).

   Ergebnis:

   * Privater Schlüssel: `id_ed25519`
   * Öffentlicher Schlüssel: `id_ed25519.pub`

---

2. **Öffentlichen Schlüssel auf die Linux-VM übertragen**

   Möglichkeit A: Mit `ssh-copy-id` (falls vorhanden):

   ```
   ssh-copy-id -i C:\Users\<DeinName>\.ssh\id_ed25519.pub nutzername@IP-der-Linux-VM
   ```

   Möglichkeit B: Manuell:

   * Öffne den öffentlichen Schlüssel in Windows mit:

     ```
     type C:\Users\<DeinName>\.ssh\id_ed25519.pub 
     und kopiere den Inhalt.
   * Auf der Linux-VM:

     ```
     mkdir -p ~/.ssh
     nano ~/.ssh/authorized_keys
     ```

     → Schlüsselinhalt einfügen.
   * Danach Berechtigungen setzen:

     ```
     chmod 700 ~/.ssh
     chmod 600 ~/.ssh/authorized_keys
     ```

3. **Windows auf linux**
---

4. **Verbindung testen**
   Von der Windows-VM aus:

   ```
   ssh nutzername@IP-der-Linux-VM
   ```

   Wenn alles korrekt ist, wirst du nicht mehr nach dem Benutzerpasswort gefragt. Wenn du beim Erstellen des Schlüssels ein Passwort vergeben hast, musst du dieses eingeben.

---

5. **Optional: Passwort-Login auf der Linux-VM deaktivieren** (mehr Sicherheit)

   * Datei `/etc/ssh/sshd_config` bearbeiten und folgende Zeilen anpassen:

     ```
     PasswordAuthentication no
     PubkeyAuthentication yes
     ```
   * SSH neu starten:

     ```
     sudo systemctl restart ssh
     ```

