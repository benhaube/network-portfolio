<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :brands-google-drive:&ensp;Google Drive Mount

1.  Place the`rclone.conf` file in the `~/.config/rclone` directory.

    ``` ini { .mono-title title="~/.config/rclone/rclone.conf" linenums="1" }
    --8<-- "rclone-gdrive.conf"
    ```

2.  Place the `.desktop` file in the `~/.config/autostart` directory.

    ``` desktop { .mono-title title="~/.config/autostart/mount-rclone.desktop" linenums="1" }
    --8<-- "mount-rclone.desktop"
    ```
