# Specification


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

## Project Objects

### Date object 

Variables:
- **`day`**, represents day of the date;
- **`month`**, represents month of the date;
- **`year`**, represents year of the date.

Functions:
- **`get`** - template for each variable, returning the value of selected variable;
- **`set`** - template for each variable, taking the val``ue as an argument for selected variable, returning the status of success as a bool-type;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "_DD.MM.YYYY_".

### Workout object

Variables:
- **`id`**, represents id of the workout, serves as a primary autoincrement key in database
- **`duration`**, represents duration of the workout in minutes
- **`type`**, represents type of the workout from the enumeration

Functions:
- **`get`** - template for each variable, returning the value of selected variable;
- **`set`** - template for each variable, taking the value as an argument for selected variable, returning the status of success as a bool-type;
- **`calculateCalories`** - function for calculating calories depending on the duration, type and physiological parameters of user, returning the calories as a double-type;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "Workout #_id_: _type_, _duration_ mins, _calculateCalories()_ calories consumed."

### User object

Variables:
- **`name`**, represents name of the user
- **`age`**, represents age of the user
- **`height`**, represents height of the user in inches
- **`weight`**, represents weight of the user in pounds

Functions:
- **`get`** - template for each variable, returning the value of selected variable;
- **`set`** - template for each variable, taking the value as an argument for selected variable, returning the status of success as a bool-type;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "_name_, _age_ y.o., _height_/12'_height_%12'', _weight_ pds.";
- **`addWorkout()`** - function for adding the new workout to database which asks for details (type and duration) via console, returning the status of success as a bool-type;
- **`deleteWorkout()`** - function for deleting the existing workout from database which asks for details (id) via console, returning the status of success as a bool-type;
- **`editWorkout()`** - function for editing the existing workout in database which asks for details (id, type, duration) via console, returning the status of success as a bool-type;
- **`setGoal()`** - function for setting user's goals which asks for details (type, as a calorie count, duration, types of workouts) via console, returning the status of success as a bool-type;
- **`trackProgress(int)`** - function for tracking progress, taking the id-value of goal as an argument, showing the current progress of user;
- **`viewStatistics()`** - function for showing the total statistics as a total of calories consumed, types of workouts and summary of their durations;
- **`changeProfile(int)`** - function for changing the user's data, taking the type of data for change (0 - name, 1 - age, 2 - height, 3 - weight) as an argument and asking for details via console, returning the status of success as a bool-type.

 ```mermaid

classDiagram

    class WorkoutType {
        <<enumeration>>
        CARDIO
        HIIT
        UPPER
        CHEST
        BACK
        ARMS
        LOWER
        GLUTES
        LEGS
        CORE
        ABS
        RUNNING
        CYCLING
        SWIMMING
        YOGA
        PILATES
    }

    class Date {
        -day : int
        -month : int
        -year : int
        +getDay() int
        +getMonth() int
        +getYear() int 
        +setDay(int) bool
        +setMonth(int) bool
        +setYear(int) bool
        +validate() bool
        +printInfo() void
    }

    class Workout {
        -id : int
        -duration : int
        -type : WorkoutType
        -calculateCalories() double
        +getDuration() WorkoutType
        +getType() int
        +setDuration(int) bool
        +setType(WorkoutType) bool
        +validate() bool
        +printInfo() void
    }

    class User {
        -name : string
        -age : int
        -height : double
        -weight : double
        +getName() string
        +getAge() int
        +getHeight() double
        +getWeight() double
        +setName(string) bool
        +setAge(int) bool
        +setHeight(double) bool
        +setWeight(double) bool
        +validate() bool
        +printInfo() void
        +addWorkout() bool
        +deleteWorkout() bool
        +editWorkout() bool
        +setGoal() bool
        +trackProgress(int) void
        +viewStatistics() void
        +changeProfile(int) bool
    }

    class Database {
        -workouts: List~Workout~
        -goals: List~string~
    }
    
    Workout "*" --* Database
    Workout <-- "1" WorkoutType
    Workout *-- "1" Date
    User .. Database
    

 ```