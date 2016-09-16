## Zimbra installation hints

It's not uncommon to find that Zimbra's MTA (mail transfer agent) server does not start, most likely due to another smtp server running on the machine. The only fix is to stop the other server, as you can't change Zimbra's primary smtp port. To do that:

1. Find the process information using that port with the command below, which should return a line ending in something like “1691/master”. The first string, "1691", is the process id, and the second string, "master", is the short name of the command.

    netstat -anp | grep :25

2. Find the detailed command information using the command below.

    ps -f -q 1691.
    