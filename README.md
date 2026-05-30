# BookMyShow Theatre Show Management System

## Author

**Anwar**  
**Version:** 1.0

---

# Project Overview

This project designs the database schema for a simplified BookMyShow-style theatre ticketing platform.

The system allows users to:

- View theatres
- Browse available movies
- View shows running on a selected date
- View show timings for each movie
- Retrieve all shows for a given theatre on a specific date

The database design follows normalization principles up to **BCNF (Boyce-Codd Normal Form)** to eliminate redundancy and maintain data consistency.

---

# Problem Statement

For a given theatre, users can view:

- Upcoming dates
- Movies running on a selected date
- Available show timings for each movie

Example:

```text
PVR Nexus Forum Mall

25-Apr-2026

Baahubali 2: The Conclusion
12:15 PM

Saaho
10:00 AM
04:10 PM
06:20 PM

Darling
01:15 PM

Salaar
01:20 PM
```

---

# Entity Identification

## 1. Theatre

Represents a movie theatre.

### Attributes

| Attribute | Description |
|------------|-------------|
| theatre_id | Unique theatre identifier |
| theatre_name | Name of theatre |
| city | City location |
| address | Theatre address |

---

## 2. Movie

Represents a movie.

### Attributes

| Attribute | Description |
|------------|-------------|
| movie_id | Unique movie identifier |
| movie_name | Movie name |
| language | Movie language |
| duration_minutes | Duration in minutes |

---

## 3. Screen

Represents a screen inside a theatre.

### Attributes

| Attribute | Description |
|------------|-------------|
| screen_id | Unique screen identifier |
| theatre_id | Associated theatre |
| screen_name | Screen name |
| capacity | Seating capacity |

---

## 4. ShowDetails

Represents a movie show.

### Attributes

| Attribute | Description |
|------------|-------------|
| show_id | Unique show identifier |
| movie_id | Associated movie |
| screen_id | Associated screen |
| show_date | Date of show |
| start_time | Start time |
| end_time | End time |

---

# Entity Relationship Diagram

```text
Theatre
   |
   | 1 : M
   |
 Screen
   |
   | 1 : M
   |
 ShowDetails
   |
   | M : 1
   |
 Movie
```

---

# Database Normalization

## First Normal Form (1NF)

- Each column contains atomic values.
- No repeating groups.
- One show timing per row.

### Example

Incorrect:

```text
show_times = "10:00 AM, 04:10 PM, 06:20 PM"
```

Correct:

```text
One record per show timing.
```

---

## Second Normal Form (2NF)

- All non-key attributes depend on the whole primary key.
- Movie details depend only on movie_id.
- Theatre details depend only on theatre_id.

---

## Third Normal Form (3NF)

- No transitive dependencies.
- Theatre information stored only in Theatre table.
- Movie information stored only in Movie table.

---

## Boyce-Codd Normal Form (BCNF)

Every determinant is a candidate key.

Examples:

```text
movie_id → movie details

theatre_id → theatre details

screen_id → screen details

show_id → show details
```

Hence the schema satisfies BCNF.

---

# Database Tables

## Theatre Table

| Column | Data Type |
|----------|----------|
| theatre_id | INT |
| theatre_name | VARCHAR(100) |
| city | VARCHAR(50) |
| address | VARCHAR(255) |

---

## Movie Table

| Column | Data Type |
|----------|----------|
| movie_id | INT |
| movie_name | VARCHAR(150) |
| language | VARCHAR(50) |
| duration_minutes | INT |

---

## Screen Table

| Column | Data Type |
|----------|----------|
| screen_id | INT |
| theatre_id | INT |
| screen_name | VARCHAR(50) |
| capacity | INT |

---

## ShowDetails Table

| Column | Data Type |
|----------|----------|
| show_id | INT |
| movie_id | INT |
| screen_id | INT |
| show_date | DATE |
| start_time | TIME |
| end_time | TIME |

---

# SQL Implementation

## Create Theatre Table

```sql
CREATE TABLE Theatre (
    theatre_id INT PRIMARY KEY AUTO_INCREMENT,
    theatre_name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    address VARCHAR(255)
);
```

---

## Create Movie Table

```sql
CREATE TABLE Movie (
    movie_id INT PRIMARY KEY AUTO_INCREMENT,
    movie_name VARCHAR(150) NOT NULL,
    language VARCHAR(50),
    duration_minutes INT
);
```

---

## Create Screen Table

```sql
CREATE TABLE Screen (
    screen_id INT PRIMARY KEY AUTO_INCREMENT,
    theatre_id INT NOT NULL,
    screen_name VARCHAR(50),
    capacity INT,

    FOREIGN KEY (theatre_id)
    REFERENCES Theatre(theatre_id)
);
```

---

## Create ShowDetails Table

```sql
CREATE TABLE ShowDetails (
    show_id INT PRIMARY KEY AUTO_INCREMENT,
    movie_id INT NOT NULL,
    screen_id INT NOT NULL,
    show_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,

    FOREIGN KEY (movie_id)
    REFERENCES Movie(movie_id),

    FOREIGN KEY (screen_id)
    REFERENCES Screen(screen_id)
);
```

---

# Sample Data

## Insert Theatre

```sql
INSERT INTO Theatre
(theatre_name, city, address)
VALUES
('PVR Nexus Forum Mall','Hyderabad','Kukatpally, Hyderabad');
```

---

## Insert Movies

```sql
INSERT INTO Movie
(movie_name, language, duration_minutes)
VALUES
('Baahubali 2: The Conclusion','Telugu',171),
('Saaho','Telugu',170),
('Darling','Telugu',152),
('Salaar','Telugu',175);
```

---

## Insert Screens

```sql
INSERT INTO Screen
(theatre_id, screen_name, capacity)
VALUES
(1,'Screen 1',250),
(1,'Screen 2',200),
(1,'Screen 3',180);
```

---

## Insert Shows

```sql
INSERT INTO ShowDetails
(movie_id,screen_id,show_date,start_time,end_time)
VALUES
(1,1,'2026-04-25','12:15:00','15:06:00'),

(2,2,'2026-04-25','10:00:00','12:50:00'),
(2,2,'2026-04-25','16:10:00','19:00:00'),
(2,3,'2026-04-25','18:20:00','21:10:00'),

(3,1,'2026-04-25','13:15:00','15:47:00'),

(4,3,'2026-04-25','13:20:00','16:15:00');
```

---

# P2 Solution

## Query to List All Shows for a Given Theatre and Date

### Input

```text
Theatre: PVR Nexus Forum Mall

Date: 2026-04-25
```

### SQL Query

```sql
SELECT
    t.theatre_name,
    m.movie_name,
    s.screen_name,
    sd.show_date,
    sd.start_time,
    sd.end_time
FROM ShowDetails sd
JOIN Movie m
    ON sd.movie_id = m.movie_id
JOIN Screen s
    ON sd.screen_id = s.screen_id
JOIN Theatre t
    ON s.theatre_id = t.theatre_id
WHERE t.theatre_name = 'PVR Nexus Forum Mall'
AND sd.show_date = '2026-04-25'
ORDER BY m.movie_name, sd.start_time;
```

---

# Expected Output

| Theatre | Movie | Screen | Date | Start Time |
|----------|----------|----------|----------|----------|
| PVR Nexus Forum Mall | Baahubali 2: The Conclusion | Screen 1 | 2026-04-25 | 12:15 PM |
| PVR Nexus Forum Mall | Darling | Screen 1 | 2026-04-25 | 01:15 PM |
| PVR Nexus Forum Mall | Saaho | Screen 2 | 2026-04-25 | 10:00 AM |
| PVR Nexus Forum Mall | Saaho | Screen 2 | 2026-04-25 | 04:10 PM |
| PVR Nexus Forum Mall | Saaho | Screen 3 | 2026-04-25 | 06:20 PM |
| PVR Nexus Forum Mall | Salaar | Screen 3 | 2026-04-25 | 01:20 PM |

---

# Conclusion

This project demonstrates the design of a normalized relational database for a theatre show management system similar to BookMyShow. The schema follows 1NF, 2NF, 3NF, and BCNF standards while supporting efficient retrieval of movie show schedules for a selected theatre and date.

---

# Submitted By

**Name:** Anwar Shaik
**Project:** BookMyShow Theatre Show Management System  
**Assignment:** Database Design & SQL Querying  
**Version:** 1.0