# About ESCS-PZEM Modules 
* This module have a smart switch along with energy sensor [PZEM-004T]
* Smart Switch works similar to ESSP-101 [Single channel Smart Switch]
* The maximum current rating depends on the contractor used inside. 
* You can turn on/off [use scheduler, timer etc] device from [Smart Access](https://play.google.com/store/apps/details?id=com.es.sa) application 
* This support webhook API. You can turn on/off device from another application using API
* You can read the voltage, current, power, energy, frequency and pf using API
     
# How it works    
[![](https://github.com/Erratums/ESP8266/blob/master/images/escs-101-02.png)](https://github.com/Erratums/ESP8266/blob/master/images/escs-101-02.png)

## How to use API
* The base url to control the device is [https://saapp.erratums.com/api.php](https://saapp.erratums.com/api.php)
* There is a unique code for each device, each action. You should contact vendor for that. 
* Once you got the unique code, use the above url and post the unique code as name `uid`
* To read the reset the PZEM [energy sensor], you need 1 more parameter `reqType`
* To read PZEM's status, send `reqType` value as `GETSTATUS`
* To reset PZEM's energy consumed, send `reqType` value as `RSTENERGY`    
### How to use PZEM API
* Switch on the device [From smart access or using API] 
* 
    
***         
[![](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/escs-101-01.png)](https://raw.githubusercontent.com/Erratums/ESP8266/master/images/escs-101-01.png)