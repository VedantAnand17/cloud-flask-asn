# Cloud Flask ASN - Simple Number Calculator

A lightweight Flask web application that provides a simple web interface for adding two numbers. Built with Python and Flask, this project serves as a basic example of web development with Flask.

## 🚀 What It Does

This application creates a web page where users can:
- Enter two numbers through a simple HTML form
- Submit the form to calculate their sum
- View the result displayed on the same page
- Handle invalid input gracefully with error messages

## 🛠️ Tech Stack

- **Backend**: Python 3.12
- **Web Framework**: Flask 3.1.1
- **Template Engine**: Jinja2 (built into Flask)
- **Frontend**: HTML with basic styling
- **Development Server**: Werkzeug (Flask's built-in server)

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package installer)
- A modern web browser

## 🚀 Quick Start

### 1. Clone or Download the Project
```bash
git clone <your-repo-url>
cd cloud-flask-asn
```

### 2. Set Up Virtual Environment
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On Linux/macOS:
source venv/bin/activate
# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install flask
```

### 4. Run the Application
```bash
python app.py
```

### 5. Open Your Browser
Navigate to `http://localhost:5000` to see the application in action!

## 🏗️ Project Structure

```
cloud-flask-asn/
├── app.py              # Main Flask application
├── venv/               # Virtual environment (created after setup)
└── README.md           # This file
```

## 🔍 Code Overview

### Main Application (`app.py`)

The application consists of:
- **Flask App Initialization**: Creates a Flask application instance
- **HTML Template**: Embedded HTML with Jinja2 templating for dynamic content
- **Route Handler**: Single route (`/`) that handles both GET and POST requests
- **Form Processing**: Extracts form data, validates input, and calculates results
- **Error Handling**: Gracefully handles invalid input with user-friendly messages

### Key Features

- **Single Page Application**: Everything happens on one page for simplicity
- **Form Validation**: Ensures only valid numbers are processed
- **Error Handling**: Provides clear feedback for invalid input
- **Responsive Design**: Basic HTML structure that works on different screen sizes

## 🧪 Testing the Application

1. **Basic Functionality**: Enter two numbers and verify the sum is correct
2. **Error Handling**: Try entering non-numeric values to test error messages
3. **Edge Cases**: Test with decimal numbers, negative numbers, and zero

## 🔧 Development

### Running in Development Mode
The application runs with `debug=True` by default, which provides:
- Auto-reload on code changes
- Detailed error messages
- Debug console in the browser

### Making Changes
To modify the application:
1. Edit `app.py`
2. Save the file
3. The Flask development server will automatically reload
4. Refresh your browser to see changes

### Adding Features
Some ideas for extending the application:
- Add more mathematical operations (subtraction, multiplication, division)
- Implement a history of calculations
- Add input validation for specific number ranges
- Include unit tests
- Add CSS styling for better visual appeal

## 🚀 Deployment

### Local Development
```bash
python app.py
```

### Production Deployment
For production deployment, consider:
- Using a production WSGI server like Gunicorn
- Setting `debug=False`
- Adding proper logging
- Implementing security headers
- Using environment variables for configuration

Example with Gunicorn:
```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

## 📚 Learning Resources

- [Flask Documentation](https://flask.palletsprojects.com/)
- [Jinja2 Template Engine](https://jinja.palletsprojects.com/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Troubleshooting

### Common Issues

**Port Already in Use**
```bash
# Kill process using port 5000
lsof -ti:5000 | xargs kill -9
```

**Virtual Environment Issues**
```bash
# Remove and recreate virtual environment
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install flask
```

**Permission Denied**
```bash
# Make sure you have write permissions
chmod +x app.py
```

---

**Happy Coding! 🎉**

If you find this project helpful, consider giving it a star ⭐
