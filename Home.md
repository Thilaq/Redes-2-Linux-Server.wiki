# Instituto Federal de Educação, Ciência e Tecnologia do Maranhão

**Aluno:** Thiago Lima de Aquino  
**Turma:** BCC-VII  
**Professor:** Paulo Henrique S. Barbosa


-Não consegui realizar a instalação e configurar nenhum dos programas ou serviços no Linux Server, procurei em todo site e pedi ajuda aos meus colegas mas não me permitia instalar, não sei como consertar isso então o trabalho se encontra incompleto, tentei o que pude pra consertar isso até o dia de entrega, mas o touchpad do meu notebook parou de funcionar hoje e eu não consegui continuar tentando consertar esse problema, Espero que entenda.-

Consegui descobrir a razão do problema caso esteja lendo isso professor é pq ainda estou editando a wiki

- Baixe a ISO[aqui](https://ubuntu.com/download/server)
- Baixe a Máquina Virtual [aqui](https://www.virtualbox.org/)
- Siga este tutorial para configurar a máquina virtual [aqui](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox/)


- Configure, clique em Configurações > Redes, clique em 'Conectado a' e mude para 'Placa em Modo Bridge' > Avançado, clique em 'Modo Promíscuo' e escolha 'Permitir Tudo'. 
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/6d30e15c-a763-4453-809b-33bc3903dcf4)

- Escolha a linguagem de preferência e avance nas telas 
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/d1587f62-780e-4b7a-a952-e24c1a1875bb)

- Ao chegar nessa tela preencha com o que é pedido, e continue avançando pelas telas. 
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/39e96b33-4ffd-4746-b545-61c4bd753188)
- Espere e clique em Reboot now
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/e7ffc70c-14aa-447d-8660-b0787c081872)
- Ao chegar nessa tela realize o Login 
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/01dbbb63-32c9-4359-a05e-34b9bb57a79a)
- Insira o seguinte comando `sudo apt-get upgrade` e em seguida este `apt install inetutils-ping net-tools iptables iptraf-ng man-db zip`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/29d58936-f62f-481c-8a33-e7933d90e89a)

-  Use este comando `sudo nano /etc/ssh/sshd_config` para entra na pasta SSH
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/1a45ede7-27d2-4742-8f53-548a3f06f374)

- Mude o número da Porta para 222, pressione CTRL + O - Enter - CTRL + X e reinicie com este comando `/etc/init.d/ssh restart` 
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/2a908d79-ad06-48b5-943f-22a5a6d23612)

No terminal do Windows
`ssh usuario@ip_maquina_virtual -p numero_porta`
![image](https://github.com/Thilaq/Redes-2-Linux-Server/assets/84451644/8c73c280-bf71-498d-92b1-bda0af33c4f2)
