# Self-Hosting Ghostly v3.3

If you want to unlock locked Ghostly's features, you should consider **self-hosting** it. Because this bot is open-source, you can freely modify it's code and run it wherever you want

# Requirements

This bot requires Node.JS ^16.6 and Typescript ^4.3.5. As host system you should consider using [Linux](https://en.wikipedia.org/wiki/Linux) (instructions here were made for [Arch Linux](https://archlinux.org/), however it should be mostly the same on a different distribution)

# Installation

First of all, install nodejs, npm and git

```bash
sudo pacman -Syy nodejs npm git
```

Then clone Ghostly repository

```bash
git clone https://github.com/5GameMaker/ghostly-v3.3
cd ghostly-v3.3
```

Compile Ghostly

```bash
tsc
```

Go to [Discord Developers Page](https://discord.com/developers/applications) and create a now bot

Copy bot token and create `.config` file inside bot's directory

`.config`
```ini
[General]
token=your-bot-token
```

To run Ghostly on startup, consider using systemd

`/etc/systemd/system/ghostly.service`
```ini
[Unit]
Description=Ghostly v3.3
DefaultDependencies=no
After=network.target

[Service]
Type=simple
User=your-user
Group=your-group
WorkingDirectory=/home/your-user/ghostly-v3.3
ExecStart=/usr/bin/node .
TimeoutStartSec=0
RemainAfterExit=yes

[Install]
WantedBy=default.target
```

```bash
sudo systemctl enable ghostly-v3.3 --now
```