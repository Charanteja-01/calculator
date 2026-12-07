# Ex.No:06 JavaScript Calculator
## Date:
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

Step 1: Project Title

Simple and Attractive Calculator.

Step 2: Description

To design and develop a simple and attractive calculator using HTML, CSS, and JavaScript. It performs basic arithmetic operations like addition, subtraction, multiplication, and division.

Step 3: Objectives
1. To create a simple calculator.
2. To perform basic mathematical operations.
3. To display calculation results instantly.
4. To develop an interactive user interface.
Step 4: Technologies Used
1. HTML
2. CSS
3. JavaScript
Step 5: Features
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
5. Clear (C)
6. Display Results
Step 6: Operations
- Enter numbers.
- Select mathematical operators.
- Calculate the result.
- Clear the display.
Step 7: Expected Output

A simple calculator webpage with number buttons, arithmetic operators, and a display screen to show results.
## PROGRAM

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
            text-align: center;
        }

        .calculator {
            background: white;
            width: 300px;
            margin: 80px auto;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 0 10px gray;
        }

        input {
            width: 90%;
            height: 40px;
            font-size: 22px;
            margin-bottom: 15px;
            text-align: right;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 5px;
            font-size: 20px;
            cursor: pointer;
            background-color: navy;
            color: white;
            border: none;
            border-radius: 5px;
        }

        button:hover {
            background-color: blue;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2>Simple Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="addValue('/')">/</button>
    <button onclick="addValue('*')">*</button>
    <button onclick="deleteLast()">DEL</button>

    <br>

    <button onclick="addValue('7')">7</button>
    <button onclick="addValue('8')">8</button>
    <button onclick="addValue('9')">9</button>
    <button onclick="addValue('-')">-</button>

    <br>

    <button onclick="addValue('4')">4</button>
    <button onclick="addValue('5')">5</button>
    <button onclick="addValue('6')">6</button>
    <button onclick="addValue('+')">+</button>

    <br>

    <button onclick="addValue('1')">1</button>
    <button onclick="addValue('2')">2</button>
    <button onclick="addValue('3')">3</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="addValue('0')">0</button>
    <button onclick="addValue('.')">.</button>

</div>

<script>
    function addValue(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function deleteLast() {
        let display = document.getElementById("display");
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        let display = document.getElementById("display");

        try {
            display.value = Function(
                '"use strict"; return (' + display.value + ')'
            )();
        } catch {
            display.value = "Error";
        }
    }
</script>

</body>
</html>



## OUTPUT
<img width="1312" height="1199" alt="image" src="https://github.com/user-attachments/assets/a643ad23-b7b1-48a1-8bd7-553ee10f0ae4" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


