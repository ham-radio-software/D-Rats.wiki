For those wondering about some yellow GPS messages appearing in the chat...

If setting up the GPS messages, either use the message provided by the DPRS button as it is, or edit it manually but REMOVE the initial 2 character group and the checksum (the info after, and including the * character).
Otherwise it will trigger a checksum error at the receivers leading to the yellow lines...
So it is either something "Marius, KN05or" or DPRS "LY  KN05OR*49" as the icon ans checksum is added by the code behind the DPRS button.

The same issue happens any time that you change your callsign (e.g. you change from IZ2LXI to IZ2LXI/P) without then go to update the checksum...
this is because the string used in d-rats changes anytime you change your callsing and therefore it is needed to regenerate the default checksum of the GPS comment. again to fix:

       preferences-> gps config - > (press DPRS button)

The same happens also if you  configured DAPRS in the QST section you must change it there also or it gives an error.