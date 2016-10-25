## Zimbra installation hints

It's not uncommon to find that Zimbra's MTA (mail transfer agent) server does not start, most likely due to another smtp server running on the machine. If this happens, you will see the following output lines when you start or restart zimbra.

        Starting mta...Failed.
    Starting saslauthd...done.
    postfix failed to start

The only fix is to stop the other server, as you can't change Zimbra's primary smtp port. To do that:

1. Find the process information using that port with the command below, which should return a line ending in something like `108600/master`. The first string, `108600`, is the process id, and the second string, `master`, is the short name of the command.

      * `netstat -anp | grep :25`

2. Find the detailed command information using the command  `ps -f -q 108600`. This will return something like the lines below.

   *   `UID         PID   PPID  C STIME TTY          TIME CMD`
   *   `root     100860      1  0 08:34 ?        00:00:00 /opt/zimbra/postfix/libexec/master -w`

3. Stop the service. In this case, as root, run `service postfix stop`.

3. Restart the server using the commands below.

    * `su - zimbra`
    * `/opt/zimbra/bin/zmcontrol restart`

The second command should produce something like the following output.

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
        Starting zmconfigd...Done.
        Starting dnscache...Done.
        Starting logger...Done.
        Starting mailbox...Done.
        Starting memcached...Done.
        Starting proxy...Done.
        Starting amavis...Done.
        Starting antispam...Done.
        Starting antivirus...Done.
        Starting opendkim...Done.
        Starting snmp...Done.
        Starting spell...Done.
        Starting mta...Done.
        Starting stats...Done.
        Starting service webapp...Done.
        Starting zimbra webapp...Done.
        Starting zimbraAdmin webapp...Done.
        Starting zimlet webapp...Done.
