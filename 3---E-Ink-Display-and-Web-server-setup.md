# **Before you start:** <br>

Before you try anything, I created a pip requirements files with all the packages I have used to make the project work, try installing them using: <br>

pip install -r requirements.txt<br>


## **E-ink display setup** <br>

-follow the instructions from this link for what to install and test the display <br>
[Display Instructions](https://www.waveshare.com/wiki/7.5inch_e-Paper_HAT)

## **Web Server**

-I followed the instructions from this tutorial, I will be pointing out the changes I made on each step, please take a look at it and set it up accordingly. <br>
[Web server setup](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04)
<br>
**Step 2**<br>
cd ~/myproject = cd /home/pi/e_paper_dashboard/www <br>
source myprojectenv/bin/activate = source dashenv/bin/activate <br>

**Step 4** <br>
in the service file, it should look like this, change the user if your user is not pi<br>
[Service]<br>
User=pi<br>
Group=www-data<br>
WorkingDirectory=/home/pi/e_paper_dashboard/www<br>
Environment="PATH=/home/pi/e_paper_dashboard/www/dashenv/bin"<br>
ExecStart=/home/pi/e_paper_dashboard/www/dashenv/bin/gunicorn --workers 3 --bind unix:Dashweb.sock -m 007 wsgi:app <br>

**Step 5** <br>
-your site project file should look like this <br>
`server {`<br>
    `listen 80;`<br>
    `server_name localhost your_ip_address;`<br>
<br>
    `location / {`<br>
        `include proxy_params;`<br>
        `proxy_pass http://unix:/home/pi/e_paper_dashboard/www/Dashweb.sock;`<br>
    `}`<br>
`}`<br>


That's it, once you complete the steps your server should be working <br>

-Go to the settings.html file and modify the action of the form -> action = "http://your_ip_address/" <br>

-try out submitting your values



