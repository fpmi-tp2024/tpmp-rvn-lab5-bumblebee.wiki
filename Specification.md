# Specification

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
- **`date`**, represents date of the workout

Functions:
- **`get`** - template for each variable, returning the value of selected variable;
- **`set`** - template for each variable, taking the value as an argument for selected variable, returning the status of success as a bool-type;
- **`calculateCalories`** - function for calculating calories depending on the duration, type and physiological parameters of user, returning the calories as a double-type;
- **`validate()`** - function for checking the validity of current variables' values, returning the status of succes as a bool-type;
- **`printInfo()`** - function for printing the object in user-friendly form, template for print: "Workout #_id_ (_date_): _type_, _duration_ mins, _calculateCalories()_ calories consumed."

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

## Project Components

 ```mermaid

---
title: Component diagram
---

classDiagram

    namespace Application {

        class User {
            <<component>>
        }

        class System {
            <<component>>
        }

    }

    class Database 

    User-->System
    System-->Database

 ```

 ```mermaid

---
title: File diagram
---

flowchart TD;

    File_1[main.cpp]
    File_2[user.cpp]-->File_1
    File_3[workout.cpp]-->File_1
    File_4[data.cpp]-->File_3
    File_5[user.h]-->File_2
    File_6[workout.h]-->File_3
    File_7[data.h]-->File_4
    File_8[database.db]-->File_1
    File_9((C++ Libraries))-->File_1
    File_9((C++ Libraries))-->File_2
    File_9((C++ Libraries))-->File_3
    File_9((C++ Libraries))-->File_4

 ```

## Project Database

 ```mermaid

---
title: Database diagram
---

classDiagram

    namespace Database {
        
        class WORKOUTS {
            + id : PRIMARY AUTOINCREMENT INTEGER
            + day : INTEGER
            + month : INTEGER
            + year : INTEGER
            + type : INTEGER
            + duration : INTEGER
            + calories : REAL
        }
        
        class GOALS {
            + id : PRIMARY AUTOINCREMENT INTEGER
            + goal : TEXT
        }
        
        class CONFIG {
            + type: PRIMARY INTEGER
            + coefficient_duration : REAL
            + coefficient_height : REAL
            + coefficient_weight: REAL
        }

        class USER {
            + id : PRIMARY AUTOINCREMENT INTEGER
            + name : TEXT
            + age : INTEGER
            + height : REAL
            + weight : REAL
        }

    }
    
    WORKOUTS <|-- CONFIG
    WORKOUTS <|-- USER
    GOALS <|-- USER

 ```