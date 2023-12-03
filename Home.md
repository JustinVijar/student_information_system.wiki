## ERD

![400579160_688551330048197_9087624915159309035_n (1)](https://github.com/JustinVijar/student_information_system/assets/145983816/043c3ac7-3528-4675-8b6f-76edf7c9b2f0)


## MySQL Query

    -- Create database
    CREATE DATABASE IF NOT EXISTS student_database_system;
    USE student_database_system;

    -- Create tables
    CREATE TABLE user (
      userID INT PRIMARY KEY,
      username VARCHAR(255),
      password VARCHAR(255),
      isFaculty BOOLEAN
    );

    CREATE TABLE student (
      studentID INT PRIMARY KEY,
      name VARCHAR(255),
      contactInformation VARCHAR(255),
      userID INT,
      FOREIGN KEY (userID) REFERENCES user(userID)
    );

    CREATE TABLE faculty (
      facultyID INT PRIMARY KEY,
      name VARCHAR(255),
      contactInformation VARCHAR(255),
      userID INT,
      FOREIGN KEY (userID) REFERENCES user(userID)
    );

    CREATE TABLE course (
      courseID INT PRIMARY KEY,
      courseName VARCHAR(255),
      syllabus TEXT,
      meetingTimes VARCHAR(255),
      prerequisites TEXT
    );

    CREATE TABLE enrollment (
      enrollmentID INT PRIMARY KEY,
      studentID INT,
      courseID INT,
      enrollmentDate TIMESTAMP,
      FOREIGN KEY (studentID) REFERENCES student(studentID),
      FOREIGN KEY (courseID) REFERENCES course(courseID)
    );

    CREATE TABLE transcript (
      transcriptID INT PRIMARY KEY,
      studentID INT,
      courseID INT,
      grade VARCHAR(10),
      creditsEarned INT,
      FOREIGN KEY (studentID) REFERENCES student(studentID),
      FOREIGN KEY (courseID) REFERENCES course(courseID)
    );