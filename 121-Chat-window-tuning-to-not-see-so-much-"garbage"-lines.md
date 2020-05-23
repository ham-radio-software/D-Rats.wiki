D-Rats can be tuned to avoid getting "garbage" lines in the chat window, like these related to stations going online/offline or malformed gps fixes.

## Hiding stations alerts on stations going online or offline

![](https://scontent-mxp1-1.xx.fbcdn.net/v/t1.0-9/96293600_1377392625790393_3129300570431553536_o.jpg?_nc_cat=105&_nc_sid=b9115d&_nc_ohc=hU6TDsI-gEYAX_h5_6H&_nc_ht=scontent-mxp1-1.xx&oh=027ce10536ea458474652b6f761f9383&oe=5EE0342E)

Go to setting under  Preferences -> Chat
you can "uncheck" the box that says "Show Status Updates In Chat".  
This will turn off the status updates in chat. However, it may be desirable to
see some status updates. If this is the case, then use instructions in the following
section to create custom bins or "filters" to sort and contain status messages.

## Hiding yellow messages related to malformed gps fixes + CQCQCQ

![](https://scontent-mxp1-1.xx.fbcdn.net/v/t1.0-0/p180x540/96358376_1377392622457060_6425783219601276928_o.jpg?_nc_cat=108&_nc_sid=b9115d&_nc_ohc=Md4Lq0JwIscAX-IDBD6&_nc_ht=scontent-mxp1-1.xx&_nc_tp=6&oh=4af95521276238f172509f22aa4db82b&oe=5EDF44C8)

## Hiding QST messages 

under Preferences -> Appearance, 
under Ignore RegEx, have this string: 

\[QST\] \[CQCQCQ\] 

Please be sure that you have a single blank space after \[QST\] and before \[CQCQCQ\] -- otherwise, D-Rats will CRASH. Then, on the filters, for the QST's, enter [QST] and press <ENTER>. 


Having removed the QST and CQCQCQ fromthe main chat window, it is possible to add them into a separate tab in the Chat creating a "Filter":

Under Chat, click on Add Filter 

For QST, enter [QST] and press <ENTER>. 
For CQ, enter CQCQCQ: and press <ENTER>. 

In this way when a QST or CQ comes in, it will go into these “filters” and the text will turn red. 

Click on the QSTbutton to view the QST’s or CQ’s from other stations.

To remove the filter, click on Remove Filter...but be sure to remove that from the Ignore RegEx. 

## Other setup

This is also in a file called "Mode Overview.PDF" that you can get at www.theweatherwonder.com/elk.htm -- and that's also where you can get a list of selected D-Star, D-Rats, and Echolink Nets, with links to DMR, CQ100, D-Star HF, and HamSphere Nets...along with some other files. 

For some "ham humor", download "The Triple Play" and "The E.D. Net" (hi hi).