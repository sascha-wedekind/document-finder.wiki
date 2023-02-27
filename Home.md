Welcome to the document-finder wiki!

# MacOS install note
The disk image (.dmg)  wasn't  build with a Apple developer ID. For this reason MacOs claims that the installed app DocumentFinder.app is invlaid or broken and doesn't start. 
To start DocumentFinder.app you have to remove all extended attributes with the command

xattr -cr /Applications/DocumentFinder.app/

The parameters means
-r means recursive
-c clear attributes
