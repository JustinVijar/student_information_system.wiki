## ERD


![368043362_688588256585244_4638684232523852141_n](https://github.com/JustinVijar/student_information_system/assets/145983816/1d0e0fe9-54b5-4f02-9327-6f1a072e2873)


## MySQL Query

    CREATE TABLE user (
      userID INT PRIMARY KEY AUTO_INCREMENT,
      username VARCHAR(255) NOT NULL,
      password VARCHAR(255) NOT NULL,
      isFaculty BOOLEAN
    );

    CREATE TABLE student (
      studentID INT PRIMARY KEY AUTO_INCREMENT,
      firstName VARCHAR(255) NOT NULL,
      middleName VARCHAR(255),
      lastName VARCHAR(255) NOT NULL,
      contactNumber VARCHAR(15),
      email VARCHAR(255),
      userID INT,
      FOREIGN KEY (userID) REFERENCES user(userID)
    );

    CREATE TABLE faculty (
      facultyID INT PRIMARY KEY AUTO_INCREMENT,
      firstName VARCHAR(255) NOT NULL,
      middleName VARCHAR(255),
      lastName VARCHAR(255) NOT NULL,
      contactNumber VARCHAR(15),
      email VARCHAR(255),
      userID INT,
      FOREIGN KEY (userID) REFERENCES user(userID)
    );

    CREATE TABLE course (
      courseID INT PRIMARY KEY AUTO_INCREMENT,
      courseName VARCHAR(255) NOT NULL,
      syllabus LONGTEXT,
      meetingTime TIMESTAMP,
      prerequisites VARCHAR(255),
      facultyID INT,
      FOREIGN KEY (facultyID) REFERENCES faculty(facultyID)
    );

    CREATE TABLE enrollment (
      enrollmentID INT PRIMARY KEY AUTO_INCREMENT,
      studentID INT,
      courseID INT,
      enrollmentDate TIMESTAMP,
      facultyID INT,
      FOREIGN KEY (studentID) REFERENCES student(studentID),
      FOREIGN KEY (courseID) REFERENCES course(courseID),
      FOREIGN KEY (facultyID) REFERENCES faculty(facultyID)
    );

    CREATE TABLE transcript (
      transcriptID INT PRIMARY KEY AUTO_INCREMENT,
      studentID INT,
      courseID INT,
      grade DOUBLE,
      creditsEarned INT,
      FOREIGN KEY (studentID) REFERENCES student(studentID),
      FOREIGN KEY (courseID) REFERENCES course(courseID)
    );