Generate a SSH key
-----------------

ssh-keygen -t rsa -b 4096 -C "<email Address"
/Users/amitverma/.ssh/<file_prefix>_id_rsa


Working with multiple GIT Account
---------------------------------

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
... add others too.

ssh-add -l
ssh-add -D            //removes all ssh entries from the ssh-agent
ssh-add ~/.ssh/id_rsa                 // Adds the relevant ssh key

cat <file_prefix>_id_rsa.pub | pbcopy

Virtual Environment
-------------------
pip install virtualenv

virtualenv venv

source venv/bin/activate

deactivate



Removing previously added files
-------------------
git rm -r --cached .

git add .

git commit -m ".gitignore fix"

Mongo DB setup
-------------------
/Users/amitverma/mongodb/bin/mongod --dbpath=/Users/amitverma/mongodb-data
