### instalação 
Comece com este comando `apt install squid`

### Criar Pastas
Comece com `mkdir -p /var/spool/squid`
Configure as permissões `chown www-data:www-data /var/spool/squid`
Palavras e URLs proibidas
`cd /etc/squid
mkdir sitesproibidos`
Permissão de leitura `chmod 777 /var/spool/squid`

### Configuração
Backup `cp /etc/squid/squid.conf /etc/squid/squid.conf.backup`
Zerar arquivo de configuração `echo 0 > /etc/squid/squid.conf`
Acesse o Arquivo `nano /etc/squid/squid.conf`
Configure conforme o texto abaixo:

http_port 3128
error_directory /usr/share/squid/errors/Portuguese
cache_mem 1024 MB
cache_dir ufs /var/spool/squid 10000 16 256
maximum_object_size_in_memory 64 KB
maximum_object_size 512 MB
cache_swap_low 70
cache_swap_high 92
access_log daemon /var/log/squid/access.log squid
cache_log /var/log/squid/cache.log
acl localnet src 192.168.1.0/24
acl Safe_ports port 80
acl Safe_ports port 21
acl Safe_ports port 443
acl CONNECT method CONNECT
http_access deny !Safe_ports

Salve, e ative o roteamento IPV4 `echo 1 > /proc/sys/net/ipv4/ip_forward`
Substituição de IP `iptables -t nat -A POSTROUTING -o emp0s3 -s 192.168.1.0/24 -j MASQUERADE`
Redirecionar conexões TCP `iptables -t nat -A PREROUTING -p tcp --dport 80 -jREDIRECT --to-port 3128`
Reinicie `/etc/init.d/squid restart`