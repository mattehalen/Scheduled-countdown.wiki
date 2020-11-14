
# Installation
* Download Scheduled-countdown from github [https://github.com/mattehalen/Scheduled-countdown](https://github.com/mattehalen/Scheduled-countdown)
Push CODE button on github and then Download ZIP
* Unzip file
* Download node js https://nodejs.org/en/download/ and install
* Open CMD or Terminal for mac users and type “CD” inside Scheduled-countdown-master folder there should be a Scheduled-countdown folder drag that created to cmd/terminal. Should loke something like this: cd C:\Users\YOUR COMPUTER NAME\Downloads\Scheduled-countdown-master\Scheduled-countdown.
MAC users may need to type **sudo CD** and then drag folder.
* Type npm install
* Type npm start
* Open browser and go to 127.0.0.1:3000/ipsettings and chose ip address or press “SET 127.0.0.1”
* Then go to your entered ipadress:3000/admin for setting up **titles **and the main website is just ipadress:3000/

## URL's you can test
* /admin
* /foh
* /stage
* /countdown
* /watch
* /mathias


# How **/admin** should work.
### Schedule tab
1. Blue sliders on the weekdays selects which days the countdown is happening on
2. The **Start Time** column tells the app what times it should countdown to. The countdown will start 7 min before **Start Time** and count up 2 min
3. The **Title** is the text being displayed during the countdown together with the countdown clock
4. Cue column tells the app if cuetime should be displayed where cuetime countdown is shown. When true (BLUE) cue-countdown will be displayed on bottom of /admin page and  /foh
5. 5 min column tells the app to use 5 min countdowns on /countdown url (more info coming on /countdown)
6. Delete button should delete selected row and reload the page. (KNOW BUG HERE) Sometimes the delete button doesn't reload the page. Please send info on what browser to me on FB or use Issues here on github.
7. Add Row should add a new row with "New row added - 12:00" and also reload the page.
8. **Load from Backup** should load a backup file. you could test this by adding rows and then use **Load from Backup**
9. **Save to Backup** should save what's currently is on the web pages table to the backup file.
10. The big **Save** button at top should save the list and resort it so the **Start Times** goes in order. It should also reload the page.


### Settings tab
1. Adjust time is adjusting the countdown time with 1 min increments.
2. Only things working on the table to the left is offsetTime & useMIDI_ProgramChange.
3. useMIDI_ProgramChange is true if 1 and false if 0. If true (1) you trigger countdowns with Program Change commands. Not yet fully implemented!

### Overview
Here you can see some of the url's what they do without having to leave the admin page. One thing we use is **5min countdown** overlay over our digital signage system. Here you can see that /countdown is an alpha webpage when not 5,4,3,2,1 min before Start Time.
The buttons "Reload 5min" & 1-5 min & "Alpha" is for /countdown. It forces the messages to be displayed. Reload 5min should make the picture correct.

# How **/countdown** should work.
This url is used for when having a digital signage system in your theater. This url is transparent until 5 min before Start Time. Then it displays a 5 min text and then 4,3,2,1 min text and becomes transparent again at Start Time. One know issue is that offsetTime doesn't always happen here. There are buttons on /admin #Overview tab that you could try use to force it to different times. Relead 5min should fix a problem if the alpha layer does not trigger correctly.

# How /foh should work.
FOH is the same as YOURIP:3000 with one exception. At the bottom the cue countdown is displayed. You can also see incoming Timecode at the top left corner.

# How /stage should work.
Stage is the same as YOURIP:3000 with one exception. At the top left corner you can see incoming Timecode.

# How /watch should work.
watch is the same as YOURIP:3000 but focuses on working on Apple Watches and android watches. To get it to send the link to your phone and then open the url from your watch. Working on a apple watch native app for sending vibrations on 5,4,3,2,1 min countdown. NOT THERE YET
 
# How /mathias should work.
Very early version of a Cuelist idea. So far only Opening tab is working.

This url listens to incoming timecode and overlays a red bar when 3sec before Timecode. You can eather type your timecode in manully or use Capture TC.
Press Button "Hide Rows ON/OFF" for not hiding rows.

# Things to test Alpha tester V1
1. Could you install it properly?
2. 
