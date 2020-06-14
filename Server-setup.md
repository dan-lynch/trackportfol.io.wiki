# Server Setup tasks

* Install **nginx**, **docker**, **docker-compose**, **git**, **certbot**

* Clone project repo git clone `https://github.com/dan-lynch/trackportfol.io.git`

* Stop Apache from running on startup `sudo systemctl disable apache2 && sudo systemctl stop apache2`

* Setup reverse proxy
> 1. Copy /.nginx/reverseproxy_nginx.conf to /etc/nginx/sites-available/trackportfol.io
> 2. Run certbot --nginx
> 3. Start nginx systemctl enable nginx

* Configure ufw firewall (enable, allow http/https/nginx)

* Lock down docker containers with: `iptables -I DOCKER-USER -i eth0 ! -s 172.20.0.1 -j DROP`

* Decrypt protected files

* Run manual_deploy.sh script (or trigger deployment using Github Actions)

* Start reverse proxy `systemctl enable nginx and systemctl start nginx`

***

> Note: If having network errors, may have to unlock Docker containers network access by running:
>
> `iptables -D DOCKER-USER -i eth0 ! -s 172.20.0.1 -j DROP`
>
> Remember to re-add rule afterwards with:
>
> `iptables -I DOCKER-USER -i eth0 ! -s 172.20.0.1 -j DROP`