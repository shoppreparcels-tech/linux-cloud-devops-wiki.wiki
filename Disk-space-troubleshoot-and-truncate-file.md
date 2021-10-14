````
sudo du --max-depth=1 -ah /

````



````
df -Th     ### T = type of file, h = Human readable
sudo du -sh *
````

````
cd /var/log/
ls -lrth
ls -lrth | grep g
````

####Now truncate the file , truncating a file means removing the file contents without deleting the file
If some process is using that file , and if you delete that file, then you need to create that file again and need to reload that service again, so better to go for truncate option

````
cd /directory/
> error.log


du -sh error.log
````

