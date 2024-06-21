### Instalação
Comece instalando `sudo apt-get install isc-dhcp-server`

### Configuração
Comece com `sudo nano /etc/default/isc-dhcp-server`
descomente essa linha
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/a08f2adc-a787-4fd7-9f47-5eb669ce886c)

vamos editar este arquivo `sudo nano /etc/dhcp/dhcp.conf`
siga a imagem
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/84d99d80-a64a-4506-88de-7c36bc4ddbca)
reinicie `sudo /etc/init.d/isc-dhcp-server restart`
verifique os status `systemctl status isc-dhcp-server`