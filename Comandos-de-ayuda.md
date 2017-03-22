
## **NOTAS VARIAS**

### En caso de necesitar configurar el SNMP

`# yum install -y net-snmp net-snmp-utils` <br />
`# cd /etc/snmp` <br />
`# cp -p snmpd.conf snmpd.conf.dist` <br />
`# echo "rocommunity public">snmpd.conf` <br />
`# echo "syslocation here" >>snmpd.conf` <br />
`# echo "syscontact root@localhost" >>snmpd.conf` <br />
`# systemctl enable snmpd && systemctl start snmpd`

### En caso de necesitar verificar que el rpm de xinetd esta correctamente configurado

`# rpm -q xinetd <br />`
`# rpm -q check_mk`

### Como revisar las dependencias de un rpm antes de instalar

rpm -qpR xinetd.2.4.noarch.rpm


