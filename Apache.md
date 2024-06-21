## Apache2

### Instalação

- Use o comando `apt install apache2 apache2-doc` para instalar o Apache.
  
  ![Instalação](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/bfb22613-a4f6-4ef9-a9d2-1ec528337a3d)

### Teste da Instalação

- Para testar a instalação, use o comando `service apache2 status`. Se aparecer uma tela como esta, o Apache estará funcionando corretamente.
  
  ![Status do Apache](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9be0cbc4-ce31-4eaf-8fe8-f15fc62ff3a0)

- Coloque o IP da máquina no seu navegador. Se o Apache estiver funcionando, você verá esta página.
  
  ![Página de Teste](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/63e3b3bd-91b2-4ff4-a7db-14248c97f2ff)

### Configuração

1. Faça um backup do Apache com o comando:
   ```bash
   sudo cp -r /etc/apache2 /etc/apache2-bkp

   ![Backup](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/4502453d-1cf9-4d13-bf01-0c3359a9de5a)

2. Alterar o arquivo de configuração charset para UTF-8.
   ![Configuração UTF-8](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/fce636b9-35fb-4be1-a42c-95e7aef26c60)

3. Deixe como na imagem e pressione `Ctrl+x > y > Enter` para salvar.
   ![Salvar Configuração](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/30a7e24e-4222-4f63-8604-ae52ed3f2bd1)

### Criação de Virtual Host

1. Vá para o diretório `/etc/apache2/` e use o comando para criar um novo arquivo de configuração:
   ```bash
   cd /etc/apache2/sites-available/
   sudo nano thiago.conf
   ```
2. Preencha com `ServerName`, `ServerAdmin` e `DocumentRoot`, e salve da mesma forma que já fizemos anteriormente:
   ![Configuração Virtual Host](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f905134c-4e9c-4769-9a22-1af4ce46b8a5)

3. Crie a pasta para o seu site:
   ```bash
   sudo mkdir /var/www/thilaq
   ```

4. Habilite o novo virtual host e desabilite o padrão:
   ```bash
   sudo a2ensite thiago.conf
   sudo a2dissite 000-default.conf
   ```
   ![Habilitar Virtual Host](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f54ccd0c-7779-4f71-9b2a-f474c2c8049e)

5. Dentro da nova pasta, crie o arquivo do seu site:
   ```bash
   cd /var/www/thilaq
   sudo touch index.html
   sudo nano index.html
   ```
   ![Criar Site](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/35a0ecd4-bae0-4730-980e-3320f8a888a9)

### Finalização

- Dê reload no serviço do Apache:
  ```bash
  sudo systemctl restart apache2
  ```

- Insira o IP no seu navegador para ver seu site.
  ![Site no Navegador](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/e089aa4e-1a3e-433b-855b-fb8a9aad5d46)
```