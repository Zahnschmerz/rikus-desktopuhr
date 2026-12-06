# Rikus Desktopuhr

**Nine clocks right on your Linux desktop — behind all windows, built in native Rust for all major desktops and five Linux distributions.**
Free of charge with your personal activation code (not needed on Rikus OS).

➡️ **Website, interactive preview & free activation code: https://desktopuhr.rikus.info**

---

## 🇬🇧 English

### What it does

Rikus Desktopuhr puts a calm clock right onto your wallpaper: behind all windows, without a
button in the panel, on every workspace — like a clock on the wall.

- **Nine clocks to choose from:** Ring, Glass card, Classic hands, Minimal hands, Flip digits,
  Tower, Calendar page, Ceramic and Glowing dots — each with three toggles of its own
  (seconds, date, weekday pills, day progress bar, calendar week and more).
- **One package for all major desktops:** GNOME (45 to 51), Xfce, Cinnamon, KDE Plasma, MATE,
  LXQt, LXDE, Openbox, Fluxbox, JWM, IceWM and Rikus OS. Existing 64-bit installations of
  `rikus-desktopuhr-gnome` automatically switch to `rikus-desktopuhr` on upgrade.
- **Simple colour & background controls (just like Rikus Kreise and Rikus Weather):**
  Light or dark (anthracite, never black), custom accent colour, custom background colour
  and smooth transparency from 0 to 100 percent.
- **Move & resize freely:** Grab and drag with the mouse or pick one of nine fixed places;
  size from 70 to 140 percent.
- **German & English:** The full interface, weekday and date follow your computer’s language.
- **Fast & power-saving in native Rust:** No Python, wakes only once a minute when seconds
  are turned off, checks for updates in the background and starts by itself at login.

### Install

Get your free personal activation code once at **https://desktopuhr.rikus.info/anmelden**
(works for all free Rikus programs; not needed on Rikus OS).

#### Debian, Ubuntu, Linux Mint, MX Linux & Rikus OS (`apt`)

```sh
sudo apt install -y curl && sudo install -d -m 755 /etc/apt/keyrings && sudo curl -fsSL https://apt.rikus.info/rikus-apt.gpg -o /etc/apt/keyrings/rikus.gpg && sudo chmod 644 /etc/apt/keyrings/rikus.gpg
echo "deb [signed-by=/etc/apt/keyrings/rikus.gpg] https://apt.rikus.info stable main" | sudo tee /etc/apt/sources.list.d/rikus.list
sudo apt update && sudo apt install rikus-desktopuhr
```

#### Arch Linux & CachyOS (`pacman`)

```sh
curl -fsSL https://pacman.rikus.info/rikus.gpg | sudo pacman-key --add - && sudo pacman-key --lsign-key 23777DE50A404FDD68D1CBD59C1F63AB5C67A05B
grep -q '^\[rikus\]' /etc/pacman.conf || printf '\n[rikus]\nServer = https://pacman.rikus.info/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu rikus-desktopuhr
```

*(If Arch says “There is no secret key available to sign with”, run `sudo pacman-key --init` once and repeat step 1.)*

#### Fedora (`dnf`)

```sh
sudo dnf config-manager addrepo --from-repofile=https://rpm.rikus.info/fedora/rikus.repo
sudo dnf install rikus-desktopuhr
```

#### openSUSE Tumbleweed (`zypper`)

```sh
sudo rpm --import https://rpm.rikus.info/opensuse/RPM-GPG-KEY-rikus
sudo zypper addrepo https://rpm.rikus.info/opensuse/rikus.repo
sudo zypper install rikus-desktopuhr
```

#### Void Linux (`xbps`, x86_64 glibc)

```sh
echo 'repository=https://xbps.rikus.info' | sudo tee /etc/xbps.d/10-rikus.conf
sudo xbps-install -S rikus-desktopuhr
```

On GNOME, log out once and back in after installing. Right-click the clock at any time to open the settings.

### Requirements

64-bit Linux (Debian 13, Ubuntu 24.04+, Linux Mint 22, MX Linux 25, Arch Linux, CachyOS, Fedora,
openSUSE Tumbleweed, Void Linux or Rikus OS). Older systems (Debian 12 / MX Linux 23), ARM and
32-bit remain on the previous version (`1.1` / `0.9`) via `apt.rikus.info`.

### Current version

**2.0.0** (7 December 2026) — complete native Rust rebuild with nine clocks, new Kreise/Weather
colour controls, integrated GNOME 45–51 support, full German/English UI, background update check
and official packages for all five Linux package sources.
Full changelog (German & English): https://desktopuhr.rikus.info/aenderungen

### Where the code lives

This page is the **contact point**, not the source archive. The program is delivered through
the website and the official package repositories above, not from here.
Use **Issues** for bug reports and questions — or write through the form on the website:
https://desktopuhr.rikus.info/schreiben

---

## 🇩🇪 Deutsch

### Was es macht

Rikus Desktopuhr stellt eine ruhige Uhr direkt auf dein Hintergrundbild: hinter alle Fenster,
ohne Knopf in der Leiste, auf jede Arbeitsfläche — wie eine Uhr an der Wand.

- **Neun Uhren zur Wahl:** Ring, Glaskarte, Zeiger klassisch, Zeiger minimal, Klappzahlen,
  Turm, Kalenderblatt, Keramik und Leuchtpunkte — jede mit drei eigenen Schaltern
  (Sekunden, Datum, Wochentage, Tagesbalken, Kalenderwoche und mehr).
- **Ein Paket für alle großen Desktops:** GNOME (45 bis 51), Xfce, Cinnamon, KDE Plasma, MATE,
  LXQt, LXDE, Openbox, Fluxbox, JWM, IceWM und Rikus OS. Bestehende 64-Bit-Installationen von
  `rikus-desktopuhr-gnome` wechseln beim Aktualisieren automatisch auf `rikus-desktopuhr`.
- **Einfache Farb- und Hintergrundwahl (genau wie bei Rikus Kreise und Rikus Weather):**
  Hell oder Dunkel (Anthrazit, nie Schwarz), eigene Akzentfarbe, eigene Hintergrundfarbe und
  stufenlose Durchsichtigkeit von 0 bis 100 Prozent.
- **Frei verschieben und vergrößern:** Mit der Maus anfassen und ziehen oder eine von neun
  festen Stellen wählen; Größe von 70 bis 140 Prozent.
- **Deutsch und Englisch:** Oberfläche, Wochentag und Datum folgen komplett der Sprache des Rechners.
- **Schnell und sparsam in nativem Rust:** Ohne Python, weckt ohne Sekunden nur einmal pro
  Minute auf, prüft im Hintergrund auf neue Fassungen und startet nach dem Anmelden von selbst.

### Installieren

Deinen kostenlosen persönlichen Freischaltcode bekommst du einmalig auf
**https://desktopuhr.rikus.info/anmelden** (gilt für alle kostenlosen Rikus-Programme;
auf Rikus OS nicht nötig).

#### Debian, Ubuntu, Linux Mint, MX Linux & Rikus OS (`apt`)

```sh
sudo apt install -y curl && sudo install -d -m 755 /etc/apt/keyrings && sudo curl -fsSL https://apt.rikus.info/rikus-apt.gpg -o /etc/apt/keyrings/rikus.gpg && sudo chmod 644 /etc/apt/keyrings/rikus.gpg
echo "deb [signed-by=/etc/apt/keyrings/rikus.gpg] https://apt.rikus.info stable main" | sudo tee /etc/apt/sources.list.d/rikus.list
sudo apt update && sudo apt install rikus-desktopuhr
```

#### Arch Linux & CachyOS (`pacman`)

```sh
curl -fsSL https://pacman.rikus.info/rikus.gpg | sudo pacman-key --add - && sudo pacman-key --lsign-key 23777DE50A404FDD68D1CBD59C1F63AB5C67A05B
grep -q '^\[rikus\]' /etc/pacman.conf || printf '\n[rikus]\nServer = https://pacman.rikus.info/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu rikus-desktopuhr
```

*(Erscheint auf einem ganz neuen Arch „There is no secret key available to sign with“, einmal `sudo pacman-key --init` ausführen und Schritt 1 wiederholen.)*

#### Fedora (`dnf`)

```sh
sudo dnf config-manager addrepo --from-repofile=https://rpm.rikus.info/fedora/rikus.repo
sudo dnf install rikus-desktopuhr
```

#### openSUSE Tumbleweed (`zypper`)

```sh
sudo rpm --import https://rpm.rikus.info/opensuse/RPM-GPG-KEY-rikus
sudo zypper addrepo https://rpm.rikus.info/opensuse/rikus.repo
sudo zypper install rikus-desktopuhr
```

#### Void Linux (`xbps`, x86_64 glibc)

```sh
echo 'repository=https://xbps.rikus.info' | sudo tee /etc/xbps.d/10-rikus.conf
sudo xbps-install -S rikus-desktopuhr
```

Unter GNOME nach dem Installieren einmal ab- und wieder anmelden. Ein Rechtsklick auf die Uhr öffnet jederzeit die Einstellungen.

### Was du brauchst

64-Bit-Linux (Debian 13, Ubuntu 24.04+, Linux Mint 22, MX Linux 25, Arch Linux, CachyOS, Fedora,
openSUSE Tumbleweed, Void Linux oder Rikus OS). Ältere Systeme (Debian 12 / MX Linux 23), ARM
und 32-Bit bleiben über `apt.rikus.info` unverändert auf der bisherigen Fassung (`1.1` / `0.9`).

### Aktuelle Fassung

**2.0.0** (7. Dezember 2026) — kompletter Neubau in nativem Rust mit neun Uhren, neuem
Kreise-/Weather-Farbmodell, eingebauter GNOME-45-bis-51-Unterstützung, vollständiger
deutsch-/englischer Oberfläche, Update-Prüfung und Paketen für alle fünf Linux-Paketquellen.
Alle Änderungen, deutsch und englisch: https://desktopuhr.rikus.info/aenderungen

### Wo der Quelltext liegt

Diese Seite ist die **Anlaufstelle**, nicht das Archiv des Quelltextes. Das Programm kommt über
die Webseite und die offiziellen Paketquellen oben, nicht von hier.
Fehler und Fragen bitte unter **Issues** — oder über das Formular auf der Webseite:
https://desktopuhr.rikus.info/schreiben

---

## More free programs / Weitere kostenlose Programme

All Rikus programs / Alle Rikus-Programme: **https://programme.rikus.info**

## Nutzungsbedingungen / Terms of use

Copyright (C) 2026 Gilbert Rikus. **Alle Rechte vorbehalten. All rights reserved.**

Kostenlos zu benutzen, privat wie geschäftlich. Verändern, Übernehmen in andere Programme,
Weiterverkaufen und KI-Training sind **nicht** gestattet. Der vollständige Wortlaut liegt
jedem Paket als `LICENSE` bei.

Free to use for personal and commercial purposes. Modifying, reusing in other programs,
reselling and AI training are **not** permitted. The full text ships with every package as `LICENSE`.

---

© Gilbert Rikus · https://rikus.info
