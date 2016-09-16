## Zimbra installation hints

It's not uncommon to find that Zimbra's MTA (mail transfer agent) server does not start, most likely due to another smtp server running on the machine. The only fix is to stop the other server, as you can't change Zimbra's primary smtp port. To do that:

1. Find the process information using that port with the command below, which should return a line ending in something like “1691/master”. The first string, "1691", is the process id, and the second string, "master", is the short name of the command.

     netstat -anp | grep :25

2. Find the detailed command information using the command below.

     ps -f -q 1691

This will return something like the line below.

     UID         PID   PPID  C STIME TTY          TIME CMD
     root     100860      1  0 08:34 ?        00:00:00 /opt/zimbra/postfix/libexec/master -w


3. Restart the server using the commands below.

     su - zimbra
     /opt/zimbra/bin/xmcontrol restart

This will produce something like the following output.

    Host centosvm.corp.emc.com
        Stopping vmware-ha...skipped.
            /opt/zimbra/bin/zmhactl missing or not executable.
        Stopping zmconfigd...Done.
        Stopping zimlet webapp...Done.
        Stopping zimbraAdmin webapp...Done.
        Stopping zimbra webapp...Done.
        Stopping service webapp...Done.
        Stopping stats...Done.
        Stopping mta...Done.
        Stopping spell...Done.
        Stopping snmp...Done.
        Stopping cbpolicyd...Done.
        Stopping archiving...Done.
        Stopping opendkim...Done.
        Stopping amavis...Done.
        Stopping antivirus...Done.
        Stopping antispam...Done.
        Stopping proxy...Done.
        Stopping memcached...Done.
        Stopping mailbox...Done.
        Stopping logger...Done.
        Stopping dnscache...Done.
        Stopping ldap...Done.
    Host centosvm.corp.emc.com
        Starting ldap...Done.