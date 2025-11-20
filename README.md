# Desafio de Projeto

## Gerenciamento de instancias EC2 AWS

### Buscando o Id de uma VPC defaut na região

Nesse comando eu busco uma vpc default e salvo o valor em uma variavel no shell.

![Buscar VPC](images/buscar-vpc.png)

#### O que é uma VPC?
> VPC (Virtual Private Cloud) é basicamente uma rede privada dentro da AWS onde você coloca suas instâncias EC2, bancos de dados, etc.

### Buscando uma subnet

Buscando uma subnet e salvando em uma variavel no shell.

![Buscar Subnet](images/buscar-subnet.png)

#### O que é uma Subnet?
> Subnet é uma sub-rede dentro da VPC, tipo um pedaço da sua rede maior.

### Security group

Nessa sequencia de comandos, eu defini valores para nomear o arquivo de key pair e também já dar o nome para o SG.

Depois foi criado o arquivo de key pair, alterado as permissões para apenas leitura.

> O Arquivo de key pair será nescessário para após criada a instancia, você conseguir se conectar via ssh com a VM.

Depois foi criado o SG, já passando como parâmetros os dados que foram salvos anteriormente, e salvando o ID em uma variavel.

No ultimo comando foi aberta a porta 22 para conexão ssh.

> A porta 22 é a porta padrão, o recomendado é que use uma porta diferente, assim dificulta ataques de hackers no ssh. Aqui usei a porta padrão apenas para demonstração, essa maquina será excluida.

![Criação e configuração do SG](images/sg.png)

### Buscando a imagem do sistema operacional

Nesse comando foi buscado o ID da imagem, no caso a última versão o amazon linux, e salvando em uma variavel.

![Buscando a AMI](images/ami.png)

### Rodando a instancia

Aqui nessa sequencia de comando, primeiro colocamos a instancia para rodar na aws.

No site já podemos ver a instancia criada.

![Aws tela](images/aws.png)

Depois pegamos o ID da instancia e usamos um comando `awk` para pegar apenas a parte que nos interessa do retorno e salvar em uma variavel.

![Rodando a instancia](images/instancias.png)

### Conectando a instancia

Aqui pegamos o ip publico da instancia ec2 e fizemos a conexão ssh com o servidor.

![Conectando](images/ssh.png)