
This script requires rclone, sudo, and passwordless sudo. In a [cloudbox](https://github.com/Cloudbox/Cloudbox) environment all this will be in place already.

Requires `./etc/fuse.conf` to have

`# Allow non-root users to specify the allow_other or allow_root mount options.`

`user_allow_other`