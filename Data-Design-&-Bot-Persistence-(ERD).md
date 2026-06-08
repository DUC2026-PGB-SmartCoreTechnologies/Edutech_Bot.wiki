1.Relationship One-to-One
-- Table: Students
CREATE TABLE sample_students (
    student_id VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

-- Student table: Account Telegram (One-to-One)
CREATE TABLE sample_telegram_accounts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    telegram_id BIGINT NOT NULL UNIQUE,
    student_id VARCHAR(20) NOT NULL UNIQUE,
    
    CONSTRAINT fk_one_to_one_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);


2.Relationship One-to-Many
-- Student table: Submitting assignments
CREATE TABLE sample_student_submissions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id VARCHAR(20) NOT NULL,
    submitted_file VARCHAR(255) NOT NULL,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_one_to_many_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);


3.Relationship Many-to-Many
-- Table: Subjects/Courses
CREATE TABLE sample_courses (
    course_id INT AUTO_INCREMENT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

-- Pivot Table: Enrollment
CREATE TABLE sample_course_enrollments (
    student_id VARCHAR(20) NOT NULL,
    course_id INT NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Set a Composite Primary Key to prevent a student from registering for the same course twice.
    PRIMARY KEY (student_id, course_id),
    
    -- Relationship Line 1 goes to the student table.
    CONSTRAINT fk_many_to_many_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE,
    
    -- Relationship Line 2 goes to the subject table
    CONSTRAINT fk_many_to_many_course 
    FOREIGN KEY (course_id) REFERENCES sample_courses(course_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);
