# Zabbix & Slack for Monitoring & Alerts

Zabbix is an open-source network monitoring and management software that provides a centralized platform for monitoring the performance and availability of network resources, servers, applications, and services. It offers a wide range of features including monitoring, alerting, visualization, performance and capacity planning, fault management, and distributed monitoring. With Zabbix, users can monitor various devices and systems, both agent-based and agentless, and receive notifications and alerts based on predefined triggers and thresholds. The software provides a web-based interface for visualizing monitoring data through customizable dashboards, graphs, and reports. This enables users to analyze trends, identify issues, and make informed decisions. Zabbix also assists in capacity planning by analyzing historical data and predicting future resource requirements. It helps administrators proactively detect and manage faults, minimizing downtime and ensuring the smooth operation of network resources. The software supports distributed monitoring setups, allowing multiple Zabbix servers to collect and process monitoring data from different locations.

In summary, Zabbix is a powerful tool used by IT departments and administrators to monitor and manage the performance, availability, and health of networks, servers, and applications. It helps in proactive monitoring, fault management, capacity planning, and provides valuable insights through visualization and reporting.

# Zabbix Installation

To install Zabbix, one need to choose the integrations related to it. To start with, use the following link:

```plaintext
https://www.zabbix.com/download
```

The following page will appear:

![image.png](uploads/634a1254ce793dccd7d047d0fcdb7df7/image.png)There are three steps to install and use Zabbix:

## Step-1

#### Choose your platform

On the same web page, you will be able to see the following options table:

![image.png](uploads/920e8b743700b0d54dae682b9d159c50/image.png)

Choose the desired platforms, and install the file using as per the description in **Step-2**. I downloaded it with the following platforms:

* Zabbix 6.4
* Ubuntu
* OS 22.04 Jammy
* Zabbix Server, Frontend & Agent
* MySQL
* Apache

![image.png](uploads/1efc94cbf07229f9998f3881b2177bcc/image.png)

## Step-2

#### Install and configure Zabbix for your platform

##### a. Install Zabbix repository

```plaintext
wget https://repo.zabbix.com/zabbix/6.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.4-1+ubuntu22.04_all.deb
dpkg -i zabbix-release_6.4-1+ubuntu22.04_all.deb
apt update
```

##### b. Install Zabbix server, frontend, agent

```plaintext
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
```

##### c. Create initial database

```plaintext
mysql -uroot -p
# password
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user zabbix@localhost identified by 'password';
grant all privileges on zabbix.* to zabbix@localhost;
set global log_bin_trust_function_creators = 1;
quit;
```

On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

sudo zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix

Disable log_bin_trust_function_creators option after importing database schema.

```plaintext
mysql -uroot -p
# passwordset 
global log_bin_trust_function_creators = 0;
quit;
```

```plaintext
d. Configure the database for Zabbix server
```

Edit file /etc/zabbix/zabbix_server.conf

```plaintext
DBPassword=password
```

```plaintext
e. Start Zabbix server and agent processes
```

Start Zabbix server and agent processes and make it start at system boot.

```plaintext
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

##### f. Open Zabbix UI web page

The default URL for Zabbix UI when using Apache web server is [http://host/zabbix/](http://host/zabbix/)

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/5b9c32c6-7e76-478d-891e-7b6531f66a50)


<!--Username: Admin-->

<!--Password: zabbix-->

Following dashboard will appear upon login:


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/a8bd3c90-7ab1-4792-b574-f09c4d14c665)


\
Since my Zabbix Server is monitoring different machines, it is showing their respective statuses and triggers. As we installed **Zabix-Agent** in our linux machine hosting the **Zabbix-Server**, it's monitoring is done by default, which you can see in your **Monitoring \> Hosts** tab.

![image.png](uploads/2171f6d35639261c79fad44c3ab0166b/image.png)

## Monitoring Windows Machine

Zabbix agent is the process responsible for gathering data. You need to install it on the Windows machine that you want to monitor. Follow Zabbix agent installation instructions for Windows.

Open the following link in your favorite browser:

https://www.zabbix.com/download_agents#tab:44

the following web page will appear:

![image.png](uploads/9cd272b75e6ee0ab4eff5fae86a955eb/image.png)

Select the desired options and select DOWNLOAD button provided below.

Install the downloaded file, and open it. The following page will appear:

![image.png](uploads/40f34caa0970cefb7d5e48fcf2bd9315/image.png)

Follow the visual guidelines and details to continue installation:

![image.png](uploads/f18eaa0d1431561809d0c2e02a78fee4/image.png)

Provide the IP of Zabbix-Server (Linux) in the Zabbix server IP/DNS option and in the Server or Proxy active checks.

**Uncheck enable PSK!**

![image.png](uploads/d16fce9883704d9dd25078bd29667eb0/image.png)

![image.png](uploads/50ff58c198f2b34cd9eef3c67d2de4b2/image.png)

![image.png](uploads/c5235064831f35eb1638abe8a2b87e42/image.png)

![image.png](uploads/7d1788f4c51690bd8ecb23e97825f1ae/image.png)

Now open Windows Defender Firewall and chose "Allow an app or feature through Windows Defender Firewall"

<!--Allow another app > Browse.. > This PC > C > Program Files > Zabbix Agent > zabbix_agentd > open-->

Now move to your webpage of Zabbix, go to Monitoring\> Hosts \> Create Host. Following page will appear:

![image.png](uploads/faed7d613a30e78cf9a9140913dbaae1/image.png)

* Add a Hostname as desired
* Add templates, click templates group's select option, select "Templates/Operating systems" and "Windoes by Zabbix agent"
* Select Host Group "windows servers"
* Add interface, select agent, add windows machine's IP address

Go to Monitoring \> Hosts and see the added windows server. It's availability will be indicated by green icon of ZBX.

![image.png](uploads/a3578853aa17a2af5374e05b8bc7d479/image.png)