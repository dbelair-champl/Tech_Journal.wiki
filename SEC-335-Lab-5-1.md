> * **sudo service postgresql start**
> > * starts the PostgreSQL database that Metasploit uses.
> * **msfconsole**
> > * opens the Metasploit console
> * **msf > ?**
> > * Metasploit help menu.
> * **msf > db_status**
> > * checks the status of the database Metasploit is using.
> * **msf > workspace**
> > * Brings up a list of all workspaces in the database.
> * **msf > workspace _workspace_name_**
> > * Changes to the specified workspace.
> * **msf > workspace -a _desired_workspace_name_**
> > * Creates a new workspace and changes to it.
> * **msf > db_nmap _target_ip_**
> > * Runs and nmap scan on the target and adds the information to the database.
> * **msf > search _keyword_**
> > * Searches for modules with the desired keyword in it.
> * **msf > info _module_** or **msf > options _module_**
> > * Brings up variables in the specified module.
> * **msf > use _module_**
> > * loads the specified module to allow changing of its variables and running it.
> * **msf _module_type_(_module_) > back**
> > * Stops using the active module.
> * **msf _module_type_(_module_) > set _variable_name_ _setting_**
> > * changes the value of a variable in the active module.
> * **msf _module_type_(_module_) > exploit**
> > * executes the active module.
> * **msf _module_type_(_module_) > sessions**
> > * Lists active sessions.
> * **msf _module_type_(_module_) > sessions -c '_command_to_execute_in_session_' -i _session_id_**
> > * executes a command in an active session.