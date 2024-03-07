# Integration with Wazuh

* Now this is the easier part, now you go to your wazuh dashboard through whatever machine you choose that can access it, log in then you want to enable OSquery 
   1. Settings
   2. Modules
   3. Threat Detection and Respones
   4. Under here you will see "Osquery" and you want to toggle that on
* Once that is on we have to then go BACK to WEB01 where we installed OSQuery and access the Wazuh config file
  * `cd /var/ossec/etc/`
  * sudo nano ossec.conf
  * Scroll down until you see the header "<!-- OSquery Integration -->" 
  * In here you want to make sure you put `<disabled>`no`</disbaled>` as `yes`
* ALSO just a tip anytime you make changes use systemctl for wazuh and restart it 
   * `sudo systemctl restart wazuh-manager`
   * Also refresh your dashboard 
* Once that is finisehd you can go back to wazuh and travel to the following: 
1. Modules
2. Threat Detection and Response
3. OSquery
4. Events
* In here you will see the events that have been flagged down from OSquery and you can click on them for more details. 