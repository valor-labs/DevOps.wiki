sudo apt install iptables iptables-persistent
sudo iptables -A INPUT -p tcp --dport 27017 -j ACCEPT
