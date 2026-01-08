><h1>Em construção</h1>
# Sumário
1. [Instalando MariaDB via Ports](#Instalando-MariaDB-via-Ports)
2. [Criar Banco de Dados Radius](#Criar-Banco-de-Dados-Radius)

**A instalação do Serviço irá ser realizada através do Ports, pois precisamos pensar nos ajustes e configurações específicas que realizaremos.**

***

Utilizando o MariaDB versão 10.3.x (MySQL)

## Instalando MariaDB via Ports
```bash
cd /usr/ports/databases/mariadb103-server/ && make BATCH=yes DISABLE_VULNERABILITIES=yes ALLOW_UNSUPPORTED_SYSTEM=yes FORCE_PKG_REGISTER=yes install clean
```
### Verifica status do MySQL:
```bash
/usr/local/etc/rc.d/mysql-server status
```
### Start o serviço:
```bash
/usr/local/etc/rc.d/mysql-server restart
```
## Criar Banco de Dados Radius
* Não iremos tratar dos campos IPv6 como framedipv6address, delegatedipv6prefix e outros.
### Logar no Mysql
```bash
mysql -p
```
### Mudar senha local do acesso ao Mysql
```ruby
SET PASSWORD FOR `root`@`localhost`=PASSWORD('password');
```
```sql
###########################################################################
# $Id$                 #
#                                                                         #
#  schema.sql                       rlm_sql - FreeRADIUS SQL Module       #
#                                                                         #
#     Database schema for MySQL rlm_sql module                            #
#                                                                         #
#     To load:                                                            #
#         mysql -uroot -prootpass radius < schema.sql                     #
#                                                                         #
#                                   Mike Machado <mike@innercite.com>     #
###########################################################################
#
# Table structure for table 'radacct'
#

CREATE TABLE radacct (
  radacctid bigint(21) NOT NULL auto_increment,
  acctsessionid varchar(64) NOT NULL default '',
  acctuniqueid varchar(32) NOT NULL default '',
  username varchar(64) NOT NULL default '',
  groupname varchar(64) NOT NULL default '',
  realm varchar(64) default '',
  nasipaddress varchar(15) NOT NULL default '',
  nasportid varchar(50) default NULL,
  nasporttype varchar(32) default NULL,
  acctstarttime datetime NULL default NULL,
  acctupdatetime datetime NULL default NULL,
  acctstoptime datetime NULL default NULL,
  acctinterval int(12) default NULL,
  acctsessiontime int(12) unsigned default NULL,
  acctauthentic varchar(32) default NULL,
  connectinfo_start varchar(50) default NULL,
  connectinfo_stop varchar(50) default NULL,
  acctinputoctets bigint(20) default NULL,
  acctoutputoctets bigint(20) default NULL,
  calledstationid varchar(50) NOT NULL default '',
  callingstationid varchar(50) NOT NULL default '',
  acctterminatecause varchar(32) NOT NULL default '',
  servicetype varchar(32) default NULL,
  framedprotocol varchar(32) default NULL,
  framedipaddress varchar(15) NOT NULL default '',
  PRIMARY KEY (radacctid),
  UNIQUE KEY acctuniqueid (acctuniqueid),
  KEY username (username),
  KEY framedipaddress (framedipaddress),
  KEY acctsessionid (acctsessionid),
  KEY acctsessiontime (acctsessiontime),
  KEY acctstarttime (acctstarttime),
  KEY acctinterval (acctinterval),
  KEY acctstoptime (acctstoptime),
  KEY nasipaddress (nasipaddress)
) ENGINE = INNODB;

#
# Table structure for table 'radcheck'
#

CREATE TABLE radcheck (
  id int(11) unsigned NOT NULL auto_increment,
  username varchar(64) NOT NULL default '',
  attribute varchar(64)  NOT NULL default '',
  op char(2) NOT NULL DEFAULT '==',
  value varchar(253) NOT NULL default '',
  PRIMARY KEY  (id),
  KEY username (username(32))
);

#
# Table structure for table 'radgroupcheck'
#

CREATE TABLE radgroupcheck (
  id int(11) unsigned NOT NULL auto_increment,
  groupname varchar(64) NOT NULL default '',
  attribute varchar(64)  NOT NULL default '',
  op char(2) NOT NULL DEFAULT '==',
  value varchar(253)  NOT NULL default '',
  PRIMARY KEY  (id),
  KEY groupname (groupname(32))
);

#
# Table structure for table 'radgroupreply'
#

CREATE TABLE radgroupreply (
  id int(11) unsigned NOT NULL auto_increment,
  groupname varchar(64) NOT NULL default '',
  attribute varchar(64)  NOT NULL default '',
  op char(2) NOT NULL DEFAULT '=',
  value varchar(253)  NOT NULL default '',
  PRIMARY KEY  (id),
  KEY groupname (groupname(32))
);

#
# Table structure for table 'radreply'
#

CREATE TABLE radreply (
  id int(11) unsigned NOT NULL auto_increment,
  username varchar(64) NOT NULL default '',
  attribute varchar(64) NOT NULL default '',
  op char(2) NOT NULL DEFAULT '=',
  value varchar(253) NOT NULL default '',
  PRIMARY KEY  (id),
  KEY username (username(32))
);


#
# Table structure for table 'radusergroup'
#

CREATE TABLE radusergroup (
  username varchar(64) NOT NULL default '',
  groupname varchar(64) NOT NULL default '',
  priority int(11) NOT NULL default '1',
  KEY username (username(32))
);

#
# Table structure for table 'radpostauth'
#
CREATE TABLE radpostauth (
  id int(11) NOT NULL auto_increment,
  username varchar(64) NOT NULL default '',
  pass varchar(64) NOT NULL default '',
  reply varchar(32) NOT NULL default '',
  authdate timestamp NOT NULL,
  PRIMARY KEY  (id)
) ENGINE = INNODB;

#
# Table structure for table 'nas'
#
CREATE TABLE nas (
  id int(10) NOT NULL auto_increment,
  nasname varchar(128) NOT NULL,
  shortname varchar(32),
  type varchar(30) DEFAULT 'other',
  ports int(5),
  secret varchar(60) DEFAULT 'secret' NOT NULL,
  server varchar(64),
  community varchar(50),
  description varchar(200) DEFAULT 'RADIUS Client',
  PRIMARY KEY (id),
  KEY nasname (nasname)
);
```
### Criar usuário local para comunicação do Banco de Dados
Obs.: Iremos habilitar acesso local no arquivo /usr/local/etc/raddb/mods-available/sql posteriormente.

```sql
CREATE USER `radius`@`localhost`;
FLUSH PRIVILEGES;
GRANT ALTER,ALTER ROUTINE,CREATE,CREATE ROUTINE,CREATE TEMPORARY TABLES,CREATE VIEW,DELETE,DROP,EVENT,EXECUTE,GRANT OPTION,INDEX,INSERT,LOCK TABLES,REFERENCES,SELECT,SHOW VIEW,TRIGGER,UPDATE ON `radius`.* TO `radius`@`localhost` WITH GRANT OPTION;
FLUSH PRIVILEGES;
SHOW GRANTS FOR `radius`@`localhost`;
SET PASSWORD FOR `radius`@`localhost`=PASSWORD('password');
FLUSH PRIVILEGES;
```
### Restart o serviço
```bash
 /usr/local/etc/rc.d/mysql-server restart 
```
## Configurar arquivos raiusd.conf e sql (mods-available)
* Neste exemplo iremos utilizar o editor VI

### Descomentar as seguintes linhas
* Obs.:
```bash
vi /usr/local/etc/raddb/radiusd.conf
```
    auth = no para auth = yes

    auth_badpass = yes 
    auth_goodpass = no

* Obs.:
```bash
vi /usr/local/etc/raddb/mods-available/sql
```
    dialect = "sqllite"
para
    dialect = "mysql"

### Alterar 
   driver = "rlm_sql_null"
para:
   driver = "rlm_sql_mysql"

### Comentar as seguintes linhas: (Obs: Para freeradius versão 3.19)
```sql
    tls {
         ca_file = "/etc/ssl/certs/my_ca.crt"
		 ca_path = "/etc/ssl/certs/"
         certificate_file = "/etc/ssl/certs/private/client.crt"
         private_key_file = "/etc/ssl/certs/private/client.key"
         cipher = "DHE-RSA-AES256-SHA:AES128-SHA"

         tls_required = yes
		 tls_check_cert = no
         tls_check_cert_cn = no
    }
```
### Descomentar as linhas:
```sql
        server = "localhost"
        port = 3306
        login = "radius"
        password = "password" <- # Alterar a senha

        read_clients = yes
```