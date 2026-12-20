# Ex.06 Design of a Standard Calculator
## Date:16.10.2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
calculator html

<html>
    <head>
        <title>Calculator</title>
        <link rel="stylesheet" href="calculator.css">
        <script src="calculator.js"></script>
    </head>
<body>
    <header>
            <a>CALCULATOR</a>
    </header>
 <div class="calculator">
        <input type="text" id="display" readonly>

        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="clear" onclick="deleteLast()">DEL</button>
            <button class="operator" onclick="appendValue('%')">%</button>
            <button class="operator" onclick="appendValue('/')">÷</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="operator" onclick="appendValue('*')">×</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="operator" onclick="appendValue('-')">−</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button class="operator" onclick="appendValue('+')">+</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>
    
     <footer>
        <p>Designed by Shaik Saud.S - (26013211) &copy; 2026</p>
    </footer>
</body>
</html>

calculator.css

 header 
 {
            display: flex;
            position: fixed;
            width: 100%;
            padding: 18px;
            font-weight: bold;
            top: 0;
            left: 0;
            justify-content: center;
            background-color: gold;
            color: black;
        }
         body {
            background: white;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
        }

         .calculator {
            background-color: #222;
            padding: 20px;
            border-radius: 15px;
            width: 300px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }
 #display {
            width: 100%;
            height: 60px;
            font-size: 28px;
            text-align: right;
            padding: 10px;
            border: none;
            border-radius: 8px;
            background-color: #f1f1f1;
            margin-bottom: 15px;
        }

.buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }
 button {
            height: 55px;
            font-size: 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background-color: #444;
            color: white;
        }


        .operator {
            background-color: #ff9800;
        }

        .clear {
            background-color: #e53935;
        }

        .equal {
            background-color: #43a047;
        }
footer 
{
    background: black;
    color: #d4af37;
    text-align: center;
    padding: 18px;
    border-top: 2px solid #d4af37;
    position: fixed;
    bottom: 0;
    width: 100%;
}

calculator.js

function appendValue(value) {
            document.getElementById('display').value += value;
        }
        function clearDisplay() {
            document.getElementById('display').value = '';
        }
        function calculate() {
            const display = document.getElementById('display');
           display.value = eval(display.value);
        }
```
## OUTPUT:
![alt text](<Screenshot 2026-12-20 232644.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
