`apt-get install net-tools`

`netstat -pant`


> Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:9001            0.0.0.0:*               LISTEN      4772/bitcoind   
tcp        0      0 0.0.0.0:9002            0.0.0.0:*               LISTEN      4772/bitcoind   
tcp        0      0 172.17.0.2:59378        54.190.57.49:9002       ESTABLISHED 4772/bitcoind   
tcp6       0      0 :::9002                 :::*                    LISTEN      4772/bitcoind  