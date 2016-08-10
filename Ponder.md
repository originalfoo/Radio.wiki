## Radio Mast

Tall mast, big power drain (increases as more stuff added).

Connect circuit to mast

Mast transmits data to other masts in range

Need way of choosing data in vs data out - wire color?

Range based on sectors 

Packet loss: Atmospheric conditions cause interference resulting in packet loss. Made much worse if you have radio towers too close to each other. Mitigate with tech.

## Listening stations

Detector - maybe a satellite dish?

Golf ball building. Big power drain. Used for espionage.

## Modules

For radio mast (4 slots - 4 mast __only 2 can be used__, 2 data):

* Booster (mast) - boost range by one sector in given direction N,W,S,E
* WIFI (mast) - requires digital box; provide local radio network... then use separate 'radio interface' entities to connect local circuits to radio network, possibly allowing naming of packets (eg. so receivers can choose what packets to receive)
* Digital box (data) - enable digital communication
* Modulator (data) - enable second data channel, reduce packet loss, etc.
* Encryption (data) - encrypt packets.
* Efficiency module (data) - decrease energy consumption
* Speed module (data) - more packets per minute

Listening stations (2 data slot):

* Phase tracker - increase interception of phase modulated messages
* Decryption - increase interception of encrypted messages
* Efficiency module - decrease energy consumption
* Speed module - more attempts per minute

## Techs

Main radio branch:

* Radio - enable radio mast
  * Phase Modulation - additional carrier signal, reduce packet loss, make snooping harder
    * Digital Radio - enable packet naming, big reduction in packet loss, make snooping harder
      * WiFi - local area radio; enable 'radio interface' (IoT!) entity
      * Advanced Radio - reduce packet loss, additional module slot
      * Encryption - eradicate packet loss, make snooping much more difficult

Espionage branch (requires Radio):

* Signal Detector - detect non-allied radio/radar signals over vast area (help find enemy bases, outposts, etc)
  * Snooping - chance of intercepting non-allied messages
    * Phase Tracking - improved interception (combats phase modulation)
      * Decryption - improved interception against encrypted messages
      * Passive monitoring - make snooping stations harder to detect
      * Advanced espionage - increase success rate, additional module slot