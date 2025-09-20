# Web Server Log Analyzer

This project is a **Log File Analyzer** for web server logs (Apache/Nginx). It parses access logs to generate a summarized report, including 404 errors, most requested pages, and top IP addresses. The project also includes a traffic generator to simulate requests for testing.

Features:

- Analyze Apache access logs.
- Count total requests and 404 errors.
- Generate summary of HTTP status codes.
- Identify top requested pages.
- Identify top IP addresses.
- Save the summarized report to a file (`report.txt`).
- Optional traffic generator script to simulate web traffic for testing.

1. Install Required Software:

connect to EC2 server then

Run these commands

sudo apt update

sudo apt install python3 python3-pip apache2 curl git -y

2. Start Apache Web Server
   
sudo systemctl start apache2

sudo systemctl enable apache2

4. Generate Traffic

bash

Copy code

cd ~/log-analyzer

chmod +x generate_traffic.sh

./generate_traffic.sh

This will simulate multiple requests to your server, including some 404 errors.

6. Run Log File Analyzer:

bash

Copy code

python3 log_analyzer.py /var/log/apache2/access.log

The script will display the summary report in the console.

A copy of the report will be saved to report.txt in the project folder.

PUSH code to Github:


git init

git add .

git commit -m "initial"

git push -u origin main

