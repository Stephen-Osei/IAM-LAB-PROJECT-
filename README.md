# IAM-LAB-PROJECT-
The purpose of this lab is to show some knowledge I have about IAM by using a real industry-standard tool.
# Project goal
Set up a cloud identity and access management system in Okta for a small healthcare clinic. Control who can access what through groups, protect every account with multi-factor authentication (MFA), and handle the identity tickets a help desk gets every day: lockouts, lost phones, password resets, role changes and employees who leave.

# Objectives
• Create users and departments, and place people in groups automatically with group rules
•	Give a help desk technician only the admin rights the job needs (least privilege)
•	Enforce a strong password policy with automatic lockout
•	Require MFA with Okta Verify for every user
•	Control which apps each department sees on their Okta dashboard
•	Resolve IAM help desk tickets and record them in osTicket
•	Investigate sign-in activity in the System Log

# Part 0 
CREATE AN OKTA ACCOUNT
In this part, I will install Okta Verify on my phone, which is free, create an Okta developer account, and utilize the 30-day free trial for this lab.
<img width="1206" height="2622" alt="image" src="https://github.com/user-attachments/assets/31570f71-667e-4904-9a2d-ce39972a81dc" />
After verifying my account through my email, my free trial account is ready for setup.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18aeda20-e591-4a02-ab51-a15c9c92ae08" />
Using this QR code provided, I will add my developer account to my phone.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/dbc06d5d-6e5c-4c4b-b4cd-d57c4f5d7c98" />
After scanning the QR code, a token is provided on the Okta Verify app to validate the account. 
Then it takes you to the next screen.
The apps I'm likely to work with will be Google 365 and Slack. 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f1f33d10-1f6f-4c08-8918-cfa24df15b4a" />
 I chose to import users from Excel by a CSV or XLS file. 
  For the final setup screen, I chose multi-factor authentication because that is the focal point of this project.
  <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/8bf7030d-d765-4d37-9a16-44986bc317dc" />

Now I have successfully set up my Okta developer account.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18bec950-8be7-4f10-b0a3-750b9dfcf602" />
### ADMIN CONSOLE
### CREATE BACKUP ADMIN

# PART 1 
CREATING USERS, GROUPS, AND GROUP RULES

This will be a clinic simulation, so I will create the various departments and staff.

1. Creating groups
I will first start with creating groups. I will do this by going to Directory> then I will click on Groups.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/14cc8303-a9ba-4c5f-843e-76e60db3cb0a" />
Now the Groups screen opens.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/6bfa15a7-f42a-4a1c-9e10-0a01028f3a7d" />
Now I will create four groups, Pharmacy, Nursing, Billing and IT, then I will give each group a description.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/ea397665-0502-4e2b-aa27-de939a7bc9cb" />

2. Creating a group rule
Now that I have created groups, I will set rules for all groups.
I will do this by clicking on the Rules tab> then Add Rule.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/68233ca8-664a-42ae-8794-cb24dbf13eb8" />
Now I will add rules for the Pharmacy department, Nursing department, Billing department and IT department.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/90cdf08e-98d8-405d-b3d7-9f9d1fa52994" />
The above screen shows the format of my rule.
 This rule is an automatic sorting rule, which basically means anyone whose department is pharmacy goes into the pharmacy group.
- Rule name (Pharmacy Department)
- If (department equals pharmacy)
- Then assign to (pharmacy)
  I will use this rule for the other groups. 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7339ee63-9ba9-411a-86de-123a3c571e0a" />

3. Creating Users
   Now that I have created groups and rules, I will proceed with creating users. For the free trial, I can only have 10 users max, so I will create 4 users for the sake of my lab.
   To create users, I will go to the Directory> click on People> then Add Person.  
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/b7a3d1af-f955-4c38-b179-5f0c32126a4e" />
I will use plus addressing. This will make all the emails come to me. Google will ignore everything behind the plus, but to the Okta platform they are different emails. This will save me the time of creating multiple emails for the lab.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/2454a481-8a18-4508-8b65-9c815cb68820" />
I noticed in the free version I have to use the same email I used to create my account.
Now I have created 4 users. 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f6348700-e865-4646-8975-2fc273563226" />

4. Set departments
Now I will open each person's profile tab and add their departments.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e0db6a64-f9c9-438a-8acf-44bc77f21a91" />
5. Checking results
 So, like I said earlier, all of my users should have been added automatically to their groups, but that didn't happen because the rules are inactive.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/387518e2-1252-4f87-bb69-d763b115f6c8" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/a2b7e5ce-bd36-498a-9b9e-d345e3d34e7f" />
 This is a safety feature. This allows admins to review their rules because rules can change access for many people at once, and a simple typo can cause this.

 So now I will review the rule and activate it, and all users will be placed in their various departments.
 <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e2835680-573a-410a-be14-1109c814731b" />
Everything looks good, so I will go ahead and activate the rules.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/db9f2b22-debb-460c-bb87-ab0771e6ef22" />
Now you can see that all users are assigned to their groups.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/cdd904d0-1861-4269-8ac6-7f0e79401f29" />
Dana Shaw of the IT department didn't get assigned a group initially because of a typo. I had to copy and paste the department I assigned to her in her profile and edit the rule's if function. This shows why rules aren't active right away after creation.
All of my users are grouped by role, which makes this role-based access control (RBAC)

- PART 2
least privilege
because Dana SHaw is in IT she will need to unlock accounts and reset passwords ONLY she shouldnt be able to change security settings.

1. Assigning The role
i will do this by going to the security menu on the admin console> click on admionstrtors > add  add adminitrator thae at this point i can add Dana Shaw as an amonstratorand i will give her the Helpdesk Admin role. Then i click save.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/6e3d6e77-6904-4415-a5cb-4f1d7c060895" />

 
