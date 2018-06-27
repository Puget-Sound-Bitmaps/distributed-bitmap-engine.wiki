Disclaimer: it is assumed you are working in Ubuntu.
# Master not receiving messages from DBMS
If the DBMS and master processes are starting but not sending out messages to the slaves for a while, you can speed up the process by killing the DBMS process and deleting the message queue:
```bash
ipcrm -q $(ipcs | grep 666 | tr -s " " | cut -d ' ' -f 2)
```
# RPCs not registering
You need to run `rpcbind` if it isn't already.