ps -ef | grep "tcpdump"| grep root|sudo awk '{print $2}' <br>
sudo ps o pgid,args | grep mininet: | sudo awk  '{system("sudo kill --signal SIGSTOP -"$1)}' -