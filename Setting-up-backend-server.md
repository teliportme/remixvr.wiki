To setup backend server, follow the steps below.

1. Create a new server with Ubuntu 18.04 on any cloud platform. Create a new user called `ubuntu` as non root user.
2. Run the following commands
  ```bash
  sudo apt update
  sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools zlib1g-dev
  ```
3. Install pyenv `curl https://pyenv.run | bash`
4. Install python 3.6.4 `pyenv install 3.6.4`
5. Use python 3.6.4 `pyenv global 3.6.4`
6. Install virtualenv `pip install virtualenv`
7. Create new folder called remixvr `mkdir remixvr`
8. Setup virtualenv 
```bash
cd remixvr
virtualenv env
source env/bin/activate
```
9. Copy remixvr content to server and install requirements using `pip install -r requirements/dev.txt`.
10. Install uwsgi `pip install uwsgi`
11. Setup a new service `sudo vi /etc/systemd/system/remixvr.service`
12. Copy the following contents in the file. ([Reference](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uswgi-and-nginx-on-ubuntu-18-04)).
_If you're setting up staging and production on the same server make sure to update `remixvr.sock` value in remixvr.ini and setup appropriate nginx setting._

```ini
[Unit]
Description=uWSGI instance to serve remixvR
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/remixvr
Environment="PATH=/home/ubuntu/remixvr/env/bin"
ExecStart=/home/ubuntu/remixvr/env/bin/uwsgi --ini remixvr.ini

[Install]
WantedBy=multi-user.target
```

13. Run the following commands.
```bash
sudo systemctl start remixvr
sudo systemctl enable remixvr
```
14. Check if it's running by `sudo systemctl status remixvr`
15. Setup nginx to run with uwsgi. And setup letsencrypt ([Reference - from step 6](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uswgi-and-nginx-on-ubuntu-18-04))
To install nginx use the following.
```
sudo apt update
sudo apt install nginx
```

## Setting up database
1. [Install postgres](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04) and create a new database named `remixvr`.
2. Create a new user with with password as mentioned in the above article.Make sure the password is also set inside psql by using `ALTER USER db_username PASSWORD 'new_password'` command
3. We'll use this user to access our database
4. Create a `.env` file in `remixvr` parent directory and add `DATABASE_URL` with database connection url with the format mentioned [here](http://flask-sqlalchemy.pocoo.org/2.3/config/#connection-uri-format).
5. Restart remixvr service `sudo systemctl restart remixvr`
6. Setup database `flask db upgrade`
6. Test everything is working propertly by accessing the api
