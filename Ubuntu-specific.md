# Enable database backends for GnuCash
## MySQL
```bash
sudo apt-get install libdbd-mysql
```
## PostgreSQL
```bash
sudo apt-get install libdbd-pgsql
```
## SQLite
```bash
sudo apt-get install libdbd-sqlite3
```
# Desktop entries
## Add a searchable desktop entry
Local desktop entries (application launchers) are stored in ```~/.local/share/applications``` folder. A desktop entry stored there is searchable and can be added to favorites (Gnome side bar).
## Create a new desktop entry from a command line 
Run ```gnome-desktop-item-edit --create-new filename.desktop``` to create a new desktop entry called ```filename.desktop```
# Configuration
## Moving window buttons
To the left:
```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,maximize,minimize:'
```
To the right:
```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close,maximize,minimize'
```
# How to trust the HTTPS development certificate
```bash
sudo dotnet dev-certs https --export-path /usr/local/share/ca-certificates/dotnet.crt
sudo update-ca-certificates
```
