# Python OOP Lab

## Project Overview

This project demonstrates the fundamental concepts of Object-Oriented Programming (OOP) in Python.

It contains two Python classes: `Book` and `Coffee`. Each class demonstrates how to create objects, define attributes, use properties, validate data, and implement methods.

## Project Structure

```text
python-oop1-lab/
│
├── lib/
│   ├── book.py
│   ├── coffee.py
│   └── testing/
│       ├── book_test.py
│       └── coffee_test.py
│
├── Pipfile
├── Pipfile.lock
├── pytest.ini
└── README.md
```

## Features

### 1. Book Class

The `Book` class demonstrates:

- Creating book objects using a constructor (`__init__`).
- Storing book titles and page counts.
- Using properties and setters to validate page counts.
- Ensuring page counts are integers.
- Implementing a `turn_page()` method.

### 2. Coffee Class

The `Coffee` class demonstrates:

- Creating coffee objects using a constructor (`__init__`).
- Storing coffee sizes and prices.
- Validating coffee sizes (Small, Medium, or Large).
- Using properties and setters.
- Implementing a `tip()` method that prints a message and increases the coffee price by 1.

## Technologies Used

- Python 3
- Pytest
- Git and GitHub
- Pipenv

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Honorine01/python-oop1-lab.git
```

2. Navigate into the project directory:

```bash
cd python-oop1-lab
```

3. Install project dependencies:

```bash
pipenv install --dev
```

4. Activate the virtual environment:

```bash
pipenv shell
```

## Running the Tests

Run all project tests using:

```bash
pytest
```

To test the Book class:

```bash
pytest lib/testing/book_test.py
```

To test the Coffee class:

```bash
pytest lib/testing/coffee_test.py
```

## Concepts Practised

- Object-Oriented Programming
- Classes and Objects
- Constructors (`__init__`)
- Instance attributes
- Properties and setters
- Data validation
- Instance methods
- Automated testing with Pytest
- Version control using Git and GitHub

## Test Results

All 7 tests passed successfully.

## Author

Honorine Kosgei