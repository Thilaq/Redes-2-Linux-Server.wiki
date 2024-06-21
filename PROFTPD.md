### Instalação
Instale o ProFTPD e a documentação utilizando o comando `apt install proftpd proftpd-doc`.

### Configuração

Aqui estão algumas configurações importantes para ajustar no servidor:

1. **Nome do servidor:**
   - Configure o nome do servidor em `ServerName`.

2. **"Descomentar" a linha que contém `Default Root ~`:**
   - Certifique-se de remover o comentário (`#`) na linha que contém `Default Root ~` para definir o diretório raiz padrão.

3. **Limitar números de usuários simultâneos:**
   - Em `MaxInstances`, o número padrão é definido como 30. Recomenda-se alterar para 5 para melhorar o desempenho.

4. **Limitar taxa de download:**
   - Adicione a linha `TransferRate RETR 8:10` ao final do arquivo para configurar a limitação de download.

5. **Ocultar links do sistema:**
   - Altere a configuração de "on" para "off" em `ShowSymLinks` para ocultar os links do sistema.

6. **Bloquear acesso via terminal:**
   - Descomente a linha `RequireValidShell off` para impedir o acesso via terminal.

7. **Bloquear acesso via root:**
   - Inclua a linha `RootLogin off` abaixo da configuração anterior para restringir o acesso ao root.

8. **"Descomentar" tag que permite o acesso anônimo:**
   - Procure pela tag `</Anonymous>` no arquivo de configuração e remova o comentário para permitir o acesso anônimo.

9. **Restringir para 2 a quantidade de acessos anônimos simultâneos:**
   - Ajuste a configuração `MaxClients` para limitar o número máximo de acessos anônimos simultâneos para dois.

### Criação do Usuário
Para criar o usuário:

```bash
adduser thiagoff
```

![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/5671a1e9-0d73-4e4c-918e-d67feeaccb89)

### Criar Pasta FTP
Crie uma pasta FTP para o usuário:

```bash
mkdir /home/thiagoff/ftp
chmod 770 /home/thiagoff/ftp
```

Configure o acesso do usuário `thiagoff` à pasta FTP.

Edite o arquivo `/etc/passwd` conforme mostrado na imagem:

![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/1a7edbfc-713a-41f9-a018-d52195cab6b2)

### Teste
Adicione um arquivo de teste na pasta FTP:

```bash
touch /home/albertoff/ftp/teste.txt
```

Reinicie o serviço do ProFTPD:

```bash
/etc/init.d/proftpd restart
```

Verifique o status do serviço do ProFTPD:

```bash
/etc/init.d/proftpd status
```

Acesse a partir do seu explorador de arquivos utilizando o IP do servidor:

![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ae318a78-1a2e-4e66-815a-52002f451c43)

Estas etapas devem ajudar a configurar e testar o servidor FTP utilizando ProFTPD de acordo com suas necessidades. Certifique-se de ajustar as configurações conforme a sua infraestrutura e requisitos específicos.