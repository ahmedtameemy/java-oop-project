# java-oop-project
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


