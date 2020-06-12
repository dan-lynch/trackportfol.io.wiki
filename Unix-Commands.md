# Helpful Unix Commands

`sudo apt update`

`sudo apt upgrade`

***

`sudo ufw allow OpenSSH`

`sudo ufw allow 'Nginx Full'`

`sudo ufw enable`

***

`adduser <user>`

`usermod -aG sudo <user>`

`rsync --archive --chown=<user:<user> ~/.ssh /home/<user>`

***

`sudo systemctl status nginx`

`sudo systemctl restart nginx`

***

`sudo chown -R $USER:$USER /var/www/<dir>/html`

`sudo chmod -R 755 /var/www/<dir>`

`sudo ln -s /etc/nginx/sites-available/trackportfol.io /etc/nginx/sites-enabled/`

***

`sudo snap install --beta --classic certbot`

`sudo certbot --nginx`

***

`sudo apt install php-fpm`

`sudo systemctl restart php7.4-fpm`

***

`sudo apt update`

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

`sudo apt update`

`apt-cache policy docker-ce`

`sudo apt install docker-ce`

`sudo usermod -aG docker ${USER}`