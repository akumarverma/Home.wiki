Generate a SSH key
-----------------

ssh-keygen -t rsa -b 4096 -C "<email Address"
/Users/amitverma/.ssh/<file_prefix>_id_rsa

cat <file_prefix>_id_rsa.pub | pbcopy

Virtual Environment
-------------------
pip install virtualenv

virtialenv vena

source venv/bin/activate

deactivate
