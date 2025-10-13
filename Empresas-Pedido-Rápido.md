- [**Configurar Pedido Rápido**](#configurar-pedido-rápido)
- [**Pedido Rápido**](#pedido-rápido)
  * [**Pedido Rápido em Serviço de Viagem**](#pedido-rápido-em-serviço-de-viagem)
  * [**Pedido Rápido em Serviço de Entrega**](#pedido-rápido-em-serviço-de-entrega)

# **Configurar Pedido Rápido**

No perfil de Administrador é possível configurar o "Pedido Rápido".

![image](https://user-images.githubusercontent.com/73498763/207713750-adb9d24a-c09a-4c61-a074-124a4d3e67fd.png)

1- **ID**: Número Identificador gerado automaticamente.

2- **Data/Hora Cadastro**: Exibe a Data e hora da realização do cadastro automaticamente.

3- **Descrição (Obrigatório)**: É a descrição do "Pedido Rápido" que irá aparecer para a Empresa na hora de solicitar. Recomendamos que utilize nome de Bairro, Zonas, Região etc.

4- **Empresa (Obrigatório)**: É a Empresa que você vai vincular esta configuração de "Pedido Rápido".

5- **Serviço Região**: Define qual serviço (Viagem ou Entrega) (Conveniado) será utilizado na configuração.

 - **ATENÇÃO 1**: Apenas "Serviços Conveniados" e Vinculados a esta Empresa poderão ser utilizados.
 - **ATENÇÃO 2**: Para Serviços de Viagem, no menu "Serviços > Serviços por Região" é preciso ter a opção "Valor Combinado" marcado.
 - **ATENÇÃO 3**: Para Serviços de Entrega, no menu "Cadastrar > Veículos > Agrupamentos" as opções "Medida", "Peso", "Produto", "Documento Fiscal" e "Produto Único" precisam estar desmarcados.

6- **Tipo Pagamento**: Define qual o Tipo de Pagamento disponível para utilização, se não selecionar nenhum, todos os Tipos de Pagamento disponíveis em "Serviço por Região" do "Serviço" específico, estarão disponíveis para a Empresa solicitar.

7- **Valor**: Define o Valor Fixo que será cobrado para as solicitações.

8- **Gravar**: Para incluir um novo registro, basta popular cada um dos campos, e Gravar.


# **Pedido Rápido**

O "Pedido Rápido" é uma função destinada exclusivamente para a utilização de um perfil de "Empresa", para realizar solicitações de forma mais rápida e dinâmica.

No painel do perfil da empresa é possível notar duas novas opções em "Viagens" e "Entregas" conforme destacado na imagem abaixo.

A empresa ao entrar no menu de Pedido Rápido terá que indicar 3 campos, não há necessidade de um "Endereço de Origem" ou "Endereço de Destino".
 - **OBS 1**: O "Endereço de Origem" é o utilizado o Endereço no cadastro da empresa.
 - **OBS 2**: O "Endereço de Destino" seria o informado na "Descrição" do menu "Configurar Pedido Rápido" no cadastro da empresa.

![image](https://user-images.githubusercontent.com/73498763/207959083-76a5b15b-fde0-410f-8c8f-bd7d9e5ef480.png)


## **Pedido Rápido em Serviço de Viagem**

![image](https://user-images.githubusercontent.com/73498763/208112854-8b341520-04a5-4c88-b9bb-aaf0e7014acc.png)

**Bairro Destino (2)**: Apresenta todos os Pedidos Rápidos que foram configurados em "Configurar Pedido Rápido"

**Serviço Itens (3)**: Apresenta o Serviço Região configurado em "Configurar Pedido Rápido".
 - Caso não tenha sido selecionado nenhum "Serviço Região" em "Configurar Pedido Rápido" será apresentado todos os Serviços Por Região (Viagem) que atendam os requisitos. (ATENÇÃO 2)

**Forma de Pagamento (4)**: Apresenta o Tipo de Pagamento que foi configurado em "Configurar Pedido Rápido".
 - Caso não tenha sido selecionado nenhum "Tipo Pagamento" em "Configurar Pedido Rápido" será apresentado todos os Tipos de Pagamento configurados dentro do menu "Serviços > Serviços por Região".

**Criar Solicitação (5)**: Realiza a criação da solicitação, a mesma será enviada para um prestador disponível e poderá ser verificado no painel das solicitação.

Após o pedido ser criado, nesta tela apresenta a seguinte informação em "Pedidos Rápidos em Andamento".

![image](https://user-images.githubusercontent.com/73498763/208113206-1cfc96a1-6d73-4ebf-aeb0-b25a95e9b79f.png)

Será enviado a solicitação para o prestador que estiver no Raio de Atendimento configurado no "Serviço por Região". Assim ele poderá aceitar ou não a solicitação, e será apresentada para ele conforme abaixo.

![image](https://user-images.githubusercontent.com/73498763/208113416-252e8e6d-4d3d-4a19-a928-43a50977065d.png)

 - 1 - É o Endereço cadastrado na Empresa. (Endereço de Origem).
 - 2 - É a Observação do Endereço, mostra o que foi configurado em "Descrição". (Teoricamente o Bairro de Destino).

Após aceitar a solicitação, o prestador será apresentado a rota até o Endereço de Origem (Empresa).

![image](https://user-images.githubusercontent.com/73498763/208114942-d28b88ae-f026-4b06-b927-c57cf27937e8.png)

Ao chegar no local e iniciar a solicitação não será apresentado rota ao prestador, mas o mesmo pode verificar a informação conforme configurado na "Descrição" em "Configurar Pedido Rápido" clicando no "i" acima da solicitação, ou em contato com a Empresa que definiu o local para "Pedido Rápido".

![image](https://user-images.githubusercontent.com/73498763/208115846-507d2cc3-53d0-41ec-9d9a-0c828fd29256.png)

![image](https://user-images.githubusercontent.com/73498763/208116662-32014407-8bec-4798-9cbe-a004636b5a12.png)


## **Pedido Rápido em Serviço de Entrega**

![image](https://user-images.githubusercontent.com/73498763/207963596-6af33945-cc57-429d-98ab-3d421372c9b3.png)

**Bairro Destino (2)**: Apresenta todos os Pedidos Rápidos que foram configurados em "Configurar Pedido Rápido"

**Serviço Itens (3)**: Apresenta o Serviço Região configurado em "Configurar Pedido Rápido".
 - Caso não tenha sido selecionado nenhum "Serviço Região" em "Configurar Pedido Rápido" será apresentado todos os Serviços Por Região (Entrega) que atendam os requisitos. (ATENÇÃO 3)

**Forma de Pagamento (4)**: Apresenta o Tipo de Pagamento que foi configurado em "Configurar Pedido Rápido".
 - Caso não tenha sido selecionado nenhum "Tipo Pagamento" em "Configurar Pedido Rápido" será apresentado todos os Tipos de Pagamento configurados dentro do menu "Serviços > Serviços por Região".

**Criar Solicitação (5)**: Realiza a criação da solicitação, a mesma será enviada para um prestador disponível e poderá ser verificado no painel das solicitação.

Após o pedido ser criado, nesta tela apresenta a seguinte informação em "Pedidos Rápidos em Andamento".

![image](https://user-images.githubusercontent.com/73498763/207968300-6e14a72f-959b-4cbe-bb13-6cceb2a281e9.png)

Será enviado a solicitação para o prestador que estiver no Raio de Atendimento configurado no "Serviço por Região". Assim ele poderá aceitar ou não a solicitação, e será apresentada para ele conforme abaixo.

![image](https://user-images.githubusercontent.com/73498763/208100434-a2aa8748-bb44-41ae-a4a5-bc55677fbba5.png)

 - 1 - É o Endereço cadastrado na Empresa. (Endereço de Origem).
 - 2 - É a Observação do Endereço, mostra o que foi configurado em "Descrição". (Teoricamente o Bairro de Destino).

Após aceitar ficará disponível para visualizar a solicitação em "Coleta". 
 - **ATENÇÃO***: Na Coleta, a rota que irá apresentar vai ser a configurada na Empresa.

Ao realizar a "Coleta" a solicitação será encaminhada para "Entrega".

Ao realizar a "Entrega" a solicitação será finalizada e o status da mesma mudara para "Finalizada".
 - ***ATENÇÃO***: Na Entrega, não será apresentado rota no mapa.

![image](https://user-images.githubusercontent.com/73498763/208104898-18b1f07c-49a3-4085-8e5e-a5b4c9c3971b.png)

