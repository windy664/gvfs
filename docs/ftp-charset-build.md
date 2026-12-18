# Building the FTP charset patches

This fork carries two patches for the FTP backend:

- `feature/ftp-charset` — read and write file names in a non-UTF-8 charset
  (`GBK`, `GB2312`, …) through the `GVFS_FTP_CHARSET` environment variable or
  the `charset` mount option.
- `fix/ftp-bad-symlink` — when a server reports an entry as a symlink but
  cannot say what it points at, keep the entry from the listing instead of
  dropping the whole directory.

They apply on top of gvfs 1.62.0.

## Build

The FTP backend only needs its own daemon and the two common libraries:

```sh
git clone -b fix/ftp-bad-symlink https://github.com/windy664/gvfs.git
cd gvfs

meson setup build --prefix="$PWD/prefix" \
  -Dgphoto2=false -Dgoa=false -Donedrive=false \
  -Dman=false -Dsystemduserunitdir=no -Dtmpfilesdir=no

ninja -C build common/libgvfscommon.so daemon/libgvfsdaemon.so daemon/gvfsd-ftp
```

`-Dgoa=false` also requires `-Donedrive=false`, because the OneDrive backend
depends on GOA. Disable other optional backends the same way if their
dependencies are not installed.

## Deploy as a user-local override

The patched daemon is installed under `~/.local`, so no system package file is
replaced:

```sh
install -m 755 build/daemon/gvfsd-ftp         ~/.local/libexec/gvfs/gvfsd-ftp
install -m 755 build/daemon/libgvfsdaemon.so  ~/.local/libexec/gvfs/libgvfsdaemon.so
install -m 755 build/common/libgvfscommon.so  ~/.local/libexec/common/libgvfscommon.so

systemctl --user restart gvfs-daemon.service
```

A user-level mount definition has to point `ftp.mount` at the patched daemon
and pass the charset, for example:

```
# ~/.config/systemd/user/gvfs-daemon.service.d/override.conf
[Service]
Environment=GVFS_MOUNTABLE_DIR=%h/.local/share/gvfs/mounts
Environment=GVFS_FTP_CHARSET=gbk
```

```ini
# ~/.local/share/gvfs/mounts/ftp.mount
[Mount]
Type=ftp
Exec=/home/USER/.local/libexec/gvfs/gvfsd-ftp
AutoMount=false
Scheme=ftp
DefaultPort=21
HostnameIsInetAddress=true
```

## Rollback

Remove the user-local override and restart the daemon; the packaged
`/usr/lib/gvfsd-ftp` is used again:

```sh
rm -rf ~/.local/libexec/gvfs ~/.local/libexec/common
rm -rf ~/.config/systemd/user/gvfs-daemon.service.d
rm -rf ~/.local/share/gvfs/mounts
systemctl --user daemon-reload
systemctl --user restart gvfs-daemon.service
```
