# 📚 Offline Wikipedia — Ubuntu, Fedora, openSUSE and Arch Linux

Keep the **whole Wikipedia on your computer** and read it without internet, with search and pictures.
You need two things: the free reader **Kiwix** and one big file with the articles (a `.zim` file).

*Written December 2026, Kiwix 2.5.*

![Offline Wikipedia in Kiwix: the Linux article in Ukrainian](images/kiwix-wikipedia.png)

*Ukrainian Wikipedia in Kiwix on Arch Linux. Article: [Linux](https://uk.wikipedia.org/wiki/Linux), Wikipedia contributors, CC BY-SA 4.0.*

**Jump to:** [Install Kiwix](#-step-1-install-kiwix) · [Choose a version](#-step-2-choose-a-version) ·
[Download](#️-step-3-download) · [Open](#-step-4-open-it) · [Search](#-search) ·
[Menu entry](#-add-wikipedia-to-the-applications-menu) · [Share on your network](#-read-it-from-a-phone-or-another-computer)

---

## 📦 Step 1: Install Kiwix

### 🟠 Ubuntu

```bash
sudo apt update
sudo apt install kiwix
```

The package is in the `universe` repository. Ubuntu 22.04 and 24.04 ship older versions (2.1 and 2.3); for a newer one
on these two releases use the Kiwix team's PPA:

```bash
sudo add-apt-repository ppa:kiwixteam/release
sudo apt update
sudo apt install kiwix
```

### 🔵 Fedora

```bash
sudo dnf install kiwix-desktop
```

### 🟢 openSUSE

Tumbleweed:

```bash
sudo zypper refresh
sudo zypper install kiwix-desktop
```

Leap has no Kiwix package in its main repository: use [Flatpak](#-any-distro-flatpak).

### 🟣 Arch Linux

```bash
sudo pacman -Syu kiwix-desktop
```

### 📦 Any distro: Flatpak

Install `flatpak` with your package manager first, then:

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub org.kiwix.desktop
```

Flatpak apps can't see your files by default. Allow Kiwix to read the folder used in this guide:

```bash
flatpak override --user --filesystem=~/Wikipedia:ro org.kiwix.desktop
```

> With Flatpak, write `flatpak run org.kiwix.desktop` wherever this guide says `kiwix-desktop`.

---

## 🧭 Step 2: Choose a version

Each language comes in three variants:

| Variant | What is inside |
| --- | --- |
| `maxi` | full articles **with pictures** |
| `nopic` | full articles, text only |
| `mini` | only the introduction of each article |

Sizes in December 2026:

| Language | `maxi` | `nopic` | `mini` |
| --- | --- | --- | --- |
| English (`en`) | 119 GB | 49 GB | 13 GB |
| French (`fr`) | 52 GB | 12 GB | 5.3 GB |
| German (`de`) | 45 GB | 17 GB | 5.4 GB |
| Spanish (`es`) | 34 GB | 12 GB | 3.8 GB |
| Ukrainian (`uk`) | 26 GB | 10 GB | 4.4 GB |
| Polish (`pl`) | 21 GB | 7.5 GB | 2.0 GB |

Want something small to try first? Files with `top` in the name hold a selection of popular articles:
`wikipedia_en_top_mini` is about 300 MB, `wikipedia_en_top_maxi` 6.5 GB.

Check your free space:

```bash
df -h ~
```

> ⚠️ A USB disk formatted as **FAT32** can't hold files over 4 GB. Use exFAT, NTFS or ext4.

---

## ⬇️ Step 3: Download

**1.** Open the list **[download.kiwix.org/zim/wikipedia](https://download.kiwix.org/zim/wikipedia/)** and copy the exact
file name. The date at the end changes, and old files are removed.

```
wikipedia_uk_all_maxi_2026-04.zim
          │   │   │     └ date
          │   │   └ variant
          │   └ all articles (or top, a topic…)
          └ language
```

**2.** Put the name in `FILE` and download:

```bash
mkdir -p ~/Wikipedia
cd ~/Wikipedia
FILE=wikipedia_uk_all_maxi_2026-04.zim
wget -c https://download.kiwix.org/zim/wikipedia/$FILE
```

Connection lost? Run the same `wget -c` again: it **continues** where it stopped. At 10 MB/s, 26 GB takes about 50 minutes.

**3.** Check that the file is not damaged (same terminal, takes a few minutes for big files):

```bash
wget https://download.kiwix.org/zim/wikipedia/$FILE.sha256
sha256sum -c $FILE.sha256
```

It must say `OK`.

> 💡 You can also download inside Kiwix: first tab (the kiwi bird) → online files → pick a language → **Download**.
> For very large files the terminal is easier to control.

---

## 📖 Step 4: Open it

```bash
kiwix-desktop ~/Wikipedia/wikipedia_uk_all_maxi_2026-04.zim
```

Or start **Kiwix** from the menu and open the file with **Ctrl+O**.

---

## 🔎 Search

* **Find an article:** press **Ctrl+L**, type the title, pick it from the list.
* **Find a word in all articles:** type it in the same field and choose the **last line** of the list,
  marked *fulltext search*. It appears only if the file has a full-text index.
* **Find a word on the page:** **Ctrl+F**.

| Keys | Action |
| --- | --- |
| **Ctrl+L** or **F6** | search for an article |
| **Ctrl+F** or **F3** | find on the page |
| **Ctrl+R** | random article |
| **Alt+←** | back |
| **Alt+Home** | main page |

In some languages (Ukrainian, for example) the search doesn't know word forms. Nothing found? Try the basic form of the word.

---

## 🚀 Add "Wikipedia" to the applications menu

This entry opens your file directly. It works in GNOME, KDE, Xfce, and in rofi (`rofi -show drun`) on i3 or Sway.
Change `FILE` to your file name:

```bash
FILE=wikipedia_uk_all_maxi_2026-04.zim
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/wikipedia-offline.desktop <<END
[Desktop Entry]
Type=Application
Name=Wikipedia
Comment=Offline Wikipedia (Kiwix)
Exec=kiwix-desktop $HOME/Wikipedia/$FILE
Icon=kiwix-desktop
Terminal=false
Categories=Education;
Keywords=wiki;kiwix;offline;
END
```

Flatpak: use `Exec=flatpak run org.kiwix.desktop $HOME/Wikipedia/$FILE` and `Icon=org.kiwix.desktop`.

---

## 📱 Read it from a phone or another computer

`kiwix-serve` turns your computer into a small Wikipedia website for the home network.

| System | Install |
| --- | --- |
| Ubuntu | `sudo apt install kiwix-tools` |
| Fedora | `sudo dnf install kiwix-tools` |
| openSUSE Tumbleweed | `sudo zypper install kiwix-tools` |
| Arch Linux | `sudo pacman -Syu kiwix-tools` |

```bash
kiwix-serve --port 8080 ~/Wikipedia/*.zim
```

On this computer open `http://localhost:8080`. On other devices use this computer's address, for example
`http://192.168.1.20:8080` (find it with `ip -brief address`). Stop the server with **Ctrl+C**.

If other devices can't connect, open the port in the firewall:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp     # Ubuntu (ufw); use your own network
sudo firewall-cmd --add-port=8080/tcp                             # Fedora, openSUSE; until reboot
```

There is no password, so keep it inside your home network. Only for yourself? Add `--address 127.0.0.1`.

---

## 🔄 Update

A `.zim` file is a snapshot and never changes by itself. New versions come out every few months:

1. Download the new file ([Step 3](#️-step-3-download)).
2. Open it and check that it works.
3. Delete the old file, and change the name in the menu entry.

---

## 🗑️ Remove

```bash
sudo apt remove kiwix                 # Ubuntu
sudo dnf remove kiwix-desktop         # Fedora
sudo zypper remove kiwix-desktop      # openSUSE
sudo pacman -Rns kiwix-desktop        # Arch
flatpak uninstall org.kiwix.desktop   # Flatpak
```

The articles and the menu entry:

```bash
rm ~/.local/share/applications/wikipedia-offline.desktop
rm -r ~/Wikipedia
```

---

## 🧩 Troubleshooting

| Problem | Fix |
| --- | --- |
| `404 Not Found` while downloading | the file was replaced by a newer one: take the current name from the [list](https://download.kiwix.org/zim/wikipedia/) |
| The file doesn't open | check it with `sha256sum -c`; finish the download with `wget -c` |
| Flatpak version doesn't see the file | run the `flatpak override` command from Step 1 |
| The search field doesn't find articles | switch to the Wikipedia tab; the kiwi tab is the library |
| Links with a small arrow don't open | they lead to the internet, not to the offline copy |
| `File too large` on a USB disk | the disk is FAT32: format it as exFAT (this erases it) |

---

## 🌍 More than Wikipedia

Kiwix also opens Wiktionary, Wikivoyage, Project Gutenberg books, Stack Exchange and more:
[library.kiwix.org](https://library.kiwix.org/)

---

## 🔗 More info

* Kiwix: [kiwix.org](https://kiwix.org/)
* All files: [download.kiwix.org/zim](https://download.kiwix.org/zim/)
* Source code: [github.com/kiwix/kiwix-desktop](https://github.com/kiwix/kiwix-desktop)
* `kiwix-serve` manual: [kiwix-tools.readthedocs.io](https://kiwix-tools.readthedocs.io/)

Wikipedia text is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This guide is not
affiliated with Wikimedia or Kiwix.
