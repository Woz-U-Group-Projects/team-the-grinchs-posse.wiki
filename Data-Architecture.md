## Data Architecture Analysis

### by Robert Hieger

As the Gift Wish List is very much a data-driven application reliant on database transactions and CRUD
operations, I felt it important to make a basic analysis of the data architecture.

The Entity Relationship Diagram (ERD) below is a first rendering and subject to change and/or triage.

![Gift Wish List ERD](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/commit/aa7fbe013b895a98a851c2f51f3802aa3ca31374#diff-12064547918388523ed8cd0eaf88c557)

---

## A FEW NOTES ABOUT THE DIAGRAM:

1. One point of uncertainty to be addressed concerns the inclusion of the password in the User table.
It is considered unacceptable to store plain text passwords in a database. Rather application of a
hash and salting are recommended. It is, as of yet, unclear to me how to implement this in a database.

1. The notation **PK** in the top column of every entity (table) stands for **primary key**, i.e. the primary
index for the table, and the column that uniquely identifies a row.

1. The notation **NOT NULL** means that MySQL will assure that any column thus marked will not be
allowed to remain empty or NULL.

1. The notation **FK** that appears at the end of some column descriptions stands for **foreign key**,
a column which the diagram clearly shows relates to a corresponding **primary key** in another table
or tables.

---

[Return to Wiki Home](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/wiki)
