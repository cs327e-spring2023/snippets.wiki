To install and configure MySQL Workbench on MacOS using a DMG archive, follow these straightforward steps.

Step 1: Install MySQL Workbench

	1	Open the DMG file: Double-click the downloaded .dmg file. A new window will pop up showing the MySQL Workbench icon and a shortcut to your Applications folder.
	2	Drag and Drop: Click and hold the MySQL Workbench icon, then drag it directly into the Applications folder icon in that same window.
	3	Wait for completion: MacOS will copy the application files over. Once completed, you can unmount (eject) the DMG file from your desktop.

Step 2: Open for the First Time

	1	Open your Applications folder and click on MySQL Workbench.
	2	If MacOS blocks it with a warning stating it is "from an unidentified developer":
	◦	Click Cancel on the alert.
	◦	Open your Mac's System Settings (or System Preferences).
	◦	Go to Privacy & Security.
	◦	Scroll down to the Security section and click Open Anyway.
	3	If it issues another warning, click Continue.

Step 3: Configure Your First Connection
To use the tool, you need to connect it to an active MySQL server (either running locally on your Mac or hosted remotely).

	1	Launch MySQL Workbench and click the + icon next to the "MySQL Connections" header on the main landing screen.
	2	In the setup window, fill out the following standard details:
	◦	Connection Name: Give it any recognizable name (e.g., Local Server or MySQL).
	◦	Connection Method: Leave this as Standard (TCP/IP).
	◦	Hostname: Use 127.0.0.1 or localhost if the server runs directly on your Mac.
	◦	Port: Keep the default 3306 (unless you changed it during server setup).
	◦	Username: Enter your database user (the default administrator account is root).
	3	Click Test Connection in the bottom right corner.
	5	When prompted, type in the password you set up during your MySQL Server installation.
	6	Click OK to save. Your new connection tile will appear on the dashboard. Just click it anytime to open your SQL query editor workspace.