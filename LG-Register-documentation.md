 ### Coil Register (0x01) 
 **Register** | **HA Address** | **Description** | **Explanation** 
 --------------- | ------------------- | ------------------------------------------------ | ------------------------------------- 
 00001 | 0 | Aktivieren / Deaktivieren (Heizung / Kühlung) | 0 : Betrieb AUS / 1 : Betrieb EIN 
 00002 | 1 | Aktivieren / Deaktivieren (DHW) | 0 : Betrieb AUS / 1 : Betrieb EIN 
 00003 | 2 | Einstellung Silent Modus | 0: Ruhemodus AUS / 1: Ruhemodus EIN 
 00004 | 3 | Auslösung Desinfektionsbetrieb | 0: Status halten / 1: Betriebsstart 
 00005 | 4 | Notaus | 0: Normaler Betrieb / 1: Notaus 
 00006 | 5 | Auslöser Notaus-Betrieb | 0: Status halten / 1: Betriebsstart 

***

 ### Diskretes Register (0x02)
 **Register** | **HA Address** | **Description** | **Explanation** 
 --------------- | ------------------- | ---------------------------------------------- | ----------------------------------------------------- 
 10001 | 0 | Status Wasserdurchfluss | 0: Durchflussrate OK / 1: Durchflussrate zu niedrig 
 10002 | 1 | Wasserpumpenstatus | 0: Wasserpumpen AUS / 1: Wasserpumpen EIN 
 10003 | 2 | Ext. Wasserpumpenstatus | 0: Wasserpumpen AUS / 1: Wasserpumpen EIN 
 10004 | 3 | Kompressorstatus | 0: Kompressor AUS / 1: Kompressor EIN 
 10005 | 4 | Abtaustatus | 0: Abtauen AUS / 1: Abtauen EIN 
 10006 | 5 | DHW-Heizstatus | 0: DHW inaktiv / 1: DHW aktiv 
 10007 | 6 | Desinfektionsstatus DHW-Speicher | 0: Desinfektion inaktiv / 1: Desinfektion aktiv 
 10008 | 7 | Status Silent Modus | 0: Ruhemodus inaktiv / 1: Ruhemodus aktiv 
 10009 | 8 | Kühlstatus | 0: Keine Kühlung / 1: Kühlbetrieb 
 10010 | 9 | Status der Solarpumpe | 0: Solarpumpe AUS / 1: Solarpumpe EIN 
 10011 | 10 | Status Zusatzheizung (Schritt 1) | 0: AUS / 1: EIN 
 10012 | 11 | Status Zusatzheizung (Schritt 2) | 0: AUS / 1: EIN 
 10013 | 12 | Status DHW-Verstärkerheizung | 0: AUS / 1: EIN 
 10014 | 13 | Fehlermeldung | 0: Kein Fehler / 1: Fehlerstatus 
 10015 | 14 | Notbetrieb verfügbar (Raumheizung/-Kühlung) | 0: Nicht verfügbar / 1: Verfügbar 
 10016 | 15 | Notbetrieb verfügbar (WW) | 0: Nicht verfügbar / 1: Verfügbar 
 10017 | 16 | Status Mischpumpe | 0: Mischpumpe AUS / 1: Mischpumpe EIN 

***
 ### Input Register (0x04) 
 **Register** | **HA Address** | **Description** | **Explanation** 
 --------------- | ------------------- | --------------------------------- | ------------------------------------------------------------------------------------- 
 30001 | 0 | Fehlerkennung | Fehlerkennung 
 30002 | 1 | ODU-Betriebszyklus | 0: Standby (AUS) / 1: Kühlung / 2: Heizung 
 30003 | 2 | Wassereinlasstemp. | [0.1 °C ×10] 
 30004 | 3 | Wasserauslasstemp. | [0.1 °C ×10] 
 30005 | 4 | Auslasstemp. Ersatzheizgerät | [0.1 °C ×10] 
 30006 | 5 | DHW Temperatur | [0.1 °C ×10] 
 30007 | 6 | Sonnenkollektortemp. | [0.1 °C ×10] 
 30008 | 7 | Raumlufttemp. (Kreis 1) | [0.1 °C ×10] 
 30009 | 8 | Aktuelle Durchflussrate | [0.1 l/min ×10] 
 30010 | 9 | Durchflusstemp. (Kreis 2) | [0.1 °C ×10] 
 30011 | 10 | Raumlufttemp. (Kreis 2) | [0.1 °C ×10] 
 30012 | 11 | Energiezustand-Eingang | 0 : Energiezustand 0<br>1 : Energiezustand 1…. 
 30013 | 12 | Außenlufttemp. | [0.1 °C ×10] 
 30014 | 13 | Water pressure | [0.1 bar ×10] 
 30037 | 36 | ENERGY_INSTANTANEOUS_TOTAL (High) | [Wh] 
 30038 | 37 | ENERGY_INSTANTANEOUS_TOTAL (Low) | [Wh] 
 30039 | 38 | ENERGY_ACCUMULATIVE_TOTAL (High) | [Wh] 
 30040 | 39 | ENERGY_ACCUMULATIVE_TOTAL (Low) | [Wh] 
 30041 | 40 | ENERGY_INSTANTANEOUS_HEAT (High) | [Wh] 
 30042 | 41 | ENERGY_INSTANTANEOUS_HEAT (Low) | [Wh] 
 30043 | 42 | ENERGY_ACCUMULATIVE_COOL (High) | [Wh] 
 30044 | 43 | ENERGY_ACCUMULATIVE_COOL (Low) | [Wh] 
 30045 | 44 | ENERGY_ACCUMULATIVE_DHW (High) | [Wh] 
 30046 | 45 | ENERGY_ACCUMULATIVE_DHW (Low) | [Wh] 
 30017 | 16 | Temperatur Flüssiggas | [0.1 °C ×1] 
 30019 | 18 | Temperatur Absaugung | [0.1 °C ×1] 
 30020 | 19 | Heißgastemperatur | [0.1 °C ×1] 
 30021 | 20 | Dampftemperatur vor Verdampfer | [0.1 °C ×1] 
 30022 | 21 | Dampftemperatur nach Verdampfer | [0.1 °C ×1] 
 30023 | 22 | Dampfdruck Kondensator | [0.1 °C ×1] 
 30024 | 23 | Dampfdruck Kondensator | [0.1 °C ×1] 
 30025 | 24 | Kompressordrehzahl | [Hz] 
 39998 | 39997 | Gerätegruppe | 0x8X (0x80, 0x83, 0x88, 0x89) 
 39999 | 39998 | Geräteinfo | Split: 0<br>Monoblock: 3<br>Hochtemp. : 4<br>Mittlere Temp. : 5<br>System-Boiler: 6 

Note: For products before Dec. 2023, energy registers (30037-30046) and compressor modulation (40024) are not available.

***


 ### Holding Register (0x03)
 **Register** | **HA Address** | **Description** | **Explanation** 
 --------------- | ------------------- | ------------------- | --------------------------- 
 40001 | 0 | Betriebsmodus (Kreis 1/2) | 0: Kühlung / 4: Heizung / 3: Auto 
 40002 | 1 | Steuermethode (Kreis 1/2) | 0: Wasserauslasstemp. Steuerung <br>1: Wassereinlasstemp. Steuerung<br>2: Raumluftsteuerung 
 40003 | 2 | Zieltemp. (Heizung / Kühlung) Kreis 1 | [0.1 °C ×10] 
 40004 | 3 | Raumlufttemp. Kreis 1 | [0.1 °C ×10] 
 40005 | 4 | Schaltwert (Ziel) im Auto-Modus Kreis 1 | 1K 
 40006 | 5 | Zieltemp. (Heizung / Kühlung) Kreis 2 | [0.1 °C ×10] 
 40008 | 7 | Schaltwert (Ziel) im Auto-Modus Kreis 2 | 1K 
 40009 | 8 | DHW Ziel Temp. | [0.1 °C ×10] 
 40010 | 9 | Energiezustand-Eingang | 0: Nicht verwenden<br>1: Erzwungen Aus (gleich TB_SG1=schließen /<br>TB_SG2=öffnen)<br>2: Normalbetrieb (gleich TB_SG1=öffnen /<br>TB_SG2=öffnen)<br>3 : Ein-Empfehlung (gleich TB_SG1=öffnen /<br>TB_SG2=schließen)<br>4 : Ein-Befehl (gleich TB_SG1=schließen /<br>TB_SG2=schließen)<br>5 : Ein-Befehl Schritt 2 (++ Stromverbrauch<br>verglichen mit Normal)<br>6 : Ein-Empfehlung Schritt 1 (+ Stromverbrauch<br>verglichen mit Normal)<br>7 : Energiesparmodus (- Stromverbrauch<br>verglichen mit Normal)<br>8 : Superenergiesparmodus (-- Stromverbrauch<br>verglichen mit Normal) 
 40024 | 23 | Compressor Modulation | 0: Not Used /40~100:Compressor Modulation 
 49999 | 9998 | Produktinfo |  
