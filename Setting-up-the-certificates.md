On a new Ubuntu system we need to install a package before we proceed<br>
sudo apt-get install libnss3-tools <br> 
mkdir -p $HOME/.pki/nssdb<br>
certutil -d $HOME/.pki/nssdb -N<br>
This last step will require you to provide a password.

Use the below command to list all cetrificates<br>
certutil -d sql:$HOME/.pki/nssdb -L <br><br>
And this one to add new certificates<br>
certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n <certificate nickname> \
-i <certificate filename> 
