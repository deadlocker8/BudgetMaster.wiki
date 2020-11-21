# Installation

## 1. Start the BudgetMaster executable
The start will fail but don't panic! This is intended because we have not provided a valid settings file yet.
BudgetMaster will automatically create a default settings file on first start.

## 2. Prepare general settings
* Navigate to `your_home_directory/Deadlocker/BudgetMaster/`
* Open the file `settings.properties` with your default text editor
* Change the server port if you want
* [Get an SSL certificate](https://github.com/deadlocker8/BudgetMaster/wiki/HTTPS)
* Fill in the SSL settings
  * `<path_to_keystore>` needs to be replaced with the path to the *.p12-file created in the previous step (The path can be relative to the location of the BudgetMaster executable or as absolute.)
  * `<keystore_password>` needs to be replaced with the password you specified for the *.p12-file
  * `<keystore_alias>` needs to be replaced with the alias you specified in the *.p12-file (specified by the `-name` option)
* [Further information about all command line options and settings](https://github.com/deadlocker8/BudgetMaster/wiki/Command-line-options-&-settings)

## 3. Start the BudgetMaster executable
Login with the default Password `BudgetMaster`

## 4. Setup BudgetMaster
* Switch to the settings page
* Immediately change your password so that it no longer equals the default one
* Choose your additional settings

## 5. DONE!

