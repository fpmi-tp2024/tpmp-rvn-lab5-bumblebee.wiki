# Specification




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
- **`set`** - template for each variable, taking the vaue as an argument for selected variable, returning the status of success as a bool-type;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "_DD.MM.YYYY_".

### Workout object

Variables:
- **`id`**, represents id of the workout, serves as a primary autoincrement key in database
- **`duration`**, represents duration of the workout in minutes
- **`type`**, represents type of the workout from the enumeration

Functions:
- **`get`** - template for each variable, returning the value of selected variable;
- **`set`** - template for each variable, taking the vaue as an argument for selected variable, returning the status of success as a bool-type;
- **`calculateCalories`** - function for calculating calories depending on the duration, type and physiological parameters of user;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "Workout #_id_: _type_, _duration_ mins, _calculateCalories()_ calories consumed."

### User object

    class User {
        -name : string
        -age : int
        -height : double
        -weight : double
        +getName() string
        +getAge() int
        +getHeight() double
        +getWeight() double
        +getName(string) bool
        +getAge(int) bool
        +getHeight(double) bool
        +getWeight(double) bool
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
        +getName(string) bool
        +getAge(int) bool
        +getHeight(double) bool
        +getWeight(double) bool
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