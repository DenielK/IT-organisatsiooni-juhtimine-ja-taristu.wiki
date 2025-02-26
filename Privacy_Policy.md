**This code allows the user to enter information to create a privacy policy, then saves that information into two files:**

1. A JSON file (privacy_template.json) that contains the entered data.
2. An HTML file (privacy_template.html) that generates a web page with the privacy policy using the entered data.


**How the code works:**

The program asks the user for:
* Company name.
* Email address (with a check for the @ symbol).
* The date the data was collected.
* A description of how the data is used.
* Data retention period.
* Consent to the use of cookies.

After data collection:
* This data is saved to a JSON file.
* An HTML page is created using this data.
* Two files are generated:
* privacy_template.json (the entered data is saved).
* privacy_template.html (privacy policy web page is generated).

**How to run the code:**
* Make sure you have Python installed.
* Copy the code into a file with a .py extension, such as generate_privacy_policy.py.
* Open a terminal or command prompt.
* Navigate to the directory where your .py file is located.
* Run the file using the command:
* * python generate_privacy_policy.py
* Follow the instructions in the console, entering the required data.
* After executing the program, you will get two files: privacy_template.json and privacy_template.html in the current directory.

**or**

* Open .py file
* and launch test by F5