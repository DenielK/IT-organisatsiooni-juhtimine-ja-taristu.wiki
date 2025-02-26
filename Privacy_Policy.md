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