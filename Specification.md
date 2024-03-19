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

---
title: Class diagram
---

classDiagram

    class Date {
        -day : int
        -month : int
        -year : int
        +getDay() int
        +getMonth() int
        +getYear() int 
        +getDay(int) void
        +getMonth(int) void
        +getYear(int) void
        +validate() bool
        +printInfo() void
    }

    class Workout {
    }

    class User {
        -id : int
        -id : int
        -id : int
        -id : int
        +validate() bool 
    }

    

    Address "1" --o Product
    Producer "1" --o Product
    Date "1" --o Product
    Product "*" --o Shop
    Shop "*" o-- Chain

    Address "1" --o Customer
    User --o Customer
    Customer o-- "*" Order
    User --o Administrator
    
    Order o-- "1" Cart
    Order o-- "1" Shipping

    Product "*" --o Cart
    Shop "1" --o Order

 ```