sudo apt install iptables iptables-persistent wget

sudo iptables -A INPUT -p tcp --dport 27017 -j ACCEPT

sudo /etc/init.d/iptables-persistent save

wget https://raw.githubusercontent.com/valor-software/DevOps/trafcount/mongo_tr_counter.py

sudo chmod +x mongo_tr_counter.py

sudo mv mongo_tr_counter.py /usr/local/bin/

add `/usr/local/bin/mongo_tr_counter.py &` to /etc/rc.local before `exit 0`

sudo /etc/init.d/rc.local start