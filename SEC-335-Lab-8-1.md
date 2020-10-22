Unshadow
> * **sudo unshadow _passwd_file_ _shadow_file_ > _file_to_output_to_**
> > * combines the /etc/passwd and /etc/shadow files into one for use with JTR. Command does not work without sudo.
> > * Use Metasploit to get contents of target machine's /etc/passwd and /etc/shadow onto the box you will be using JTR on.

John the Ripper
> * **sudo john _unshadowed_file_for_cracking_**
> > * Runs John the Ripper to crack passwords in the unshadowed file.
> * **sudo john --show _unshadowed_file_for_cracking_**
> > * Shows cracked passwords. 