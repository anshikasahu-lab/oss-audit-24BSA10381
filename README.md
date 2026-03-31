Student Details

Name: Anshika Sahu
Registration Number: 24BSA10381
Course: Open Source Software
Project: OSS Capstone

Chosen Software

Linux Kernel

The Linux Kernel is the core component of the Linux operating system. It manages hardware resources, handles process execution, and performs essential system-level operations. It is one of the most influential and widely used open-source projects in modern computing.

Project Overview

This project presents a detailed study of the Linux Kernel from both technical and philosophical perspectives. It covers its history, licensing model, ecosystem, and global impact. Additionally, five shell scripts have been developed to demonstrate practical Linux functionalities and system interactions.

Scripts Description
1. System Identity Report (script1.sh)

Displays key system information, including:

Kernel version
Current user
System uptime
Linux distribution
Date and time
License information
2. Linux Kernel Package Inspector (script2.sh)
Checks whether the Linux Kernel package is installed
Displays kernel version and related details
Uses a case statement to describe kernel functionalities
3. Disk and Permission Auditor (script3.sh)

Scans important directories such as:
/etc, /var/log, /home, /boot, /lib/modules

Displays:

Disk usage
File permissions
Ownership details
4. Kernel Log File Analyzer (script4.sh)
Reads system log files
Counts occurrences of a specified keyword (default: "kernel")
Displays the last 5 matching log entries
5. Open Source Manifesto Generator (script5.sh)
Accepts user input via terminal
Generates a personalized open-source statement
Saves the output to a file named a.txt
How to Run the Scripts

Step 1: Open terminal and navigate to the project directory
How to Run the Scripts

Step 1: Open terminal and navigate to the project directory
Step 2: Grant execution permissions
chmod +x *.sh
Step 3: Execute the scripts
./script1.sh  
./script2.sh  
./script3.sh  
./script4.sh /var/log/syslog kernel  
./script5.sh
Requirements
Linux Mint (or any Ubuntu-based distribution)
Bash shell
Basic Linux commands: uname, grep, awk, du, ls, date
Notes
Script 4 may require root privileges:
sudo ./script4.sh /var/log/syslog kernel

oss-audit-24bsa10381/
├── script1.sh  
├── script2.sh  
├── script3.sh  
├── script4.sh  
├── script5.sh  
├── README.md  
└── report.pdf  

Conclusion

Working on this project provided a deeper understanding of how the Linux Kernel operates behind the scenes. It also helped bridge the gap between theoretical concepts—such as open-source licensing—and practical system-level operations through shell scripting. This experience enhanced both technical skills and appreciation for open-source development.