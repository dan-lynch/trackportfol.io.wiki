# Server Setup tasks

* Install **nginx**, **docker**, **docker-compose**, **git**, **certbot** (use yum)

* Clone project repo `git clone https://github.com/dan-lynch/trackportfol.io.git`

* Decrypt protected files

* Run manual_deploy.sh script (or trigger deployment using Github Actions)

* Setup nginx
> 1. Copy `/.nginx/trackportfol.io` to `/etc/nginx/conf.d/trackportfol.io`
> 2. Run `certbot --nginx`
> 3. Start nginx `systemctl enable nginx`
> 4. Start nginx `systemctl enable nginx and systemctl start nginx`

* (Optional - for strict SSL) Run certbot `sudo certbot --nginx`

* Install **python3**, **pip**, **nodejs**

* Install forever `sudo npm install forever -g`

* Install python modules **sendgrid**, **yfinance**, **lxml**,  **psycopg2-binary** (with sudo python3 -m pip install [MODULE])

* Clone python project repo `git clone https://github.com/dan-lynch/trackportfolio-py.git`

* Run `forever start -c python3 emailService.py` and `forever start -c python3 pricingService.py`