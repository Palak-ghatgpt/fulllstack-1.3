<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Person Class Hierarchy Demo</title>
</head>
<body>
  <h1>Person / Student / Teacher Demo</h1>
  <pre id="output"></pre>

  <script>
    // Base class Person with properties name and age, and method to display basic info
    class Person {
      constructor(name, age) {
        this.name = name;
        this.age = age;
      }

      displayInfo() {
        return `Name: ${this.name}\nAge: ${this.age}`;
      }
    }

    // Subclass Student extending Person, adding property course (or grade)
    class Student extends Person {
      constructor(name, age, course) {
        super(name, age);  // call parent constructor
        this.course = course;
      }

      // override or extend the displayInfo method to include course
      displayInfo() {
        const baseInfo = super.displayInfo();
        return `${baseInfo}\nCourse: ${this.course}`;
      }
    }

    // Subclass Teacher extending Person, adding property subject (or department)
    class Teacher extends Person {
      constructor(name, age, subject) {
        super(name, age);
        this.subject = subject;
      }

      // override or extend displayInfo to include subject
      displayInfo() {
        const baseInfo = super.displayInfo();
        return `${baseInfo}\nSubject: ${this.subject}`;
      }
    }

    // Create instances of Student and Teacher and call their methods
    const student1 = new Student("Alice Johnson", 20, "Computer Science");
    const teacher1 = new Teacher("Dr. Bob Smith", 45, "Mathematics");

    // Prepare output
    let outputText = "=== Student Info ===\n" + student1.displayInfo() + "\n\n";
    outputText += "=== Teacher Info ===\n" + teacher1.displayInfo();

    // Display in <pre> element
    document.getElementById("output").textContent = outputText;
  </script>
</body>
</html>
