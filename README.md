# AD DS Configuration for permissions and access

# Summary
After setting up DHCP and DNS services with AD successfully, I added several client accounts to AD each with different log in credentials after joining the Domain and permissions for files on server. 
This taught me about Group policies and permissions, adding users to the domain and how to access files from PCs to the server.

# Documentation

On Server within server manager, click AD DS, right click selecting Active Directory Users and Computers, right click lab.local selecting new then User. 
Create account for Client 1 and password. Further Information can be entered for credentials but this is not needed at this time.
On Client 1 go settings, system, about,Domain and Workgroups and enter admin log in, on Computer Name tab select Network ID, This computer is part of a buisness network then click next, My company uses a network with a domain then click next, next again, then enter username/password set up in server previously and enter domain name as lab.local. Click next and select Administrator account, then restart for changes to take affect.

# Creating folder and permissions

On server create folder named Work, with four further folders within, each with one document within.
Right Click on folder called work, click properties, select security tab, click edit, click add and enter Client 1 in text box followed by check names. Auto fill pathway to Client 1, click OK. Click on Client 1 then adjust permissions in box below ticking read & execute, List folder contents and Read, click ok.
Within Work folder do the same to each folder with permissions. Two folders with no permissions to client 1, 1 folder with permissions to read & execute, list folder and read, last folder with full permissions excluding special permissions.

On Client 1 log back in then use WIN + R and typing \\winserver to show files accessible to client, Work folder and its contents show, but only allowing access to folders within permissions for Client 1.
This was done with a second log in called Client 2, alternating to a standard account instead of administrator and inverse of permissions given to Client 1 for work folder and its contents. Same result with Client 2 only able to access folders given permissions to.

# Troubleshooting

- Issue - Logging in to Client 2 made Client 1 dissapear on log in screen
Fix - Checked users whilst on Client 2 ensuring profile was still there, reset password using admin credentials which allowed access back in to Client 1

 
