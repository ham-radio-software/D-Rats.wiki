Here is a way to transfer all the ratflectors without re-entering all the info all the time.

1) go to the D-Rats config directory, usually something like:
     C:\Users\YOUR NAME\AppData\Roaming\D-RATS

2) save your current config file with a different name:
       d-rats.config  --> d-rats.config.1

3) open the d-rats.config file with notepad (or any other editor)

4) go at the end of the file, you will find a section "ports",

`[ports]`

`ports_0 = True,net:k3pdr.dstargateway.org:9000,,False,False,K3PDR`

`ports_1 = False,net:localhost:9000,,False,False,Local RATflector`

`ports_2 = True,net:ref.d-rats.com:9000,,False,False,RAT`

4) copy all the lines of interest and and paste in the config file

5) open the new config file from the D-Rats-Ev config directory, usually something like:
     C:\Users\YOUR NAME\AppData\Roaming\D-RATS-EV\d-rats.config

and paste the lines in the same section at the end of the file

note: pay attention to not duplicate the [ports] section title


