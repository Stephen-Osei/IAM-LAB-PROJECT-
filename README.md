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

# Part O 
CREATE AN OKTA ACCOUNT
in this part i will install Okta Verify on my phone, which is free and create an Okta developer account and untilze the 30 day free trial for this lab
<img width="1206" height="2622" alt="image" src="https://github.com/user-attachments/assets/31570f71-667e-4904-9a2d-ce39972a81dc" />
after verifying my account through my email, my free trial account is ready for set up
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18aeda20-e591-4a02-ab51-a15c9c92ae08" />
Using this QR code provied i will add my developer account to my phone
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/dbc06d5d-6e5c-4c4b-b4cd-d57c4f5d7c98" />
after scanning the QR code, a token is provided on the OKTA Verify app to validate the account 
the it takes you to the next screen
The apps im likely to work with will be Google 365 and Slack 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f1f33d10-1f6f-4c08-8918-cfa24df15b4a" />
 i chose to import users from excel by a csv or xls file 
  for the final setup screen i chose multifactor Authentication becase that is the focal point of this project
  <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/8bf7030d-d765-4d37-9a16-44986bc317dc" />

now I have sucessfully set up my OKTA devloper account susecfully
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18bec950-8be7-4f10-b0a3-750b9dfcf602" />
### ADMIN CONSOLE
### CREATE BACKUP ADMIN

# PART 1 
CREATING USERS, GROUPS, AND GROUP RULES

This will be a clinic simulation so i will create the various departments and staff.

1. creating groups
i will fist start with creating groups i will do this by going to directory> the i will click on groups.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/14cc8303-a9ba-4c5f-843e-76e60db3cb0a" />
now the groups screen opens
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/6bfa15a7-f42a-4a1c-9e10-0a01028f3a7d" />
now i will create four groups Pharmacy,Nursing, Billing and IT tehn i will give each group a discription
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/ea397665-0502-4e2b-aa27-de939a7bc9cb" />

2.creating a group rule
Now that i have created groups i will set rules for all groups.
I will do this by clicking on the rules tab> then add rule
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/68233ca8-664a-42ae-8794-cb24dbf13eb8" />
now i will add rules pharmacy department, Nursing department, Billing department and IT department
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/90cdf08e-98d8-405d-b3d7-9f9d1fa52994" />
The above screenshows the format of my rule.
 This rule is an automatic sorting rule which basiclly means if anyones whos department is pharmacy going into the pharmacy.
- Rule name (Pharmacy Department)
- if (department equals pharmacy)
- then assign to (pharmacy)
  i will use this rule for the other groups. 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7339ee63-9ba9-411a-86de-123a3c571e0a" />

3. Creating Users
   Now that i have created groups and rules i will proceed with creating users. for the free trial i can only have 10 users max so i will create 4 users fro the sake of my lab
   to create users i will got the directory> click on people> then add person  
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/b7a3d1af-f955-4c38-b179-5f0c32126a4e" />
i will use plus addressing this will make all he emails come to me.Google will ignore everthing behind the plus but to the OKTA Platform they are differnt emails. This will save me the time from creating multiple emails for the lab.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/2454a481-8a18-4508-8b65-9c815cb68820" />
i noticed in the free version i have to use the same email i used to create my account
now i have created 4 users 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f6348700-e865-4646-8975-2fc273563226" />

4. Set departments
now i will open each persons profile tab and add their departments
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e0db6a64-f9c9-438a-8acf-44bc77f21a91" />
5. checking results
 so like i said earlier all of my users should have been added automatically to thier groups but that didnt happen because the rules are inactive

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/387518e2-1252-4f87-bb69-d763b115f6c8" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/a2b7e5ce-bd36-498a-9b9e-d345e3d34e7f" />
 this is a safety feature. this allows admions to review thier rules because rules can change access for many people at once and a simple typo can cause this.

 so now i will review the rule and activate it and all users will be palced in their various departmnets.
 <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e2835680-573a-410a-be14-1109c814731b" />
everything looks good so i will go ahead and activate the rules
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/db9f2b22-debb-460c-bb87-ab0771e6ef22" />
now you can see that all users are assiged to their groups
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/cdd904d0-1861-4269-8ac6-7f0e79401f29" />
Dana Shaw of the IT department didnt get assigned a group intially because of a typo. I had to copy and paste the department i assigned to her in her profile and edit the rules if function. This shows why rules arent active right away after cretaion.

