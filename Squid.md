### Instalação
Instale o Squid com o comando:
```bash
apt install squid
```

### Criar Pastas
Crie as pastas necessárias:
```bash
mkdir -p /var/spool/squid
chown www-data:www-data /var/spool/squid
cd /etc/squid
mkdir sitesproibidos
chmod 777 /var/spool/squid
```

### Configuração
1. **Backup do arquivo de configuração:**
   ```bash
   cp /etc/squid/squid.conf /etc/squid/squid.conf.backup
   ```

2. **Zere o arquivo de configuração:**
   ```bash
   echo 0 > /etc/squid/squid.conf
   ```

3. **Edite o arquivo de configuração:**
   ```bash
   nano /etc/squid/squid.conf
   ```

4. **Adicione as seguintes configurações:**

```plaintext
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
```

5. **Ative o roteamento IPv4:**
   ```bash
   echo 1 > /proc/sys/net/ipv4/ip_forward
   ```

6. **Substituição de IP:**
   ```bash
   iptables -t nat -A POSTROUTING -o emp0s3 -s 192.168.1.0/24 -j MASQUERADE
   ```

7. **Redirecionar conexões TCP:**
   ```bash
   iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3128
   ```

8. **Reinicie o Squid:**
   ```bash
   /etc/init.d/squid restart
   ```