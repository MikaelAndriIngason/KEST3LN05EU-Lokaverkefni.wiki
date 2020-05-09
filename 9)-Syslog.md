**Rsyslog server configuration**
> $ sudo nano /etc/rsyslog.conf

![syslogconf](https://github.com/MikaelAndriIngason/KEST3LN05EU-Lokaverkefni/blob/master/Screenshots/rsyslog_conf.PNG)

***

**Rsyslog client configuration**
> $ sudo nano /etc/rsyslog.conf

![syslogclientconf](https://github.com/MikaelAndriIngason/KEST3LN05EU-Lokaverkefni/blob/master/Screenshots/rsyslog_conf_client.PNG)

***

**Rsyslog status**
> $ netstat -4altunp | grep 514

![rsyslogstatus](https://github.com/MikaelAndriIngason/KEST3LN05EU-Lokaverkefni/blob/master/Screenshots/rsyslog_listening.PNG)

***

**Client logs**  
![clientproof](https://github.com/MikaelAndriIngason/KEST3LN05EU-Lokaverkefni/blob/master/Screenshots/rsyslog_proof.PNG)