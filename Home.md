# Instituto Federal de Educação, Ciência e Tecnologia do Maranhão

**Aluno:** Thiago Lima de Aquino  
**Turma:** BCC-VII  
**Professor:** Paulo Henrique S. Barbosa

---

**Relatório de Atividades:**

Não consegui realizar a instalação e configurar nenhum dos programas ou serviços no Linux Server. Procurei em todo site e pedi ajuda aos meus colegas, mas não consegui instalar. Não sei como consertar isso, então o trabalho se encontra incompleto. Tentei o que pude até o dia de entrega, mas o touchpad do meu notebook parou de funcionar hoje e eu não consegui continuar tentando consertar esse problema. Espero que entenda.

Consegui descobrir a razão do problema. Caso esteja lendo isso, professor, é porque ainda estou editando a wiki.

---

## Passo a Passo para Instalação e Configuração:

1. Baixe a ISO [aqui](https://ubuntu.com/download/server).
2. Baixe a Máquina Virtual [aqui](https://www.virtualbox.org/).
3. Siga este tutorial para configurar a máquina virtual [aqui](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox/).

4. Configure a máquina virtual:
    - Clique em **Configurações** > **Redes**, clique em 'Conectado a' e mude para 'Placa em Modo Bridge' > **Avançado**, clique em 'Modo Promíscuo' e escolha 'Permitir Tudo'.  
      ![Configurações de Rede](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/6d30e15c-a763-4453-809b-33bc3903dcf4)
      
5. Escolha a linguagem de preferência e avance nas telas.  
    ![Escolha da Linguagem](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/d1587f62-780e-4b7a-a952-e24c1a1875bb)

6. Preencha as informações na tela apropriada e continue avançando.  
    ![Preenchimento de Informações](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/39e96b33-4ffd-4746-b545-61c4bd753188)

7. Espere a instalação e clique em **Reboot now**.  
    ![Reboot](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/e7ffc70c-14aa-447d-8660-b0787c081872)

8. Realize o login na tela de login.  
    ![Login](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/01dbbb63-32c9-4359-a05e-34b9bb57a79a)

9. Insira os seguintes comandos:
    - `sudo apt-get upgrade`
    - `apt install inetutils-ping net-tools iptables iptraf-ng man-db zip`  
      ![Comandos](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/29d58936-f62f-481c-8a33-e7933d90e89a)
## OpenSSH
1. Use o comando `sudo nano /etc/ssh/sshd_config` para entrar na pasta SSH.  
    ![Pasta SSH](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/1a45ede7-27d2-4742-8f53-548a3f06f374)
2. Mude o número da porta para 222, pressione `CTRL + O`, `Enter`, `CTRL + X` e reinicie com este comando `/etc/init.d/ssh restart`.  
    ![Configuração da Porta](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/2a908d79-ad06-48b5-943f-22a5a6d23612)
3. No terminal do Windows, use o comando:
    ```
    ssh usuario@ip_maquina_virtual -p numero_porta
    ```
    ![Terminal do Windows](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/8c73c280-bf71-498d-92b1-bda0af33c4f2)
