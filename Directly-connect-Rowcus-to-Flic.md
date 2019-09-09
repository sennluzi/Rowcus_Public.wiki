Mind. Firmware 0.1.8 erforderlich

1. Einen Uodate-Netzwerk (zusätzliches WLAN / Handy-Hotspot) mit dem Namen "Rowcus" und dem Passwort "rowcusrowcus" einrichten. Dieses Netzwerk muss mit dem Internet verbunden sein. 
2. Den PC mit dem Update-Netzwerk verbinden. 
3. Rowcus (neu)starten. Rowcus macht nun nicht automatisches ein eigenes WLAN, sondern verbindet sich mit dem Update-WLAN. 
4. Die IP des PCs herausfinden. Z. B. mit `ifconfig`
5. Die IP des Rowcus herausfinden. Z. B. am PC mit `nmap -sn xxx.xxx.xxx.xxx/24` wobei `xxx.xxx.xxx.xxx` die IP des PCs ist.
6. Mit SSH zu Rowcus verbinden: `ssh rowcus@yyy.yyy.yyy.yyy` wobei `yyy.yyy.yyy.yyy` die IP des Rowcus ist.
7. `sudo rowcus-stop` ausführen. 
8. `./flic_simpleclient/simpleclient localhost` ausführen
9. `startScanWizard` eintippen
10. Den Flic einmal drücken. Falls der Flic schon einmal mit einem anderen Gerät verbunden war, erscheint die Meldung, dass man den Flic zusätzlich für 7s drücken soll um ihn wieder öffentlich zu machen. Danach ist der Flic verbunden.
11. Mit Ctrl+C den Flic-Dialog beenden. Und mit `sudo reboot` Rowcus neustarten. Gleich danach das Update-Netzwerk beenden. 