Follow these steps to create and set up your GCP project for this class.

**Create project**

1. Go to the [GCP Console](https://console.cloud.google.com/) and log in using your gmail account (not your utexas account). If you do not have a gmail account, please create one now before proceeding. Note: It must be a gmail account that can share a GCP project.
2. Once you have signed in, a GCP project may be created. GCP may create one named 'My First Project'. If one is not auto-created, start by clicking on the dropdown menu on the top navigation bar, to the right of the 'Google Cloud' heading. In the pop-up, click on 'New project'. Leave the Location as is.
3. The name of your project will need to be the same as your chosen repository name (GitHub repo name == GCP project name). Please do not use underscores in the project name, not allowed by GCP. So, you will need to rename your GCP project. **Take a screenshot of your GCP project name.**
TO RENAME A PROJECT: Select it and click on the three vertical dots on the top-right of the navigation bar (the Settings and utilities menu, next to your account badge) and click on 'Project Settings' in the dropdown. Under Settings, you will be able to change the Project name. Change the Project Name to your group name. Once you have changed the Project Name, click Save.
4. If needed later, to create a new GCP project, start by clicking on the dropdown menu on the top navigation bar, to the right of the 'Google Cloud' heading. In the pop-up, click on 'New project'. Leave the Location as is.

**Grant permissions on your project**

5. Click on the navigation menu on the top-left corner, select **IAM & Admin**, and navigate to the **IAM** menu (at top of left panel).
6. Click on **Grant Access** in the center panel to add your partner's account as a co-editor of your joint GCP Project. This will give him/her ownership access to the GCP Project for team work.
7. Enter your partner's gmail account in the **New principals** input box. 
8. Under **Assign roles**, in the Role input box, scroll down to select **Project** and assign the **Editor** role to this email account.
9. Click on the **Save** button.

**Create billing alert**

10. Click on the navigation menu (three bars) on the top-left corner, select **Billing**.
11. From the Billing overview page, it will prompt you to link your 'Billing Account for Education' to your project. Then, click on the 'Budgets & alerts' link on the left-hand side of the page. 
12. Click on the 'Create Budget' button and fill out the form as follows:
* Budget name: Credits budget
* Time range: Monthly
* Projects: All projects
* Services: All services
* Uncheck Savings programs
* Uncheck Other savings
* (Click NEXT)
* Budget type: Specified amount
* Target amount: 50
* (Click NEXT)
* Keep the default alert threshold rules of 50%, 90%, and 100%
* Make sure that 'Email alerts to billing admins and users' is checked
* Click the FINISH button

**Take a screenshot of your billing alerts.**

**Grant billing Permissions**

13. Still on the billing page, navigate to to the left side menu. Scroll to the bottom of the menu and select **Account Management**
14. Once on this page, on the right hand side there is an info panel titled **My Billing Account**. Click the button that says **Add Principal**
15. Enter your partner's gmail account in the **New principals** input box.
16. Under assign roles, select **Billing Account Administrator** from the billing category, and hit save. 