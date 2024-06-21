### Instalação
Instale com este comando `apt install proftpd proftpd-doc`

### Configuração
Backup `cp  /etc/proftpd/proftpd.conf /etc/proftpd/proftpd.conf.backup`
arquivo de configuração `nano /etc/proftpd/proftpd.conf` 

Aqui está uma versão reformulada para parecer que outra pessoa escreveu:

---

Aqui estão algumas configurações importantes para ajustar no servidor:

1. **Nome do servidor:**
   - Informe o nome do servidor em `ServerName`.

2. **"Descomentar" a linha que contém `Default Root ~`:**


3. **Limitar números de usuários simultâneos:**
   - O número padrão é definido para 30 em `MaxInstances`. Recomenda-se alterar para 5 para otimizar o desempenho.

4. **Limitar taxa de download:**
   - Adicione a seguinte linha `TransferRate RETR 8:10` final do arquivo para configurar a limitação de download.

5. **Ocultar links do sistema:**
   - Altere a configuração de "on" para "off" em `ShowSymLinks` para ocultar os links do sistema.

6. **Bloquear acesso via terminal:**
   - Descomente a linha `RequireValidShell` off para impedir o acesso via terminal.

7. **Bloquear acesso via root:**
   - Inclua a linha `RootLogin` off logo abaixo do passo anterior para restringir o acesso ao root.

8. **"Descomentar" tag que permite o acesso anônimo:**
   - procure pela tag `</Anonymous>` que deve ser descomentada para permitir o acesso anônimo.

9. **Restringir para 2 a quantidade de acessos anônimos simultâneos:**
   - Ajuste a configuração `MaxClients` para limitar o número máximo de acessos anônimos simultâneos para dois.

Criação do Usuário `adduser thiagoff`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/5671a1e9-0d73-4e4c-918e-d67feeaccb89)
Criar pasta ftp `mkdir /home/thiagoff/ftp`
Configurando acesso
`thiagoff:thiagoff /home/thiagoff/ftp`
`chmod 770 /home/thiagoff/ftp`

coloque o comando `nano /etc/passwd` e encontre a linha com o usuário criado e ajuste de acordo com a imagem e salve.
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/1a7edbfc-713a-41f9-a018-d52195cab6b2)

### Teste
Adicionar arquivos na pasta `touch /home/albertoff/ftp/teste.txt`
reiniciar `/etc/init.d/proftpd restart`
verificar `/etc/init.d/proftpd status`

E procurar no seu explorador de arquivos com o IP
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ae318a78-1a2e-4e66-815a-52002f451c43)


