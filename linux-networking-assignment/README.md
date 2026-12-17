# Linux & Networking Assignment

Environment: Ubuntu on WSL (Windows Subsystem for Linux)


## Task 1 – Users, groups and permissions

### Commands used

```bash
sudo groupadd dev                                          # create group "dev"
sudo useradd -m -s /bin/bash jonas                         # create user "jonas" with home directory
sudo usermod -aG dev jonas                                 # add "jonas" to group "dev"
sudo mkdir /srv/project                                    # create a directory
echo "Projekto failas" | sudo tee /srv/project/notes.txt   # create a file
sudo chown -R jonas:dev /srv/project                       # owner: jonas, group: dev
sudo chmod 770 /srv/project                                # dir: rwx for owner and group, none for others
sudo chmod 660 /srv/project/notes.txt                      # file: rw for owner and group, none for others
```

### Result

```
$ ls -ld /srv/project
drwxrwx--- 1 jonas dev 4096 Dec 17 20:39 /srv/project

$ sudo ls -l /srv/project
-rw-rw---- 1 jonas dev 16 Dec 17 20:39 notes.txt
```

### Explanation

- `770` on the directory: the owner and the group can read, write and enter it; others have no access.
- `660` on the file: the owner and the group can read and write it; others have no access.
- Permission digits: r = 4, w = 2, x = 1. The order is owner, group, others.

## Task 2 – ping and traceroute

TODO

## Task 3 – netstat and ifconfig

TODO

## Task 4 – SSH server with key-based authentication

TODO

## Task 5 – Firewall (iptables)

TODO
