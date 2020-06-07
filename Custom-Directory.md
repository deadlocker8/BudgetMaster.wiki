From version `2.4.0` BudgetMaster is supporting a new command line option to override the default save directory, where your settings, database and automatic backups will be stored.

In order to set the save directory to `C:/BudgetMaster` start BudgetMaster with the following command:  
`java -jar BudgetMaster.jar --customFolder="C:/BudgetMaster"`

**Note:** The specified path must be absolute!  
**Note:** The specified folder and all parent directories will be created if they do not exist.