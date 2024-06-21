### Instalação
Intale o Bind9 `apt install bind9 bind9utils bind9-doc`

### Configuração
Acesse a pasta do serviço `cd /etc/bind` e crie um arquivo de configuração `nano named.conf.local`

Troque pelo seu nome e IP, atenção que o IP se encontra invertido
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ff77ee35-e3d4-49c4-bd7b-19f4b4840d4f)

Agora vamos definir o DNS `nano named.conf.options`, descomente as linhas e mude para 1.1.1.1 como na imagem
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/69a7681a-eee1-4906-9536-cd8610003eb3)

Crie `cp db.local db.thilaq.com` e configure `nano db.thilaq.com`
siga a imagem abaixo
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9e436b5c-8d01-4a39-9006-cdc28d8232f1)

Configure o seguinte arquivo `cp db.0 db.1.168.192.in-addr.arpa`
`nano db.1.168.192.in-addr.arpa`
siga a imagem abaixo
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ba19b90d-d556-483b-97d9-35e34db2644c)

e agora configuraremos este arquivo `nano /etc/resolv.conf`
siga a imagem
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/a82190f4-6181-4f97-8d2b-1d48da0e3bef)

vamos atualizar os arquivos host
`nano /etc/hosts`
siga a imagem abaixo
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9a199288-d4e7-447c-92a7-786cb38220c0)

e reiniciaremos `systemctl restart bind9`
