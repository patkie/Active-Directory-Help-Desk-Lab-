# Windows Active Directory & Help Desk Lab

I set up a small Windows domain in VirtualBox to get hands-on practice with Active Directory. I used two Windows Server 2022 VMs: `AD-DC01` ran Active Directory and DNS, and `AD-MEMBER01` joined the domain and hosted the shared folder. I created a regular domain account called `AD\labuser` so I could test what a user could actually access.

## 1. Getting the second server to join the domain

At first, `AD-MEMBER01` couldn't find the domain controller. I checked `ipconfig` and saw that it had given itself a `169.254.x.x` address. I set its IP to `192.168.50.20` and pointed its DNS at `AD-DC01` (`192.168.50.10`). I used `nslookup` to make sure the server could find the domain controller, then tried joining the domain again. After restarting, I opened Command Prompt as `labuser` and ran `whoami` to check that the domain account worked.

![whoami shows ad\labuser on AD-MEMBER01](Screenshots/1.png)

## 2. Fixing access to a shared folder

When I ran `dir \\AD-MEMBER01\LabShare` as `labuser`, I got **Access is denied**. I gave the user Read permission and ran the same command again. This time I could list the folder, but Windows still blocked me from creating a file. That was the result I wanted: the user could see what was in the share without being able to write to it.

![LabShare returns Access is denied before Read permission is granted](Screenshots/2.png)

![labuser can list LabShare but cannot create a file](Screenshots/3.png)

I then created a security group called `LabShare-Readers`, added `labuser` to it, and gave the group Read permission. I removed the permission I had given `labuser` directly, opened a fresh Command Prompt as that user, and checked the folder again. The listing still worked. Now I can manage access by changing who's in the group.

![LabShare-Readers has Read permission and labuser is no longer listed directly](Screenshots/5.png)

![labuser can still list LabShare after switching to group permissions](Screenshots/4.png)

## 3. Resetting a user's password

I reset `labuser`'s password on `AD-DC01` in Active Directory Users and Computers. When I tried to test it with `runas`, I got error `1907` because I had left **User must change password at next logon** checked. I cleared that requirement for the lab test and tried again with the new password. This time a new Command Prompt opened on `AD-MEMBER01`, and `whoami` showed `ad\labuser`.

![Active Directory confirms that labuser's password was changed](Screenshots/7.png)

![runas opens a new Command Prompt and whoami confirms ad\labuser](Screenshots/8.png)
