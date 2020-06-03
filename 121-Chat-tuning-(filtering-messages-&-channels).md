D-Rats can be tuned to avoid getting "garbage" lines in the chat window, like these related to stations going online/offline or malformed gps fixes.

## Hiding stations alerts on stations going online or offline

![](https://scontent-mxp1-1.xx.fbcdn.net/v/t1.0-9/96293600_1377392625790393_3129300570431553536_o.jpg?_nc_cat=105&_nc_sid=b9115d&_nc_ohc=hU6TDsI-gEYAX_h5_6H&_nc_ht=scontent-mxp1-1.xx&oh=027ce10536ea458474652b6f761f9383&oe=5EE0342E)

Go to setting under  Preferences -> Chat
you can "uncheck" the box that says "Show Status Updates In Chat".  
This will turn off the status updates in chat. However, it may be desirable to
see some status updates. If this is the case, then use instructions in the following
section to create custom bins or "filters" to sort and contain status messages.

## Hiding yellow messages related to malformed gps fixes & CQCQCQ

![](https://scontent-mxp1-1.xx.fbcdn.net/v/t1.0-0/p180x540/96358376_1377392622457060_6425783219601276928_o.jpg?_nc_cat=108&_nc_sid=b9115d&_nc_ohc=Md4Lq0JwIscAX-IDBD6&_nc_ht=scontent-mxp1-1.xx&_nc_tp=6&oh=4af95521276238f172509f22aa4db82b&oe=5EDF44C8)

## Changing text coloring for QST and CQ messages 

Under Preferences -> Appearance, then 
under Ignore RegEx, include this string: 

\[QST\] \[CQCQCQ\] 
which causes the text for these status messages to be colored with the color selected for ignore RegEx.

Please be sure that you have a single blank space after \[QST\] and before \[CQCQCQ\] -- otherwise, D-Rats will CRASH. Then, on the filters, for the QST's, enter [QST] and press <ENTER>. 

## Confining QSTs to a chat tab using a filter
Having removed the QST and CQCQCQ from the main chat window, it is possible to add them into a separate tab in the Chat creating a "Filter":

Under Chat, click on Add Filter 

For QST, enter [QST] and press <ENTER>. 
For CQ, enter CQCQCQ: and press <ENTER>. 

In this way when a QST or CQCQCQ comes in, it will go into these “filter” tabs and the tab text will turn red until it is clicked. 

Click on the QST button to view the QST’s or CQCQCQ’s from other stations.

To remove the filter, click on Remove Filter... the Ignore RegEx text appearance color will be activated for QSTs aand CQs. 

## More status messages working, -> More filters needed  
As recent d-rats development reactivates functions within d-rats, more status messages are possible to fill the "Main" Chat window. The status messages may include [QST], CQCQCQ, and weather reports. In addition, as more d-rats functions are reactivated, more d-rats users are rediscovering d-rats. This creates even more status messages such as "Now Online", "Now Offline", and "Now Unattended". There is nothing wrong with status messages. They can provide useful information. However, on popular internet ratflectors, the large amount of status messages can make it difficult to have a conversation in the "Main" Chat window. There is the Private Chat filter, but this filter is not widely used. Another way to de-clutter the "Main" Chat window and only see conversations between stations is by using filters.  

The following filters can be created and will filter most of the status traffic from the "Main" Chat:    
    [QST]   
    CQCQCQ   
    Current weather at   
    Now Online   
    Now Offline   
    Now Unattended   

As status messages are diverted to filters, the filter button text will turn red indicating a status message has been filtered and can be viewed. The text will turn black after the filter content is viewed. If a filter needs to be temporarily disabled, just click on the filter, then click "Remove Filter" at the top of the Chat window. So, give these filters a try and see if they make using d-rats a more pleasurable experience. You can always delete them if you decide not to use them.    

# Chat colors and Ignoring messages
In addition to creating a [QST] filter, go to Preferences>Appearance and enter \[QST] on the ignore line. This will do two things. First, [QST]s will change to the Ignore color. Secondly, the Chat sound will be suppressed. While you are on that page, enter your callsign on the Notice line, followed by (?i). Any text containing your callsign (upper case or lower case) will change to the Notice color. Another way to clean up your screen is to disable "Show status updates in chat" on the Chat page.

## Other setup
This is also in a file called "Mode Overview.PDF" that you can get at www.theweatherwonder.com/elk.htm -- and that's also where you can get a list of selected D-Star, D-Rats, and Echolink Nets, with links to DMR, CQ100, D-Star HF, and HamSphere Nets...along with some other files. 