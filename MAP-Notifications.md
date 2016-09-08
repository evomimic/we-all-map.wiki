## Values Expressed:
- User-Control over Notifications
- Pull-rather-than-Push

## Design Principles:
- User-Centered Design
- Multi-Channel Notification Management

## Overview:

It is easy to get over-loaded and distracted by the volume of notification messages – principally email. Some sources of notifications (e.g., forums) allow some notifier-side control on the frequency of messages (e.g., 1 per notification, 1 per day, 1 per week, 1 per X number of messages), but such options are only offered by a small number of notification sources. For all other sources, the user has no options. This violates the MAP’s _user-centered design principle_. 

MAP unifies notification management from a user’s perspective by allow user control over the sources of notification, the frequency of notification and the medium for notification. MAP adds a layer of indirection between the notification source and the notification delivery. Within this layer, user-specified notification policies can be enforced.

![Figure 1. MAP Notifications Architecture](https://github.com/evomimic/we-all-map/blob/master/MAP%20Notifications%20Architecture.png)


## MAP Notification Object


## Sources of Notification

## Notification End-Point
MAP offers an _**email notification end-point**_, since email is such a common method of sending notifications. However, emails sent to this end-point do not immediately show up in the individual's inbox. As noted above, MAP inserts a level of indirection.  
