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
The purpose of my app is to help people stick to their habits. Users can input the habits they want to start/maintain and the app reminds them of the tasks using an alarm and tracks how well users have been doing their habits using a color-coded calendar.

#### Audience
My app is generalized to be used by everyone of all age groups and interests. Each user customizes what they want to track. This app is perfect for anyone who has trouble remembering daily tasks or wants to start grooming better habits for their lives.

#### Experience
A normal user would input all their daily/weekly tasks along with an optional time for when they would want to be reminded of this task. Once a task is completed, the user checks it off the list. A power user would be more competitive and aim to keep the streak going and collect more points to unlock more features.

[Back to top ^](#)

---

### Technical

#### Screens
- List of tasks/habits
- More information about habit / Delete
- Add new habits
- Color-coded calendar
- Store to use points for upgrades (ability to add more habits, transfer forgotten tasks to the next day, or see charts/graphs of the progress)
- Connect with friends

#### External services
- Google Calendar API
- Firebase
- CoreData

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
- ListHabitsView - list of habits/tasks / points
- HabitInformationView - more information of habits (i.e. alarm time) / edit alarm time / add new habit
- calendarView - tracking calendar
- storeView - store

* View Controllers
  * [list all view controllers you will need] 
- ListHabitsViewController
- HabitInformationViewController
- calendarViewController
- storeViewController

* Other Classes
  * [list any other classes you will need]

#### Data models
* [list all Firebase data models your app will need]
- Username
- Password
- Progress (days of keeping up the habits)

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]
- Create list of habits screen [5 hours] - Make Screen and View Controller
- Create more information/add habits screen [5 hours] - Make Screen and View Controller to Code except for alarm

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
- Implement CoreData [1 day]
- Add alarm to add habits screen [2 days]
- Create calendar API [2 days]

#### Week 3
* [goals for the week]
- Find and add icons for app [2 hours]
- Add code for point system and implement it on habitCell [1 day]
- Build store UI [1 day]
- Add code behind store [2 days]

#### Week 4
* [goals for the week, should be finishing all core features]
- Finalize everything [1 day]
- Make logo, … [1 day]
- Write descriptions [1 day]
- Fixing bugs and more polishing - ongoing timeframe - make sure there aren’t any majorbugsUser testing [3 hours]
- Launching the app [8-12 hours] - setting up developer account and iTunes account,then uploading to iTunes account

#### Week 5


[Back to top ^](#)