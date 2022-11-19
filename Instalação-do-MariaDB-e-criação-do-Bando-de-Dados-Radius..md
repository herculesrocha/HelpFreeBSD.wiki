><h1>Em construção - Ainda em Portugês</h1>
# Sumário
 </summary>
     

 <ul class="list-style-none mx-4 px-1">
</li>
      <li class="my-2" style="padding-left: 24px;">
        <a class="Link--primary" data-analytics-event="{&quot;category&quot;:&quot;Wiki&quot;,&quot;action&quot;:&quot;toc_click&quot;,&quot;label&quot;:null}" href="[/herculesrocha/HelpFreeBSD/wiki/Instala%C3%A7%C3%A3o-do-MariaDB-e-cria%C3%A7%C3%A3o-do-Bando-de-Dados-Radius.#logar-no-mysql](view-source:https://github.com/herculesrocha/HelpFreeBSD/wiki/Instala%C3%A7%C3%A3o-do-MariaDB-e-cria%C3%A7%C3%A3o-do-Bando-de-Dados-Radius.#logar-no-mysql)">Objetivo do Documento</a>
      </li>
</ul>
1. [Comando para instalação via Ports:](### Comando para instalação via Ports:)

A instalação do Serviço irá ser realizada através do Ports, pois precisamos pensar nos ajustes e configurações específicas que realizaremos.

***

Utilizando o MariaDB versão 10.3.x (MySQL)

### Comando para instalação via Ports:
cd /usr/ports/databases/mariadb103-server/ && make BATCH=yes DISABLE_VULNERABILITIES=yes ALLOW_UNSUPPORTED_SYSTEM=yes FORCE_PKG_REGISTER=yes install clean

### Verifica status do MySQL:
/usr/local/etc/rc.d/mysql-server status

### Start o serviço
/usr/local/etc/rc.d/mysql-server restart

## Criar Banco de Dados Radius
### Logar no Mysql
mysql -p

### Mudar senha local do acesso ao Mysql
SET PASSWORD FOR `root`@`localhost`=PASSWORD('password');

### Criar usuário local para comunicação do Banco de Dados
Obs.: Iremos habilitar acesso local no arquivo /usr/local/etc/raddb/mods-available/sql posteriormente.

CREATE USER `radius`@`localhost`;
FLUSH PRIVILEGES;
GRANT ALTER,ALTER ROUTINE,CREATE,CREATE ROUTINE,CREATE TEMPORARY TABLES,CREATE VIEW,DELETE,DROP,EVENT,EXECUTE,GRANT OPTION,INDEX,INSERT,LOCK TABLES,REFERENCES,SELECT,SHOW VIEW,TRIGGER,UPDATE ON `radius`.* TO `radius`@`localhost` WITH GRANT OPTION;
FLUSH PRIVILEGES;
SHOW GRANTS FOR `radius`@`localhost`;
SET PASSWORD FOR `radius`@`localhost`=PASSWORD('password');
FLUSH PRIVILEGES;
