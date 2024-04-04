# Functionality


## Use-case

This use-case diagram represents a fitness application where a user can perform various actions. The user can delete a workout, add a workout, edit a workout, set a goal, track progress, view statistics, and change their profile. These actions are all performed through the application, which interacts with a database for validation and storage of user information.

Case #1 (Interacting with the information about workouts):
1. User enters the application.
2. User selects the option to delete a workout, to add a new workout or to edit an existing workout.
3. User interacts with the workout edit feature.
4. The application saves the data to the database.
5. Finishing session.

Case #2 (Interacting with the information about goals):
1. User enters the application.
2. User selects the option to add a goal or to track a goal.
3. User interacts with the goal setting feature or the goal tracking feature
4. User views statistics regarding their workouts.
5. The application saves the data to the database.
6. Finishing session.

Case #3 (Interacting with the profile information)
1. User enters the application.
2. User selects the option to edit a profile info.
3. User interacts with the profile edit feature.
4. The application saves the data to the database.
5. Finishing session.

 ```mermaid

---
title: Case diagram
---

flowchart TD;

    User((User))-->Action_1[Delete workout]-. extends .->Action_3[Edit workout]
    User((User))-->Action_2[Add workout]-. extends .->Action_3[Edit workout]
    User((User))-->Action_3[Edit workout]-->Application((Application))
    User((User))-->Action_4[Set goal]-->Application((Application))
    User((User))-->Action_5[Track progress]-->Application((Application))
    User((User))-->Action_6[View Statistics]-->Application((Application))-->Database[(Database)]
    User((User))-->Action_7[Change profile]-->Application((Application))-->Action_8[Validate]-->Database[(Database)]

 ```