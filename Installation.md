## This installation is eligible for EP-2018
**Master** : PC that in robot body

**Slave**  : Your PC

This EP using Ubuntu 16.04.3 both of **Master** and **Slave**

For **Master**, we use `eros` as **username** and `robot-name` as **pc name**

**Example** : `eros@fulan` -- `eros` as **username** and `fulan` as **pc name**

### Setting Up LAN Connection
1. Enable `Desktop Sharing` for Controlling in **Master**
2. Install `openssh-server` for ssh in **Master**
3. Install `screen` for ssh running in background in **Master**
4. `chmod +x *` inside `/env` for running environment from ssh in **Master**
5. Enable sudo without password `sudo visudo` , in **Master**
   Insert following script:
```
eros ALL=(ALL) NOPASSWD: ALL
%sys ALL=(ALL) NOPASSWD: ALL
```
### ssh-keygen for ssh without password in **Slave**
Change `ip_robot` with ip of robot.
```
# ssh-keygen
# ssh-copy-id -i ~/.ssh/id_rsa.pub ip_robot
# ssh-add
# ssh ip_robot

to register another robot, repeat it from ssh-copy-id (don't overwrite ssh-keygen)
```
### Remove modemmanager for non-root access ttyUSB in **Master**
```
# sudo apt-get remove modemmanager
# sudo usermod -a -G dialout eros
# sudo init 6
```
### Setting Up Background Run Application in **Master**
We use `screen` to run this platform in background mode
```
# sudo apt-get update
# sudo apt-get install screen
```
### Setting Up Catkin Build in **Master**
instead using catkin_make, we use catkin build to build our workspace
```
# sudo apt-get update
# sudo apt-get install python-catkin-tools
```

### Setting Up Editor

We use sublime-text for editor and run through ssh

**Slave** Installation
1. Install sublime-text
```
# wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
# echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
# sudo apt-get update
# sudo apt-get install sublime-text
```
2. Setting-Up Sublime package
```
# git clone https://github.com/randy3k/RemoteSubl.git rsub
# mv rsub/ ~/.config/sublime-text-3/Packages/rsub
```

**Master** Installation
1. Setting-Up Package
```
# sudo wget -O /usr/local/bin/rmate \https://raw.github.com/aurora/rmate/master/rmate
# sudo chmod a+x /usr/local/bin/rmate
```

### Inserting Files to Master and Slave
**Master**
```
/param
/reborn_ws
/env
```
**Slave**
```
/ew
```

### Setting in **Slave**

Insert `/ew` to **PATH**
```
# echo 'export PATH=$PATH:~/ew/' >> ~/.bashrc
# source ~/.bashrc
# sudo apt-get install php php-xml
```

### Edit your hosts in **Slave**
```
# sudo nano /etc/hosts
```
Put your `ip_robot` and `robot-name` to use ssh with robot name as hostname

Example : `10.42.43.44 tigreal`

**Documented by Khilmi 2018**