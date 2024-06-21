### Instalação
Para começar, instale o servidor DHCP com o comando:
```bash
sudo apt-get install isc-dhcp-server
```

### Configuração
1. **Edite o arquivo de configuração do servidor DHCP:**
   ```bash
   sudo nano /etc/default/isc-dhcp-server
   ```
   - Descomente a linha conforme mostrado na imagem abaixo:
   ![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/a08f2adc-a787-4fd7-9f47-5eb669ce886c)

2. **Edite o arquivo principal de configuração DHCP:**
   ```bash
   sudo nano /etc/dhcp/dhcp.conf
   ```
   - Siga as instruções mostradas na imagem abaixo:
   ![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/84d99d80-a64a-4506-88de-7c36bc4ddbca)

3. **Reinicie o servidor DHCP:**
   ```bash
   sudo /etc/init.d/isc-dhcp-server restart
   ```

4. **Verifique o status do servidor DHCP:**
   ```bash
   systemctl status isc-dhcp-server
   ```