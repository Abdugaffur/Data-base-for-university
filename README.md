# Westford Event Management Database

`westford.accdb` is a Microsoft Access database for managing students, events, participant registrations, referees, and competition results.

The project is designed primarily for local use in Microsoft Windows.

## Features

- Store student information
- Maintain a list of events and their schedules
- Register students for events
- Manage referee information
- Enter scores and mark winners
- Navigate related records through Microsoft Access forms

## Database Structure

### Main Tables

| Table | Purpose |
|---|---|
| `students` | Student information |
| `events` | Events or competitions |
| `registrations` | Links students to selected events |
| `refereel` | Referee information |
| `result` | Registration results and final scores |

### `students` Table Fields

| Field | Type |
|---|---|
| `student id` | Number |
| `first name` | Short Text |
| `last name` | Short Text |
| `email id` | Short Text |
| `phone number` | Short Text |

### `events` Table Fields

| Field | Type |
|---|---|
| `event id` | Number |
| `event name` | Short Text |
| `rules` | Long Text |
| `criteria` | Long Text |
| `schedule` | Date and Time |

### `registrations` Table Fields

| Field | Type |
|---|---|
| `registration id` | Number |
| `student id` | Number; linked to `students` |
| `event id` | Number; linked to `events` |

### `refereel` Table Fields

| Field | Type |
|---|---|
| `refereel id` | Number |
| `name` | Short Text |
| `email` | Short Text |
| `phone` | Short Text |

### `result` Table Fields

| Field | Type |
|---|---|
| `result id` | Number |
| `registration id` | Number; linked to `registrations` |
| `score` | Number |
| `winner` | Yes/No |
| `refereel id` | Number; linked to `refereel` |

## Relationships

- One student can have multiple registrations.
- One event can have multiple registrations.
- A registration can have an associated result.
- A referee can be associated with one or more results.

Main database relationships:

```text
students ──< registrations >── events
                   │
                   └── result >── refereel
```

## User Interface

The database includes the following forms:

| Form | Purpose |
|---|---|
| `frmstudents` | Manage student records |
| `subfrmRegistration` | Register participants |
| `result subform` | View or enter results |
| `result subform1` | Additional result form |
| `subresult` | Subform for result records |

## Requirements

- Microsoft Windows
- Microsoft Access or Microsoft 365 with support for opening `.accdb` files
- Microsoft Access Database Engine of the matching architecture if the database is used from an external application or through ODBC

Microsoft Access Database Engine is normally not required for standard use directly in Microsoft Access.

## Getting Started

1. Save the project folder in a location where you have write access.
2. Open [`westford.accdb`](westford.accdb) in Microsoft Access.
3. If Access displays a security warning, enable content only when the database comes from a trusted source.
4. Use the database forms to enter and view records.

Do not run Microsoft Access with administrator privileges solely to open the database. Make sure the project folder has both read and write permissions, otherwise Access may not be able to save changes.

## Backup

Create a backup before editing the database structure:

```powershell
Copy-Item .\westford.accdb .\westford-backup.accdb
```

Regularly copy the database after completing work and store the backup separately from the active project folder.

## Working Recommendations

- Do not rename tables or fields without updating all related forms.
- Use unique identifiers for students, events, registrations, and referees.
- Do not open and edit the same database copy from multiple locations at the same time.
- Close the database only after data entry is complete.
- Before sharing the database over a network, verify the local and network configuration of Microsoft Access.

## Project Structure

```text
proekt/
├── westford.accdb
└── README.md
```
