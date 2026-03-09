📚 Library Management System using ASP.NET, ADO.NET, and C# 

A Library Management System (LMS) is a web application used to manage books, members, and borrowing/returning operations in a library.

This system is built using:

C# – application logic

ASP.NET – web interface

ADO.NET – database connectivity

SQL Server – data storage

In this project, ADO.NET executes SQL queries directly to interact with the database.

1️⃣ Purpose of Library Management System

A library system helps to:

Manage books

Register library members

Issue books

Return books

Track due dates

Generate reports

Example record:

Book: Database Systems
Author: Elmasri
Available Copies: 5

2️⃣ Main Modules of the System

1. Book Management

Admin can manage books.

Functions:

Add book

Edit book

Delete book

View book list

Example fields:

BookId
Title
Author
Publisher
Quantity
2. Member Management

Stores member information.

Example:

MemberId
Name
Email
Phone
Address

Members can borrow books.

3. Book Issue Module

When a member borrows a book.

Example:

Member: John
Book: C# Programming
Issue Date: 01-03-2026
Due Date: 15-03-2026
4. Book Return Module

When the book is returned:

Return Date: 10-03-2026
Fine: ₹0

If returned late → system calculates fine.

5. Reports

System can generate:

Book inventory report

Issued books report

Late return report

Member activity report

3️⃣ System Architecture

Library system uses 3-tier architecture.

User (Browser)
      ↓
ASP.NET Web Application
      ↓
ADO.NET Data Access
      ↓
SQL Server Database

4️⃣ Database Design

Main tables:

Books Table
Books
-------
BookId
Title
Author
Publisher
Quantity
Members Table
Members
--------
MemberId
Name
Email
Phone
Issue Table
IssueBooks
-----------
IssueId
BookId
MemberId
IssueDate
DueDate
ReturnDate

5️⃣ ER Diagram

Books
   |
   | (1)
   |
   |-----< IssueBooks >-----|
                            |
                            | (1)
                         Members

Meaning:

One book → issued many times

One member → can borrow many books

6️⃣ ADO.NET Database Connection

Example connection code:

using System.Data.SqlClient;

string connectionString =
"Server=localhost;Database=LibraryDB;Trusted_Connection=True;";

SqlConnection con = new SqlConnection(connectionString);

con.Open();

Console.WriteLine("Database Connected");

con.Close();

7️⃣ Insert Book Record

Example using ADO.NET:

string query = "INSERT INTO Books(Title,Author,Publisher,Quantity) VALUES(@t,@a,@p,@q)";

SqlCommand cmd = new SqlCommand(query, con);

cmd.Parameters.AddWithValue("@t", txtTitle.Text);
cmd.Parameters.AddWithValue("@a", txtAuthor.Text);
cmd.Parameters.AddWithValue("@p", txtPublisher.Text);
cmd.Parameters.AddWithValue("@q", txtQuantity.Text);

con.Open();

cmd.ExecuteNonQuery();

con.Close();

This adds a book to the database.

8️⃣ Display Books

Example query:

string query = "SELECT * FROM Books";

SqlCommand cmd = new SqlCommand(query, con);

con.Open();

SqlDataReader reader = cmd.ExecuteReader();

while(reader.Read())
{
    Console.WriteLine(reader["Title"]);
}

con.Close();

9️⃣ Book Issue Logic

Example logic:

Member requests book
        ↓
System checks availability
        ↓
Book issued
        ↓
Quantity decreases

🔟 Book Return Logic

Member returns book
        ↓
System checks due date
        ↓
If late → fine calculated
        ↓
Book quantity increases

1️⃣1️⃣ Project Folder Structure

Example ASP.NET project:

LibraryManagementSystem
│
├── AddBook.aspx
├── ViewBooks.aspx
├── IssueBook.aspx
├── ReturnBook.aspx
│
├── App_Code
│   └── Database.cs
│
├── Scripts
├── Styles
│
└── Web.config


1️⃣2️⃣ Workflow of Library System

Admin logs in
      ↓
Add books
      ↓
Register members
      ↓
Issue books
      ↓
Return books
      ↓
Update database

1️⃣3️⃣ Advantages

✔ Organized book records
✔ Fast book search
✔ Accurate issue/return tracking
✔ Automated fine calculation
✔ Reduces manual work


1️⃣4️⃣ Real-World Use

Library systems are used in:

Schools

Universities

Public libraries

Research institutions

✅ In simple words:
A Library Management System using ASP.NET, ADO.NET, and C# is a web application that manages books, members, and borrowing operations using SQL Server database.