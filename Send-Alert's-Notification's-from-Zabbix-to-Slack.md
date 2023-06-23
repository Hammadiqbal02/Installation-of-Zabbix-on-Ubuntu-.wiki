## Slack Setup
The first step is to create an App and retrieve a Slack bot token. Slack’s API works really well but if your workplace has been in use for years it can be frustrating to find the correct page that has the information you need. They seem to have changed their API a few times and it’s not very clear which page you need to go to for which tokens, and what those tokens specifically do. I’ll try to make it clear in these instructions.
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/4c8d6d73-d8ce-47e5-8a54-c8e3e9beb997)


Start at https://api.slack.com/apps. You will need to login to your Workplace if you are not logged in already. When logged in, the page should look like this:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/f6577f72-304a-4f59-a3c8-2bdb701059d4)


Click on Create an App. Name the app Zabbix Alerts or something similar:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/fd28fd01-306c-4b65-b9c4-ebd36642aabf)


It should take you to the Basic Information for your new app:
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/a1be1855-cbc1-4566-b03b-0571a52d890a)


Click on “Bots” on the bottom left. Now you are directed to App Home (which is not the Bots page)

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/96c0b751-e59c-49ca-b747-3673be071f5f)


click on :OAuth and Permission and get bot-token 

![c](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/7f147412-2e55-43ea-805b-51cab19df021)

Under Bot Token Scopes add an OAuth Scope of “chat:write”:


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/6bda2205-b2ba-4a0b-a31e-d6fa7aeb8fa3)


Now that the Bot Token has a scope, the “Install App in Workplace” button located on the same page (OAuth & Permissions) should be green. Click on it and it should redirect you to a page, then be redirected back to the OAuth & Permissions page, but now you have a Bot User OAuth Access Token:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/1ca06180-13b3-42c9-8df9-17703bca3a43)


The last step is to create a test Slack channel and add the app. Open Slack and create a channel named zabbix-test or whatever you want to name it:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/ff93adca-f670-48b7-8ade-9607014f1686)


Since Slack is so intuitive you have to click the (i) Details button in the top right corner of the channel box, then click More, then click Add apps. From there you can select your Zabbix Alerts app:


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/8793f4bd-4ea4-4d63-8c0f-d32ebd60d529)


When you click Add it will say something about Zabbix Alerts in the main chat area:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/bce9e1e9-e764-47ee-b5bb-1b6cfb7d0e83)

That should be all that is required for Slack setup. Everything else is on Zabbix now.




Zabbix Setup
I highly, highly recommend considering updating to Zabbix 5.0+ for the sole reason that it allows for secret macros. The official documentation for Zabbix 6.4.3 Slack integration allows any user with access to global macros to see the bot token in plain text.


IF YOU DON'T HAVE SLACK FILE YOU CAN DOWNLOAD IT FROM ZABBIX OFFICAL:

https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/slack/media_slack.yaml


you will get your machine server-compatible version from here : 
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/5afa150b-1eb0-4cc7-8800-0b259e340fa2)


you can create and import Media type's if slack not available 

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/f8521945-4f52-4778-bd72-f80b34c6ed73)

## Zabbix Webhook configuration
Create a global macro
1. Before setting up the Webhook, you need to setup the global macro {$ZABBIX.URL}, which must contain the URL to the Zabbix frontend.

2. In the Administration > Media types section, import the [media_slack.yaml](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/slack/media_slack.yaml)

3. Open the added Slack media type and set bot_token to the previously created token.

You can also choose between two notification modes:
alarm (default)
Update messages will be attached as replies to Slack message thread
Recovery message from Zabbix will update initial message
event
Recovery and update messages from Zabbix will be posted as new messages
4. Click the Update button to save the Webhook settings.

5. To receive notifications in Slack, you need to create a Zabbix user and add Media with the Slack type.

The Send to field can contain several variants of values:

Channel name in #channel_name format
User name in @slack_user format for direct messages
Identifier (for example: GQMNQ5G5R)
6. You must add your bot to the target channel



### You can add Macros here :  $Zabbix_url : hhtp://ip/zabbix   $Zabbix.url=ip   in macros  

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/c88cdae5-3a74-4105-853b-0327d0a8445b)



nce you upload that, there should be a green bar at the top of the screen that says success, then navigate back to the Media types page and select Slack. You should be presented with many fields:
You must Enable it 
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/fdc96131-3287-45b2-8604-3a230bf0e599)

whne you click on slack it will open like below : 

bot_token is set for {$SLACKTOKEN} put the bot token
Remember to scroll to the bottom and click Update when you make any updates.


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/a1a7804d-c000-422c-b45b-95314d2afcd2)

## Now need to Test the Notification Alert


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/e309b2ac-e7ce-4387-9de5-ccdee0340e8f)

Click on Test and enter value's:


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/ec828456-029c-446d-8bd9-d828eef98243)



open your slack app and see 

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/fd691867-8687-474d-b42d-5a1adad1fc60)

if you did not get check and verify it your app is install on your channel 

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/c8449d0f-cb33-48ce-a79f-7dfb86a051c6)

Now just navigate to Adminstration > Users. You will need to create a user for every channel or direct message that is used. For example, I want to send notifications to #zabbix-test channel, so I create a user specifically for that. If I wanted to send notifications to #zabbix-alerts also, I would have to create a second user. So to start I am creating Alias “Slack_zabbix-test” and it is added to the Group “No access to the frontend”:


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/d73782ea-cf39-4ebd-9020-cca9ee40e59e)
Go to the Media tab and add the Type “Slack” and Send to should be your channel name, so for my case it is #zabbix-test:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/a410145e-5f11-4a5c-8700-93da1a484bd0)


Leave all the severity levels default, we will define what triggers cause notifications with Actions. Add the Media and add the user:
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/60969e99-8667-43de-982c-2fed56cc7362)


This sets up all of the routing needed to get notifications to Slack, now we just need to setup triggers to cause notifications. Navigate to 
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/4e3e8d21-a7f4-4420-9fe9-4b8d15800a9d)



![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/4441fbdd-b409-4d5f-bb94-7d20f7c4e50d)

Set the Name to “Report to #zabbix-test Slack” or whatever you named your channel. This is where you clearly define what triggers will cause notifications to go to Slack. The easiest way to keep your Zabbix system under control is to use Tags here. I’ll set mine to “Tag value” and have the name be “#slack_zabbix-test” “equals” “1”. This means any tag with the name of #slack_zabbix-test and the value of 1 will be sent to the Slack channel #zabbix-test.


when you click on it add a condition if for host or host group or trigger 
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/418b31eb-36b7-4b6d-b058-d469ca41d715)

when you click on add
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/98bf2e6e-b1b3-4034-a1f8-4af92292f605)

click on 2nd tab Operations:

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/53108fc9-dee5-42cb-9ac8-38aac1335b8f)


can add for user or user group and after all of these click update  :

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/161fba42-2805-4b23-961f-fec4eab48ccc)
 



you can make more Trigger actions and Get Enable them in the most right corner :
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/fee1d27f-8f40-47eb-9a02-58ab6b77cc86)



Click Update then head over to Monitoring > Problems and make sure a  host is selected. After a minute or two you should see the problems start. If you look under Actions you will see it also sent a notification to Slack.

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/cdbffa0d-5073-4e7d-9b89-031e3a014977)


if there is a problem it will show like below

![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/3705cc1a-188f-4009-8c50-81dbbdc579ab)


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/e6016274-52eb-4341-8333-21517d127a56)


after the source is up it will show recovery alert 
![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/d269fcb4-9bbd-47a1-b806-cadd498a50a8)


![image](https://github.com/Hammadiqbal02/Installation-of-Zabbix-on-Ubuntu-/assets/136422749/2943ea43-3df6-40d8-9c37-01930270e04a)


# Conclusion
Any trigger generated in Zabbix can be specifically routed to any Slack channel as a message with details about the host experiencing the trigger. It is not difficult to setup and it provides users with simple notifications that don’t require checking Zabbix.





