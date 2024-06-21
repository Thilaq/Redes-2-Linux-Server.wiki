Aqui está o texto reescrito em Markdown para melhor organização e clareza:


## Instalação

Para instalar o Samba e os pacotes comuns:

```bash
apt-get install samba samba-common
```

## Pastas Compartilhadas

Para criar as pastas compartilhadas:

```bash
mkdir /home/samba             # Criar pasta 'public'
mkdir -p /var/samba/ifma      # Criar pasta 'ifma' em /var/samba
chmod 777 /home/samba         # Definir permissões para /home/samba
chmod -R 755 /var/samba       # Definir permissões para /var/samba
```

## Configuração

Realize um backup do arquivo de configuração original:

```bash
cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
```

Configure o arquivo smb.conf utilizando um editor de texto, por exemplo, o Nano:

```bash
nano /etc/samba/smb.conf
```

Para referência, utilize as imagens disponíveis nos seguintes links:
- ![Captura de tela 2024-06-21 143315](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/f754a7a6-56e0-4255-8043-3a326213530a)
- ![Captura de tela 2024-06-21 143323](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/1ae5a3a0-e3c2-4a2c-82cf-3ca009a8360c)

## Teste

Após configurar, reinicie o serviço Samba:

```bash
/etc/init.d/smbd restart
```

Verifique o status para garantir que o serviço esteja em execução:

```bash
/etc/init.d/smbd status
```

Para testar o compartilhamento, no Windows pressione `Windows + R` e digite `\\seuip`. Se aparecer a tela a seguir, o compartilhamento está funcionando:

![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/4e51645a-59eb-4680-8b42-c33f5767d980)
