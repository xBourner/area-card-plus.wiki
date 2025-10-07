# Why i cant see entities?
* Be sure to assign the entities to any area in your HA environment. Also if the status is "off" or "idle" the entities wont shown up in default.

<br>

# How does the card work?
* The card searches through all devices and entities in your HA. The ones that are assigned to any area will be used for further calculation. There is a filter that only shows entities that are not in any of this states ["closed","locked","off","docked","idle","standby","paused","auto","not_home","disarmed","0"]

<br>

# What domains are supported?
* the following domains are supported in the card overview: ["light","switch","fan","media_player","lock","vacuum","cover","script","scene"]
* All Domains are supported in the popup

<br>
