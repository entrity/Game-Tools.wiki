# Download

To download the game, you must use wine to install Steam and then launch Steam. The game will be downloaded to `<wine-steam-root>/steamapps/common/King's Quest Collection`

# Steam with desktop

Using a steam desktop seems to be the only way to get my touchscreen to work with King's Quest.

wine steam explore /desktop=kq,1024x768

# Dosbox without steam

To have a decent window size, modify `dosbox.conf` in `<wine-steam-root>/steamapps/common/King's Quest Collection/dosbox-0.63`, then run dosbox *without* Steam:

```bash
# In linux bash...
cd "~/.wine/drive_c/Program Files (x86)/Steam/steamapps/common/King's Quest Collection/dosbox-0.63"
wine dosbox.exe
# In wine shell... (assuming SteamWindows symlinks to your steam root)
mount c /home/<username>/SteamWindows
c:
cd steama~1/common/king~1/kq6
sierra.exe # can't run dokq6.exe b/c dosbox will complain that windows is needed
```

## Automatically mount drive

Edit `dosbox.conf`:

```
[autoexec]
# Lines in this section will be run at startup.
mount c "/home/markham/.wine/drive_c/Program Files (x86)/Steam/steamapps/common/King's Quest Collection"
c:
cd kq6
```