# Database

## Candidates

SQLite: No

- Given that I plan to host my database on an Oracle Cloud instance and need to access it from outside as it is a serverless and file-based database.

PostgreSQL: Yes

- Scalability: PostgreSQL can handle a large number of concurrent users and data sizes, making it suitable for a variety of projects, from small to large scale.
- Cloud support: PostgreSQL is compatible with various cloud platforms, including Oracle Cloud, and can be easily set up and managed on these platforms.
- Extensibility: PostgreSQL supports custom functions, data types, and operators, which allows you to extend its capabilities as needed.
- Security: PostgreSQL offers a robust security model, including SSL support for secure communication, and role-based authentication and authorization.
  - Even tough I will not store any personal data
- ACID-compliant: PostgreSQL is ACID-compliant, ensuring the reliability and integrity of your data.

## PostgreSQL Version

14

## PostgreSQL Setup

1. Update and upgrade `apt` package manager

   > `sudo apt update`  
   > `sudo apt upgrade`

2. Install Docker

3. Pull official PostgreSQL image

4. Run on port 5432
