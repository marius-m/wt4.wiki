# WT4
Brief description how to set-up and run the tool.

## General
There are way more details how to use the tools, but here are the main aspects to get you going.

Table of contents: 

1. [Set-up to JIRA account](#Set-up)
2. [Main screen](#Main-screen)
3. Running the clock
4. Custom worklogs
5. Summary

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

