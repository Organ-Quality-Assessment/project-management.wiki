Caddy is an extensible, cross-platform, open-source web server written in Go. It handles a lot of configuration for you, including automatic HTTPS with Let's Encrypt and automatic renewal.

On this page, we go through setting up Caddy on Oracle Linux.

By default, the Caddy package is not included in the Oracle Linux 8 default repo, so you will need to enable the special repository on your system.

`dnf install 'dnf-command(copr)'`

`dnf copr enable @caddy/caddy`

Once the repository is enabled, you can install the Caddy web server with the following command:

`dnf install caddy -y`

Once Caddy is installed, verify the Caddy version using the following command:

`caddy version`

Sample output:

`v2.5.1 h1:bAWwslD1jNeCzDa+jDCNwb8M3UJ2tPa8UZFFzPVmGKs=`

Next, start the Caddy service and enable it to start at system reboot:

`systemctl start caddy`

`systemctl enable caddy`

You can also check the status of the Caddy service using the following command:

`systemctl status caddy`

Now, open your web browser and access the Caddy web server using the URL http://your-server-ip. You should see the Caddy test page.