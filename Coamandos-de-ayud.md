
## **NOTAS VARIAS**

### En caso de necesitar configurar el SNMP

`# yum install -y net-snmp net-snmp-utils` <br />
`# cd /etc/snmp` <br />
`# cp -p snmpd.conf snmpd.conf.dist` <br />
`# echo "rocommunity public">snmpd.conf` <br />
`# echo "syslocation here" >>snmpd.conf` <br />
`# echo "syscontact root@localhost" >>snmpd.conf` <br />
`# systemctl enable snmpd && systemctl start snmpd`