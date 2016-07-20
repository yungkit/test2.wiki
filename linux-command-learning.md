根据时间删除文件
1.find / -mtime +n -exec rm -rf {} 
先执行文件查找，然后再执行rm命令
 
2.
find . -ctime +3 -type f | xargs rm -rf