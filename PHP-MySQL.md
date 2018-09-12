
	sudo apt-get install apache2

	sudo systemctl  enable  apache2

	sudo systemctl  restart  apache2

	sudo apt-get install php7.0-mysql php7.0-curl php7.0-json php7.0-cgi  php7.0 libapache2-mod-php7.0

	sudo apt-get install mysql-server mysql-client

	user and pass root


sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf

chinh bind-address  tu 127.0.0.1 --> 0.0.0.0 ---> de cho phep tat ca cac IP



 mysql -uroot -proot
 
 create database sensorDtb;
 
 create user 'sensorlog'@'localhost' identified by 'sensorlog12345';
 
 grant all privileges on sensorDtb.* to 'sensorlog'@'localhost';
 
 GRANT ALL PRIVILEGES ON sensorDtb.* TO 'sensorlog'@'%' IDENTIFIED BY 'sensorlog12345';
 
 flush privileges;

	sudo systemctl restart mysql;

	sudo systemctl status mysql;

change owner cua /var/log/html/ de chep code cho de ( user la ubuntu (amazoncloud))

	cd /var/www/html/
	sudo chown -R ubuntu: .

	


code php test

////Connect to local database
$connected_dtb = mysqli_connect("localhost", "sensorlog", "sensorlog12345", "sensorDtb");
if (!$connected_dtb) {
    $conn_status['dbconnect_status'] = 'failed';
    $conn_status['status'] = mysqli_connect_errno() . PHP_EOL;
    $conn_status['more_info'] = mysqli_connect_error() . PHP_EOL;
    echo (json_encode($conn_status));
    die(); //Exit
}



