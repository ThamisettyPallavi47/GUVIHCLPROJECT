# 🗓️ Team Availability Calendar — Java + MongoDB (CLI)

A command-line application to manage team members’ availability, compare time slots, and schedule meetings.
Built using Java and MongoDB, following a clean DAO → Service → Model architecture.

## 🌟 Features

➕ Add team members
📄 View all members
✏️ Update available slots
❌ Delete members
🔍 Find common availability among multiple team members
📅 Schedule meetings (stored in MongoDB)
🧱 Clear code structure (DAO / Service / Model)
💬 Interactive command-line menu


## 📸 Screenshots

> Store these images in a `/screenshots/` folder inside your root project and update if needed.

### Folder Structure
![Folder](./screenshot/folderdirectory.png)

### Create
![create](./screenshot/output.png)

### Read
![read](./screenshot/read.png)

### Update
![update](./screenshot/update.png)

### Delete
![delete](./screenshot/delete.png)

### Common Availability
![common](./screenshot/common%20slots.png)

### Schedule Meeting
![Schedule](./screenshot/schedulemeeting.png)

### MongoDB Connection
![mongoDB](./screenshot/mongodb.png)


## 🛠️ Technologies Used

Component	                Technology
Language	             Java (JDK 8+ / 11+ Recommended)
Database	             MongoDB
Drivers	                 MongoDB Java Sync Driver
Interface	             Command Line (Console Menu)

## 🔧 Requirements

Before running the project, ensure you have:

 1.Java JDK installed (java -version to check)

 2.MongoDB running locally (mongodb://localhost:27017)

 3.The following JAR files inside a lib/ folder:
  mongodb-driver-sync-4.11.0.jar
  mongodb-driver-core-4.11.0.jar
  bson-4.11.0.jar

# ▶️ How to Run the Project (Step-by-Step)

## 1️⃣ Open Command Prompt and navigate to project folder

  cd "folder path"

  Example: cd "C:\Users\palla\OneDrive\Desktop\TeamAvalibilityCalendar"

## 2️⃣ Compile the project

Run this exact command:
javac -cp ".;lib\mongodb-driver-sync-4.11.0.jar;lib\mongodb-driver-core-4.11.0.jar;lib\bson-4.11.0.jar" -d out src\com\teamcalendar\dao\*.java src\com\teamcalendar\model\*.java src\com\teamcalendar\service\*.java src\com\teamcalendar\Main.java

✔ This compiles all .java files into the out/ folder.

## 3️⃣ Run the application

java -cp ".;out;lib\mongodb-driver-sync-4.11.0.jar;lib\mongodb-driver-core-4.11.0.jar;lib\bson-4.11.0.jar" com.teamcalendar.Main

If successful, you should see:
=== Team Availability Calendar ===
1. Add Member
2. Show Members
3. Update Member Slots
4. Delete Member
5. Find Common Availability
6. Schedule Meeting
7. Exit
Enter choice:


## 🗄 MongoDB Collections Example
team_members
{
  "_id": "202",
  "name": "kalyan",
  "email": "kalyangmail.com",
  "availableSlots": ["mon", "sat"]
}

meetings
{
  "meetingId": "uuid-generated-id",
  "timeSlot": "mon",
  "participantIds": ["202", "203"]
}


## ❌ MongoDB not connecting
Check if MongoDB is running: mongosh or open Compass

Default URI in MongoDBConnection is:

mongodb://localhost:27017