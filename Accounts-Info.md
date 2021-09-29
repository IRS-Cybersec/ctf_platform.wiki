# For Users:

## Managing my Account
Simply headed over to the `Settings` page by clicking on the blue area on the sidebar and the `Settings` button. There are 3 operations:
- Upload a profile picture for your account (Note: This might take quite some time to update due to browser caches)
- Change your password
- Delete your own account

# For Admins:

### General Notes
- Usernames & emails must be unique
- There is currently no way for a user to reset his own password in the event he forgets it. Please kindly assist them by using the change password option for such users

## Managing Accounts
You can perform the following operations on accounts inside the `Users` admin panel:
- Delete any number of accounts
  - This will remove any transaction records by that user and also **any challenges created by that user**
- Change the user permissions of accounts 
- Change the user password of accounts

## Types of Accounts 🦸 
There are **3 types** of accounts in Sieberrsec Training Platform.

- **0 - Normal User**: Has access to the basic functions and nothing else
- **1 - Challenge Creator User**: Has the additional power of submitting new challenges, but not modifying existing ones
- **2 - Admin User**: Has full access to the platform via the admin panel. Can **see hidden challenges**

Account permissions can be changed inside the admin panel by an Admin User. An admin account is automatically created on start-up if none are detected in the database (the login details can be found in the Docker output/logs).

## Various Settings 🔧 

### Disable User Registration 🚫 
Prevents new users from signing up on the register page. 
- Admins can **still create new accounts** via the admin sign up page inside the `Users` admin panel.

### Disable Admin Scores 💯 🚫 
Prevents users from seeing the scores of any admins. Useful if you want to hide your admins from affecting the scoreboard

### Profile Picture Max Upload Size 🖼️ 
Limits the maximum profile picture size allowed for the users' profile picture (in **Bytes**).
- Set to `0` if you do not want users to upload their own profile pictures
- You can **change the default profile picture** by replacing the default profile picture. More info in [installation](https://github.com/IRS-Cybersec/ctf_platform/wiki/Manual-Production-Deployment#setting-up-nginx-reverse-proxy-to-the-api)

## Profile Picture Upload Path 🖼️ 
Sets where profile pictures are saved inside the docker.
- Modifying this path will require you to modify the `Dockerfile` to point the volumes to this new path as well. Only edit if you know what you are doing 