Disclaimer: it is assumed you are working in Ubuntu.
# Master not receiving messages from DBMS
If the DBMS and master processes are starting but not sending out messages to the slaves for a while, you can speed up the process by killing the DBMS process and deleting the message queue.
1. View the message queues with `ipcs`.
2. Delete the one you're using by finding its ID and running `ipcrm -q id`.
# RPCs not registering
You need to run `rpcbind` if it isn't already.