Raspberry Time Sync.
Uses timesyncd:  
Configuration file is in /etc/systemd/timesyncd.conf  
Check status:  
sudo systemctl status systemd-timesyncd  
sudo systemctl restart systemd-timesyncd  
sudo systemctl daemon-reload  
  
systemd directory and file  
/lib/systemd/system/systemd/systemd-timesyncd.service  

