# Airport Management System

A menu-driven C++ console application for managing an airport's employees, tickets, flights and passenger feedback. Built as an Object-Oriented Programming semester project at FAST NUCES, Peshawar.

## Features

| Menu | What you can do |
| --- | --- |
| **Airport Details** | Name, location, history and an ASCII map of the fictional *Solara International Airport* |
| **Administrator → Employees** | Add, remove, update, clear and view airline and airport employees |
| **Administrator → Ticket Booking** | Book, delete, change seat type, search, list and back up tickets |
| **Administrator → Flight Details** | Add, update, delete and view international and domestic flights |
| **Passenger** | View flight details (booking is handled at the ticket booth) |
| **Feedback** | Leave a comment, saved to file |

The administrator menu uses the demo password `admin321`, set in the source code.

## Build and run

```bash
g++ -std=c++17 employee.cpp airline_employees.cpp airport_employees.cpp \
    flight_Schedule_type.cpp ticket_booking.cpp mainfinal.cpp -o airport
./airport
```

The single-file version builds on its own:

```bash
g++ -std=c++17 Complete_code.c++ -o airport
```

Run from the repository root so the program can find its text files.

## Data storage

| File | Contents |
| --- | --- |
| `International.txt`, `Domestic.txt` | Flight schedules |
| `feedback.txt` | Passenger feedback |
| `passenger_copy.txt` | Ticket backups (created on first backup) |

Employee and ticket records are held in memory and are cleared when the program closes.

## Design

![Class diagram](final_class_diagram_2.jpg)

| Class | Role |
| --- | --- |
| `Employee` | Base class: ID, name, salary, designation |
| `Airline_Employee` | Adds company and shift hours |
| `Airport_Employee` | Adds department |
| `Airline`, `Airport` | Manage their employee lists |
| `Ticket_Booking` | One ticket: passenger, route, seat type, random ticket ID |
| `Passenger` | Dynamic array of tickets, with a copy constructor used for backups |
| `Flight_Schedule` | Date, time, city, flight code |
| `Flight_Type` | Composed of arrival and departure schedules; edits the flight files |

Concepts used: inheritance, virtual functions, composition, encapsulation, copy constructors, dynamic memory, vectors and file handling.

## Project files

| File | Purpose |
| --- | --- |
| `mainfinal.cpp` | Menus and program flow |
| `employee.cpp`, `employees.h` | Base employee class |
| `airline_employees.*`, `airport_employees.*` | Employee types and managers |
| `ticket_booking.*` | Tickets and passengers |
| `flight_Schedule_type.*` | Flight schedules |
| `Complete_code.c++` | The whole application in one file |
| [`final_Project_Report.pdf`](final_Project_Report.pdf), `Project_Report.docx` | Project report |
| `final_class_diagram 1.jpg`, `final_class_diagram_2.jpg` | Class diagrams |

## Known limitations

- Ticket search can read past the end of the ticket list.
- Input is not validated; entering text where a number is expected breaks the menu.

## Team

- Alishba Tariq
- Muhammad Hasnain Saleem
