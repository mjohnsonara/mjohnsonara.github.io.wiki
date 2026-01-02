This script helps creates the Bid Info for a project. It requires a StudyArea and ProposedSurveyMethod class in a geodatabase and a Bid Info doc in the ARA Template

It happens in two steps. After the first step it will open browser windows to get the OASD data and the drive times.

NB: This requires docx and win32 which are not included in the arcGIS python. In order to install this you will need to modify your environment, which means you'll need to create a new environment using Project>Package Manager in arcpro then use the cog to create a clone environment and activate it. If this doesnt work you can clone it from the command line as admin, then you'll need to activate it, or use the path to the new python explicitly in the next steps. You can then use the command line by running Python Command Prompt (in the Start Menu) as Administrator to install the packages

python -m pip install python-docx 

python -m pip install pywin32


_References:_
https://python-docx.readthedocs.io/en/latest/user/install.html#install