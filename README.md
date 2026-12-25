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
 Pop ups have to be activated or allowed for to assign admins if not the platform  wont allow you to.
now Dana Shaw is an Helpdesk Admin
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/426fa967-02b9-49f0-9b7d-596c710a9750" />

2. Testing Danas Admin Account
 Now I will open another browser window sign in to my OKTA account as Dana sey her a new password and MFA then open her admin console.

I will do this by going to my trial-7152967.okta.com because this is my org with OKTA then i will type in Dana's username and temporary
password
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18b41059-3f68-433e-b782-9d422595c344" />
after loging in as Dana im prompted to change my password just like i assigned when i was creating users earlier
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/dcab7cff-34cb-4c9b-8850-33cc087e37f0" />
now that i ahve created a new password i will authenticate here again through the OKTA verify application for fufil my MFA goal.
<img width="1206" height="2622" alt="image" src="https://github.com/user-attachments/assets/de20568a-ccb0-4536-a193-66b9cc1b51c5" />
Now i have added Dana Shaws account to the OKTA verify application.


This is Dana Shaws dashboard 
What she can do
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/fbd0f6bc-129a-4960-866d-f8eedf323983" />
its is noticable that danas account looks very differnt from mine and its also obvious that hers access and contorls are limmited compared to my account
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5de46065-50a9-4724-8f0a-7099d45a0770" />
after going to directory its seen that she can reset passwords 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/59cc3f6d-e840-477f-b46a-577928774b03" />
after clicking on the more actions drop down menu it can be seen she has the ability to unlock accounts as well 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5563b304-9a1c-417d-8f99-3617a36fa27f" />
 she also has access to devices and the ability to mangage them as well
 <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/36f73e9e-7e14-4f83-b730-441428308900" />

 what she cant do
 she doesnt have a security menu or policy settings 
 i noticed she also cant add people either

 # PART3
1. PASSWORD POLICIES 
 in this part i will be creating password policies for the users 
 the requiremts will be a strong password and a lock out after 5 wrong repeated guesses 

to do this i will go to security> authenticators then i will find passwords and choose actions then click on edit to add a new password policy. I will name it clinic staff and i will assign it to all my departments.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/3bc333fb-50b3-4fce-b201-ee37ef1f97ac" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/b4a09d62-d948-497d-88c7-ecceb5b4ee3f" />
in the passwords requiremnt i retricted the use of common passwords to prevent password attacks like dictionary,brute force and rainbow attacks form becoming easily sucssful
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/4f6ca93f-2b8d-47de-b799-3854f97fa434" />
and this is the password security i enforced 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/03628d34-a2aa-4f20-b673-02aa190cdee1" />
i will name the rule "Staff Password rule" and keep the settings at default
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/777543a9-bb98-4502-8928-1253edee5b81" />

2. TESTING PASSWORD RULES
now im about to put the password rules to the test
my test subject will be Ava Brown i will log in as  her to change her password. one that doesnt follow the policy to see the results to see if it works.
after useing the password summer2026 i get a notification that the requirements were not met. this means my password rule is in effect.
it also list the requirments for the password.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/9214aee2-c3c3-464b-a857-952c98063cc2" />

3. TESTING LOCKOUT
now i will test the lockout on Ava by making 5 consecutive wrong attempts.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/566c41cd-b1ab-405d-bdbd-7b00a39f7201" />
after the 5th attampt to sign in the message above appears and going back to the log in screen will tell Ava that she is unable to sign in
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/1df590ad-0b85-43e5-84bc-ca649126021d" />
this means the lockout policy is working as well.

# PART4
MFA WITH OKTA VERIFY
in this part i will make every staff member set up OKTA verfiy and make it a requriemnt every time they sign in. I will use the push notification for this MFA

1. CHECKING AUTHENTICATORS
i will do this by going to security on the admin console> go to authenticators> and enrollment tab> then i will click on add policy,to be able to add authenticators.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/53311e4f-7e16-44b5-8c03-5d00ceb2ebd9" />
i have assiging OKTA verfy as required and that applies to all of my departments/ groups.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/2a16b2a7-96bc-4d1a-ae97-38144897d639" />
and i will keep the rule at defaults

2. REQURING MFA AT EVERY LOGIN
to do this i will go to the admin console and go to global session policy in the security menu.

to create the policy i will click on add policy and i will name it "MFA at every sign in" and i wll assign it to all of my groups 
   
   <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/bb03ae76-469e-4ecd-afc1-513ac1f76035" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/d7f6a680-69ab-40ae-82dc-6e5482090a9c" />
after the creating the ploicy i will add a rule that allows all users to login from anywhere,makes MFA a requirement and prompts users to for MFA at every login
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/688853ae-7571-45ad-b7d8-c7b9e195b3f7" />
most of the configurations are default the only thing i had to chnage was the "users will be prompted to for MFA".
Now the policy has been created 
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/759ffbe5-f6c9-4a61-b693-754985a27110" />

3. ENROLLING AS A USER & TESTING
now i will login in a differnt tab as Ben Ortiz to test it.
i wasnt able to log in as Ben Ortiz for some reason so now i will troubleshoot and figure out why. so i can proced with my testing
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/4fd4f190-278c-4501-b170-d616e67ea99f" />
so taking a look at the admin console it dosnt look like hes locked out
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/75fc10dd-9919-47af-9e1d-433790005176" />
so now i think it probaly one of the rules that i created
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/44ff65d0-7c59-44c8-9a02-d1b1ef43439e" />
now looking at the rule its allowed so this means its working. i dint think that can be the problem but since MFA is required and i havent set up an MFA for Ben Ortiz to verify on OKTA verfy i will deactived the rule instead of editing the rule then i will try again and see if it works.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/cf3007d3-c443-4f16-ab8d-6c0d50e6c821" />
now that the rule is inactive i will try once again.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/a3b9d6f4-d8e2-4330-b306-17965e5bd8c0" />
still not working
so now i will try something else i will go to the authenticators and deactivate the Clinic staff MFA ploicy and see what happens to prevent edits.
 <img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/2494bb51-c448-488b-89d5-43c1df8365c8" />
after deactivating the policy I was able to log into Bens account. now i will set a new password for ben and add his account to the  OKTA verify app
<img width="1206" height="2622" alt="image" src="https://github.com/user-attachments/assets/0f194ca6-7ff9-4f4d-ad40-70ba3e4b2fcb" />
now i have added Bens account to the OKTA verfiy account and i should be able to log into his account.
so now i will reactivate the policies i deactivaed and test the policiy.
so i get a notification that an additional form of authentication is required to login so this menas it works.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/6d039972-aa05-408b-84e9-b5c376793b31" />
 
# PART5
APP ACCESS BY GROUP
i will be adding apps to my orgnizatiion and give each department the apps they need. 
1. ADDING A BOOKMARK APP FOR IT
i will go to application and resouces on the admin console> go to applications and the browse App catalog
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/43387502-cc07-4520-a376-f196872898ea" />
i will be using the bookmark app i will add the integration
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/646cf2f1-839a-4d22-932b-ed717a728905" />
i will label it "Help Desk Tickets"
now that it is acttive i will assign it to IT ONLY because Dana Shaw is the help desk admin and she is the one fit of this app for her job.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c94cbad7-6d12-4c40-8b41-896857590d79" />
2.ASSIGNING AN APP FOR THE REST OF THE DEPARTMENTS
 now i will add another bookmark app for the rest of the departments and i will name it Clinical iNTRANET
The clinical Intranet app has been assigned to everyone
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/26a1032e-4254-460c-ae3c-366b86b806b9" />
the everyone group is excluded because it inclued everyone in the org.even one not in the department.
4. COMPARING DASHBOARDS
This is Dana shaws dashboard and she has access to both apps
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/24e1f87c-8778-43e0-a632-705997af3a7e" />
and this is Ben Ortizs dashboard he only has one app
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/606939ba-15bc-46de-b58f-2bda84ea89cb" />
so now each departments access comes from thier group and not by by setting it up for each person.

# PART 6
in this part i will create some helpdesk ticket scearios in the admin console to simulte a real time helpdesk ticket.
