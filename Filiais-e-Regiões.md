- [**Filiais e Regiões**](#filiais-e-regiões)
  * [**Filial**](#filial)
  * [**Região**](#região)
- [**Replicação de Serviços**](#replicação-de-serviços)
  * [**Administradores da Filial / Região**](#administradores-da-filial--região)

Se preferir, [clique aqui para ver um video sobre FILIAIS](https://youtu.be/7NOzCEBCtoM), ou [clique aqui para ver um video sobre REGIÕES](https://youtu.be/NMcJoE7yhdo).


# **Filiais e Regiões**

O sistema permite a configuração de uma ou várias filiais e regiões, possibilitando delegar a administração de uma determinada região para uma pessoa ou grupo, que terá seu papel restrito aos dados daquela filial ou região. A configurações de inúmeras regiões por sua vez, permite a configuração de uma tabela de preços e condições para cada REGIÃO, ou seja, será considerado os preços para cada cidade que fizer parte dessa REGIÃO.

## **Filial**

Acesse o menu: "Cadastros > Filiais".
<!-- Menu Filiais -->
![image](https://user-images.githubusercontent.com/73498763/183254586-e90d6504-a630-494b-b2de-e74c7ec2d0eb.png)

Para cadastrar uma filial basta preencher os campos da imagem abaixo:

<!-- Criar filial-->
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/3423378b-79a1-4b84-9b09-815ed0fd0a73)

<!--<img src="./.attachments/image-86bf80e1-ad3a-4390-8a2e-c50eecd1ae10.png">-->

1- **Filial ID**: Numero de identificação referente a filial. (Gerado automaticamente).

2- **Data Cadastro**: Dada do dia da criação do cadastro. (Gerado automaticamente).

3- **Nome**: Campo em que cria ou altera o nome de uma filial.

4- **Telefone**: Define um telefone para o cadastro que esteja alterando ou criando.

5- **Email**: Cadastra ou altera um email para filial.

6- **E-mail SAC**: Informa o e-mail relacionado a filial que vem o SAC. ( Vai exibir o contato da filial em que o cliente se encontra)

7- **Telefone de Contato**: Número do telefone para contato com o serviço de atendimento ao cliente da plataforma, que será disponibilizado na opção Fale Conosco.

8- **Telefone de Contato Whatsapp**: Número do telefone para contato com o serviço de atendimento ao cliente da plataforma, que será disponibilizado na opção Fale Conosco na opção de "Enviar Mensagem Whatsapp" neste menu.

9- **Outras Informações**: Nesse campo pode escrever alguma informação adicional referente a filial. (Será exibido na opção Fale Conosco)

10- **Gravar**: Grava a filial com os dados informado.

11- **Cancelar**: Apaga os dados dos campos ou sai sem salvar quando estiver editando um filial.

## **Região**

Acesse o menu: "Cadastros > Regiões".
<!--<img src="./.attachments/image-bc431a31-49cb-4aaa-8e7e-fbfc515bcaf4.png" width="200">-->

<!-- Menu Região -->    
![image](https://user-images.githubusercontent.com/73498763/183260737-83875742-2d1b-4368-be8a-8e07be9c820d.png)


Para criar uma região é necessário seguir os seguintes passos:

 - 1 - Informar um nome ou descrição para a região que deseja criar;
 - 2 - Selecionar uma filial para qual a região em questão deverá pertencer; 
 - 3 - Escreva um Fuso horário para a Região;
 - 4 - Definir ser será uma região atendida apenas por prestadores locais, coleta e entrega (veja explicação mais abaixo);
 - 5 - Antes de gravar deve vincular uma cidade na região;
 - 6 - Selecione um estado a qual a cidade que queira adicionar pertence;
 - 7 - Escolha uma cidade para incluir na região;
 - 8 - Clique no botão "Adicionar" para acrescentar a lista de cidades na região;
 - 9 - E finalmente clicar em "Gravar";
 - 10 - Nesse Poup defina quais serviço que deseja replicar na região.

<!--Gravar Região-->
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/5c9a8076-1237-458c-8735-be8c0050aea6)
<!--Vincular Região/Cidade-->
![image](https://user-images.githubusercontent.com/73498763/183263483-10f9c2d7-45ad-470c-812d-24f0c0b2c0af.png)
<!--Serviço na Região-->
![image](https://user-images.githubusercontent.com/73498763/183263697-c71cdfb4-6e0b-421a-af89-3618ea849ae9.png)



**Atenção: uma cidade não pode estar cadastradas em duas regiões.**
 Caso tente incluir uma cidade que já foi cadastrada em uma outra Região, por segurança, o sistema não apresentará essa cidade.

<!--<img src="./.attachments/image-44a4089d-b63d-44a3-96b1-3f8cd8a484ba.png">-->





## **Atendimento exclusivo por prestadores locais**

Com esta opção marcada, quando houver uma solicitação em uma cidade da região, somente os prestadores aprovados para esta região serão chamados. Caso tenha algum prestador aprovado em outra região nesta cidade, e no raio de atendimento das chamadas ele será ignorado pelo sistema, até que ele seja o prestador mais próximo do endereço de origem de uma solicitação cujo destino seja a cidade para a qual está aprovado.

**Exemplo:** O prestador "João" aprovado para a região "Central de São Paulo", que contém apenas a cidade de São Paulo vai levar um cliente para Guarulhos, onde há a região "Central de Guarulhos" configurada, que está com a opção **Atendimento exclusivo por prestadores locais** marcada. Enquanto esse prestador estiver em Guarulhos o sistema NÃO irá enviar chamadas para ele, mesmo estando mais próximo dos endereços de origem das solicitações. Ele só será chamado caso seja o mais próximo do endereço de origem **E** o endereço de destino da solicitação seja para a "Central de São Paulo";

- **Atenção:** Com esta opção DESMARCADA, quando houver uma solicitação em uma cidade da região, E tenha prestadores de OUTRAS REGIÕES atendendo nessa região, o sistema irá chamar esse prestador caso ele seja o mais próximo da origem. Porém, somente tocará para prestadores de outras regiões, caso tenha ao menos UM prestador que pertença a essa região em questão, e ele precisará estar "ONLine" e disponível para atendimento, pois somente assim o sistema conseguirá aplicar os valores da região em questão, mesmo que tenha prestadores de outras regiões no raio de atendimento da solicitação.
- Caso **não tenha nenhum prestador OnLine que pertença a essa região** o sistema não enviará a solicitação para demais prestadores de outras regiões.  
Nesse caso, o ideal é o administrador colocar ao menos um prestador online na região para conseguir atender ela.




## **Opções relacionadas a Coleta e Entrega**

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/983a449d-ca39-4356-ae22-f6d9035d72df)  

1- **Coleta**: Marque essa opção se essa região atenderá serviços do tipo de Entrega. Essa opção define apenas que ela estará disponível para "Coletas". Caso queira que ela atenda também para "Entrega", o campo ao lado também deve ser marcado. Veja explicação abaixo.

2- **Entrega**: Marque essa opção se essa região atenderá serviços do tipo de Entrega. Essa opção define apenas que ela estará disponível para "Entrega". Caso queira que ela atenda também para "Coleta", o campo ao lado também deve ser marcado, conforme orientado acima.

- **"Atenção"**: caso queira que na região esteja disponibilizada ambos os serviços, marque os dois campos "Coleta e Entrega". 

3- **Região entrega em qualquer endereço**: Se marcada, essa opção na região que **já esteja marcada com a opção "Coleta"**, tem o seguinte efeito:
Caso habilitado, se uma solicitação de entrega for feita nessa região de coleta, a entrega da solicitação poderá ser feita em qualquer endereço (sem validação da região de entrega).  
    Se a opção NÃO estiver marcada, só será possível fazer entregas para cidades que estejam associadas a essa região, desde que a opção "Entrega" esteja marcada.

!![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/aff6e9b7-7ac8-4b45-9bfa-4035d9c18df8)

4- **Permite informar destino depois:** No aplicativo do passageiro, exibe a opção de informar o destino depois. Nesse caso, clicando nessa opção é possível iniciar uma solicitação sem informar o endereço de destino.
- **Atenção 1:** Caso este campo esteja ATIVADO e o campo de informar destino depois configurado no menu "Configurações > Sistema" estiver DESATIVADO, não irá funcionar, é necessário que este campo esteja ATIVO para que o da Região funcione corretamente. Veja o tópico [Configurações Sistema]
- **Atenção 2:** Esse campo **não pode ser usado quando a opção "Valor Pré calculado" esteja marcada** dentro do Serviço por Região. Pois o serviço com "valor pré calculado", utilizará o valor que foi estimado, conforme o destino informado na hora que é feita a solicitação. 
Se o passageiro marcar "Informar destino depois", não haverá destino informado, e com isso o valor da distância ficará "0" (zero).
  **Resumindo**, para o funcionamento correto do sistema, o admin precisa escolher:
=> Deixar como "NÃO pre-calculado" (Opção "Valor pré calculado" DESMARCADA), ou;
=> NÃO informar destino depois (Opção "Permite informar destino depois" DESMARCADO).

- A opção **"Valor pré calculado"** fica em "Configurações > Serviços > Serviços por Região", dentro de cada serviço. Veja o tópico [Serviços por Região](/SERVIÇOS/Serviços-Por-Região).




## **Opções relacionadas ao Saque**

<img width="1319" height="168" alt="image" src="https://github.com/user-attachments/assets/e07e526a-1339-47fe-bf59-3f8b9adae67e" />


1- **Exibe Retirar Saldo (Prestador)**: No aplicativo do prestador, no menu financeiro será exibida a opção SOLICITAR RETIRADA DO SALDO onde o prestador pode enviar um alerta para a plataforma informando que gostaria de sacar o seu saldo. O administrador consegue verificar esses pedidos através do painel no menu Financeiro > Pedidos de Saque. É possível também adicionar uma descrição informando as condições do saque.

2- **Exibe Retirar Saldo Imediato (Prestador)**: Assim como na opção acima, será habilitada a opção de solicitar retirada do saldo, porém é possível criar uma condição diferente. Por exemplo, garantir que a transferência será feita em menos tempo mediante ao pagamento de uma taxa ou porcentagem. É possível também adicionar uma descrição informando as condições do saque imediato.

Abaixo uma imagem de como o saque e o saque imediato são exibidos no aplicativo do prestador:

<img width="353" height="660" alt="image" src="https://github.com/user-attachments/assets/101e612a-b306-4b4d-b0ca-753087a98d48" />

**Atenção: O processo de transferência para o prestador deve ser feito manualmente pelo Administrador, a solicitação de saque gera somente um alerta para a plataforma.**


# **Replicação de Serviços**
Quando uma região é criada, o sistema permite que escolha quais ou todos os serviços atuais sejam replicado para esta nova região, para facilitar o cadastro, bastando apenas a configuração dos valores e condições, sem necessidade de criar os registros "do zero".
Quando um serviço novo é criado, essa mesma escolha de replicação também ocorre, porém é do serviço para todas as regiões existentes.

Caso queira criar um novo serviço, verifique o tópico [SERVIÇOS (clique aqui)](https://github.com/devbasetecnologia/devmobility/wiki/SERVI%C3%87OS).

A partir dai, basta apenas configurar os serviços por região, conforme explicado no tópico [Serviços Por Região (clique aqui)](https://github.com/devbasetecnologia/devmobility/wiki/Servi%C3%A7os-Por-Regi%C3%A3o).

Após a configuração dos [Serviços por Região](https://github.com/devbasetecnologia/devmobility/wiki/Servi%C3%A7os-Por-Regi%C3%A3o) seus valores e condições, é necessário aprovar os prestadores para atuarem nesta nova filial/região, através da tela **Menu > Prestadores > Listar:

<!--MENU PRESTADRO/LISTAR -->
![image](https://user-images.githubusercontent.com/73498763/183268018-793b6dfd-d808-4f2d-b87a-ae84537b76d4.png)

Escolha o prestador que deseja aprovar e clique no botão "**Ações**" e escolha a opção **Aprovar/Detalhe**.

<!--BOTÃO AÇÃO -->
![image](https://user-images.githubusercontent.com/73498763/183268489-b097f4c1-b0a8-48f5-acc7-046bc71e8fca.png)

Seguindo a ordem numérica conforme imagem abaixo ou seguindo a documentação específica de [Cadastro e Aprovação de Prestadores](https://github.com/devbasetecnologia/devmobility/wiki/Cadastro-e-Aprova%C3%A7%C3%A3o-de-Prestadores)
<!--configuração na tela do prestador -->
![image](https://user-images.githubusercontent.com/73498763/183267255-32361726-7445-4660-8679-a3644b383ac9.png)

<!--<img src="./.attachments/image-fe976a11-0ae3-4e06-9816-6e3f3435eccf.png">-->

## **Administradores da Filial / Região**

Após filial e região criadas, se necessário, é possivel criar o(s) usuário(s) administrador(es) que será(ão) responsável(is) por esta filial;
É possível criar o(s) administrador(es) através do menu **Cadastros > Administradores**:

<!--Menu Administrador -->
![image](https://user-images.githubusercontent.com/73498763/183267356-42f792d5-72d3-416a-8330-19dd1cd21918.png)


e preenchendo os campos como na imagem abaixo:

<!--<img src="./.attachments/image-e7c2bce2-2f0e-41bc-9f94-8f15c4f2d60a.png">-->

<!--CADASTRO ADMINISTRADOR PERFIL -->
![image](https://user-images.githubusercontent.com/73498763/183267624-a64a74e3-ead1-4769-8156-678a01b1396f.png)


Assim que o administrador for criado, receberá um e-mail para cadastrar uma senha e assim também poder acessar o painel web.


