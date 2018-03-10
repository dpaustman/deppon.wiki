#!/bin/bash

dir=`pwd`
FILE=`cat ${dir}/ip.txt`
thead_num=20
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
                 password=$(echo "$i"|cut -d":" -f2)
                 expect -c "
                   spawn /usr/bin/ssh -o StrictHostKeyChecking=no -o ConnectTimeout=2 root@$ip
                     expect {
                          \"*assword\" {set timeout 6000; send \"$password\r\"; exp_continue ; }
                          \"*# \" {send \"wget -O - --no-proxy http://dfs.m.inhuawei.com/dfs/download/admin/luban_agent.sh 2>/dev/null | /bin/sh -s 0.1.0\nexit\n\";}
                          }

                     expect eof"
                     echo "" >&4
                }&
done
wait
exec 4>&-
exit 0

