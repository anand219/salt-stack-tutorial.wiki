#scrip to install salt master and salt minion
#!/usr/bin/env bash
#
HOST_NAME=$1;
HOST_IP=$2;
#
# Need to be root to run this
if [ "$(whoami)" != "root" ]; then
    echo "*** ERROR: You need to run this installer as root (or sudo)";
    echo "";
    exit -10;
elif [ -z "$HOST_NAME" ] || [ -z "$HOST_IP" ]; then
    echo "";
    echo "Usage: $0 <hostname> <host-ip>";
    echo "";
    exit -20;
fi
#
WORKINGDIR=`pwd`;
cd "`dirname "${0}"`";
BASEDIR=`pwd`;
#
echo "Configuring networking settings...";
/bin/sed -i "/${HOST_NAME}/d" /etc/hosts;
echo "127.0.0.1 ${HOST_NAME}" >> /etc/hosts;
if [ -z `grep HOSTNAME /etc/sysconfig/network` ]
then
  echo "HOSTNAME=${HOST_NAME}" >> /etc/sysconfig/network
else
  ed /etc/sysconfig/network << __EOF__
/HOST
d
i
HOSTNAME=${HOST_NAME}
.
w
q
__EOF__
fi
hostname ${HOST_NAME};
/sbin/service network restart;
sleep 2;

#
cd /tmp;
ed /etc/sysconfig/iptables <<__END__
/22
i
-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 31337 -j ACCEPT
-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 4505 -j ACCEPT
-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 4506 -j ACCEPT
.
0a
*nat
:PREROUTING ACCEPT [42:1836]
:POSTROUTING ACCEPT [135:8100]
:OUTPUT ACCEPT [1451:91141]
-A PREROUTING -i eth0 -p tcp -m tcp --dport 8443 -j REDIRECT --to-ports 7070
-A POSTROUTING -o eth0 -j MASQUERADE
COMMIT
.
w
q
__END__
/sbin/service iptables restart;
yum install -y salt-master;
echo "auto_accept: True" >>/etc/salt/master;
/sbin/service salt-master start;
/sbin/chkconfig salt-master on;
echo "Installed Salt management server ";
#
yum -y install salt-minion;
echo "master: ${HOST_IP}" >> /etc/salt/minion;
/sbin/service salt-minion start;
/sbin/chkconfig salt-minion on;
echo "Installed Salt minion";
#
#
# Pre-create nacl.properties so that mysql installer can see it
mkdir -p /usr/local/sg/chaldron;
printf "TARGET_ENV=\"vb\"\n"  > /tmp/nacl.properties;
/bin/cp /tmp/nacl.properties /usr/local/sg/nacl.properties;
chown -R chaldron:chaldron /usr/local/sg;
#
echo "Setting up Java, Node, Python, GIT etc...";
/bin/bash "$BASEDIR"/png_system_setup.sh;
cd "$WORKINGDIR";
#

