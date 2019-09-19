# WT4
Brief description how to set-up and run the tool.

## General
There are way more details how to use the tools, but here are the main aspects to get you going.

Table of contents: 

1. [Set-up to JIRA account](#Set-up)
2. [Main screen](#Main-screen)
3. Saving worklogs

## Set-up
You can use the app even without the connection to JIRA, but to take full advangage of the app, it's recommended to connect. 

There are two types of connections (Press to find out more)
- [Basic](Set-up-Basic) - most common one, easiest to set-up (This is probably you wanna use)
- [OAuth](Set-up-Auth) - more secure, but requires an additional set-up

## Main screen
Main screen presents your whole day's worklogs.

![Main overview](imgs/main_overview.png)

1. Start / stop clock
   - Press on 'Envelope' to save
2. Change worklog view as
   - Day's view
   - Week's view
   - Day's view as a list
3. Settings
   - Account settings - configure connection to JIRA
   - Settings - basic summary of your day's work
4. Worklogs. Different color represents their different state
   - Green worklogs - synchronized with JIRA
   - Yellow worklogs - waiting for synchronization (stored locally)
5. Last time synchronized with JIRA
   - This action occurs automatically or can be triggered by pressing on it

#### Shortcuts
- Press `cmd + s` / `ctrl + s` will activate 'Save' of new ticket 
- Press and hold `alt` will enter 'Edit' mode
   
#### Pro tips
- Double click on empty space will create new worklog
- Secondary mouse click may show more options
- Change the scale of current display by context menu (secondary click on empty calendar space)
- Pressing and holding 'alt' will let you actively edit worklogs

## Saving worklogs
There are multiple ways to save / edit worklogs

### Active clock
- Press 'Clock' to start tracking your time
  - Pressing again will turn it off
- Press mini 'Envelope' to save as a new worklog
- In opened screen you may enter
  - Worklog comment
  - Ticket worklog belongs to
  - Change time and duration
  
#### Shortcuts
- Press `cmd + enter` / `ctrl + enter` to save worklog
- Press `cmd + f` / `ctrl + f` to enter ticket search screen
- Press `esc` to close screen
  
#### Pro tips
- Press 'Magnifying glass' to search for tickets
- Entering comment / ticket code / change time will be 'remembered' when you close the screen
