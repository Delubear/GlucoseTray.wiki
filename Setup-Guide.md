Welcome to the GlucoseTray wiki!

Defining your settings and what they mean:

{
  "IsDarkMode": true,
  "MinutesUntilStale": 15,
  "RefreshIntervalInMinutes": 5,
  "DATA_SOURCE_OPTIONS": "Dexcom,Nightscout",
  "DataSource": "Dexcom",
  "DEXCOM_SERVER_OPTIONS": "DexcomShare1,DexcomShare2,DexcomInternational",
  "DexcomServer": "DexcomShare1", // For most US users, select US Share 1. If you experience issues, try US Share 2. For International users, please select International.
  "DexcomUsername": "", // DexCom username and password used to log into [DexCom Clarity](https://clarity.dexcom.com/#/overview)
  "DexcomPassword": "",
  "NightscoutUrl": "", // The URL of your Nightscouts instance homepage, i.e. https://mytestaccount.herokupapp.com
  "NightscoutToken": "", // If you lockdown access to your Nightscout site/API, you can enter your access key here so the application can reach your data.
  "DISPLAY_UNIT_TYPE_OPTIONS": "Mg,Mmol",
  "DisplayUnitType": "Mg",
  "SERVER_UNIT_TYPE_OPTIONS": "Mg,Mmol",
  "ServerUnitType": "Mg",
  "CriticalLowMgThreshold": 55,
  "LowMgThreshold": 70,
  "HighMgThreshold": 250,
  "CriticalHighMgThreshold": 300,
  "CriticalLowMmolThreshold": 3,
  "LowMmolThreshold": 3.8,
  "HighMmolThreshold": 13.8,
  "CriticalHighMmolThreshold": 16.6
}



### Alerts
Tick the box to get a windows alert when your glucose readings cross the stated threshold. Critically Low Alerts show a message box, while the others show a notification.


## Double-Click the taskbar icon to display a windows notification with your current glucose reading.