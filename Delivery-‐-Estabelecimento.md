## Cadastro e aprovação do Estabelecimento Delivery  

Ao acessar o menu Cadastros > Delivery > Estabelecimento, você terá acesso a cadastrar os estabelecimentos que utilizarão a plataforma de delivery através do seu aplicativo. 

Para que o estabelecimento seja devidamente cadastrado o primeiro passo é preencher as informações dos campos abaixo conforme indicado na imagem/índice. 

⚠️ Nas configurações do estabelecimento é possível definir funcionalidades para AUTOMAÇÃO conforme wiki [Automação Estabelecimento](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-Automatização-Estabelecimento).
  
<img alt="chrome_0nHcke7s50" src="https://github.com/user-attachments/assets/e2329363-195e-4973-8a2c-81f231b57c3f" />

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Nome**: Informe aqui o Nome do estabelecimento que está sendo cadastrada.

4- **Documento**: Informe o CNPJ referente ao estabelecimento que está sendo cadastrado.

5- **E-mail**: Digite o e-mail do estabelecimento ou contato responsável por ele. O e-mail incluído neste campo será criado o primeiro administrador para o painel do estabelecimento.

6- **Telefone**: Informe o Telefone referente ao estabelecimento.

7- **Valor Mínimo Pedido**: Nesse campo é informado o valor mínimo para que o cliente possa realizar o pedido no estabelecimento.

8- **Tempo Mínimo Pedido**:  Nesse campo é informado o tempo mínimo para que um pedido desse estabelecimento fique pronto para entrega.

9- **Tempo Máximo Pedido**: Nesse campo é informado o tempo máximo para que um pedido desse estabelecimento fique pronto para entrega.

10- **Empresa**: Aqui deve ser selecionada a empresa que o estabelecimento está vinculado. Essa empresa deve ter sido cadastrada anteriormente no menu Cadastros > Delivery > Empresas Delivery.

11- **Tipo Estabelecimento**: Nesse campo é informado o tipo do estabelecimento, restaurante ou mercado.

12- **Filial**: Selecione a Filial correspondente a esse estabelecimento.

13- **Região**: Selecione a Região correspondente a esse estabelecimento.

14- **Valor Limite Negativo Repasse**: Nesse campo será informado o valor limite que o estabelecimento pode ter em sua posse. Após ultrapassar o limite, o estabelecimento não conseguirá receber pedidos nos tipos de pagamento em posse do estabelecimento(dinheiro, pix para o estabelecimento etc).

15- **Permite Retirar Pedido Balcão**: Nessa flag definimos se o estabelecimento aceita retirada ou somente entrega.

16- **Aberto?**: Nessa flag definimos se o estabelecimento já está aberto.

17- **Foto**: Aqui definimos o logotipo do estabelecimento no aplicativo.

18- **Banner**: Aqui definimos o banner do estabelecimento no aplicativo.

19- **Utiliza Alerta para Novo Pedido?**: Nessa flag definimos se ao receber um novo pedido o painel estabelecimento irá emitir um aviso sonoro.

20- **Habilita Estabelecimento criar uma entrega?**: Nessa flag definimos se o estabelecimento conseguirá criar uma entrega diretamente pelo painel, sem a necessidade de um cliente realizar um pedido.

21- **Gravar**: Após informar os campos necessários, clique em "Gravar", para salvar as informações e assim iniciar o cadastro completo do Estabelecimento.

# *Aprovação do estabelecimento*

Após preencher as informações acima de forma correta, duas coisas acontecem:

**1-** No topo da tela irá aparecer uma mensagem referente a aprovação do estabelecimento assim como na imagem abaixo:

<img width="1121" height="190" alt="image" src="https://github.com/user-attachments/assets/c3c442c3-2dd4-4a2c-b4d3-11170290ef29" />


**2-** O painel irá liberar os novos campos para serem preenchidos. Esses campos possuem mais detalhes referentes ao estabelecimento, como endereço, horários, administradores etc.

* **Somente após o preenchimento correto de todas as informações listadas abaixo será possível realizar a aprovação do estabelecimento. Após a aprovação será possível editar as informações no painel estabelecimento e fazer com que o estabelecimento seja visível no aplicativo.**

### **Abaixo estão os novos campos que serão liberados e a forma correta de realizar o seu preenchimento:**

## Conta Bancária

<img width="814" height="399" alt="image" src="https://github.com/user-attachments/assets/cbbe751c-9974-4deb-82ef-3ecbdb3b5c65" />

1- **ID do Recebedor**: No caso de utilização do gateway de pagamento PAGARME por parte do estabelecimento, aqui iremos inserir o ID do Recebedor do estabelecimento ao realizar sua configuração.

2- **Renda Média Mensal**: Aqui você pode inserir a Renda média mensal do estabelecimento caso queira ter essa informação para controle interno.

3- **Status**: No caso de utilização do gateway de pagamento PAGARME por parte do estabelecimento, aqui teremos o status do recebedor (Aprovado ou não).

4- **ID**: Número identificador, gerado automaticamente pelo sistema.

5- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

6- **Nome Favorecido**: Informe aqui o nome do favorecido da conta vinculada ao estabelecimento.

7- **CPF/CNPJ**: Informe o documento referente a conta bancária que está sendo cadastrada.

8- **Banco**: Informe o banco da conta vinculada estabelecimento (Caso o banco não esteja na lista, é possível cadastrar o banco no menu Financeiro > Banco).

9- **Agência**: Informe a agência da conta vinculada estabelecimento.

10- **Núm. Conta**: Informe o número da conta vinculada estabelecimento.

11- **Dígito**: Informe o dígito da conta vinculada estabelecimento

12- **Tipo de Conta Bancária**: Informe o tipo da conta vinculada estabelecimento.

13- **Gravar**: Após informar os campos necessários, clique em "Gravar"

**OBS 1: Caso não utilize o gateway de pagamento PAGARME, você pode inserir os dados da conta do estabelecimento para controle interno.**

**OBS 2: Caso o estabelecimento utilize o gateway de pagamento PAGARME, nossa equipe irá preencher os dados acima com os dados localizados no cadastro do estabelecimento na PAGARME.**

## Sócio Diretor

<img width="823" height="264" alt="image" src="https://github.com/user-attachments/assets/d8969a8b-e7f2-4116-aea1-e07dee0a0c11" />

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Nome**: Informe aqui o nome do responsável pelo estabelecimento.

4- **CPF**: Informe o CPF do responsável pelo estabelecimento.

5- **E-mail**: Digite o e-mail do responsável pelo estabelecimento.

6- **Data de Nascimento**: Informe a data de nascimento do responsável pelo estabelecimento.

7- **Telefone**: Informe o Telefone do responsável pelo estabelecimento.

8- **Gravar**: Após informar os campos necessários, clique em "Gravar".

## Administradores

<img width="818" height="327" alt="image" src="https://github.com/user-attachments/assets/790d5163-f2c9-49ab-97f3-4e1c3a3b7eaf" />

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Nome**: Informe aqui o Nome do administrador que está sendo cadastrado.

4- **Documento**: Informe o CPF/CNPJ do administrador que está sendo cadastrado.

5- **E-mail**: Digite o e-mail do administrador que está sendo cadastrado. (Este e-mail será o login do administrador no painel do estabelecimento).

6- **Status**: Informe aqui o Status do administrador, Ativo ou Inativo.

7- **Senha**: Informe aqui a senha do administrador que está sendo cadastrado(Ao criar o cadastro, o administrador recebe um e-mail para criação da senha).

8- **Operador**: Informe aqui se esse administrador terá acesso "Master" ou acesso somente de "Operador" no painel estabelecimento. 
O perfil de Operador é somente para visualização e funções básicas do painel estabelecimento. Já caso não marque essa opção, o administrador terá acesso para visualizar e alterar diversas informações no painel estabelecimento.

9- **Gravar**: Após informar os campos necessários, clique em "Gravar"

## Tipo Pagamento

Nesse menu você deve selecionar quais são os tipos de pagamento aceitos pelo **estabelecimento**.

Após selecionar os tipos de pagamento, clique no botão **Gravar** para salvar as alterações.

<img width="578" height="267" alt="image" src="https://github.com/user-attachments/assets/0fa215dc-1700-4e9a-a72c-83e4238d71d4" />

## Categorias

Nesse menu você deve selecionar em qual ou quais categorias o estabelecimento se enquadra (Pizzaria, hamburgueria, farmácia, etc).

Após selecionar as categorias, clique no botão **Gravar** para salvar as alterações.

<img width="807" height="182" alt="image" src="https://github.com/user-attachments/assets/1b81eac8-57e7-4655-92ee-63fdfdd9cba5" />
<img width="805" height="289" alt="image" src="https://github.com/user-attachments/assets/dd2a85f1-0fde-47d8-80e4-b18def36f277" />

**OBS: Caso não localize o tipo de estabelecimento desejado, pode realizar o cadastro no menu "Cadastros > Delivery > Categorias Estabelecimento"**

## Agenda

<img width="631" height="571" alt="image" src="https://github.com/user-attachments/assets/c7871211-cd1b-4610-8a26-27072caeab41" />

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Dia da Semana**: Neste campo é selecionado o dia da semana, como "Domingo", "Segunda", "Terça", "Quarta", "Quinta", "Sexta" ou "Sábado" no qual será definido horário de funcionamento (ou se irá funcionar nesse dia)

3- **Ativo**: Nessa flag você define se o estabelecimento estará ativo naquele dia da semana. Esse campo é apenas informativo para o cliente, o que será considerado se o estabelecimento está Ativo ou não é se no PAINEL ESTABELECIMENTO estiver ABERTO ou FECHADO.

4- **Hora Início**: Neste campo você define se o dia da semana será ativo ou não. Deixando o campo ativo em branco, você define que o estabelecimento não abre neste dia da semana.

5- **Hora Fim**: Digite o e-mail do administrador que está sendo cadastrado. (Este e-mail será o login do administrador no painel do estabelecimento).

6 - **Gravar**: Após informar os campos necessários, clique em "Gravar".

## Endereço  

Neste menu você deve inserir o endereço do estabelecimento. Ao realizar a busca pelo campo "Pesquisar Endereço" o sistema irá preencher automáticamente os campos assim que selecionar o endereço. Caso o sistema não encontre o endereço e/ou estejam faltando informações, você pode alterar manualmente os campos.(Exceto o ID e o Data/Hora Cadastro que são gerados automaticamente).

Após selecionar as categorias, clique no botão **Gravar** para salvar as alterações.

<img width="820" height="571" alt="image" src="https://github.com/user-attachments/assets/f2f96e85-5124-4bf5-b185-ce6f4f20aa42" />
