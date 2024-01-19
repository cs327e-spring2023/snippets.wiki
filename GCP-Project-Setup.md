Follow these steps to create and set up your GCP project for this class.

**Create project**
1. Go to the [GCP Console](https://console.cloud.google.com/) and log in using your gmail account (not your utexas account). If you do not have a gmail account, please create one now before proceeding.
2. Once you have signed in, a GCP project will be created by the name of 'My First Project'. The name of this project needs to be changed to your chosen group name (group name == GitHub repo name == GCP project name).
3. To rename the GCP project, change the context of your console to My First Project. This can be done by clicking on the dropdown menu on the top navigation bar, right next to the Google Cloud heading.
4. Once the context has been changed, click on the three dots (Settings and utilities menu) on the top-right of the blue navigation bar and click on 'Project Settings' in the dropdown.
5. Under Settings, you will be able to change the Project name. Change the Project Name to your team name. Once you have changed the Project Name, click Save.

**Grant permissions on your project**

6. Click on the navigation menu on the top-left corner, select **IAM & Admin**, and navigate to the **IAM** menu (at top of left panel).
7. Click on **Grant Access** to add the instructors staff account as a co-owner of your GCP Project. This will give the instructors access to your GCP Project for grading and debugging purposes.
8. Enter cs327e.spring2024@gmail.com in the **New principals** input box. Under **Assign roles**, in the Role input box, scroll down to select **Project** and assign the **Owner** role to this email account. 
9. Repeat step 8 with your partner's gmail account to grant him/her ownership access to your joint GCP project.

**Create billing alert**

10. Click on the navigation menu (three bars) on the top-left corner, select **Billing**.
11. From the Billing overview page, click on the 'Budgets & alerts' link on the left-hand side of the page.
12. Click on the 'Create Budget' button and fill out the form as follows:
* Budget name: Credits budget
* Time range: Monthly
* Projects: All projects
* Services: All services
* Uncheck Discounts
* Uncheck Promotions and others
* (Click NEXT)
* Budget type: Specified amount
* Target amount: 50
* (Click NEXT)
* Keep the default alert threshold rules of 50%, 90%, and 100%
* Make sure that 'Email alerts to billing admins and users' is checked
* Click the FINISH button

**Grant billing Permissions**

13. Still on the billing page, navigate to to the left side menu. Scroll to the bottom of the menu and select **Account Management**
14. Once on this page, on the right hand side there is an info panel titled **My Billing Account**. Click the button that says **Add Principal**
15. Enter cs327e.spring2024@gmail.com in the **New principals** input box.
16. Under assign roles, select **Billing Account Administrator** from the billing category, and hit save. 