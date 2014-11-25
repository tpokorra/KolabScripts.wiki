Links
-----

Useful links:
* https://rtcamp.com/tutorials/mail/postfix-debugging/
* https://rtcamp.com/tutorials/mail/postfix-queue/

Useful commands:

    mailq
    postfix flush
    postqueue -i <MAILID>

Error: emails stuck in queue
----------------------------
/var/log/maillog shows:

    timed out while receiving the initial server greeting

This happens when sending emails should connect to amavis. 

After a reboot of the whole machine, the emails were sent.
