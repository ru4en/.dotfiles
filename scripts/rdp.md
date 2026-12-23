# rdp
Usage: rdp [host] [-m safe|avc|legacy|fast] [-c client] [-n] [-v] [--no-tunnel]
Config: rdp.toml ([defaults] and [hosts.NAME]); keys: hostname user domain remote_port
ssh_tunnel unlock_session client mode network cert fullscreen dynamic_resolution
clipboard extra_args. Modes: safe=/gfx:rfx /gdi:sw, avc=/gfx:AVC444 /gdi:sw,
legacy=-gfx /gdi:sw, fast=/gfx /gdi:hw. Old 'gfx' key is ignored.
If app windows are missing: try -m safe, then -m avc, then -m legacy.
