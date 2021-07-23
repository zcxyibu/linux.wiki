jar包解压 jar -xvf hello.jar\
jar包压缩 jar -cvfoM hello.jar /zc\
防火墙  systemctl status firewalld.service\
清理缓存  echo 3 > /proc/sys/vm/drop_caches\
替换  sed -i  's/zhouchao/zhou1chao1/g'  \`grep -rl 'zhouchao' ./\`\
追加  sed -i  's/匹配行/a\追加内容'  file
超级权限  chattr -RV +i  /data01;lsattr  /data01\
修改编码方式  locale  LANG=en_US.UTF-8\
管道的应用  cat zc.txt |awk -F 'N' '{print $2}'|xargs echo $1|cut -d 'X' -f2|xargs echo $1|cut -d 'V' -f1\
查看系统版本  lsb_release -a\
定时任务 crontab -l    #50 15 * * * python /home/daedb/cctest/timeset/settime.py >> /home/daedb/cctest/timeset/settime1.log 2>&1 </dev/null
开机自启动 /etc/rc.d/rc.local \
磁盘读写速率:
> 写： dd if=/dev/sdl1 of=test.bin bs=5k count=100000 conv=fdatasync
>        （ dd if=/dev/zero of=test.bin bs=5k count=100000 conv=fsync）
>        (dd if=/dev/zero of=test.bin bs=5k count=100000)\
> 每次写入5k,写入1万次\
> 读： dd if=test.bin  of=/dev/null  

软链接 ln -s zc/ zc1  将zc软链接到zc1\
代理登录  ssh -C -f -N -g -L 29085:192.168.62.64:29085 rhino@10.45.150.171\
环境变量区别  \~/.bashrc 用户不一定登录，只要以该用户身份运行命令就行      \~/.bash_profile 只有用户登录才生效\
shell脚本多行注释  
> : '  
> 内容  
> '  

shell脚本多行打印  
> cat << HELP  
> 内容   
> help  
