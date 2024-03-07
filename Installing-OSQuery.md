# Initial Install 

* We installed OSquery on Web01 because there was a lot more documentation on how to install this on Linux then windows
* We have to install yum utils first before because if you do not then you will not be able to do this 
   * `sudo yum install yum-utils`
* Keep in mind that if you do not have access to internet this will not work! 
* From there we are going to use the `curl` to basically get a GPG Key online 
  * `sudo curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`
* Then we want to add this key we got to the osquery repository 
   * `sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`
* Once key has been added we need to enable this repository 
   * `sudo yum-config-manager --enable osquery-s3-rpm-repo`
* Now we just install osquery 
  * `sudo yum install osquery`

# Configure OSQuery 

* We want to go to the osquery configuration file which we will create under `/etc/osquery`
   * `nano osquery.conf` 
* From here there is all sorts of directions you go depending on how complex and in depth you want your OSQuery on wazuh to be so you can add all sorts of different flags that OSQuery will track down, however, we created a very simple configuration. 

![image](https://github.com/AdieStevens/OSQuery-Project/assets/90576946/b4304034-9b4f-4196-bb72-8ac98f108f9a)


* Now we need to enable the osquery daemon to make sure it will run 
   * `sudo systemctl enable --now osqueryd`