# 🚦 Traffic Radar System

A Java console application that checks cars passing a radar for traffic violations, records each violation, and prints the total fine per car.

**Vision:** help regulate traffic flow by detecting violations automatically.

## Features

- Detects **speeding** based on vehicle type (private car, bus, truck)
- Detects **unfastened seatbelts**
- Records every violation with name, plate number, date, fine amount and description
- Prints a fine summary per plate number: total amount + list of violations
- **Extensible:** a new violation type only needs a new class that implements `ViolatedRule`

## Design

```mermaid
classDiagram
    class ViolatedRule {
        <<interface>>
        +test(Car car) boolean
    }
    class speedViolation
    class SeatbeltViolation
    class Radar {
        +addCar(Car car)
    }
    class Car {
        plateNumber
        speed
        typeCar
        Seatbelt_status
        List~Violation~ violations
    }
    class Violation {
        name
        plateNumber
        date
        price
        description
    }
    ViolatedRule <|.. speedViolation
    ViolatedRule <|.. SeatbeltViolation
    Radar ..> ViolatedRule : checks with
    Radar ..> Car
    Car "1" o-- "*" Violation
```

| Class | Responsibility |
|---|---|
| `Radar` | Receives cars and runs every rule against them |
| `ViolatedRule` | Interface for a traffic rule (`test(car)`) |
| `speedViolation` | Speed limit per vehicle type — fine 300 |
| `SeatbeltViolation` | Seatbelt not fastened — fine 100 |
| `Car` | Plate number, speed, type, seatbelt status, list of violations |
| `Violation` | One recorded violation |

## Tech

Java 22 · Maven · OOP (interfaces, polymorphism, open/closed principle)

## Run

```bash
git clone https://github.com/ESMAILNASR/Radar-system.git
cd Radar-system
mvn compile
java -cp target/classes app
```

### Sample output

```
Traffic fine for car ABD1235
Total amount : 400
 Violataions :
     speed of 100 exceeded max allowed 80 : 300
     Seatbelt not fastned : 100
```

## Requirements

1. Create a violation when one exists
2. Get all fines: plate number with total amount
3. Get all violated rules with a count for each

Non-functional: the system should be extensible.
