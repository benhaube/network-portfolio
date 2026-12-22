<!-- 
Copyright (c) 2026 Benjamin Haube
SPDX-License-Identifier: ISC
-->

### :symbols-folder-key:&ensp;Encrypted Documents

1.  Open `kdewallet`, create a folder named `Passwords`, create an entry called `gocryptfspass`, and type in the password.
2.  Place the `.desktop` file in the `~/.config/autostart` directory.

    ``` desktop { .mono-title title="~/.config/autostart/mount-gocryptfs.desktop" linenums="1" }
    --8<-- "mount-gocryptfs.desktop"
    ```
