On a new Ubuntu system we need to install a package before we proceed
sudo apt-get install libnss3-tools  
Use the below command to list all cetrificates<br>
certutil -d sql:$HOME/.pki/nssdb -L <br><br>
And this one to add new certificates<br>
certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n <certificate nickname> \
-i <certificate filename> 
