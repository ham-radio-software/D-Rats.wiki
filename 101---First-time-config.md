If you are new to D-RATS, set up these items first.

Press [ALT+P] to open the config window.

1.	Under Preferences, be sure your callsign is correct.
Personalize the Sign-on, Sign-off and Ping reply messages.
Note: if you plan to use Winlink beware that the Callsing shall be matching your SSID on Winlink.

2.	Under "Gps config", Set your latitude and longitude.
Also update your "default GPS comment" clicking the DPRS button and set an icon of your choice.
Note: This last point shall be done every time you change your Callsign to avoid annoying yellow messages in the chat about checksum

3.	Under Appearance, type your callsign on the Notice Reg Ex line.

4.	Under Sounds, assign .wav files for each event (not available on Linux distros).

5.	Under Messages, enable "Automatically Forward Messages".
	Set Queue flush interval to 30 seconds.
	Set Station TTL to 600 seconds.
        Note: These settings should be "by default" starting with version 0.3.6.

6.	Under Transfers, enable "Remote File Transfers".
	Set Warmup Length to 16.
	Set Warmup Timeout to 0.

        _Note 1: These settings should be "by default" starting with version 0.3.6._

        _Note 2: Pending on whether you are going to use the RADIO, the NET or even a TNC_
        _you have to adjust so that the transfer is the most effective:_
        _* 1.024 to NET, _
        _* 512 to RADIO or TNC_

        _Warmup Length: _
        _The number of bytes to prefix to each packet after a period of idle. _
        _This may help to "warm up" a handheld radio on the receiving end that is in power save mode._
        _Revert resets value to default settings._

        _Warmup timeout: _
        _The number of seconds between transmissions that is considered to be "idle", _
        _thus causing the next transmission to include the prefix pad, as described above. _
        _Revert resets value to default settings._

        _Force transmission delay: _
        _Always wait this many seconds before transmitting a packet. Revert resets value to default settings._

7.	Click Save to close the config window.

8.	Personalize the My Status message in the lower right corner of the Main window.
	Delete the text and insert your own (e.g. Myname in City, State, [Locator]).

