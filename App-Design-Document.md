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
    * [Week 6](#week-6)

---

### App Design

#### Objective

Group Connect is an app that allows users to connect via a map, where users can see all the locations of others in their groups. Create a group to keep track of your family and friends when traveling together to make sure no one gets lost, and make meeting up with others so much easier.

#### Audience

The users of Group Connect are anyone who wants to be able to keep a group of people connected and make meeting up easier. Users can be family members, friends, or a tour group in any occasion where people need to split up.

#### Experience

When a group of people want to split up and still know the locations of others in the group on demand, a group leader would begin by going into the app and creating the group. Then, the group leader would tell the others in the group or send the group code to all members, allowing the members access into the app. Once members join the group, they can see the locations of all members or leave the group. When the people want to meet up, they can simply check the map and see where everybody in the group can meet up easily. Users would have a simple and quick way to see where their friends and family are on demand without having to do anything after making a group.

[Back to top ^](#)

---

### Technical

#### Screens
* Username Screen - set your name!
* Start Screen - Enter in group code and tap JOIN to enter an existing group, or tap CREATE to make your own group!
* Map Screen - Displays group code on top, map in the middle with members' locations, and LEAVE button to leave your current group.

#### External services
* UserDefaults?
* Google Maps API
* Firebase API

#### Views, View Controllers, and other Classes
* Views
  * Username Screen View
  * Group Choosing View
  * Map Screen View
* View Controllers
  * CreateUsernameViewController
  * ChooseGroupViewController
  * GroupMapViewController
* Other Classes
  * LocationService.swift

#### Data models
* Group.swift
* User.swift

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

1. Google Maps API - Implementing current location - 2 days
2. Creating Firebase Database - Current Location - 1 day
3. Users vs Firebase Authentication? (Create Username) - 1 day
4. Groups in Firebase Database (Creating and Joining Groups) - 4 days
5. Displaying locations of group members - 2 days
6. Adding member labels over corresponding location dots - 1 day
7. Polishing app and UI

#### Week 1
_planning your app_
* Planning milestones

#### Week 2
* Google Maps API - Current location - 2 days
* Creating Firebase Database - Current Location - 1 day

#### Week 3
* Users vs Firebase Authentication? (Create Username) - 1 day
* Groups in Firebase Database (Creating and Joining Groups) - 4 days

#### Week 4
_finishing a usable build_
* Displaying locations of group members - 2 days (Usable Build)
* Adding member labels over corresponding location dots - 1 day

#### Week 5
_starting the polish_
* Polishing app and UI

#### Week 6
_submitting to the App Store_
* Completing app for Demo Day

[Back to top ^](#)