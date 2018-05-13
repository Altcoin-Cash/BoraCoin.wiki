##### Here is the steps I used for adding BORA masternode to a Linux system. 
##### Setup is done on a Ubuntu 16.04 VPS from http://vultr.altcoincash.xyz/.

### From control wallet debug window

masternode genkey     ### gets MASTERNODE_PRIVKEY

getaccountaddress mn  ###  make masternode address

##### Send 8080 BORA to the generated address and wait till fully confirmated

masternode outputs    ### retrieve COLLAB_OUTPUT and COLLAB_PLACEMENT

##### Add this line to masternode.conf at control wallet, create file in appdata folder if needed

MN1 IP:25888 MASTERNODE_PRIVKEY COLLAB_OUTPUT COLLAB_PLACEMENT

##### Add to Bora.conf of control wallet

masternode=1

masternodeprivkey=MASTERNODE_PRIVKEY

externalip=IP-to-vps:25888

***

### Build and configure VPS 
##### make sure your VPS meet dependencies at https://github.com/tonyzenwinski/BoraCoin/blob/master/doc/build-unix.txt

##### Set firewall rules on server

ufw allow ssh/tcp

ufw limit ssh/tcp

ufw allow 25888/tcp

ufw allow 25889/tcp

ufw logging on 

ufw enable

ufw status

##### create a user for BORA and switch to user bora

adduser bora

usermod -aG sudo bora

su bora

cd

##### get wallet and build it

wget https://github.com/tonyzenwinski/BoraCoin/archive/V1.0.tar.gz

tar -xvzf V1.0.tar.gz

cd BoraCoin-1.0/src/

make -f makefile.unix

##### Then start the daemon to create config folder:

 /home/bora/BoraCoin-1.0/src/borad -daemon

##### Stop the daemon: 

service bora stop

#####  you may need to chose Bora service here

##### config Bora.conf on masternode:

nano /home/bora/.Bora/Bora.conf

addnode=221.162.18.253:25888

masternode=1 externalip=IP:25888

masternodeprivkey=MASTERNODE_PRIVKEY

rpcuser=Borarpc

rpcpassword=somethingdifferent

rpcallowip=127.0.0.1

maxconnections=256

masternode=1

##### ctrl+x to exit, answer Y to save

##### Then start the daemon again:

 /home/bora/BoraCoin-1.0/src/borad -daemon

OR

service bora start

***
### In wallet > Debug

masternode start


