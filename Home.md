#!/bin/bash

dir=`pwd`
FILE=`cat ${dir}/ip.txt`
for i  in ${FILE}
do
ip=$(echo "$i"| cut -d":" -f1)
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
#!/bin/bash

dir=`pwd`
FILE=`cat ${dir}/ip.txt | uniq`
thead_num=3
tmp_fifo_file="/tmp/$$.fifo"
mkfifo $tmp_fifo_file
exec 4<>$tmp_fifo_file
rm -f $tmp_fifo_file
for ((i=0;i<$thead_num;i++))
do
        echo ""

done >&4

for i in $FILE
do
        read -u4
                {
                 ip=$(echo "$i"|cut -d":" -f1)
                 passwd=$(echo "$i"|cut -d":" -f2)
                 sshpass -p $passwd ssh -o StrictHostKeyChecking=no -o ConnectTimeout=2 root@$ip "pwd"
                     echo "" >&4
                }&
done
wait
exec 4>&-
exit 0



