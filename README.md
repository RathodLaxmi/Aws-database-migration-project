# AWS Database Migration: EC2 MySQL to Amazon RDS

## Project Overview
This project demonstrates the migration of a MySQL database hosted on an Amazon EC2 instance to Amazon RDS (Relational Database Service).

The main objective is to move the database from a self-managed environment to a managed AWS database service.

## AWS Services Used
- Amazon EC2 – Hosts the source MySQL database.
- Amazon RDS – Hosts the migrated database.
- AWS VPC – Provides network connectivity.
- Security Groups – Controls database access.
- MySQL – Database management system.

## Project Implementation Steps
1. Launch an EC2 instance.
2. Connect to EC2 using SSH.
3. Install and configure MySQL Server.
4. Create a database and insert sample records.
5. Create an Amazon RDS MySQL instance.
6. Configure RDS security groups.
7. Export the database from EC2 using mysqldump.
8. Transfer the database backup.
9. Import the database into Amazon RDS.
10. Connect to RDS and verify the migrated data.

## Expected Output
- Successful migration of MySQL database from EC2 to RDS.
- Database and tables available in Amazon RDS.
- Successful database connectivity and data verification.

## Skills Learned
- AWS EC2
- Amazon RDS
- MySQL Database Administration
- Linux Commands
- Database Backup and Restore
- AWS Networking and Security Groups

## Conclusion
Successfully migrated a MySQL database from an EC2 instance to Amazon RDS, demonstrating database migration, backup, restoration, and cloud database management.
