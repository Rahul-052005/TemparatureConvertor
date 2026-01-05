Temperature Converter – HTML/CSS/JavaScript

A simple, browser-based temperature converter that converts values between Celsius (°C), Fahrenheit (°F), and Kelvin (K). Designed with clean UI, basic validation, and instant output.

📌 Features

Converts between Celsius, Fahrenheit, and Kelvin

Input validation to prevent incorrect entries

Minimal UI with responsive layout

Fast, client-side JavaScript (no backend required)

Straightforward code structure suitable for beginners

📁 Project Structure
/
│── index.html      # Full UI and conversion logic
└── README.md       # Documentation

🛠️ Technologies Used

HTML5 — structure

CSS3 — styling

JavaScript — conversion logic

Everything runs in the browser. No libraries, no dependencies.

🚀 How It Works

User enters a temperature value.

User selects the unit (C, F, or K).

Script validates the input:

if (val.trim() === "" || isNaN(val))


Conversion is calculated using:

Celsius → Fahrenheit + Kelvin
(val * 9/5) + 32
val + 273.15

Fahrenheit → Celsius + Kelvin
(val - 32) * 5/9
c + 273.15

Kelvin → Celsius + Fahrenheit
val - 273.15
(c * 9/5) + 32


Output updates inside the result box.

📸 UI Overview

Input field for temperature

Dropdown to choose input unit

Button to convert

Output box showing result

The layout is clean and centered for better usability.

🔧 How to Use

Download or clone the project.

Open index.html in any browser.

Enter temperature → select unit → click Convert.

📄 License

Free for personal or academic use. Modify as needed.
