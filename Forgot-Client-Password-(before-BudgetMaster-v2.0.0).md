### Forgot Client Password

The client password is used to deny access to your BudgetMaster for people using our computer unattended.  

If you accidentially forget your client password, don't worry.  
All you have to do is to navigate to 
`%appdata%/Deadlocker/BudgetMaster/` and open `settings.json`  

In the opened file delete the part
`"clientSecret":"<long cryptical hash here>", `  
_(Don't forget to delete the comma!)_

Save the file and re-open BudgetMaster. You will be prompted for your new client password.

_Note: Changing or resetting your client password doesn't affect your security. Your data will still only be available with the correct server password that should not be confused with the client password here._