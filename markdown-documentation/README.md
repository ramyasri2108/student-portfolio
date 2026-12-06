# Student Portfolio

## About
I am learning Python, web development, Git, and technical documentation.

## Projects
- **Python Calculator:** A command-line calculator.
- **Responsive Web Page:** An HTML and CSS practice project.

## Technologies Used
- Python
- HTML
- CSS
- Git
- GitHub
- Markdown

## How to Run
Run the Python calculator using this command:

```bash
python3 calculator.py

This creates your Markdown documentation file.

## Step 4: Create the Python Calculator

Your documentation mentions `calculator.py`. So let's create that file too, making sure the run command actually works.

Copy and paste:

```bash
cat > calculator.py <<'EOF'
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("Addition:", num1 + num2)
print("Subtraction:", num1 - num2)
print("Multiplication:", num1 * num2)

if num2 != 0:
    print("Division:", num1 / num2)
else:
    print("Division: Cannot divide by zero")
