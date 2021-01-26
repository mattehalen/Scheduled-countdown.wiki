
# Installation
* Download Scheduled-countdown from github
https://github.com/mattehalen/Scheduled-countdown/releases/tag/Alpha_V.1.0.0


# Run App
1. The Main window will pop up and here you can chose to change what port the Webserver is runing on. The default is 3000.
Press start_server ONCE !. (no conformation at this point). If you push it more then once the server crashes and you need to restart the app.
![Main window](https://github.com/mattehalen/Scheduled-countdown/blob/master/github_assets/Main%20window.png?raw=true)

2. Start a web-browser and enter http://localhost:3000/admin. 
_Chrome is the preferred browser but should work on Safari aswell. Other browsers is not tested yet._

# How **/admin** should work.
### Schedule tab
1. **Weekdays toggles** - here you can chose which days the countdown should work on. if toggle is set to the left it false and the app should only display the current time.
2. **Title** - Here you put the text you want to be displayed over the countdown.
3. **Start Time** - When your show should start.
4. **Cue Length** - If you have cue songs you can enter the length of them here and get a countdown to when that cue song/cue list should be started to end at the start time. _Cue countdown is displayed on /admin & /foh. IF cue toggle is set to the right_
5. **Cue** - This is a toggle to enable cue countdown.
6. **5Min** - This is a toggle to enable 5min countdown on /countdown.
7. **Del** - Delete the row
![Schedule tab](https://github.com/mattehalen/Scheduled-countdown/blob/master/github_assets/Schedule-tab.png?raw=true)

At the bottom of the page you will find the
1. Add Row
2. Save to Backup - backup title
3. Load from Backup
4. Overwrite Backup
5. Delete from Backup
All these name should be self-explanatory.

![Bottom](https://github.com/mattehalen/Scheduled-countdown/blob/master/github_assets/Schedule-tab-bottom.png?raw=true)
### Settings tab
here you have your settings for when the countdown should start and what colors the bg should be at at those time and some different settings for MIDI and ART-NET. 
_Those are not yet implementet propperly._

![Settings tab](https://github.com/mattehalen/Scheduled-countdown/blob/master/github_assets/Settings-tab.png?raw=true)

### Overview
here you can see the different pages you can acces and how they are different.
![](https://github.com/mattehalen/Scheduled-countdown/blob/master/github_assets/Overview-tab.png?raw=true)





## URL's you can test
* /admin
* /foh
* /stage
* /countdown
* /watch (please test on apple-watch / andriod watches)

***


### You should be able to access these pages from all computers connected to where your app is running.
### If your IP adress of the computer running the app is 192.168.0.12 and your connected to the same ip range on the same network you should be able to use  192.168.0.12:3000/ and 192.168.0.12:3000/admin 192.168.0.12:3000/foh and all the others.

