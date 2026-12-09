# Bennett Simply Secure Payment (SSP) configuration

With the right soft keys press the following password to gain access to programming modes:

<img src="https://github.com/sebarenzi/visorium/blob/main/images/bennett-right-keypad.png" alt="Bennet Right Keypad" width="15%" />

•	Manager Mode Password: 122114

•	Goto to Mode 28 (Telematics Config)

-	**Remote Broker IP:** The IP of the Visorium Local Server
-	**Remote Broker Port:** The port configured in the MQTT Broker (1884 by default)
-	**Identifier:** This value cannot be change, it is automatically created
-	**Identifier Type:** Extended
- 	**Quality-of-Service:** 0

After seting up the configuration, restart de SSP (Mode 9)


<img src="https://github.com/sebarenzi/visorium/blob/main/images/option28.png" alt="Mode 28 Configuration" width="50%" />
