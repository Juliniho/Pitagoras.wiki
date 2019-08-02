````
Command line instructions
You can also upload existing files from your computer using the instructions below.

Create a new repository
git clone https://domain/glpi.git
cd glpi
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master

Push an existing folder
cd existing_folder
git init
git remote add origin https://domain/glpi.git
git add .
git commit -m "Initial commit"
git push -u origin master

Push an existing Git repository
cd existing_repo
git remote rename origin old-origin
git remote add origin https://domain/glpi.git
git push -u origin --all
git push -u origin --tags
````