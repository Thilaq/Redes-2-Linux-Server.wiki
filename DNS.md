## Instalação e Configuração do Bind9

### Instalação

- Instale o Bind9 com o comando:
  ```bash
  apt install bind9 bind9utils bind9-doc
  ```

### Configuração

1. Acesse a pasta do serviço:
   ```bash
   cd /etc/bind
   ```

2. Crie um arquivo de configuração:
   ```bash
   nano named.conf.local
   ```
   - Troque pelo seu nome e IP, lembrando que o IP se encontra invertido.
   
   ![Configuração Local](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ff77ee35-e3d4-49c4-bd7b-19f4b4840d4f)

3. Defina o DNS:
   ```bash
   nano named.conf.options
   ```
   - Descomente as linhas e mude para `1.1.1.1` conforme a imagem.
   
   ![Configuração de DNS](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/69a7681a-eee1-4906-9536-cd8610003eb3)

4. Crie e configure o arquivo `db.thilaq.com`:
   ```bash
   cp db.local db.thilaq.com
   nano db.thilaq.com
   ```
   - Siga a imagem abaixo para a configuração.
   
   ![Configuração db.thilaq.com](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9e436b5c-8d01-4a39-9006-cdc28d8232f1)

5. Configure o arquivo `db.1.168.192.in-addr.arpa`:
   ```bash
   cp db.0 db.1.168.192.in-addr.arpa
   nano db.1.168.192.in-addr.arpa
   ```
   - Siga a imagem abaixo para a configuração.
   
   ![Configuração db.1.168.192.in-addr.arpa](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/ba19b90d-d556-483b-97d9-35e34db2644c)

6. Configure o arquivo `resolv.conf`:
   ```bash
   nano /etc/resolv.conf
   ```
   - Siga a imagem abaixo para a configuração.
   
   ![Configuração resolv.conf](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/a82190f4-6181-4f97-8d2b-1d48da0e3bef)

7. Atualize os arquivos de hosts:
   ```bash
   nano /etc/hosts
   ```
   - Siga a imagem abaixo para a configuração.
   
   ![Configuração /etc/hosts](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/9a199288-d4e7-447c-92a7-786cb38220c0)

8. Reinicie o serviço Bind9:
   ```bash
   systemctl restart bind9
   ```
