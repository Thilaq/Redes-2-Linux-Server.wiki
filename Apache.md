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

Preencha com ServerName, ServerAdmin e DocumentRoot, e salve da mesma forma que já fizemos anteriormente:
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f905134c-4e9c-4769-9a22-1af4ce46b8a5)
vamos criar a pasta `cd /var/www/mkdir thilaq`

vamos habilitar nosso virtual host `a2ensite thilaq.conf`, `a2dissite 000-default.conf`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f54ccd0c-7779-4f71-9b2a-f474c2c8049e)

dentro da nossa pasta iremos criar nosso site
`touch index.html
nano index.html`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/35a0ecd4-bae0-4730-980e-3320f8a888a9)

dê reload ` systemctl restart apache2`
insira o IP no seu navegador
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/e089aa4e-1a3e-433b-855b-fb8a9aad5d46)

