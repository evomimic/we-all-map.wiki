## Values Expressed:
- User-Control over Notifications
- Pull-rather-than-Push

## Design Principles:
- User-Centered Design
- Multi-Channel Notification Management
- Any-to-Any Mapping for NotificationSource to Delivery Venue

## Overview:

It is easy to get over-loaded and distracted by the volume of notification messages – principally email. Some sources of notifications (e.g., forums) allow some notifier-side control on the frequency of messages (e.g., 1 per notification, 1 per day, 1 per week, 1 per X number of messages), but such options are only offered by a small number of notification sources. For all other sources, the user has no options. This violates the MAP’s _user-centered design principle_. 

MAP unifies notification management from a user’s perspective by allow user control over the sources of notification, the frequency of notification and the medium for notification. MAP adds a layer of indirection between the notification source and the notification delivery. Within this layer, user-specified notification policies can be enforced. 

The MAP Notification facilities allows _**any-to-any mapping between Notification Sources and end-points and Notification Delivery Venues**_. This is another way of empowering users. In traditional schemes, the choice of delivery venue is made by the sender. For example, if they send you an email, it will show up in your email inbox. By decoupling end-points from delivery venues, MAP allows the user to specify the policies they would like applied to all incoming notifications. Default policies are always provided that implement reasonable behaviors. In this way, new users are not burdened with complexity. They can grow into greater control over their inbound notifications if and when they choose.

![Figure 1. MAP Notifications Architecture](https://github.com/evomimic/we-all-map/blob/master/MAP%20Notifications%20Architecture.png)

### Notification Sources
This can be any _agent_ that issues notifications. Sources can either be from within MAP (i.e., MAP Topic Subscriptions, Alerts, Task Notifications, etc.) or external to MAP. 

### MAP Notification End-Points
MAP offers various types of notification end-points which provide a well-defined target to which _notification sources_ can send user-specific notifications. For example,  a RESTful service end-point would allow notifications to be sent to a REST service. MAP also offers user-specific _**email notification end-points**_, since email is such a common method of sending notifications. However, emails sent to this end-point's email address do not immediately show up in the individual's inbox. As noted above, MAP inserts a level of indirection. The _Notification End-Points_ create a _MAPNotificationObject_ for each inbound notification they receive. 

### MAPNotificationObject
The _MAPNotificationObject_ contains the content of the notification as well as meta-data about that notification (e.g., notification source, arrival time stamp). 

### MAP Notification Handling
A _**MAPNotificationHandler**_ _notices_ when a new MAPNotificationObject is created (the exact method of noticing is TBD). The handler uses meta-data extracted from the MAPNotificationObject in conjunction with the MAP user-defined notification policies to determine how to handle the inbound notification. 

### MAP Notification Policy Management
MAP provides a set of default notification policies that may be changed or extended by MAP users. These policies allow control over _**delivery venue**_, _**message-aggregation**_, and _**delivery schedule**_.

#### Delivery Venue
This indicates where the notification should be delivered by the _MAPNotificationDispatcher_. Examples of delivery venues are shown in the architecture diagram. The MAP Portals themselves provide notification delivery venues. Note that due to _message aggregation options_, the number of notifications actually delivered can be less than the number of inbound notifications received. Also, multiple _delivery venues_ can be specified for the same inbound notification. The _message aggregation option_ and _delivery schedule_ can be different for each _delivery venue_.

#### Message Aggregation Options :
*    1-to-1 - a notification is delivered for each inbound notification received 
* Aggregate-by-time -- all inbound notifications received within the specified time-interval (hour, day, week, month) are aggregated into a single outbound "digest" notification. 
* Aggregate-by-message-count -- all inbound notifications are aggregated into a single outbound "digest" notification until the specified number of inbound messages have been received. 

#### Delivery Schedule
*    _As soon as available_ -- Note the time at which a notification becomes available depends on the message aggregation option. For example, a once per day aggregate-by-time notification only becomes available to be delivered once per day.
*    _At specific times_ -- Allows a specific schedule to be set up for this delivery venue.
*    _Never_ -- this option is not strictly required. Simply omitting a delivery venue will result in notifications never being delivered to that venue. However, the _never_ option is included to provide a simple enable/disable for a _delivery venue_ without losing its other settings.  