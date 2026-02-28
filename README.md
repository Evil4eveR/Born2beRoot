# Born2beroot

*This project has been created as part of the 42 curriculum by ymarmoud.*

## Description
**Born2beroot** is a system administration project designed to introduce the fundamentals of **virtualization** and server hardening. The goal is to set up a strictly configured virtual machine (VM) using **Debian** (or CentOS) without a graphical interface. 

The project focuses on:
* **Security:** Implementing a strict password policy, sudo restrictions, and a UFW firewall.
* **Storage Management:** Using **LVM (Logical Volume Management)** to create an encrypted partitioning scheme.
* **Services:** Configuring an SSH service on a non-standard port and ensuring **AppArmor** is running.
* **Automation:** Writing a Bash monitoring script that broadcasts system health data to all logged-in users at regular intervals via `cron`.

## Instructions

### 1. Installation & Configuration

#### VirtualBox and Partition LVM

* Install the latest stable version of **Debian** in VirtualBox/UTM.
* During partitioning, select **Guided - use entire disk and set up encrypted LVM** for no bonus, **Manual** for the bonus.
* Configure the hostname as `[your_login]42`.

#### Linux Command 
***Enter the following commands***

* Switch to root User
`su`

* Install sudo package
`apt install sudo`

* Check the version and verify instalation
`sudo -V`

* Creating a new user
`sudo adduser [username]`

* Creating a new group
`sudo addgroup [groupname]`

* Update the system
`sudo apt update`

* Install OpenSSH server
`sudo apt install openssh-server`

* Verify the instalation
`sudo service ssh status`

* Configuring SSH  
	1. `nano /etc/ssh/sshd_config`  
		Find the #Port 22  
		Change to: Port 4242  
		Find: #PermitRootLogin prohibit-password  
		Change to: PermitRootLogin no  
	2. `nano /etc/ssh/ssh_config`  
		#Port 22 -> Port 4242  
	3. `sudo service ssh restart`

* Install UFW package
`sudo apt install ufw`
Once the instalation is complete, Enable UFW
`sudo ufw enable`

### 2. Running the Monitoring Script
To ensure the script runs every 10 minutes (as per project requirements):
1. create a script file named monitoring.sh `nano monitoring.sh`
2. Move your script to a secure location: `sudo mv monitoring.sh /usr/local/bin/`.
3. Give it execution permissions: `sudo chmod +x /usr/local/bin/monitoring.sh`.
4. Open the root crontab: `sudo crontab -e`.
5. Add the following line at the bottom:  
`*/10 * * * * /usr/local/bin/monitoring.sh`

### 3. Submission
Generate the signature of your virtual disk for the `signature.txt` file:
* **Linux/macOS:** `shasum [your_vm_name].vdi`
* **Windows:** `certUtil -hashfile [your_vm_name].vdi sha1`

## Resources

### References
* [Introduction to LVM | Linux Academy](https://www.youtube.com/watch?v=dMHFArkANP8&list=PLAoA-usw1t-4sIlwNXKS2RIn0ZBx4VQhn): Video about System Administrator 
* [The Debian Administrator's Handbook](https://debian-handbook.info/browse/stable/): The primary guide for Debian configuration.
* [LVM Documentation](https://wiki.debian.org/LVM): Detailed info on Logical Volume Management.
* [UFW Guide](https://help.ubuntu.com/community/UFW): Simple firewall configuration basics.
* [Sudoers Manual](https://man7.org/linux/man-pages/man5/sudoers.5.html): Rules for defining sudo privileges.

### AI Usage
AI (Gemini) was utilized during this project for the following specific tasks:
* **Script Debugging:** Assisted in troubleshooting the `monitoring.sh` script, specifically resolving issues where the `wall` command produced no visible output and refining the `awk` commands for disk usage calculation.
* **Technical Explanations:** Used to clarify the conceptual differences between `apt` and `aptitude` to prepare for the oral defense.
