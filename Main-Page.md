# Welcome to the Condenser wiki!

## About
Condenser is a piece of software designed and developed with the aim of assisting digital forensic practitioners in the recovery and preliminary analysis of Steam in-game web browser artefacts.


## User Guide
### Starting a New Session
The first task that one must perform within Condenser is setting up the session. Firstly you'll be presented with selecting your source directory. This should be the Steam directory. It is highly important to note that you should not be using Condenser with data that is not an image or that is currently in use by the Steam application.  
You must then select your output directory. This is the directory to which Condenser will write all user-prompted data that it outputs to. Please ensure that it is in no way write-protected.


### Web Artefact Discovery
The web artefact discovery should be the first tool that you use on any dataset. It will discover all files in the config and httpcache directories of the Steam folder. While not all of these files are inherently relevant to the web artefacts, many of those that aren't still have relevance to the Steam installation overall and are helpful in determining further information about the installation (the .vdf files for example).

### Web Artefact Copying



