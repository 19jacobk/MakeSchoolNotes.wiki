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
This app uses coreData to save the user's typed out notes. Each note displays its own title and date, and can be selected to be further edited.

#### Audience
This app targets all phone users, as it is very helpful in day to day actions.

#### Experience
As a user, I want to be able to save lists of groceries to my phone, so I remember to buy them.
This is very similar to the basic iphone notes app.

[Back to top ^](#)
---

### Technical

#### Screens
The first screen is a table view that has table cells that act as references to the notes. Clicking on these table cells will lead you to the note screen, where you can change the title or body content. You can also press the add note button to create a new note, which will take you to an empty note screen.

#### External services
coreData is the one external service being used, so that the notes will be saved to the phone.

#### Views, View Controllers, and other Classes
* Views
ListNotesTableView - Displays table cell references to each of the notes. notes can be created or deleted here.
DisplayNoteView - Displays the notes with titles and body sections. Both can be edited in this page. Cancel and Save Buttons are provided to return back to the ListNotesTableView
* View Controllers
ListNotesTableViewController - contains the code for displaying, creating, or deleting notes, and also handles the segue to the DisplayNoteView
DisplayNoteViewController - contains the code for editing note content and returning to the ListNotesTableView
* Other Classes
CoreDataHelper - contains the code that saves, adds, deletes, or retrieves notes from the phone's memory.

#### Data models


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)