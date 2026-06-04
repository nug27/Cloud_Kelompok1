### Management Server Credential:


- Create VM and set the assigned VMnet on NAT mode so the VM live behind the host device. This is so that when host device connect to wifi with captive portal (login page),
the VM doesn't need to relogin. Using bridged mode treat the VM as separate device with it's own mac address, forcing relogin on captive porta. Same credential can't be used
by multiple sessions at the same time.

hostname: cloudstack-management
username: management
password: g12026

- VMnet on NAT mode will put two things for it to work, which are NAT gateway and a virtual adapter. NAT gateway act as a virtual router to process and translate packet from
outside network into the VM internal network. the virtual adapter is just an identification badge for host device so VM can communicate with host locally. 
  
Subnet ip: 192.168.126.0/24
NAT gateway address: 192.168.126.2
Virtual adapter address: 192.168.126.1
VM address: 192.168.126.3

- For convenience, install openSSH and enable ssh. use "sudo systemctl enable --now ssh" to auto-start openSSH on boot.
- To let SSH login as root securely, utilize public SSH key instead of root user password. First, generate the key from powershell using :
```
ssh-keygen -t <type of algorithm> -f <path to store the key> -C "key label" -> ssh-keygen -t ed25519 -f ~/.ssh/ed25519_adi -C "k1-cloud-adi" 
```
- Then add password if wanted. Open the .pub file and copy the line.
```
cat ~/.ssh/ed25519_adi.pub
```
- if you previously have VM with the same ip, remove the SSH footprint of the old VM first, otherwise you can't SSH to the new VM.
```
ssh-keygen -R <ip address>
```
- Paste the line into /root/.ssh/authorized_keys file inside VM (SSH with regular user first). Dont forget to limit the permission of .ssh folder and the authorized_keys file so SSH doesn't ignore them.
```
sudo chmod 700 /root/.ssh
sudo chmod 600 /root/.ssh/authorized_keys
```
- Register the VM into vscode SSH config file.
```
Host cloudstack-management
  HostName 192.168.126.3
  User root
  IdentityFile ~/.ssh/ed25519_adi
```

SSH key label: k1-cloud-adi
algorithm: ed25519
SSH key password: g1adi
key file name: ed25519_adi, edd25519_adi.pub


### How to Configure Cloudstack Management:


- You would need two things installed, cloudstack-management which is the main cloudstack program for management server, and mysql-server that act as a database to store
information regarding cloudstack.

1. install mysql database & cloudstack management.
```bash
# add repository
mkdir -p /etc/apt/keyrings
wget -O- http://packages.shapeblue.com/release.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/cloudstack.gpg > /dev/null
echo deb [signed-by=/etc/apt/keyrings/cloudstack.gpg] http://packages.shapeblue.com/cloudstack/upstream/debian/4.22 / > /etc/apt/sources.list.d/cloudstack.list
# installation
apt-get update -y
apt-get install cloudstack-management mysql-server
sudo systemctl enable --now mysql
```

2. Configure the behaviour of mysql database. the config file is inside "/etc/mysql/mysql.conf.d/mysqld.conf".
```yaml
[mysqld]
server_id = 1
sql-mode="STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION,ERROR_FOR_DIVISION_BY_ZERO,NO_ZERO_DATE,NO_ZERO_IN_DATE,NO_ENGINE_SUBSTITUTION"
innodb_rollback_on_timeout=1  # rollback the entire transaction if database timeout instead of just the current command
innodb_lock_wait_timeout=600  # lock the row that is being edited for 600 seconds
max_connections=1000
log-bin=mysql-bin             # turn on binary logging
binlog-format = 'ROW'         # log the data changed instead of the command that change it
```
restart mysql using "systemctl restart mysql" to apply the change.
It is also recommended to setup password for mysql root user.
```bash
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'YourNewStrongPassword'; # g12026 will be used as the password for mysql root user
FLUSH PRIVILEGES;
exit
```

3. Deploy the database.
```bash
# template
sudo cloudstack-setup-databases <username>:<password>@<hostname> --deploy-as=<root_username>:<root_password> -i <management_server_ip>
# final command
sudo cloudstack-setup-databases cloud:g12026@localhost --deploy-as=root:g12026 -i 192.168.126.3
sudo cloudstack-setup-management
sudo systemctl enable --now cloudstack-management
# username:password@hostname -> the credential of mysql being used by cloudstack to talk to database.
# root_username:root_password -> the credential of mysql root user. the password can be left blank if mysql and management server are in the same device.
```



### Configure Nginx to bridge connection between tester and compute server



1. Install nginx.
```bash
sudo apt install nginx
```
- The way nginx work is that you have to create a configuration file that will be stored inside "etc/nginx/sites-available/". To apply a config file,
you need to add shortcut/symlink inside "etc/nginx/sites-enabled/" so nginx can load the config file. There is already a config file named "default" and a symlink tied to it. 
You need to delete that shortcut using :
```bash
sudo rm /etc/nginx/sites-enabled/default
```

2. Create configuration file and add symlink to it. Then restart nginx
```bash
sudo nano /etc/nginx/sites-available/cloudstack-proxy
sudo ln -s /etc/nginx/sites-available/cloudstack-proxy /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```



### How to Configure Local Compute Server



- You would need these programs installed :
cloudstack-agent, qemu-kvm, libvirt-daemon-system, libvirt-clients, bridge-utils, cpu-checker
Almost all of those programs would be automatically installed alongside cloudstack-agent. the only thing you need to install manually alongside it is bridge-utils.

1. install cloudstack-agent and other necessary programs.
```bash
sudo apt install cloudstack-agent bridge-utils
```
- The network interface we use earlier (ens33) is not bridge. guest VM need a bridge so it can attach its address into that bridge and access internet.

2. Change the yaml file on "etc/netplan/" to add bridge interface called cloudbr0 that use ens33 to reach outside network.
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
  bridges:
    cloudbr0:
      interfaces: [ens33]
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.126.3/24
      routes:
        - to: default
          via: 192.168.126.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
      parameters:
        stp: false
        forward-delay: 0
```
Use "sudo netplan try" to apply the new netplan config.

3. Configure "/etc/libvirt/libvirtd.conf" to make libvirt daemon listen to TCP port 16509.
```conf
listen_tls = 0
listen_tcp = 1
tcp_port = "16509"
auth_tcp = "none"
mdns_adv = 0
```
Then add --listen argument to "etc/default/libvirtd" so libvirt daemon start listening to port assigned in config file.
```
LIBVIRTD_ARGS="--listen"
```
Then open "/etc/libvirt/qemu.conf" to bind qemu VNC to all interface instead of 127.0.0.1 address.
```
vnc_listen = "0.0.0.0"
```

4. Disable AppArmor so that it wont block libvirt.
```bash
sudo ln -s /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/
sudo ln -s /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper /etc/apparmor.d/disable/
sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.libvirtd
sudo apparmor_parser -R /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper
```
Then disable systemd socket so libvirtd can listen to TCP port without conflict with systemd.
```bash
sudo systemctl stop libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
sudo systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
sudo systemctl start libvirtd
sudo systemctl start cloudstack-agent
```



### How to Configure Local Storage Server



- You would need these programs installed :
nfs-kernel-server, nfs-common, chrony
nfs-common is already included inside nfs-kernel-server so no need for manual installation.

1. Install nfs-kernal-server and other necessary programs.
```bash
sudo apt install nfs-kernel-server chrony
```

2. create primary and secondary folder at "/exports/" and set the appropriate access.
```bash
sudo mkdir -p /export/primary
sudo mkdir -p /export/secondary
sudo chmod -R 777 /export
```

3. Configure NFS bouncer inside "/etc/exports".
```
/export/primary *(rw,async,no_root_squash,no_subtree_check)
/export/secondary *(rw,async,no_root_squash,no_subtree_check)
```

4. Apply and start NFS engine alongside chrony.
```bash
sudo exportfs -arv
sudo systemctl enable nfs-kernel-server
sudo systemctl restart nfs-kernel-server

sudo systemctl enable --now chrony
sudo chronyc tracking
```

5. Download and unpack system VM from Apache.
```bash
sudo /usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt \
-m /export/secondary \
-u http://download.cloudstack.org/systemvm/4.22/systemvmtemplate-4.22.0-x86_64-kvm.qcow2.bz2 \
-h kvm -F
```



### How to Download Image



1. Download the image manually in VM.
```bash
wget https://github.com/cirros-dev/cirros/releases/download/0.6.2/cirros-0.6.2-x86_64-disk.img -O /tmp/cirros.img
```

2. Create a temporary web server to serve the downloaded image.
```bash
cd /tmp
python3 -m http.server 8000
```

3. Use the temporary webserver URL to create template.






























































































































































































#### zone specs :
DNS1: 8.8.8.8
internal DNS1: 8.8.8.8

#### pod specs :
gateway: 172.16.100.1
netmask: 255.255.255.0
start ip: 172.16.100.10
end ip: 172.16.100.20

#### host spec :
wsl ip: 172.16.100.2 ($ ip addr show eth0)
hostname: wsl ip
host username: root
host password: admin123

