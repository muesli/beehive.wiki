This page provides an overview of all available Bees.

## Common Bees

#### [[CronBee]]
CronBee triggers events in certain intervals - just like the real cron on Unix machines.

##### Events:
 * [x] Timer triggered

#### [[EMailBee]]
This bee is able to send emails.

##### Actions:
 * [x] Send email

#### [[HTMLExtractBee]]
Extracts meta information from web sites, like the HTML title-tag, prominent images and more.

##### Events:
 * [x] Information extracted

##### Actions:
 * [x] Extract information from website

#### [[IRCBee]]
The IRCBee interfaces with Internet Relay Chat servers. It acts as a client and enables you to receive and send messages on IRC.

##### Events:
 * [x] Message received

##### Actions:
 * [x] Send message
 * [x] Join channel
 * [x] Part channel

#### [[JabberBee]]
This bee connects to an XMPP/Jabber server, triggering events on incoming messages as well as offering an action to send messages.

##### Events:
 * [x] Message received

##### Actions:
 * [x] Send message

#### [[JenkinsBee]]
Triggers events when a build job's state changes and offers an action to trigger new builds on a Jenkins CI.

##### Events:
 * [x] Status changed

##### Actions:
 * [x] Trigger build

#### [[NagiosBee]]
Watches a Nagios instance for status changes and triggers events accordingly.

##### Events:
 * [x] Status changed

#### [[RSSBee]]
Polls RSS feeds and fires events when new feed items have been found.

##### Events:
 * [x] New feed item

#### [[TimeBee]]
A bee that fires events at given timestamps.

##### Events:
 * [x] Timer triggered

#### [[TumblrBee]]
The TumblrBee allows you to post new texts and quotes to a Tumblr blog.

##### Actions:
 * [x] Post text
 * [x] Post quote

#### [[TwitterBee]]
Fires events when new mentions have been found and allows you to post new tweets.

##### Events:
 * [x] New mention found

##### Actions:
 * [x] Post tweet

#### [[WebBee]]
A tiny HTTP server ready to receive GET or POST requests, which cause events to be fired accordingly. It also allows you to send POST requests with JSON data to other servers yourself. 

##### Events:
 * [x] GET request received
 * [x] POST request received

##### Actions:
 * [x] POST request with JSON data

#### [[TelegramBee]]
A bee that allows to send messages through Telegram using Telegram's API and bots.

##### Events:
 * [x] Read messages from Telegram's bot.

##### Actions:
 * [x] Send messages to a Telegram chat.

#### [[TransmissionBee]]
A bee that allows to add torrents/magnets using Telegram's bot.

##### Events:
 * [x] Read torrents/magnets from Telegram.

##### Actions:
 * [x] Add torrents to Transmission Daemon using Transmission API.

## Special Duty Bees

#### [[AnelPowerCtrlBee]]
Anel PowerCtrls are network-enabled power sockets. This bee lets you turn on/off those remote power sockets.

##### Actions:
 * [x] Turn on/off power socket

#### [[EFABee]]
A Bee that can query EFA (Elektronische Fahrplan Auskunft) APIs for train and bus schedules.

##### Events:
 * [x] Departure for stop found

##### Actions:
 * [x] Retrieve next departures for a stop

#### [[HueBee]]
HueBee is able to talk to the Philips Hue bridge, enabling you to turn your lights on or off, and even to change their colors.

##### Actions:
 * [x] Turn on/off light
 * [x] Set color on light

#### [[NotificationBee]]
Provides an action to trigger freedesktop.org notifications.

##### Actions:
 * [x] Notify

#### [[SerialBee]]
SerialBee reads and writes from tty/serial (COM port) devices.

##### Events:
 * [x] Line received

##### Actions:
 * [x] Send text 

#### [[SpaceAPIBee]]
A bee that connects to a SpaceAPI instance, usually run in hacker spaces.

##### Events:
 * [x] Status of the space has changed

##### Actions:
 * [x] Query current space status
