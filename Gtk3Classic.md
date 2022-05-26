A package that restores some old GTK features to GTK 3.

Source: https://github.com/lah7/gtk3-classic

## Installing

```sh
sudo add-apt-repository ppa:lah7/gtk3-classic
# I ran sudo apt dist-upgrade here but it might not have been necessary
# sudo apt dist-upgrade
sudo apt update
sudo apt upgrade
```

## Uninstalling

Running `sudo add-apt-repository ppa:lah7/gtk3-classic` prints this message, containing instructions for uninstalling:

```
You are about to add the following PPA:
 
Patches to provide a more traditional experience to GTK+3.

Builds are provided WITHOUT WARRANTY. If you encounter issues with
specific applications, try re-installing the original GTK+3. Please
don't file bug reports to applications as this is unsupported, instead,
raise them as issues on our repository:

For details on patches, and any additional steps you may need to take:
https://github.com/lah7/gtk3-classic

If you wish to uninstall later:
    sudo apt-get install ppa-purge
    sudo ppa-purge ppa:lah7/gtk3-classic

 More info: https://launchpad.net/~lah7/+archive/ubuntu/gtk3-classic
Press Enter to continue or Ctrl+C to cancel
```

## Treeview Zebra Stripes
CSS snippets for adding zebra stripes to treeviews are here: https://github.com/lah7/gtk3-classic/wiki/Treeview:-Alternating-Colours-CSS
