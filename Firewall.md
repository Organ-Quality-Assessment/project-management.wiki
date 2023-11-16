On Oracle compute instance, you need to open ports with firewall rules for them to be accessible.

Check the ports are available:

```
nmap -p 80 <ip_address>
nmap -p 443 <ip_address>
```

Even when they are open from nmap perspective, you still need the firewall rules.

```
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
sudo firewall-cmd --permanent --zone=public --add-port=443/tcp
sudo firewall-cmd --reload
```

With AWS, a similar thing can be configured from the console for the ec2 instance.