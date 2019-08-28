The Dusun gateways are configured through a web service which means the gateways should be connected with a computer first. The Dusun gateway can be connected through wired connection and Wi-Fi connection. 

## Gateway connection

### 1) Wired connection

The two RJ45 ports gateway includes a WLAN port and a LAN ports. The wired connection of this type gateway is shown figure 2-A. Users can use the gateway default LAN IP address: 192.168.66.1 to connect it.  



![1](images/1.png)

Figure 2-A Direct connection

The one RJ45 port gateway includes a WLAN port only. The wired connection of this type gateway is shown in below Figure 2-B. A router is used to ensure the gateway and the PC are in the same local area network. Users should log into the router to check the gateway’s IP address for connecting it.



![connection_type2](images/connection_type2.png)

Figure 2-B Connection via a router

After the above physical connection is completed, please open a web browser on PC, Input Gateway IP address；Enter the username and Password（default Username: root Password: root），login to the gateway.

![authorization_required_1](images/authorization_required_1.png)



### 2) WIFI connection

The Dusun gateway supports WIFI connection to login it, but WIFI is not enabled default. The WIFI should be enabled first if user want to use WIFI to connect a gateway. Users should login the gateway through the above wired connection to enable the WIFI module. After the connection is established, please follow the below steps to enable WIFI:

1) Login the gateway (see above figure);

2) Select Dusun > Wifi Manage.

![3.wifi_manage](images/3.wifi_manage.png)



3) Enable Device Radio0 and configure Wifi Interface Wlan0（Wifi Mode:ap, Wifi SSID: Input your own; WIFI Encryption: PSK2 or others; WIFI key: your password）

![4.wifi_manage](images/4.wifi_manage.png)



4) Click the Save & Apply button, and waiting the changes to be applied.

![5.wifi_manage](images/5.wifi_manage.png)

5) Then we can connect the Wifi(for this case:Dusun123) and connect the gateway through Wifi.



![6.connect_wifi](images/6.connect_wifi.png)

![7.connect_wifi](images/7.connect_wifi.png)

## Gateway configuration

After the connection between the gateway and computer is established, the gateway can be configured following these steps:

1) Open a web browser on PC, input the gateway IP address, enter the username and Password （default username: root password: root），login to the gateway; 

2) Make system configuration at the system menu, the timezone, password and others can be revised here.

![2](images/2.png)

3) Configure network at the network sub-memu.

![Interface_Overview](images/Interface_Overview.png)

![interfaces_wan_configuration](images/interfaces_wan_configuration.png)



4) Change other settings, such as ZigBee 3.0/Z-Wave and MQTT settings.

Zigbee setting

![19.zigbee_setting](images/19.zigbee_setting.png)Z-Wave setting

![develop_application_communicating_with_zwave_device](images/develop_application_communicating_with_zwave_device.png)







