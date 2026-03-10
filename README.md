# XFCE4 Panel Tasklist Icon Fix

Fixes uneven icon sizes in the grouped window popup menu on **Linux Mint XFCE / Ubuntu Noble (xfce4-panel 4.18.4, amd64)**.

**Before:** minimized windows show a small (16px) icon in the group popup menu, active windows show full size.  
**After:** all icons in the group popup menu are the same size.

---

## Quick Install (Recommended)

Download `libtasklist-patched.deb` from [Releases](../../releases) and install:

```bash
sudo dpkg -i --force-overwrite libtasklist-patched.deb
xfce4-panel -q && sleep 1 && xfce4-panel &
```

> ⚠️ Only works on **xfce4-panel 4.18.4**, **amd64**, **Ubuntu Noble / Linux Mint 22 XFCE**.  
> Check your version: `xfce4-panel --version`

---

## Build From Source

If you want to compile it yourself, follow these steps exactly.

### Step 1 — Enable source repositories

```bash
sudo sed -i 's/^# deb-src/deb-src/' /etc/apt/sources.list
sudo apt update
```

If `apt source` still fails, check Mint's repo file:

```bash
grep "deb-src" /etc/apt/sources.list.d/official-package-repositories.list
```

If no deb-src lines exist:

```bash
sudo sed -i '/^deb /p;s/^deb /deb-src /' /etc/apt/sources.list.d/official-package-repositories.list
sudo apt update
```

### Step 2 — Download the source

```bash
cd ~
apt source xfce4-panel
cd xfce4-panel-4.18.4
```

### Step 3 — Create fake intltool scripts

The build system requires intltool but it's not available. Create stubs:

```bash
sudo bash -c 'echo -e "#!/bin/bash\necho 0.51.0" > /usr/local/bin/intltool-update'
sudo bash -c 'echo -e "#!/bin/bash\nexit 0" > /usr/local/bin/intltool-merge'
sudo bash -c 'echo -e "#!/bin/bash\nexit 0" > /usr/local/bin/intltool-extract'
sudo chmod +x /usr/local/bin/intltool-update
sudo chmod +x /usr/local/bin/intltool-merge
sudo chmod +x /usr/local/bin/intltool-extract
```

### Step 4 — Patch configure to skip intltool version check

```bash
cd ~/xfce4-panel-4.18.4
sed -i 's/configure: error: Your intltool is too old/echo "skipping intltool check"/' configure
sed -i 's/intltool-update: command not found/true/' configure
```

### Step 5 — Download missing dev headers manually

Dev packages are not available in the repos. Download and extract them:

```bash
cd /tmp

# libwnck headers
wget "http://mirrors.kernel.org/ubuntu/pool/main/libw/libwnck3/libwnck-3-dev_40.1-1_amd64.deb" -O libwnck-3-dev.deb

# xfce dev headers
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libxfconf-0-dev_4.18.1-1build3_amd64.deb" -O libxfconf-0-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libxfce4ui-2-dev_4.18.4-1build4_amd64.deb" -O libxfce4ui-2-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libxfce4util-dev_4.18.1-2build3_amd64.deb" -O libxfce4util-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libxfce4panel-2.0-dev_4.18.4-1ubuntu0.1_amd64.deb" -O libxfce4panel-2.0-dev.deb

# gtk and related headers
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libgtk-3-dev_3.24.41-4ubuntu1_amd64.deb" -O libgtk-3-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libpango1.0-dev_1.54.0+ds-1_amd64.deb" -O libpango-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libatk1.0-dev_2.52.0-1build1_amd64.deb" -O libatk-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libgdk-pixbuf-2.0-dev_2.42.10+dfsg-3ubuntu3_amd64.deb" -O libgdk-pixbuf-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libcairo2-dev_1.18.0-3build1_amd64.deb" -O libcairo-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libglib2.0-dev_2.80.0-6ubuntu3_amd64.deb" -O libglib-dev.deb
wget "https://launchpad.net/ubuntu/+archive/primary/+files/libharfbuzz-dev_8.3.0-2build1_amd64.deb" -O libharfbuzz-dev.deb
```

Extract all headers and `.pc` files:

```bash
mkdir -p /tmp/devheaders

for deb in libwnck-3-dev.deb libxfconf-0-dev.deb libxfce4ui-2-dev.deb \
           libxfce4util-dev.deb libxfce4panel-2.0-dev.deb libgtk-3-dev.deb \
           libpango-dev.deb libatk-dev.deb libgdk-pixbuf-dev.deb \
           libcairo-dev.deb libglib-dev.deb libharfbuzz-dev.deb; do
  dpkg-deb -x /tmp/$deb /tmp/devheaders/ 2>/dev/null
done

sudo cp -r /tmp/devheaders/usr/include/* /usr/include/ 2>/dev/null
sudo cp -r /tmp/devheaders/usr/lib/x86_64-linux-gnu/pkgconfig/*.pc \
  /usr/lib/x86_64-linux-gnu/pkgconfig/ 2>/dev/null || true
sudo cp -r /tmp/devheaders/usr/share/pkgconfig/*.pc \
  /usr/share/pkgconfig/ 2>/dev/null || true
```

### Step 6 — Create missing linker symlinks

```bash
cd /usr/lib/x86_64-linux-gnu

sudo ln -sf libwnck-3.so.0 libwnck-3.so
sudo ln -sf libxfce4panel-2.0.so.4 libxfce4panel-2.0.so
sudo ln -sf libxfce4util.so.7 libxfce4util.so
sudo ln -sf libgtk-3.so.0 libgtk-3.so
sudo ln -sf libgdk-3.so.0 libgdk-3.so
sudo ln -sf libpangocairo-1.0.so.0 libpangocairo-1.0.so
sudo ln -sf libpango-1.0.so.0 libpango-1.0.so
sudo ln -sf libharfbuzz.so.0 libharfbuzz.so
sudo ln -sf libatk-1.0.so.0 libatk-1.0.so
sudo ln -sf libgdk_pixbuf-2.0.so.0 libgdk_pixbuf-2.0.so
sudo ln -sf libxfconf-0.so.3 libxfconf-0.so
sudo ln -sf $(ls libxfce4ui-2.so.* 2>/dev/null | head -1) libxfce4ui-2.so
```

### Step 7 — Apply source patches

```bash
cd ~/xfce4-panel-4.18.4/plugins/tasklist
```

**Fix 1** — Remove forced mini icon for group popup menu:
```bash
sed -i 's/if (type == CHILD_TYPE_GROUP_MENU || size < WNCK_DEFAULT_ICON_SIZE)/if (size < WNCK_DEFAULT_ICON_SIZE)/' tasklist-widget.c
```

**Fix 2** — Fix compile error (M_PI → G_PI):
```bash
sed -i 's/2 \* M_PI/2 * G_PI/' tasklist-widget.c
```

**Fix 3** — Disable icon fading for minimized windows via xfconf.  
First find your tasklist plugin ID:
```bash
xfconf-query -c xfce4-panel -lv | grep -i task
```
Then set (replace `plugin-6` with your actual ID):
```bash
xfconf-query -c xfce4-panel -p /plugins/plugin-6/minimized-icon-lucency -n -t int -s 100
```

### Step 8 — Compile

```bash
cd ~/xfce4-panel-4.18.4/plugins/tasklist

CFLAGS=$(pkg-config --cflags libxfce4panel-2.0 libxfce4ui-2 gtk+-3.0 libxfconf-0 2>/dev/null)
LIBS=$(pkg-config --libs libxfce4panel-2.0 libxfce4ui-2 gtk+-3.0 libxfconf-0 2>/dev/null)

gcc -shared -fPIC \
  -D_GNU_SOURCE \
  -DWNCK_I_KNOW_THIS_IS_UNSTABLE \
  $CFLAGS \
  -I/usr/include/glib-2.0 \
  -I/usr/lib/x86_64-linux-gnu/glib-2.0/include \
  -I/usr/include/pango-1.0 \
  -I/usr/include/harfbuzz \
  -I/usr/include/cairo \
  -I/usr/include/gdk-pixbuf-2.0 \
  -I/usr/include/atk-1.0 \
  -I/usr/include/gtk-3.0 \
  -I/usr/include/xfce4/libxfce4ui-2 \
  -I/usr/include/libwnck-3.0 \
  -I/usr/include/xfce4 \
  -I/usr/include/xfce4/xfconf-0 \
  -I../../ \
  -I../../common \
  tasklist.c tasklist-widget.c \
  $LIBS \
  -L/usr/lib/x86_64-linux-gnu -lwnck-3 \
  -o libtasklist.so

ls -la libtasklist.so
```

### Step 9 — Install

```bash
sudo rm /usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libtasklist.so
sudo cp libtasklist.so /usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libtasklist.so
xfce4-panel -q && sleep 1 && xfce4-panel &
```

### Step 10 — Package as .deb (optional, for other machines)

```bash
mkdir -p ~/libtasklist-patched/DEBIAN
mkdir -p ~/libtasklist-patched/usr/lib/x86_64-linux-gnu/xfce4/panel/plugins

cp ~/xfce4-panel-4.18.4/plugins/tasklist/libtasklist.so \
  ~/libtasklist-patched/usr/lib/x86_64-linux-gnu/xfce4/panel/plugins/libtasklist.so

cat > ~/libtasklist-patched/DEBIAN/control << EOF
Package: libtasklist-patched
Version: 4.18.4-1
Architecture: amd64
Maintainer: xfce
Depends: xfce4-panel
Description: Patched xfce4-panel tasklist plugin
 Fixes group menu icon size for minimized windows.
 For xfce4-panel 4.18.4 on Ubuntu Noble / Linux Mint 22 XFCE.
EOF

cat > ~/libtasklist-patched/DEBIAN/postinst << EOF
#!/bin/bash
xfce4-panel -r 2>/dev/null || true
EOF
chmod +x ~/libtasklist-patched/DEBIAN/postinst

dpkg-deb --build ~/libtasklist-patched ~/libtasklist-patched.deb
ls -la ~/libtasklist-patched.deb
```

Install on another machine:

```bash
sudo dpkg -i --force-overwrite libtasklist-patched.deb
```

---

## What was changed

Only one line in `plugins/tasklist/tasklist-widget.c` (line ~690):

```c
// Before:
if (type == CHILD_TYPE_GROUP_MENU || size < WNCK_DEFAULT_ICON_SIZE)
    pixbuf = wnck_window_get_mini_icon (window);

// After:
if (size < WNCK_DEFAULT_ICON_SIZE)
    pixbuf = wnck_window_get_mini_icon (window);
```

The original code always forced group popup menu items to use the 16px mini icon (`CHILD_TYPE_GROUP_MENU`), regardless of panel size. Removing that condition makes the menu use the same full-size icon as the taskbar buttons.

---

## Notes

- After a system update that upgrades `xfce4-panel`, reinstall the `.deb` or redo Steps 7–9.
- Only `libtasklist.so` is replaced — all other panel plugins are untouched.
- Tested on Linux Mint 22 XFCE (Ubuntu Noble base), xfce4-panel 4.18.4, amd64.
