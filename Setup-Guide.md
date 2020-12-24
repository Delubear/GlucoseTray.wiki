Welcome to the GlucoseTray wiki!

Defining your settings and what they mean:

![screenshot image](https://github.com/Delubear/GlucoseTray/blob/master/settings-screenshot.png?raw=true)


## Glucose Datasource:
Dexcom - For DexCom users, you can use your DexCom username and password to get your results directly from DexCom.
Nightscout - For users of [Nightscout](http://www.nightscout.info/), you can pull your results from your Nightscout instance.

### DexCom Specific Settings (only visible when DexCom datasource is selected):
Username and Password - Enter your DexCom username and password used to log into [DexCom Clarity](https://clarity.dexcom.com/#/overview).
DexCom Server - For most US users, select US Share 1. If you experience issues, try US Share 2. For International users, please select International.

### Nightscout Specific Settings (only visible when Nightscout datasource is selected):
Nightscout Url - The URL of your Nightscouts instance homepage with no trailing /. i.e. https://mytestaccount.herokupapp.com
Access Token - If you lockdown access to your Nightscout site/API, you can enter your access key here so the application can reach your data.

## Glucose Unit:
Select whether you prefer to view your results in MG/DL or MMOL/L.

## Glucose Thresholds:
These values control what we consider the limits for our different ranges.
When set to MG/DL for Glucose Unit, the fields accept whole numbers.
When set to MMOL/L for Glucose Unit, the fields accept up to one decimal place.
High values are shown in RED when displaying.
Warning High values are shown in YELLOW when displaying.
Warning Low values are shown in YELLOW when displaying.
LOW values are shown in RED when displaying.
Critically Low values are shown in RED when displaying.
Values between Warning Low and Warning High are considered within the desired range and are shown in white.

### Alerts
Tick the box to get a windows alert when your glucose readings cross the stated threshold. Critically Low Alerts show a message box, while the others show a notification.

## Polling Rate:
The number of seconds we wait between querying for a new result.

## Results Stale After:
The number of minutes we will for a new result before considering the data stale.
If we cannot contact and datasource server and get a new result, the last result will keep showing.  Once that result is older than our Stale period, it will be displayed with a strikethrough effect.

## Log Level:
Controls the amount of logging that will be kept.

## Debug Mode:
Enables or disables Debug Mode.  Debug mode will turn on additional logging and information.

## Database Location:
The file path to where you wish to have the database stored.  Please enter this as a full path and indicate a file ending in .db.  If the file does not already exist, it will be created.

## Inverse Server Data Source
The application assumes data will come from Nightscout/DexCom as MG/DL.  If it is MMOL in your case, or you are not sure but your readings are off by a factor of 18, then check this box to use the proper calculations.

# Hit SAVE to commit your settings and changes


## Setting the application to run automatically when you log on:
When the application is running, right-click it in your taskbar and select 'Enable run at startup'.
You can disable it the same way.

## Double-Click the taskbar icon to display a windows notification with your current glucose reading.