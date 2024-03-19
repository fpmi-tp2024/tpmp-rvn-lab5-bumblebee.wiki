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

 ```mermaid

---
title: Class diagram
---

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