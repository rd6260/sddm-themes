# rd's SDDM Themes

A collection of my minimal, opinionated SDDM login themes.

## Themes


### ironclad

Install it with `./install.sh ironclad`.

![ironclad theme screenshot](screenshots/ironclad.png)


### pinkslip

Install it with `./install.sh pinkslip`.

![pinkslip theme screenshot](screenshots/pinkslip.png)

### nothing

Install it with `./install.sh nothing`.

![nothing theme screenshot](screenshots/nothing.png)


### CBRPNK

Install it with `./install.sh CBRPNK`.

![CBRPNK theme screenshot](screenshots/cbrpnk.png)


## Installation

```bash
git clone https://github.com/rd6260/sddm-themes.git
cd sddm-themes
./install.sh
```

Run it as your normal user. The script lists the available themes and asks which one to install, then asks for your `sudo` password only when it needs to write to system folders. To skip the menu, pass the theme name (case-sensitive, as the folder is named): `./install.sh ironclad`.

It will:
1. Copy the chosen theme to `/usr/share/sddm/themes/`
2. Write `/etc/sddm.conf.d/theme.conf` with `Current=<theme>`

Then restart SDDM:

```bash
sudo systemctl restart sddm
```



## Requirements

- SDDM ≥ 0.20
- Qt 6
- Roboto or Inter system font (fallback to sans-serif)


## License

MIT
