防火墙  systemctl status firewalld.service\
清理缓存  echo 3 > /proc/sys/vm/drop_caches\
替换  sed -i  's/zhouchao/zhou1chao1/g'  \`grep -rl 'zhouchao' ./\`\
超级权限  chattr -RV +i  /data01;lsattr  /data01\
修改编码方式  locale  LANG=en_US.UTF-8\