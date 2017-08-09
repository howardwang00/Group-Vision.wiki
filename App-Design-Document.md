## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

### App Design

#### Objective

Group Connect is an app that allows users to connect via a map, where users can see all the locations of others in their groups. Create a group to keep track of your family and friends when traveling together to make sure no one gets lost, and make meeting up with others so much easier.

#### Audience

The users of Group Connect are anyone who wants to be able to keep a group of people connected and make meeting up easier. Users can be family members, friends, or a tour group in any occasion where people need to split up.

#### Experience

When a group of people want to split up and still know the locations of others in the group on demand, a group leader would begin by going into the app and creating the group. Then, the group leader would tell the others in the group or send the group code to all members, allowing the members access into the app. Once members join the group, they can see the locations of all members or leave the group. When the people want to meet up, they can simply check the map and see where everybody in the group can meet up easily. Users would have a simple and quick way to see where their friends and family are on demand without hassle after making a group.

[Back to top ^](#)

---

### Technical

#### Screens
* Create Username Screen - set your name!
* Group Screen - Enter in group code and tap JOIN to enter an existing group, or tap CREATE to make your own group!
* Map Screen - Displays group code on top, map in the middle with members' locations, and LEAVE button to leave your current group.

#### External services
* UserDefaults
* Google Maps API
* Firebase API
* Marker Icons:
    * Credit: https://support.flaticon.com/hc/en-us/articles/207248209-How-I-must-insert-the-attribution-
    * Possible Choices:
        * https://www.flaticon.com/free-icon/rec_196107
        * https://www.flaticon.com/free-icon/rec_183627
        * https://www.flaticon.com/free-icon/dot-inside-a-circle_106874
        * https://www.flaticon.com/free-icon/success_148767

* https://color.adobe.com/
* https://coolors.co/ef271b-f75c03-004e64-ffae03-00cc66

#### Views, View Controllers, and other Classes
* Views
  * Create Username Screen View
  * Group Choosing View
  * Map Screen View
* View Controllers
  * CreateUsernameViewController
  * GroupViewController
  * MapViewController
* Other Classes
  * GroupService.swift
  * LocationService.swift

#### Data models
* User.swift

[Back to top ^](#)

---

### MVP Milestones

#### Week 1
* Make UI for Creating Username - 1 day
* Implement Firebase Anonymous Authentication - User ID and Name Only - 5 days
    * Create User and UserService classes - 1 day
    * Attempt to create users without Authentication - Permission Denied - 2 days
    * https://firebase.google.com/docs/auth/ios/anonymous-auth

#### Week 2
* Firebase Anonymous Authentication (Continued) - 1 day
    * Add Anonymous Authentication and Store Usernames in Database
    * Implement logged in User logic
* Build UI for Creating and Joining Groups - 1 day
* Google Maps API - Displaying current location on a map UI - 1 day https://developers.google.com/maps/documentation/ios-sdk/
https://developers.google.com/places/ios-api/start
    * Add Cocoapods, Get Google Maps Key, Get Current Location
    * Display Current Location on app
* Group Creation and Joining UI, Create Groups on Firebase - 2 day

#### Week 3
_finishing a usable build_
* Groups
    * Use Dictionary Keys for Groups - 1 day
    * Displaying Group Code and Leaving Groups - 1 day
    * Joining Groups, Put Location on Firebase. Add Leave Confirmation - 1 day
    * Alert for non-existing group, Stay in Group When App Boots
* Displaying locations of group members - 4 days
    * Use Markers to Display Group Member Locations - 1 day
    * Show username when tapping dot, Refactor Firebase Database for Usernames - 1 day


#### Week 4
_starting the polish_
* Displaying locations of group members - cont
    * Group Code Alert, Customize Markers - 1 day
    * Show time last active when tapping dot - 1 day
    * Work out App Design and UI, Add Changing Username in Separate Screen from CreateUsername - 1 day
    * Adding Meetup Locations, Creating markers for meetup, Adding Confirmation Button - 2 days

#### Week 5
_submitting to the App Store_
  * Revert Meetups, Color Scheme for Create Username - 1 day
  * Color Scheme and Fonts Design of App - 1 day
  * Add Launch Screen?, Push to App Store (Icon, Keywords, Screenshot, and Description) - 1 day
  * Add Extra Features


​#### Extra Features:
* Joining Multiple Groups
* More Security for Groups - Password
* Tutorial/Help
* Indicate Meetup Locations
* Meetup Nofications
* Animate Meetup - https://medium.com/@RobertGummesson/a-look-at-uiview-animation-curves-part-1-191d9e6de0ab
* Group Leader - Ban People From Groups
* Group Expiration Time - set by leader or member
* Group list - Tap Name to go to their location. Bar similar to Slack
* Customizable Location Dot
* Animations for Markers - Failed to work
* Share Group Code Using IMessage/text
* Tell Users to Turn Auto Capitalization On for Entering Group Code
* Location Radius
* Zooming out - Nearby Markers Merge
* Scannable Group QR Code

[Back to top ^](#)