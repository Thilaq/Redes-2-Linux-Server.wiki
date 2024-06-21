## Apache2

- Use o comando `apt install apache2 apache2-doc` para a instalação do Apache
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/bfb22613-a4f6-4ef9-a9d2-1ec528337a3d)

- Para testar use o comando `service apache2 status` se aparecer uma tela como esta, estará funcionando
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9be0cbc4-ce31-4eaf-8fe8-f15fc62ff3a0)

- Coloque o Ip da máquina no seu navegador, verá esta página se estiver funcionando
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/63e3b3bd-91b2-4ff4-a7db-14248c97f2ff)

### Configuração
Faremos um backup do Apache com este  comando `sudo cp -r /etc/apache2 /etc/apache2-bkp`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/4502453d-1cf9-4d13-bf01-0c3359a9de5a)

Vamos alterar o arquivo de configuração charset para UTF-8
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/fce636b9-35fb-4be1-a42c-95e7aef26c60)

Deixe como na imagem e pressione `Ctrl+x > y > Enter` para salvar
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/30a7e24e-4222-4f63-8604-ae52ed3f2bd1)

### Criação de Virtual Host
vá para o diretório /etc/apache2/, use o comando ```cd sites-available/000-default.conf sites-available/thiago.conf``` para criar um novo comando

![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f905134c-4e9c-4769-9a22-1af4ce46b8a5)


DNS

- Use o comando `sudo apt-get install bind9 bind9utils bind9utils` para instalar o protocolo bind9

FTP

- Use o comando `sudo apt-get install proftpd` para instalar
    
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/009ed3e2-d06d-4f3a-bf5d-7699ad3d9536)

SAMBA
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/d9628e15-f43b-47d9-af3e-a4faa5f7480e)

DHCP
- use este comando para instalar `sudo apt-get install isc-dhcp-server`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/d89513f0-fda1-4116-bbf7-d187fa21800f)

SQUID
- use este comando para instalar `sudo apt install squid`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/0d4360e5-ad44-4e07-875d-6196ec1f49b2)

IPSec
- use este comando para instalar `sudo apt-get install strongswan`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f2760ba5-dd8e-42c0-8c09-863a63b89129)
