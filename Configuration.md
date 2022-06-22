This page describes how to configure ALL the things!

## dconf

The `dconf` database is the centralized config store in [[GNOME]] 3. It stores key-value data in a binary format.

To edit the dconf database, use the CLI `gsettings`, the GUI `dconf-editor`, or the "low-level" CLI `dconf` (the latter is not recommended since it doesn't check values against the types in the schema).

To see all user-altered key-value pairs, run `dconf dump /`. This works because `dconf` does not explicitly store keys until you set them; if a key is not in the database when it is read, its default value is fetched from the schema.

## ~/.config
Application config files usually go in `~/.config`. Examples:

- `~/.config/redshift.conf`

## gconf

`gconf` seems to be the deprecated predecessor to `dconf`. The GUI editor is called "Configuration Editor".

## X11

Some X applications, notably [[XScreenSaver]], have config in `/usr/share/X11/app-defaults`.