#!/bin/bash

dir=`pwd`
FILE=`cat ${dir}/ip.txt`
for i  in ${FILE}
do
ip=$(echo "$i" cut -d":" -f1)
password=$(echo "$i"|cut -d":" -f2) 
expect -c "

spawn /usr/bin/ssh-copy-id -i /root/.ssh/id_rsa.pub root@$ip 

    expect {

        \"*yes/no*\" {send \"yes\r\";exp_continue}

        \"*password*\" {send \"$password\r\";exp_continue}

        \"*password*\" {send \"$password\r\";}
}
"
done


