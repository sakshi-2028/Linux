# Practice — Users & Permissions

> Run all destructive exercises in a test VM.

## Users & groups

1. Create a user `tester` with home directory, `/bin/bash` shell, and add them to the `sudo` group.
2. Verify `tester`'s UID, GID, and group membership with `id`.
3. Set `tester`'s password and expire it — they should be forced to change it at next login.
4. Lock the account, then unlock it.
5. Create a new group `devs`. Add `tester` to `devs` without removing them from `sudo`.
6. From `/etc/passwd`, list every user with a "real" home directory (`/home/...`).
7. Delete `tester` along with their home and mail spool.

## Permissions — octal mastery

8. What is the octal for `rwxr-x---`? For `rw-r--r--`?
9. Create `~/playground/secret.txt`. Set permissions so ONLY you can read and write.
10. Create `~/playground/share.sh`. Owner can rwx, group can rx, others have nothing.
11. Recursively change a directory to `750` everywhere.
12. Set your `umask` so that newly created files default to `640`.

## chown & chgrp

13. Create a file owned by `root:root`. Then transfer ownership to `tester:devs` in one command.
14. Recursively give ownership of `/srv/web` to `www-data:www-data`.

## Special bits

15. Create a directory `/srv/team`. Make it group-owned by `devs` with **setgid** so that any new file created inside automatically belongs to `devs`.
16. Create a shared scratch directory `/srv/scratch` where everyone can write, but only the file's owner can delete their own files.
17. Find all setuid binaries on the system. Are any unexpected?
18. Find all world-writable files in `/etc`. Should any exist?

## sudo

19. Show what your current user is allowed to run with sudo.
20. Why does `sudo echo "x" >> /etc/foo` fail? Fix it without using a shell wrapper.
21. Write a `sudoers` drop-in that lets the `devs` group restart `nginx` without a password — but only nginx.
22. What's the difference between `sudo -i` and `sudo su`?

## SSH key permissions

23. Generate a new Ed25519 key. Confirm the permissions of `~/.ssh/` and the new key are `700` and `600`.
24. If `id_ed25519` is `644`, what error will ssh give you? Reproduce and fix.

➡️ Next: [04-processes-services.md](04-processes-services.md)
