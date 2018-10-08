This is annoying issue when you are trying to start your CLI and there's an existing port is being used. 
Even you restart it or quit the CLI the port is still persistent.

To fix this, terminate the port by force:

OSX:
When you run you will notify which PID is being run, terminate that PID
$ kill -9 [PID]

If still persist

- run the nestat to find the port that's running
$ netstat -anp tcp | grep 3000

 - find the PID  that's using the port and kill the port
$ kill -9 [PID]