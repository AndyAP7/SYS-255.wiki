To create groups in Linux, I use the command:
groupadd (name of group)

To add people to the group:
usermod -aG (name of group) (person you want to add to group)

To change permissions for files and directories for people, we use chmod and chgrp commands to change those permissions. Except that's not all we type. For example, we typed chmod o-rwx to remove reading, writing, and executing permissions for other users. Chmod is short for change mode, and chgrp is short for change group. 