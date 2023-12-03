## ERD


![368043362_688588256585244_4638684232523852141_n](https://github.com/JustinVijar/student_information_system/assets/145983816/1d0e0fe9-54b5-4f02-9327-6f1a072e2873)


## MySQL Query

    -- Define tables
    CREATE TABLE user (
      user_id INT PRIMARY KEY AUTO_INCREMENT,
      username VARCHAR(255) NOT NULL,
      password VARCHAR(255) NOT NULL,
      is_faculty BOOLEAN
    );

    CREATE TABLE student (
      student_id INT PRIMARY KEY AUTO_INCREMENT,
      first_name VARCHAR(255) NOT NULL,
      middle_name VARCHAR(255),
      last_name VARCHAR(255) NOT NULL,
      contact_number VARCHAR(15),
      email VARCHAR(255),
      user_id INT,
      FOREIGN KEY (user_id) REFERENCES user(user_id)
    );

    CREATE TABLE faculty (
      faculty_id INT PRIMARY KEY AUTO_INCREMENT,
      first_name VARCHAR(255) NOT NULL,
      middle_name VARCHAR(255),
      last_name VARCHAR(255) NOT NULL,
      contact_number VARCHAR(15),
      email VARCHAR(255),
      user_id INT,
      FOREIGN KEY (user_id) REFERENCES user(user_id)
    );

    CREATE TABLE course (
      course_id INT PRIMARY KEY AUTO_INCREMENT,
      course_name VARCHAR(255) NOT NULL,
      syllabus LONGBLOB,
      meeting_time TIMESTAMP,
      prerequisites VARCHAR(255),
      faculty_id INT,
      FOREIGN KEY (faculty_id) REFERENCES faculty(faculty_id)
    );

    CREATE TABLE enrollment (
      enrollment_id INT PRIMARY KEY AUTO_INCREMENT,
      student_id INT,
      course_id INT,
      enrollment_date TIMESTAMP,
      faculty_id INT,
      FOREIGN KEY (student_id) REFERENCES student(student_id),
      FOREIGN KEY (course_id) REFERENCES course(course_id),
      FOREIGN KEY (faculty_id) REFERENCES faculty(faculty_id)
    );

    CREATE TABLE transcript (
      transcript_id INT PRIMARY KEY AUTO_INCREMENT,
      student_id INT,
      course_id INT,
      grade DOUBLE,
      credits_earned INT,
      FOREIGN KEY (student_id) REFERENCES student(student_id),
      FOREIGN KEY (course_id) REFERENCES course(course_id)
    );