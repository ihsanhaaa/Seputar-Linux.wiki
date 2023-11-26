`sudo apt update`

`sudo apt install default-jdk`

`sudo groupadd tomcat`

`sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`

`cd /tmp`

`curl -O paste_the_copied_link_here` or `wget paste_the_copied_link_here` 

link download https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.65/bin/

`sudo mkdir /opt/tomcat`

`sudo tar xzvf apache-tomcat-*tar.gz -C /opt/tomcat --strip-components=1`

`cd /opt/tomcat`

`sudo chgrp -R tomcat /opt/tomcat`

`sudo chmod -R g+r conf`

`sudo chmod g+x conf`

`sudo chown -R tomcat webapps/ work/ temp/ logs/`

`sudo update-java-alternatives -l`

`sudo nano /etc/systemd/system/tomcat.service`

download https://drive.google.com/file/d/1rbchrGbs0aUVbMC0Hp2-5ysVSHQXskM8/view?usp=sharing

`sudo systemctl daemon-reload`

`sudo systemctl start tomcat`

`sudo systemctl status tomcat`

`sudo ufw allow 8080`

Open in web browser `http://server_domain_or_IP:8080`

sudo systemctl enable tomcat

***

Sumber: https://www.digitalocean.com/community/tutorials/install-tomcat-9-ubuntu-1804
