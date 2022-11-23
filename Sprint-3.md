| To Do | Doing | Done | Automate Tested |
|-------|-------|------|-----------------|
|-|-|เพิ่มสีพื้นหลังเพื่อให้ง่ายต่อการอ่าน (ของหมอ)| ✓ |
|-|-|เพิ่มสีพื้นหลังเพื่อให้ง่ายต่อการอ่าน (ผู้ดูแล)| ✓ |
|-|-|เพิ่ม handle เมื่อใส่วันที่ก่อนหน้าวันนี้ เพราะไม่สามารถจองย้อนหลังได้| ✓ |
|-|-|เพิ่ม handle เมื่อใส่เวลาไม่ถูกต้อง ใส่เกิน 24 ชั่วโมง หรือไม่ถูกแพทเทิ้ล| ✓ |

## Shell Script autosetup ✓
### Supported Linux
- <code><img height="20" src="https://avatars.githubusercontent.com/u/33972111?s=200&v=4"></code> Red Hat Enterprise Linux 8
- <code><img height="20" src="https://seeklogo.com/images/C/CentOS-logo-61929B91AB-seeklogo.com.png"></code> CentOS 8, 9
- <code><img height="20" src="https://cdn.iconscout.com/icon/free/png-256/aws-1869025-1583149.png"></code> Amazon Linux 2
- <code><img height="20" src="https://www.xilinx.com/content/xilinx/en/products/design-tools/embedded-software/ubuntu/_jcr_content/root/parsysFullWidth/xilinxflexibleslab/xilinxflexibleslab-parsys/xilinxcolumns_149128/childParsys-2/xilinximage.img.png/1629757312962.png"></code> Ubuntu 22.04 LTS
- <code><img height="20" src="https://www.shareicon.net/data/128x128/2015/09/16/101872_debian_512x512.png"></code> Debian (request sudo if you install clean debian)
#### 📕 Solution 1 Add user data on create ec2  
- Go to Advanced details  
<img height="200" src="https://cdn.discordapp.com/attachments/1008942139268419584/1032761818017431562/unknown.png"><a></a>  
- Copy this command and paste to user data
```bash
#!/bin/bash
curl https://raw.githubusercontent.com/P3TCH/minimize-dental-clinic/main/ec2_userdata.sh -o ec2_userdata.sh && chmod +x ec2_userdata.sh && bash ec2_userdata.sh
```
<img height="400" src="https://cdn.discordapp.com/attachments/1008942139268419584/1032761981268136066/unknown.png"><a></a>  
- and Launch instance  
.  
.  
#### 📕 Solution 2 Create ec2 defualt
- Launch instance first
- ssh to server and run this command on terminal
```bash
curl https://raw.githubusercontent.com/P3TCH/minimize-dental-clinic/main/install.sh -o install.sh && sudo chmod +x install.sh && bash install.sh
```
## Manual Setup
#### 1. if you not have git install git first
- MacOS (Using homebrew)
```shell
brew install git
```
- Windows (Using scoop)
```shell
scoop install git
```
- REHL8
```shell
sudo dnf update && sudo dnf install git
```
- CentOS 8 or 9, Amazon Linux 2
```shell
sudo yum update && sudo yum install git
```
- Ubuntu, Debian
```shell
sudo apt update && sudo apt install git
```
#### 2. install screen
- MacOS (Using homebrew)
```shell
brew install screen
```
- Windows Not found
- REHL8
```shell
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm -y
sudo dnf install screen -y
```
- CentOS 8 or 9, Amazon Linux 2
```shell
sudo yum install epel-release -y
sudo yum install screen -y
```
- Ubuntu, Debian
```shell
sudo apt install screen -y
```
#### 3. install node (Recommended version 16 and above.)
- MacOS, Windows
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
nvm install 16
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```
- REHL8
```shell
curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo dnf install -y nodejs
```
- CentOS 8 or 9, Amazon Linux 2
```shell
curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo yum install -y nodejs
```
- Ubuntu, Debian
```shell
curl -sL https://deb.nodesource.com/setup_16.x | sudo bash -
sudo apt -y install nodejs
```
#### 4. install mariadb
- MacOS (Using homebrew)
```bash
brew install mariadb
mysql.server start
brew services start mariadb
```
- Windows (Using scoop)
```bash
scoop install mariadb
mariadb --console
```
- REHL8
```bash
sudo dnf install mariadb-server
sudo systemctl start mariadb.service
sudo systemctl enable mariadb.service
```
- CentOS, Amazon Linux
```bash
sudo yum install mariadb-server
sudo systemctl start mariadb.service
sudo systemctl enable mariadb.service
```
- Ubuntu, Debian
```bash
sudo apt install mariadb-server
sudo systemctl start mariadb.service
sudo systemctl enable mariadb.service
```

#### 5. import table to mariadb (dentist.sql)
```bash
git clone https://github.com/P3TCH/minimize-dental-clinic.git
cd minimize-dental-clinic
sudo mysql -e "CREATE DATABASE dentist"
sudo mysql -e "FLUSH PRIVILEGES"
sudo mysql -e "SET PASSWORD FOR 'root'@'localhost' = PASSWORD('123456')"
sudo mysql -u root -p123456 dentist < dentist.sql
```
#### RUN SERVER
#### 6. Run node server
```bash
cd ~/minimize-dental-clinic/server
rm -rf node-modules
sudo npm install -g npm@8.19.2
npm install
screen -dmS mini node ~/minimize-dental-clinic/server/app.js #windows not use screen run "node ~/minimize-dental-clinic/server/app.js"
```

#### 7. Website run at port 8080 (You can change port in file app.js)
```bash
http://localhost:8080
```

## Container
Ubuntu setup enviroment