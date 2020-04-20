** What **
If you see in your logs errors like these:
`Gps       : ----------```
`Gps       : Failed to parse DPRS comment: BN  *5C ```
`Gps       : CHECKSUM(IZ2LXI-W): 38 != 92```
`Gps       : Checksum : *5C ```
`Gps       : _checksum: *26 ```
`Gps       : astidx   : 4 ```
`Gps       : ----------```

** Why **
This happens any time that you change your callsign (e.g. you change from IZ2LXI to IZ2LXI/P) 
because the string used in d-rats changes anytime you change your callsing 

** How to fix ** 
solution is simple: just go to deafult GPRS comment 
preferences-> gps config - > (press DPRS button)

