# Instância minishift com Nginx

Será apresentado um passo a passo do procedimento de criar uma instância de minishift e realizar o deploy de uma simples aplicação em Nginx retornando um JSON estático.

_*Esse procedimento foi realizado em um computador rodando Windows 10._


1 - Primeiramente instale o Virtualbox com a versão 5.1.12 ou superior (utilizei a versão 6.1).

2 - Faça o download do minishift neste [link](https://github.com/minishift/minishift/releases/download/v1.34.2/minishift-1.34.2-windows-amd64.zip). No momento a versão mais atual é a 1.34.2.

3 - Descompacte na raiz do disco C:

4 - Abra o prompt de comando ou PowerShell e navegue até o diretório que descompactou o minishift.

5 - Execute o abaixo para iniciar o minishift com suporte ao Virtualbox:
```sh
.\minishift.exe start --vm-driver virtualbox
```
_Irá criar uma máquina virtual com 4GB, 2CPUs e 20GB em disco, então tenha pelo menos este recurso sobrando._
![](https://github.com/dbulsing/nginx/blob/master/images/vm.PNG)

**Caso apresentar erro ao criar o cluster, execute o seguinte procedimento no prompt de comando.**

```sh
.\minishift.exe stop
.\minishift.exe addons disable anyuid
.\minishift.exe config set openshift-version v3.10.0
.\minishift.exe start --vm-driver virtualbox
```

6 - Acesse o endereço do servidor fornecido no final da execução do processo.
Ex: https://192.168.99.100:8443

7 - Utilize as credenciais abaixo para acessar o servidor:
```sh
Usuário: developer
Senha: Qualquer valor
ou
Usuário: system
Senha: admin
```

8 - Vá em catálogo e crie um projeto de Nginx HTTP Server.

9 - Coloque um nome da aplicação e adicione o link do Github: https://github.com/dbulsing/nginx.git.

10 - Será realizado o build no servidor e a aplicação estará no ar.
