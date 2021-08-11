# Installation
Even though this plugin itself is desktop platform independent, some false installation of Obsidian or Git breaks the plugin. 

## Plugin installation

### From within Obsidian
Go to "Settings" -> "Community plugins" -> "Browse", search for "Obsidian Git", install and enable.

### Manual
1. Download `obsidian-git-<latest-version>.zip` from the [latest release](https://github.com/denolehov/obsidian-git/releases/latest)
2. Unpack the zip in `<vault>/.obsidian/plugins/obsidian-git`
3. Reload Obsidian (CTRL + R)
4. Go to settings and disable safe mode
5. Enable `Obsidian Git`


## Windows
### Git installation
Make sure you have `3rd-party software` access enabled.

[[https://github.com/denolehov/obsidian-git/blob/master/windows-installation.png]]

**For additional advice on using Obsidian Git for the tech unfamiliar take a look at `foreveryone#6438`'s great [tutorial](https://github.com/gitobsidiantutorial/obsidian-git-tut-windows/blob/main/README.md)**

## Linux
### Obsidian installation
Known **supported** package managers:
- [Flatpak](https://flathub.org/apps/details/md.obsidian.Obsidian)
- AppImage

Known **not supported** package managers
- Snap (Snap puts Obsidian in kind of a sandbox, so that Obsidian can't access Git)

If you installed Obsidian a while ago via **Flatpak** and it doesn't work please run the following snippet.

```
$ flatpak update md.obsidian.Obsidian
$ flatpak override --reset md.obsidian.Obsidian
$ flatpak run md.obsidian.Obsidian
```
[Source of this snippet](https://github.com/flathub/md.obsidian.Obsidian/issues/5#issuecomment-736974662)

## MacOS
Nothing specific.