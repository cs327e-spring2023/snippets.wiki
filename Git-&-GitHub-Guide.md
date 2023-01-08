Please make sure you have git installed on your MAC or PC before using this guide. Git can be downloaded from [here](https://git-scm.com/downloads).

Important: In this class, the use of [...] in the guides or milestones means that it is a user input. This means that you will need to replace [...] with the appropriate information mentioned in the bracket. While replacing the [...], please do not use the brackets.
For example:
I will replace [Your Name] with Prithvi Chowhan and not [Prithvi Chowhan].

Cloning a GitHub Repository
To clone a repository from GitHub, navigate to the main page of the repository on GitHub and click on Clone or download.

Once the dialog box opens, click on the copy button.

Next, open Git Bash on Windows or Terminal on Mac.
Navigate to the location you want to clone the repository.
To list the files in the current directly, type ls and press Enter.
To change the current directory, type cd followed by the location of desired directory. For example, if the current directory has a folder named CS372E and CS327E in turn contains the folder Assignment_1, then the command would be cd CS327E\Assignment_1 on Windows and cd CS327E/Assignment_1 on MAC.
Once you have navigated to the desired location, enter the following command by replacing [INSERT CLONE LINK HERE] with the link you copied for your repository and press Enter: git clone [INSERT CLONE LINK HERE]
Creating README.md
Navigate to the main page of your repository on GitHub and click on Add README.

Once the text editor has opened, you can edit the README to enter your team information as follows:
<your full name>, <your UT EID>, <your email>
<partner’s full name>, <partner’s EID>, <partner’s email>

For example:
William Chia, chiawilliam, william.chia@utexas.edu
Prithvi Chowhan, chowdanp, chowhan@utexas.edu

Please follow the exact format as specified above without any extra editing as we may use automated grading scripts to check for your details. To insert a line break, use \ at the end of the line. Markdown does not automatically recognize line breaks through the Enter & Return keys.

Once you have input all your details, click on Commit New File at the bottom of the page.