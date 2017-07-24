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
  * [Possible Extra Features](#extras)
  * [Possible Edge Cases](#edge-cases)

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
* Geofire - https://github.com/firebase/geofire-objc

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
  * LocationService.swift

#### Data models
* Group.swift
* User.swift

[Back to top ^](#)

---

### MVP Milestones

General Process:
1. Implement Firebase Authentication - User ID and Name Only - 3 days
2. Make UI for Creating Username - Link with Firebase and UserDefaults - 1 day
3. Google Maps API - Displaying current location on a map UI - 3 days
4. Create UI for Creating and Joining Groups - 1 day
5. Adding groups in Firebase Database (Creating Groups) - 2 days
6. Joining groups - 1 day
7. Displaying locations of group members - 3 days
8. Adding member labels over corresponding location dots - 1 day
9. Polishing app and UI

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
* Google Maps API - Displaying current location on a map UI - 1 days. https://developers.google.com/maps/documentation/ios-sdk/
https://developers.google.com/places/ios-api/start
    * Add Cocoapods, Get Google Maps Key, Get Current Location
    * Display Current Location on app
* Adding groups in Firebase Database (Creating Groups) - 2 days
    * Group Creation and Joining UI, Create Groups on Firebase - 2 day

#### Week 3
_finishing a usable build_
* Groups
    * Use Dictionary Keys for Groups - 1 day
    * Joining Groups, Put Location on Firebase - 1 day
* Get Location of Users Even When App is Closed
* Displaying locations of group members - 3 days
    * Organize User Locations into Groups on Firebase - 1 Day
    * Display locations of other members - 2 days

#### Week 4
_starting the polish_
* Adding member labels over corresponding location dots - 1 day

#### Week 5
_submitting to the App Store_
* Polishing App and UI
* Completing app for Demo Day

[Back to top ^](#)'


### Possible Extra Features
* Changing Username - Separate Screen from Create Username
* Joining Multiple Groups
* Scannable Group QR Code
* Tutorial/Help
* Indicate Meetup Locations
* Group Expiration Time - set by leader or member
* Group list - Tap Name to go to their location. Bar similar to Slack
* Customizable Dot

### Possible Edge Cases
* System Reaches Maximum Number of Groups - Group Code Generation Slows Down with more existing groups, and then Crashes at Maximum Number