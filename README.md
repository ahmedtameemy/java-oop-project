# java-oop-project
# Civil Services Office (Project 18)

Java OOP project: a console application for a civil services office in Hilla. It handles requests for national ID cards, passports, and certificates. Officers can register citizens, check required papers before accepting a request, manage a priority queue (older citizens and people with disabilities are called first), track each request across its stages, print a daily report, and keep all data saved in CSV files inside the `data/` folder.

## At a glance

| Item | Details |
| :--- | :--- |
| **Language** | Java (console application) |
| **File** | `officeconsole3.java` (11 classes + `BackRequest` helper exception) |
| **Team** | 4 members |
| **Team leader** | Ahmed Tameem |
| **Lecturer** | Asst. Lec. Idrees Al-Hashemi |

> **Note for the team:** This README matches our current `officeconsole3.java` file. It explains how the classes fit together, who owns what, and who explains which helper/storage/console methods during the demo so nothing is left uncovered and no one gets overloaded. Read through your own part carefully and test it before our presentation.

## In this document
1. [What the program does](#1-what-the-program-does)
2. [Team and ownership](#2-team-and-ownership)
3. [How the classes connect](#3-how-the-classes-connect)
4. [Office rules and saved files](#4-office-rules-and-saved-files)
5. [Class by class breakdown](#5-class-by-class-breakdown)
6. [Presentation guide: method-by-method assignment](#6-presentation-guide-method-by-method-assignment)
7. [How to compile and run](#7-how-to-compile-and-run)
8. [Demo walkthrough](#8-demo-walkthrough)
9. [Quick test checklist](#9-quick-test-checklist)

---

## 1. What the program does
* **Officer login:** Officers sign in with their ID and password. The head officer can add new officers and view everyone's activity.
* **Citizen registration:** The system assigns each citizen a numeric ID automatically and records name, age, and disability status.
* **Requests & document check:** Supports National ID, Passport (normal or urgent), and Certificate (birth or marriage). It blocks duplicate open requests, enforces age 15+ for marriage certificates, lists the required papers, and refuses the request if anything is missing.
* **Priority queue:** Gives citizens a daily queue number and calls the next person based on priority first, then arrival order. Giving a queue number also starts the citizen's requests for the day.
* **Stage tracking & day progression:** Requests move through `received -> in progress -> ready -> delivered`. Starting the next day resets the queue, prints the daily report, and automatically advances started requests based on elapsed days (up to `ready`), printing a pickup message when a request becomes ready.
* **Fees, ready dates & search:** Shows the fee (IQD) and expected ready date, and lets officers search by citizen ID or request number.
* **Daily report:** Summarizes today's requests by type, total fees collected for the day, and how many citizens are still waiting in the queue.
* **CSV persistence:** Loads saved data from `data/` when the program starts and saves everything back when you shut it down.
* **Safe navigation:** Typing `0` at any prompt cancels the current action and goes back (via `BackRequest`). Every page loops until you go back, log out, or shut down from the login screen.

---

## 2. Team and ownership

| Member | Core Classes | Related Methods (from `Office`, `OfficeStorage`, `officeconsole3`) |
| :--- | :--- | :--- |
| **Shams** | `Citizen`, `CitizenList` | **Office:** `registerCitizen`, `findCitizen` <br> **OfficeStorage:** `saveCitizens`, `loadCitizens` <br> **officeconsole3:** `registerCitizen`, `isDigits`, `readId`, `readName`, `readNumber`, `readYesNo` |
| **Hassan Musaddaq** | `ServiceRequest`, `DocumentChecklist`, `ServiceCounter` | **Office:** `giveQueueNumber` <br> **officeconsole3:** `giveQueueNumber`, `callNextCitizen`, `moveRequestForward`, `sendReadyMessage` |
| **Zahraa** | `RequestList`, `Report` | **Office:** `createRequest`, `submitRequest`, `findRequest`, `findRequestsOfCitizen` <br> **OfficeStorage:** `saveRequests`, `loadRequests` <br> **officeconsole3:** `searchPage`, `searchByCitizen`, `searchByNumber`, `showFeeAndDate`, `showReport` |
| **Ahmed Tameem** (leader) | `Officer`, `Office`, `officeconsole3`, `BackRequest` | **OfficeStorage:** `clean`, `save`, `load`, `saveOfficers`, `loadOfficers`, `saveState`, `loadState` <br> **officeconsole3:** `main`, `run`, `askLogin`, `officerPage`, `showMenu`, `officersPage`, `addOfficer`, `showOfficers`, `openRequest`, `startNextDay`, `readAnswer`, `readChoice`, `readText` |

### Presentation order
| Order | Member | Main focus | What their part tells |
| :---: | :--- | :--- | :--- |
| 1 | **Shams** | `Citizen`, `CitizenList`, citizen storage & input checks | How a citizen's details are typed, validated, stored in memory, and saved/loaded in `citizens.csv`. |
| 2 | **Hassan** | `ServiceCounter`, `ServiceRequest`, `DocumentChecklist` | How a citizen takes a queue number, gets called fairly, submits a request with checked documents, and receives ready notices. |
| 3 | **Zahraa** | `RequestList`, `Report`, request storage & search | Where requests live, how we block duplicates, how officers search them, how `requests.csv` works, and how the daily report is built. |
| 4 | **Ahmed** | `Officer`, `Office`, `BackRequest`, `OfficeStorage`, `officeconsole3` | Who logs in, how `Office` connects everything, how `0` goes back, how state/officers persist, and the live demo. |

---

## 3. How the classes connect

## UML Class Diagram
<img width="3686" height="3284" alt="UML-diagram" src="https://github.com/user-attachments/assets/f966d8d4-589e-437d-915f-86038b8bfdec" />

## Interactive UML Diagram (Mermaid)

```mermaid
classDiagram
    class officeconsole3 {
        +Scanner input
        +Office office
        +OfficeStorage storage
        +Officer currentOfficer
        +main(String[] args) void
        +run() void
        +officerPage() void
    }

    class BackRequest {
        <<exception>>
    }

    class Office {
        -CitizenList citizens
        -RequestList requests
        -ServiceCounter counter
        -Officer[] officers
        -int officerCount
        -int nextOfficerId
        -int nextCitizenId
        -int today
        +getCitizens() CitizenList
        +getRequests() RequestList
        +getCounter() ServiceCounter
        +getToday() int
        +startNextDay() void
        +addOfficer(String name, String pw, boolean isHead) void
        +getOfficerCount() int
        +getOfficer(int idx) Officer
        +findOfficer(int id) Officer
        +login(int id, String pw) Officer
        +giveQueueNumber(Citizen c) int
    }

    class OfficeStorage {
        +String DATA_FOLDER
        +String CITIZENS_FILE
        +String REQUESTS_FILE
        +String OFFICERS_FILE
        +String STATE_FILE
        +save(Office office) void
        +load(Office office) void
        +clean(String s) String
    }

    class Citizen {
        -String id
        -String name
        -int age
        -boolean hasDisability
        -int ticketDay
        +getId() String
        +getName() String
        +getAge() int
        +hasDisability() boolean
        +getTicketDay() int
        +setTicketDay(int day) void
        +priorityLevel() int
        +getInfo() String
    }

    class CitizenList {
        -Citizen[] citizens
        -int count
        +getCount() int
        +get(int index) Citizen
        +find(String id) Citizen
        +add(Citizen citizen) boolean
    }

    class Officer {
        -int id
        -String name
        -String password
        -boolean isHead
        -int requestsOpened
        +getId() int
        +getName() String
        +isHead() boolean
        +getRequestsOpened() int
        +checkPassword(String attempt) boolean
        +getPasswordForStorage() String
        +countRequest() void
        +getRole() String
        +getInfo() String
    }

    class ServiceRequest {
        -int number
        -String citizenId
        -int type
        -int option
        -int status
        -int dayReceived
        -int dayStarted
        -int officerId
        +getNumber() int
        +getCitizenId() String
        +getType() int
        +getOption() int
        +getStatus() int
        +getDayReceived() int
        +getDayStarted() int
        +getOfficerId() int
        +isStarted() boolean
        +typeName() String
        +expectedReadyDay() int
        +moveToNextStage() boolean
        +updateByTime(int today) boolean
        +getInfo() String
    }

    class RequestList {
        -ServiceRequest[] requests
        -int count
        +getCount() int
        +get(int index) ServiceRequest
        +add(ServiceRequest r) boolean
        +find(int number) ServiceRequest
        +hasOpenRequest(String citId, int type, int opt) boolean
        +findByCitizen(String citizenId) ServiceRequest[]
    }

    class ServiceCounter {
        -Citizen[] waiting
        -int[] ticketNumbers
        -int waitingCount
        -int nextTicket
        -int lastCalledTicket
        +getWaitingCount() int
        +getLastCalledTicket() int
        +reset() void
        +isWaiting(String citizenId) boolean
        +giveTicket(Citizen citizen) int
        +callNext() Citizen
    }

    class DocumentChecklist {
        -String[] documents
        -boolean[] hasDoc
        +getCount() int
        +getDocument(int index) String
        +setHas(int index, boolean val) void
        +isComplete() boolean
        +missingText() String
    }

    class Report {
        +show(RequestList requests, ServiceCounter counter, int today) void
    }

    officeconsole3 --> Office : runs / owns
    officeconsole3 --> OfficeStorage : loads / saves CSV
    officeconsole3 --> Officer : currentOfficer
    officeconsole3 ..> BackRequest : catches
    officeconsole3 ..> Report : calls
    officeconsole3 ..> DocumentChecklist : validates docs

    Office *-- CitizenList : stores citizens
    Office *-- RequestList : stores requests
    Office *-- ServiceCounter : owns queue
    Office *-- Officer : stores officers

    CitizenList o-- Citizen : holds
    RequestList o-- ServiceRequest : holds
    ServiceCounter o-- Citizen : queues

    OfficeStorage ..> Office : reads / writes
```




* Solid arrows mean "uses / holds".
* Dashed arrow means `officeconsole3` catches `BackRequest` when a user types `0` to cancel an operation.

---

## 4. Office rules and saved files

### Request codes
| Field | Values |
| :--- | :--- |
| `type` | `1` = National ID, `2` = Passport, `3` = Certificate |
| `option` | Passport: `1` = normal, `2` = urgent · Certificate: `1` = birth, `2` = marriage · National ID: `0` |
| `status` | `1` = received, `2` = in progress, `3` = ready, `4` = delivered |

### Fees, completion days, and required documents
| Request | Fee (IQD) | Days to complete | Required documents |
| :--- | :---: | :---: | :--- |
| National ID | 5,000 | 10 | Birth certificate, Residence card, 2 passport photos |
| Passport (normal) | 30,000 | 14 | National ID card, Citizenship certificate, 4 passport photos |
| Passport (urgent) | 60,000 | 3 | Same as normal + Proof of urgent travel |
| Certificate (birth) | 2,000 | 2 | Hospital birth notification, ID cards of the parents |
| Certificate (marriage) | 3,000 | 2 | Court marriage contract, ID cards of both spouses |

*(Marriage certificates also require the citizen to be at least 15 years old.)*

### Priority levels (used in `ServiceCounter.callNext()`)
| Level | Meaning |
| :---: | :--- |
| `0` | Normal |
| `1` | Age 60 or older, OR has a disability |
| `2` | Both (age 60+ AND has a disability) |

### Day numbering & CSV files
Instead of real calendar dates, the office tracks a day counter (Day 1, Day 2, ...). A request's clock only starts once the citizen gets a queue number (`dayStarted`). Its expected ready day is `dayStarted + daysToComplete()`.

| File | Columns | Managed by |
| :--- | :--- | :--- |
| `data/citizens.csv` | `id, name, age, hasDisability, ticketDay` | Shams (`saveCitizens` / `loadCitizens`) |
| `data/requests.csv` | `number, citizenId, type, option, status, dayReceived, dayStarted, officerId` | Zahraa (`saveRequests` / `loadRequests`) |
| `data/officers.csv` | `id, name, password, isHead, requestsOpened` | Ahmed (`saveOfficers` / `loadOfficers`) |
| `data/office_state.csv` | `today, nextCitizenId, nextOfficerId` | Ahmed (`saveState` / `loadState`) |

---

## 5. Class by class breakdown

* **`Citizen` (Shams):** Represents one citizen visiting the office. Fields: `id`, `name`, `age`, `hasDisability`, `ticketDay`. Methods: `getId()`, `getName()`, `getAge()`, `hasDisability()`, `getTicketDay()`, `setTicketDay(int day)`, `priorityLevel()`, `getInfo()`.
* **`CitizenList` (Shams):** Holds up to 200 registered citizens in an array (`Citizen[] citizens = new Citizen[200]`). Methods: `getCount()`, `get(int index)`, `find(String id)`, `add(Citizen citizen)`.
* **`ServiceRequest` (Hassan):** Stores a single request. Starts with `status = 1` and `dayStarted = 0`. Methods: `getNumber()`, `getCitizenId()`, `getType()`, `getOption()`, `getStatus()`, `getDayReceived()`, `getDayStarted()`, `getOfficerId()`, `restoreState(int status, int dayStarted)`, `isStarted()`, `start(int today)`, `typeName()`, `statusName()`, `requiredDocuments()`, `fee()`, `daysToComplete()`, `expectedReadyDay()`, `expectedReadyText()`, `moveToNextStage()`, `updateByTime(int today)`, `getInfo()`.
* **`DocumentChecklist` (Hassan):** Tracks required documents with parallel arrays (`String[] documents`, `boolean[] hasIt`). Methods: `getCount()`, `getDocument(int index)`, `setHas(int index, boolean value)`, `isComplete()`, `missingText()`.
* **`ServiceCounter` (Hassan):** Daily waiting queue (`Citizen[100]`, `ticketNumbers[100]`). `callNext()` compares `priorityLevel()` with `>` so higher priority goes first and ties go to earlier arrivals, then shifts remaining entries left.
* **`RequestList` (Zahraa):** Stores up to 1,000 service requests. Methods: `getCount()`, `get(int index)`, `nextNumber()`, `add(ServiceRequest request)`, `find(int number)`, `hasOpenRequest(String citizenId, int type, int option)`, `findByCitizen(String citizenId)`.
* **`Report` (Zahraa):** Prints the daily report via `show(RequestList requests, ServiceCounter counter, int today)` for all requests where `dayReceived == today`.
* **`Officer` (Ahmed):** Staff credentials, role (`isHead`), and `requestsOpened`.
* **`Office` (Ahmed):** Connects citizen list, request list, queue, officers (`Officer[50]`), and day counter. Automatically adds default head officer **Ahmed** (ID `1`, password `1234`).
* **`BackRequest` (Ahmed):** `RuntimeException` thrown when the user enters `0` inside a prompt to cancel cleanly.
* **`OfficeStorage` (Shared, coordinated by Ahmed):** Reads/writes CSV files in `data/`.
* **`officeconsole3` (Ahmed):** Main class and console menu loop (Options 1–10, plus `0` to log out).

---

## 6. Presentation guide: method-by-method assignment

* **1st — Shams:** `Citizen` (constructor, getters, `priorityLevel()`, `getInfo()`), `CitizenList`, `Office.registerCitizen()` / `findCitizen()`, `OfficeStorage.saveCitizens()` / `loadCitizens()`, and console input helpers (`isDigits()`, `readId()`, `readName()`, `readNumber()`, `readYesNo()`).
* **2nd — Hassan:** `ServiceCounter` (`giveTicket()`, `callNext()`, `reset()`, `isWaiting()`), `Office.giveQueueNumber()`, `ServiceRequest` (getters, `restoreState()`, `start()`, `moveToNextStage()`, `updateByTime()`), `DocumentChecklist`, and `officeconsole3` (`giveQueueNumber()`, `callNextCitizen()`, `moveRequestForward()`, `sendReadyMessage()`).
* **3rd — Zahraa:** `RequestList` (`add()`, `find()`, `hasOpenRequest()`, `findByCitizen()`), `Office` (`createRequest()`, `submitRequest()`, `findRequest()`, `findRequestsOfCitizen()`), `OfficeStorage` (`saveRequests()`, `loadRequests()`), `searchPage()`, `showFeeAndDate()`, and `Report.show()`.
* **4th — Ahmed:** `Officer`, `Office` (constructor, `startNextDay()`, officer management, login, state restoration), `BackRequest`, `OfficeStorage` (`clean()`, `save()`, `load()`, officers/state CSV), and `officeconsole3` (`main()`, `run()`, `askLogin()`, `officerPage()`, `officersPage()`, `openRequest()`, `startNextDay()`, `readAnswer()`, `readChoice()`, `readText()`).

---

## 7. How to compile and run

```bash
javac officeconsole3.java
java officeconsole3
