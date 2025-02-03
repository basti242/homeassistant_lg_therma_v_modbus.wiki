### Gateway <a name="gateway"></a>
![IMG_4261](https://github.com/user-attachments/assets/59bbd424-c406-4b6a-b33f-670361443392)

Tested Gateways:

Device                          | Type                | Tested by                                   | Link
--------                        | --------            | --------                                    | --------
Waveshare RS485 To ETH          | tabletop device     | [basti242](https://github.com/basti242)     | [Amazon](https://amzn.eu/d/9hwIM75)
Waveshare RS485 To ETH (B)      | top-hat rail        | [fRiMMi83](https://github.com/gRiMMi83)     | [Amazon](https://amzn.eu/d/4nqkfNH)
WaveShare RS232-485-TO-WIFI-ETH | tabletop device     | [BigCabbage](https://github.com/BigCabbage) | [Amazon](https://amzn.eu/d/2aOHsr5)


## Homeassistant <a name="homeassistant"></a>

[Overview availiable Modbus Register](https://docs.google.com/spreadsheets/d/1nzYJzj6M_eGvW1HD7guehZE_RDtn0w31KEogzJ0uoaY/edit?usp=sharing)

Download the [*modbus_lg_heatpump.yaml*](https://github.com/basti242/homeassistant_lg_therma_v_modbus/blob/main/modbus_lg_heatpump.yaml)



Put the file in a folder named *integrations*. Create the folder if not exist.



![image](https://github.com/user-attachments/assets/b85ebb60-3963-4d8f-8c68-fa098d60591b)


Add a reference to your integration folder in your *configuration.yaml*. The *homeassistant:* line should be still there.
```yaml
homeassistant:
  packages: !include_dir_named integrations
```

Set the secrets in your *secrets.yaml* file

```yaml
# LG Heatpump
#-----------------------------------------------
lg_heatpump_modbus_host_ip: 10.10.1.xxx #change it to the IP adress from your gateway
lg_heatpump_modbus_port: 502
lg_heatpump_modbus_slave: 1
```
Restart your Homeassistant


## Heatpump <a name="heatpump"></a>
**Hardware settings**  
Wire connection between heatpump and gateway.  
Inside the heatpump you will find a connector named "3rd PARTY CONTROLLER". This is the connector for the modbus wire. The wire must be connected to contact A (+) and B(-).  

![connection_heatpump](https://github.com/user-attachments/assets/258c3483-5fb1-4e9a-a41a-709377e070ff)



Dip switch inside the heatpump
*Settings for 4er series*  
On the main bord of the heatpump are 2 dip switch banks, SW1 and SW2.
For us are the settings from SW1 important.  

SW1 dip 1 - ON --> The heat pump is set as a Modbus slave device.  
SW1 dip 2 - ON --> The heat pump is using a open protokoll.

![image](https://github.com/user-attachments/assets/9759fe76-785b-43c3-9957-14483a88a61e)



**Software settings**  
It is also required to set some options on the inside LG head unit (LG RS3). 
  
![image](https://github.com/user-attachments/assets/b78ce590-2876-4b27-9264-40c5444da8b5)

1. Navigate to Settings
2. ...

![image](https://github.com/user-attachments/assets/8f63e8f5-6eb2-4a65-a723-41daf5b122db)



**That’s it! You can now control the heat pump from Homeassistant.**
