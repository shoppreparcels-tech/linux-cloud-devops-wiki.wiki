
### ssh to staging server where emailq deployed
 
````
$ ssh pulse@staging-app1                   
$ cd ~/nginx/staging/conf.d/
$ staging-ses.domain.com.com.conf OR $ staging-emailq.domain.com.com.conf



###pm2 ls   you can see pm2 service “emailq” getting restarting again and again

$ pm2 stop email
$ cd /home/pulse/shoppre/emailq/server
$ node app.js

###showing following error
###for fixing this error

cd /home/pulse/shoppre/emailq/server
nano app.js
#### Change port from 1024 to "other" 
$ cd ~/emailq/server
$ node app.js

###Error fixed now

cd ~/.emailq        
###And restart server
pm2 start emailq
cd ~/emailq/
npm i -g maildev && maildev`
pm2 reload email
Pm2 log emailq

[refer here](https://docs.google.com/document/d/1UDai3kCzItQtYcUiVLea5u1lfvw4CEK7LILHnvldUL0/edit)