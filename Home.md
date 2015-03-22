# Welcome to the Condenser wiki!

## About
Condenser is a piece of software designed and developed with the aim of assisting digital forensic practitioners in the recovery and preliminary analysis of Steam in-game web browser artefacts.
Please note that Condenser is Alpha software and should be heavily tested before using it for any data that needs to be reliably analysed. Furthermore, it is paramount that it's not used on any original data sets, please ensure you're using it on only copies of data.


## User Guide
### Starting a New Session
The first task that one must perform within Condenser is setting up the session. Firstly you'll be presented with selecting your source directory. This should be the Steam directory. It is highly important to note that you should not be using Condenser with data that is not an image or that is currently in use by the Steam application.  
You must then select your output directory. This is the directory to which Condenser will write all user-prompted data that it outputs to. Please ensure that it is in no way write-protected.


### Web Artefact Discovery
The web artefact discovery should be the first tool that you use on any dataset. It will discover all files in the config and httpcache/appcache directories of the Steam folder. While not all of these files are inherently relevant to the web artefacts, many of those that aren't still have relevance to the Steam installation overall and are helpful in determining further information about the installation (the .vdf files for example).

### Web Artefact Copying
The Web Artefact copying feature can be accessed via the Tools menu. It will copy the appcache/httpcache and config directories from the source folder into the output directory specified.
After the copying process, it will ensure data integrity by checking the source files' MD5 and SHA1 hashes against the destination files' ones. At the end of the process it will display a message box informing you that it is complete.
Details of the copying process is logged to the Condenser log file; viewable via the View Logs menu item in "Help".

### CSV Output
The CSV output tool is accessible from the Tools menu. It will output the the file information and metadata of the web artefacts discovered. The following information is output for each file:
* File Name
* File Path
* File Size
* Last Access Date
* File Creation Date
* Last Modified Date
* File MD5 Hash
* File SHA1 Hash

The CSV file is created at csv_output/ inside the specified output directory.

### Cookies Database Reader
The cookies database reader opens the Cookies file in config/htmlcache/ and presents it in the data grid view in the lower half of the user interface of Condenser.

### File Carving
**Carving Folder Contents**  
The option to carve a folder content's is available via the Tools menu. It will recursively carve out the contents of a folder, all the folders and files within them. It carves for the following files:
* GIFs
* JPGs
* FLVs
* PNGs
* HTML

It will output them into the folder carve_results/ and a different sub-folder for each file type carved.


### Logging
The log path is by default C:\Condenser\logs\ and the file log.txt is the only log currently created by Condenser.
Each tool has its own prefix to each line of log output which assists with the debugging of any issues that occurs.
