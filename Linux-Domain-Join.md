Linux Domain Join allows the use of centralized active directory accounts from Windows on Linux systems, where there are normally only local accounts.

You must install realmd on the linux system you wish to use, then join the domain with the "realm join" command.

After this, you will be able to log into the linux system using any active directory Windows accounts and it will automatically create a directory for each account upon login for the first time.