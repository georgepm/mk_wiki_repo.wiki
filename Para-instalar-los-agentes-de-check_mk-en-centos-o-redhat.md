## Para Centos

### Verificar el Sistema Operativo:

`cat /proc/version`
`cat /etc/issue`

### Instalar xinetd:

`yum install xinetd`
`systemctl status xinetd`
`systemctl start xinetd`

### Instalar el agent de Check_mk:

`mkdir /tmp/check_mk_agent/`
`cd /tmp/check_mk_agent/`
`wget http://192.168.247.118/senpladesdos/check_mk/agents/check-mk-agent-1.2.8p18-1.noarch.rpm`
`rpm -ivh check-mk-agent-1.2.8p18-1.noarch.rpm`

### Verificar que existan los servicios de xinetd y check_mk:

`chkconfig –list`

### Incluir las excepciones en el firewall:

`firewall-cmd --permanent --add-port=6556/tcp`
`firewall-cmd –reload`

# Para redhat

### Verificar si existe xinetd e iniciarlo:

`service xinetd status`
`service xinetd start`

### Caso contrario instalarlo para el6:

`rpm -ivh ftp://ftp.icm.edu.pl/vol/rzm5/linux-scientificlinux/6.1/x86_64/os/Packages/xinetd-2.3.14-31.el6.x86_64.rpm`

`groupadd mockbuild`
`useradd -g mockbuild mockbuild`

`rpm -ivh xinetd-2.3.14-31.el6.x86_64.rpm`

### Agregar la excepcion en el firewall:

iptables -I INPUT -p tcp -m tcp –-dport 6556 -j ACCEPT
service iptables save
service iptables reload

# En caso de necesitar configurar el SNMP

`yum install -y net-snmp net-snmp-utils`
`# cd /etc/snmp`
`# cp -p snmpd.conf snmpd.conf.dist`
`# echo "rocommunity public">snmpd.conf`
`# echo "syslocation here" >>snmpd.conf`
`# echo "syscontact root@localhost" >>snmpd.conf`
`# systemctl enable snmpd && systemctl start snmpd`