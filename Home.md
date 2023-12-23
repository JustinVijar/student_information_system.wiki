**Feel free to change this if something is wrong by editing this wiki**

# ER Diagram

![diagram-export-12-4-2023-3_08_29-AM (1)](https://github.com/JustinVijar/student_information_system/assets/145983816/dc2a0204-6a03-4584-82c9-99519066ae7f)


# MySQL Query

    CREATE TABLE user (
        user_id INT PRIMARY KEY AUTO_INCREMENT,
        username VARCHAR(255),
        password VARCHAR(255),
        is_faculty BOOLEAN
    );

    CREATE TABLE faculty (
        faculty_id INT PRIMARY KEY AUTO_INCREMENT,
        first_name VARCHAR(255),
        middle_name VARCHAR(255),
        last_name VARCHAR(255),
        contact_number VARCHAR(20),
        email VARCHAR(255),
        user_id INT,
        password VARCHAR(255),             --NEW: ADDED THIS
    );

    CREATE TABLE student (
        student_id INT PRIMARY KEY AUTO_INCREMENT,
        first_name VARCHAR(255),
        middle_name VARCHAR(255),
        last_name VARCHAR(255),
        contact_number VARCHAR(20),
        email VARCHAR(255),
        user_id INT,
        password VARCHAR(255),             --NEW: ADDED THIS
        year_level VARCHAR(20),            --NEW: ADDED THIS
        degree_program VARCHAR(50)         --NEW: ADDED THIS
    );

    ALTER TABLE faculty
    ADD CONSTRAINT fk_faculty_user FOREIGN KEY (user_id) REFERENCES user(user_id);

    ALTER TABLE student
    ADD CONSTRAINT fk_student_user FOREIGN KEY (user_id) REFERENCES user(user_id);

    CREATE TABLE course (
        course_id INT PRIMARY KEY AUTO_INCREMENT,
        section_id INT,
        title VARCHAR(255),
        credits INT,
        description TEXT
    );

    CREATE TABLE section (
        section_id INT PRIMARY KEY AUTO_INCREMENT,
        course_id INT,
        section_name VARCHAR(255)
    );

    ALTER TABLE course
    ADD CONSTRAINT fk_course_section FOREIGN KEY (section_id) REFERENCES section(section_id);

    CREATE TABLE enrollment (
        enrollment_id INT PRIMARY KEY AUTO_INCREMENT,
        student_id INT,
        course_id INT,
        enrollment_date TIMESTAMP
    );

    ALTER TABLE enrollment
    ADD CONSTRAINT fk_enrollment_student FOREIGN KEY (student_id) REFERENCES student(student_id),
    ADD CONSTRAINT fk_enrollment_course FOREIGN KEY (course_id) REFERENCES course(course_id);

    CREATE TABLE section_schedule (
        section_schedule_id INT PRIMARY KEY AUTO_INCREMENT,
        section_id INT,
        faculty_id_instructor INT,
        meeting_time TIME,
        meeting_date_start DATE,
        meeting_date_end DATE
    );

    ALTER TABLE section_schedule
    ADD CONSTRAINT fk_schedule_section FOREIGN KEY (section_id) REFERENCES section(section_id),
    ADD CONSTRAINT fk_schedule_faculty FOREIGN KEY (faculty_id_instructor) REFERENCES faculty(faculty_id);

    CREATE TABLE prerequisites (
        prereq_id INT PRIMARY KEY AUTO_INCREMENT,
        course_id INT,
        course_id_prereq INT
    );

    ALTER TABLE prerequisites
    ADD CONSTRAINT fk_prerequisites_course FOREIGN KEY (course_id) REFERENCES course(course_id),
    ADD CONSTRAINT fk_prerequisites_prereq FOREIGN KEY (course_id_prereq) REFERENCES course(course_id);

    CREATE TABLE advisor (
        advisor_id INT PRIMARY KEY AUTO_INCREMENT,
        faculty_id INT,
        section_id INT
    );

    ALTER TABLE advisor
    ADD CONSTRAINT fk_advisor_faculty FOREIGN KEY (faculty_id) REFERENCES faculty(faculty_id),
    ADD CONSTRAINT fk_advisor_section FOREIGN KEY (section_id) REFERENCES section(section_id);

    CREATE TABLE transcript (
        transcript_id INT PRIMARY KEY AUTO_INCREMENT,
        student_id INT,
        course_id INT,
        grades DOUBLE,
        credits_earned INT,
        is_finished BOOLEAN
    );

    ALTER TABLE transcript
    ADD CONSTRAINT fk_transcript_student FOREIGN KEY (student_id) REFERENCES student(student_id),
    ADD CONSTRAINT fk_transcript_course FOREIGN KEY (course_id) REFERENCES course(course_id);