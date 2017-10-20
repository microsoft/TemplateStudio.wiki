The localization tool is located [here](https://github.com/Microsoft/WindowsTemplateStudio/tree/dev/code/tools/Localization). You can build and run it to generate the language variation files.

First get the files to locate. If is the first time we send the files to be localized, we obtain all the files that can be localized by using this command:

	localization ext -s "WTS_project_folder" -d "destination_folder"
	
Example:

	localization ext -s "C:\Users\myuser\Documents\Projects\WindowsTemplateStudio" -d "C:\Users\myusers\Desktop\localFileFolder"

Next time we need to send files to be localized, we can use a commitSHA or TagName to get the files modified from that point:

  filter by tag:

    localization ext -s "WTS_project_folder" -d "destination_folder" -t "tag_name"

filter by commit:

    localization ext -s "WTS_project_folder" -d "destination_folder" -c "commitSHA"

Examples:

	localization ext -s "C:\Users\myuser\Documents\Projects\WindowsTemplateStudio" -d "C:\Users\myusers\Desktop\localFileFolder" -t "Version1.4"
	localization ext -s "C:\Users\myuser\Documents\Projects\WindowsTemplateStudio" -d "C:\Users\myusers\Desktop\localFileFolder" -c "5146616e2846a273412cc42d60532b240514eeb2"

The extracted folder contains the same file structure as in the WTS solution. When the translated files are returned, must be overwritten in the WTS folder.

We can verify the received files are correct and not missing resx values executing the next command:

	localization verify -s "WTS_project_folder"
 
Example:

	localization verify -s "C:\Users\myuser\Documents\Projects\WindowsTemplateStudio"

Once we have overwritten the files and are verified, we commit to github, and optionally we can create a tag. One of these two values is necessary to mark the last sending of localizable files, and the next time extract only the files modified from this commit or tag.