
sudo date -s "Thu Aug 25 16:16:00 UTC 2016"
sudo hwclock -w

0.Prepair
-update
    Update packet install
	sudo apt-get update
-Cach Sua loi only lock file /var/lib/dpkg/lock  bang cach enable rw sd card ( mount rw) 
( neu ko lam cai nay se bi loi : W: Not using locking for read only lock file /var/lib/dpkg/lock)
  
  sudo mount / -o remount,rw
  
  
1.Cai PHP va Apache2 (https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md)

	sudo apt-get install apache2 php5 libapache2-mod-php5 -y
	
 - reload and restart lai apache2 --> de nhan PHP
	sudo /etc/init.d/apache2 reload
	sudo /etc/init.d/apache2 restart
 -change owner cua var/www/html ---> tu root sang pi ( de de dang tao file hon( ko can quyen sudo root)
	cd /var/www/html/
	sudo chown pi: .

 -sau khi deploy web len RPI change mod cac folder trong data ve 777 de dam bao viec ghi file cmd va log dc OK
 	cd /var/www/html/data
	chmod 777 system/
	chmod 777 manual/
	chmod 777 config/
	chmod 777 log/
	chmod 777 schedule/


	
 -test php  
   nano test.php
   
   coppy code here and save
     <?php phpinfo(); ?>
	 
	 
	 
2.Cai mySQL tren rasp
	
 - cai mysql server ( cai mysql server va php mysql package)
		
		sudo apt-get install mysql-server php5-mysql -y
 - nhap pass cho user root la root ( username : root     pass: root)
 
 - dang  nhap user root : -u(user) -p(pass)
		mysql -uroot -proot
 - tao data base :
 		mysql> create database xilodtb;
 -change sang database moi tao
		mysql> use xilodtb;
 -tao account cho database xilodtb
		mysql>create user 'admin'@'localhost' identified by 'admin';
 -grant quyen cho account nay 
		mysql> GRANT ALL PRIVILEGES ON xilodtb.* to 'admin'@'localhost';
 - flush cac quyen da grant o tren( tat ca cac quyen)
		mysql> flush privileges;
 -KEt thuc tao database
		mysql> exit;

		
		
 -Mac dinh mysql khong cho access tu ip ben ngoai ma chi cho acces tu local (vi ly so secure).---> neu tu ben ngaoi
 acess vo se bi bao la Ip ko duoc phep truy cap
  **** Cau hinh de my sql nhan duoc acess tu ( moi IP)******
  
	-chinh lai conf cua msql trong /etc/mysql/my.cnf  tim  dong bind-address (default la 127.0.0.1) 
		--> chinh lai la 0.0.0.0 de listen tu tat ca cac IP--> luu lai
	-load lai conf cho mysql : 
			sudo service mysql reload
			sudo service mysql restart
	-grant quyen duoc acces tu ip bat ky cho user admin
			GRANT ALL PRIVILEGES ON xilodtb.* TO 'admin'@'%' IDENTIFIED BY 'admin';
			flush privileges;
	( neu muon chi dinh IP chi cho IP 192.168.1.7 connect : GRANT ALL PRIVILEGES ON xilodtb.* TO 'admin'@'192.168.1.7' IDENTIFIED BY 'admin';flush privileges;)
			
*************************************************************************************************************
-sua loi fatal : not found msqli --> neu da cai goi 	php5-mysql  thi loi nay la do apche php chua load duoc thu vien
chay cmd de load lai thu vien
			sudo service mysql reload
			sudo service mysql restart





****************************************************************************

	
 - test msql and PHP	
			-First, I'll create a new MySQL user and give it access to a test database so that I'm not using MySQL's root user. 
			Heading back to the MySQL command line with:
    
					mysql -uroot -ppassword (replace with actual password)

			-Create a new database:
					mysql> create database test;

			-Create a new user with local privileges:
					mysql> create user 'pi'@'localhost' identified by 'raspberry';

			-Allow full access to the 'test' database:
					mysql> grant all privileges on test.* to 'pi'@'localhost';

			-Clean up:
					mysql> flush privileges;
					mysql> quit;

			-Now to create a PHP script to test the connection to the test database using the new user:
					cd /var/www
					nano testmysql.php
			- copy code below
			<%php
			//Try connection
			$db=mysqli_connect('localhost', 'pi', 'raspberry', 'test') or die ("Failed to connect: " . mysqli_error());
			echo "Connected OK.";
			// Clean up
			mysqli_close($db);
			?>
		

3.Cai java cho rpi:
-cai java 7 oracle
	sudo apt-get install oracle-java7-jdk
-cai cac thu vien IO cho java bao gom cac bo thu vien IO va RS232 (http://pi4j.com/) hay (https://github.com/Pi4J/pi4j)
	curl -s get.pi4j.com | sudo bash

4.Cai Jasson Lib parse json for C 

http://www.digip.org/jansson/
http://jansson.readthedocs.io/en/latest/gettingstarted.html#compiling-programs-that-use-jansson

wget http://www.digip.org/jansson/releases/jansson-2.7.tar.bz2

giai nen 
	tar xvjf filename.tar.bz2
 
vao thu muc chua src
	./configure
	make
	make check
	sudo make install
jansson 2.x ho tro pkg-config

  pkg-config --cflags --libs jansson
-->ret : -I/usr/local/include -L/usr/local/lib -ljansson

// =====sua loi  libjansson.so.4: cannot open shared object file ( neu gap) ========================

LIBJANSSON.SO.4: CANNOT OPEN SHARED OBJECT FILE: NO SUCH FILE OR DIRECTORY

Execute this

       sudo echo “/usr/local/lib” > /etc/ld.so.conf.d/usr_local.conf
	   
	   //neu bi permisson denined thi chay
	   sudo sh -c "echo '/usr/local/lib' >> /etc/ld.so.conf.d/usr_local.conf"

and

       sudo /sbin/ldconfig



5.cai libcurl --> ho tro httppost
chep src vao va build sau do install tuong tu (4)
giai nen 
	tar xvjf filename.tar.bz2
	
	./configure
	make
	make test
	sudo make install	
	
pkg-config --cflags --libs libcurl

--> ret -I/usr/local/include -L/usr/local/lib -lcurl 




(4)(5) sau khi cai xong --> usr/local/lib  --> file so
							usr/local/include -->header

							
							


============================//======================
huong dan  giai nen tar.bz2
tar xvjf filename.tar.bz2
Which will untar it to the current directory. Normally (99% of the time) it will create it's own subdirectory so you don't need to worry about that.
Just so you know:
tar - Tape ARchiver
And the options:
x - extract
v - verbose output (lists all files as they are extracted)
j - deal with bzipped file
f - read from a file, rather than a tape device


huong dan nen

tar -zcvf archive-name.tar.gz directory-name
-z : Compress archive using gzip program
-c: Create archive
-v: Verbose i.e display progress while creating archive
-f: Archive File name
// xem huong dan intall va build thu vien trong thu muc cua thu vien 


// 4-5 co the cai bang apt-get


//======================//=============================

6.Su dung Netbean de code cho RPI

-cai dat build host :
 Right click project--> properties -->Build-->Project defaults ---> Build host --> ... cau hinh build host nhu ssh
-them thu vien : co 2 cach 

  +cach 1 : neu thu vien khong qua phuc tap chi bao gom header va so thi 
			Right click project--> properties -->Build-->linker -->libraries-->(click)...-->Debug-librarys
			-->Add options -->other option --> insert parameter linker to libray (-L <path to lib file> -l<ten lib bo chu lib o dau>) vd:
					-L/usr/local/lib -lcurl
				
			--> neu khi build bao loi khong thay header file --> chua co header file trong /usr/local/include tim va chep header file vao day
			hoac them vao cmd -I<path to header directory> trong muc other option o tren.Vi du
					-I/usr/local/include -L/usr/local/lib -ljansson
	 
	+cach 2 : Neu thu vien co ho tro pkg-config thi vao muc 
				Right click project--> properties -->Build-->linker->Compilation Line-->Additional Options-->...
				`pkg-config --cflags --libs jansson` 
				
				
				
				chu y bao gom ca dau ` `
	+ Co the su dung hon hop cach 1 va cach 2 cho 2 loai thu vien khac nhau
	
+ de add cung luc jansson va libcurl
 + `pkg-config --cflags --libs libcurl jansson`	
	
//===========================================================
7.Cai bo thu vien Wiring Pi
	sudo apt-get install git-core
+lay project ve su dung git
	git clone git://git.drogon.net/wiringPi
	cd wiringPi
	git pull origin
	./build
+ test thanh cong chua 
gpio -v
gpio readall
+

/*

NOTE: To compile programs with wiringPi, you need to add:
    -lwiringPi
  to your compile line(s) To use the Gertboard, MaxDetect, etc.
  code (the devLib), you need to also add:
    -lwiringPiDev
  to your compile line(s).

*/

//co the RPI enable boot terminal cong uart ---> co the control qua cong uart nhung 
project can su dung cong uart de giao tiep ( khong su dung terminal cmd) --> disbable chu nang nay  dung 
  sudo rasp-config
  
  9. Avangce Options --> A7.Serial --> Disable shell and kernal message
  
 //cong Uart /dev/ttyAMA0
 
 10.=============set up usb wifi --> wlan0
 -Just edit 
 
		sudo nano /etc/network/interfaces 
		
 -edit noi dung 
 
		auto wlan0
		iface wlan0 inet dhcp 
                wpa-ssid {ssid}
                wpa-psk  {password}
-vidu

	auto wlan0
		iface wlan0 inet dhcp 
                wpa-ssid SSID_wifi1
                wpa-psk  qwertyuiop
 
 -sudo ifdown wlan0
 -sudo ifup wlan0
 
 //===========================================================
 Chinh static Ip cho raspberry. ( chinh : /etc/network/interfaces  ---> ko dc su dung trong raspberry) -->
 thay bang chinh thong tin  trong		/etc/dhcpcd.conf
 
   sudo nano /etc/dhcpcd.conf
 
 sau do chinh lai noi dung nhu sau.(static ip 192.168.1.141 )

         interface eth0
         static ip_address=192.168.1.141/24
         static routers=192.168.1.1
         static domain_name_servers=192.168.1.1
//==================================================================

 11.Cau hinh RTC ds1307
 
 -Enable I2c :
 sudo raspi-config 
 
 Advange option / A7 I2c enable
 
 -i2c-tool to test  : 
		sudo apt-get install i2c-tools
 
 -test ds1307 HW --> neu nhan 0x68 --> OK :  
		sudo i2cdetect -y 1 
 
 
 //============test bang tay xem RTC ds1307 co chay ko============
 -add kernel ds1307 module driver
		sudo modprobe rtc-ds1307
 -run in super user bash ( de add them tb duoc)
		sudo bash
 -Khai bao them thiet bi ( ds1307 dia chi 0x68) tren duong truyen i2c 
		echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device 
-exit super user bash
		exit
-Kiem tra rtc-ds1307 chay ko bang 
	cmd read time tu rtc-ds1307
		sudo hwclock -r
	cmd write time hien tai vao ds1307
		sudo hwclock -w
	cmd kiem tra ngay gio hien tai
		date
//=============Set tu dong su dung RTC ds1307 khi khoi dong lai co 2 cach====

//Cach 1 :================chinh deviveTree luc boot
xem file word Pi with raspbian Jessie and install of RTC

Pi with raspbian Jessie and install of RTC 
Up until Jessie I have had no problems with an RTC install with Jessie my old methods did not work.
Checking forums found that this was indeed a problem, but after cobbling together information I have the following advice that is working for me.
All of my attempts to install were wound back and any symbolic links generated removed until basically at a fresh Jessie install.
Three main bits of information from Marcus 15, Gordon77, and the README file at the following file location  
Additional overlays and parameters are documented /boot/overlays/README, specifically at about line 290 for i2c-rtc information.

Jessie now supports out of the box RTC based on ds1307,ds3231,mcp7941x and three others, mine is based on the ds3231.

			a.	After having booted to Jessie UI screen configure basic data as required including enabling i2c, I then had it also boot to CLI but not required.
			b.	sudo nano /boot/config,txt
			c.	At the bottom of this file you should now see dtparam=i2c=on
			d.	For my ds3231 unit add the line dtoverlay=i2c-rtc,ds3231
			e.	Save and exit file
			f.	sudo nano /lib/udev/hwclock-set
			g.	comment out the lines 
				if [ -e /run/system/system ]; then
					exit 0
				fi
			h.	There is no need to add i2c-bcm2708,i2c-dev and rtc-ds1307 to the /etc/modules as before.
			i.	/etc/modprobe.d/raspi-blacklist.conf has nothing in it
			j.	I then got rid of the fake hwclock
					sudo apt-get remove –purge fake-hwclock
			k. 		sudo timedatectl set-ntp true
			l.Connected to web check date and time and write to RTC
					sudo hwclock –w
			m.Reboot and check date and time with 
					sudo timedatectl status

//==================================================
//Cach 2====================Bo qua cach nay, RTC bi loi trong debian jessie
			-Chinh sua module load  trong /etc/modules
			 --> de kernel tu dong modprobe module nay khi khoi dong lai
					sudo nano /etc/modules
			-Them vao dong cuoi cung  va save lai--> sau khi khoi dong lai kernel se tim va modprobe module nay:

				rtc-ds1307

			-De add them device ds1307 tu dong them vao bus i2c luc moi boot xong thi ta them vao truoc dong exit 0 trong
			thu muc /etc/rc.local
				sudo nano /etc/rc.local
			-Them vao ngay truoc  :exit 0 
				
				echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
				sudo hwclock -s
				date
				
				exit 0 #dong nay co san
				
			-sau do khoi dong lai.

//================App run as service luc khoi dong  su dung systemd ( cho debbian 8 tro len)=====================================
12.App run as service luc khoi dong  su dung systemd ( cho debbian 8 tro len)

-chep file tu thu muc /.netbeans/remote/raspberrypi.local/hbaocr-pc-Windows-x86_64/D/Project Xilo Heo/Raspberry Pi/NetbeanCode/xiloServiceFinal/d
ist/Debug/GNU-Linux/xiloservicefinal  ra thu muc /home/pi/
 
-tao file script service : xiloCtlservice.service trong  /lib/systemd/system/

	sudo nano /lib/systemd/system/xiloCtlservice.service
	
-chep vao noi dung sau	.Sau do luu lai
		
		
		[Unit]
		Description=Xilo_Control_Service

		[Service]
		WorkingDirectory=/home/pi/
		ExecStart=/home/pi/xiloservicefinal
		SyslogIdentifier=xiloCtlService
		Restart=on-failure
		RestartSec=5

		[Install]
		WantedBy=multi-user.target
		Alias=xiloCtlservice.service
		
		
-Tao symlink cho file xiloCtlservice.service trong /etc/systemd/system/multi-user.target.wants

	sudo ln -s /lib/systemd/system/xiloCtlservice.service /etc/systemd/system/multi-user.target.wants/xiloCtlservice.service
	
-Kiem tra status service

	systemctl status xiloCtlservice.service

-Enable service ( cho phep khoi dong luc boot)

	sudo systemctl enable xiloCtlservice.service

-start service

	systemctl start xiloCtlservice.service	

-stop service

	systemctl stop xiloCtlservice.service		

==============> test service ( bang cach kill service --> no se tu dong bat lai)

- tat service  ( the 6139 bang pid cua process ktra bang top)

		sudo kill -9 6139

- ktra lai status ( ta thay su 5s service tu chay lai)

		systemctl start xiloCtlservice.service
		
