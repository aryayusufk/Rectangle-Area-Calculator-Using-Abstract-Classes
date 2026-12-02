# Rectangle Area Calculator Using Abstract Classes

A simple console-based rectangle area calculator developed using Java as part of an Algorithm and Programming II university assignment. This program calculates the area of a rectangle using its length and width while demonstrating fundamental Object-Oriented Programming (OOP) concepts, particularly abstraction, abstract classes, inheritance, and method overriding.

## Features

- **Rectangle Area Calculation** — Calculates the area of a rectangle using its length and width.
- **Abstract Class Implementation** — Uses an abstract `Shape` class as a blueprint for geometric shapes.
- **Method Overriding** — Implements the `CalculateArea()` method in the `Rectangle` class.
- **Area Display** — Displays the calculated rectangle area through console output.
- **Constructor Implementation** — Initializes rectangle dimensions through a constructor.

## Technologies Used

- **Java** — Main programming language.
- **Java Standard Library** — Handles program execution and console output.
- **Object-Oriented Programming (OOP)** — Organizes the program using classes, objects, abstraction, and inheritance.
- **Java Packages** — Organizes source code within the `UAS3` package.

## Programming Concepts

This project demonstrates several fundamental programming concepts:

- Classes and Objects
- Attributes and Methods
- Constructors
- Object Instantiation
- Abstraction
- Abstract Classes
- Abstract Methods
- Inheritance (`extends`)
- Method Overriding (`@Override`)
- Encapsulation (`private`)
- Arithmetic Operations
- Standard Output (`System.out.println()`)

## Area Calculation

The application calculates the area of a rectangle using the following mathematical formula:

\[
Area = Length \times Width
\]

### Example Calculation

The application uses the following predefined dimensions:

| No. | Parameter | Value |
|---|---|---:|
| 1 | Length | 5.0 |
| 2 | Width | 8.0 |

**Calculation:**

```text
Area = 5.0 × 8.0
Area = 40.0
```

### Expected Output

```text
Persegi Panjang
Luas: 40.0
```

## Getting Started

### Prerequisites

To compile and run this application, you need:

- Java Development Kit (JDK).
- A Java compiler (`javac`).
- A terminal or command-line interface.
- An IDE such as NetBeans, IntelliJ IDEA, or Visual Studio Code (optional).

### Installation

1. Clone this repository:

```bash
git clone https://github.com/aryayusufk/Rectangle-Area-Calculator-Using-Abstract-Classes.git
```

2. Navigate to the project directory:

```bash
cd Rectangle-Area-Calculator-Using-Abstract-Classes
```

3. Compile the Java source files:

```bash
javac -d out Shape.java Rectangle.java Main.java
```

4. Run the application:

```bash
java -cp out UAS3.Main
```

## Application Workflow

1. Start the application.
2. Initialize a `Rectangle` object with predefined length and width values.
3. Call the `DisplayArea()` method inherited from the `Shape` abstract class.
4. Execute the `CalculateArea()` method implemented in the `Rectangle` class.
5. Calculate the rectangle area by multiplying its length and width.
6. Display the calculated area through console output.

## Project Structure

```text
Rectangle-Area-Calculator-Using-Abstract-Classes/
│
├── Main.java
├── Rectangle.java
├── Shape.java
└── README.md
```

## Project Information

- **Project Type:** University Assignment
- **Course:** Algorithm and Programming II
- **Programming Language:** Java
- **Application Type:** Console-Based Application
- **Programming Paradigm:** Object-Oriented Programming (OOP)
- **Project Focus:** Abstraction, Abstract Classes, Inheritance, Method Overriding, and Geometric Area Calculation

## Contributors

This project was developed by:

**Arya Yusuf Karan**

## License

This project was created for educational purposes as part of a university assignment.
