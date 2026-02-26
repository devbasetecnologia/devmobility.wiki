<details>
<summary><b>Painel Estabelecimento</b></summary>

- [**Painel Estabelecimento Delivery**](#painel-estabelecimento-delivery)
- [**Meus Dados**](#meus-dados)
- [**Dashboards**](#dashboards)

</details>

<details>
<summary><b>Cadastros</b></summary>

- [**Cadastros**](#cadastros)
  * [**Meu Cadastro**](#meu-cadastro)
  * [**Área Estabelecimento**](#área-estabelecimento)
  * [**Cardápio**](#cardápio)
  * [**Categoria Produtos**](#categoria-cadastro)
  * [**Grupo de Complementos**](#grupo-de-complementos)
  * [**Complementos**](#complementos)
  * [**Produtos**](#produtos)
  * [**Destacar Produtos**](#destacar-produtos)
  * [**Pesquisas Produtos**](#pesquisas-produtos)

</details>

<details>
<summary><b>Pedidos Delivery</b></summary>

- [**Pedidos Delivery**](#pedidos-delivery)
  * [**Recebidos**](#recebidos)
  * [**Comandas**](#comandas)
  * [**Novo Pedido**](#novo-pedido)

</details>


<details>
<summary><b>Pedidos Histórico</b></summary>

- [**Pedidos Histórico**](#pedidos-histórico)
  * [**Todos**](#todos)
  * [**Concluídos**](#concluídos)
  * [**Em Andamento**](#em-andamento)
  * [**Cancelados**](#cancelados)
  * [**Recusados**](#recusados)
  * [**Com Ocorrência**](#com-ocorrência)
  * [**Em Aberto**](#em-aberto)

</details>

<details>
<summary><b>Financeiro</b></summary>

- [**Financeiro**](#Financeiro)
  * [**Pix - Histórico**](#pix---histórico)
  * [**Hist. Saldo Estabelecimento**](#hist-saldo-estabelecimento)
  * [**Saldo Devedor**](#saldo-devedor)

</details>

<details>
<summary><b>Relacionamentos</b></summary>

- [**Relacionamentos**](#relacionamentos)
  * [**Ocorrências**](#ocorrências)
  * [**Avaliações**](#avaliações)
  * [**BlackList**](#blacklist)

</details>

<details>
<summary><b>Relatórios</b></summary>

- [**Relatórios**](#relatórios)
  * [**Pedidos Delivery**](#pedidos-delivery)
  * [**Pedidos Produtos**](#pedidos-produtos)
  * [**Pedidos Complementos**](#pedidos-complementos)
  * [**Geração Excel**](#geração-excel)

</details>

# Painel Estabelecimento Delivery  

Toda EMPRESA criada pode acessar o PAINEL ESTABELECIMENTO para verificar as informações de cada um dos Estabelecimentos vinculados a ela e também criar novos estabelecimento, tudo isso com os dados de LOGIN e SENHA criado na EMPRESA.

Todo Estabelecimento também possui seu próprio acesso, limitado a visualizações somente do Estabelecimento em questão, assim terá acesso ao PAINEL ESTABELECIMENTO do sistema para administrar toda a operação do Delivery, podendo configurar o cardápio, complementos e administrar os pedidos recebidos.

- Exemplo: Se uma empresa tiver 3 estabelecimentos, com o acesso da EMPRESA poderá visualizar os 3 estabelecimentos com seu login e senha. Porém cada um dos 3 estabelecimentos terão um administrador que terá acesso separado, visualizando somente as informações do seu respectivo estabelecimento.

Nesta wiki possui todas as informações sobre os menus do Painel Estabelecimento, assim como uma visão de como ficará no aplicativo de cliente certas configurações realizadas.

<img src="https://github.com/user-attachments/assets/d0c3c046-8673-41e7-a246-398c9611f542" />

Dentro do Painel Estabelecimento é possível verificar na parte superior esquerda alguns campos conforme prints abaixo:

Caso esteja acessando o PainelEstabelecimento com um administrador de EMPRESA poderá verificar a informação de "Lojas Vinculadas" podendo visualizar se estão abertas ou fechadas:

<img src="https://github.com/user-attachments/assets/a88887c8-c883-4660-be6a-3d36be445211" />
<br>

Caso esteja acessando o PainelEstabelecimento com um administrador de ESTABELECIMENTO poderá visualizar as informações conforme abaixo:

<img src="https://github.com/user-attachments/assets/fa5fb46e-4587-47b6-9ab9-c22de5b6f29f" />


1/2- ***Tempo Pedido Mínimo/Máximo:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível definir um tempo que pode levar até que o pedido fique pronto, possuindo uma opção de Tempo Mínimo (1) e Tempo Máximo (2). Esta informação irá apresentar no aplicativo do cliente quando acessar a loja, o tempo apresentado para ele será o configurado neste campo mais (+) o definido no menu "Cadastros > Área Estabelecimento" com base na localização/distância do cliente. Para mais informações sobre a configuração de Área Estabelecimento clique aqui:   

([Área Estabelecimento](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-‐-Painel-Estabelecimento#área-estabelecimento))

Exemplo: 

Tempo Pedido Mínimo = 30minutos. 

Tempo Pedido Máximo = 50mintuos. 

No campo de ARÉA ESTABELECIMENTO foi definido para a distancia do usuário:

Mínimo = 10minutos.

Máximo = 20minutos. 

Dessa forma apresentando conforme print abaixo ao cliente:

<img alt="image" src="https://github.com/user-attachments/assets/dfefa519-04d2-4c11-ac1f-2cd8793280a0" />
</details><br>

3- ***Editar Tempo Pedido:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível clicar para editar o tempo Mínimo e Máximo do pedido.
</details><br>

4- ***Status Estabelecimento:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível definir se o estabelecimento está "ABERTO" ou "FECHADO", caso marcado como "ABERTO" irá apresentar para os clientes realizarem o pedido, caso esteja marcado como "FECHADO" irá informar ao cliente que a loja está FECHADA no aplicativo.

<table>
  <tr>
    <th align="center">ABERTO</th>
    <th align="center">FECHADO</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/de74780c-b4cd-476d-af39-6ab95c35a732" width="300"/>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/80ca123b-1f85-462b-b83c-22f4e3c93b99" width="300"/>
    </td>
  </tr>
</table>
</details><br>

5- ***Alertas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é apresentado todos os alertas gerados para o Estabelecimento.
</details><br>

6- ***Chat:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível o Estabelecimento entrar em contato com o Cliente que realizou o pedido assim como receber mensagens do usuário.
</details><br>

7- ***Logout:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Nesta opção o Estabelecimento consegue deslogar do painel estabelecimento, voltando para tela inicial de login, para incluir o E-mail e Senha de acesso.
</details> 

# Meus Dados

Este menu contem as informações dos dados de Nome, Documento e E-mail do administrador do estabelecimento, podendo ser alterado e também sendo possível a inclusão de uma nova senha ao acessar o campo de "Alterar Senha", basta incluir a senha atual e a nova senha desejada, em seguida clicar em "Alterar Senha".

<img src="https://github.com/user-attachments/assets/de5be6b1-e61f-467a-9726-5664544ca23a" />

<img src="https://github.com/user-attachments/assets/5df9c0e1-0060-44f5-948c-a12a3c0ea217" />


# Dashboards

<img src="https://github.com/user-attachments/assets/d937ecc0-f2c9-4705-80bd-d0b20def3ecb" />

<img src="https://github.com/user-attachments/assets/6558057d-783d-4ce8-8ec4-7f272258a065" />

1- ***Estabelecimento:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br><i><b>ATENÇÃO:</b> Campo exclusivo para ADM EMPRESA.</i>  
 
<br>Caso seja um administrador de EMPRESA realizando o acesso ao menu "PainelEstabelecimento" será possível selecionar qual o filtro de Estabelecimento, assim tendo a informação especifica somente desse estabelecimento. Caso não inclua nenhum filtro, a informação que será apresentada será baseada no calculo de TODOS os estabelecimentos.
</details><br>

2- ***Data "De":***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível definir a DATA INICIAL para o filtro. 
 
<br>Ao entrar na tela sempre irá puxar o dia ATUAL. Se deseja puxar informações de outros dias precisará alterar os campos "DE" e "ATÉ".
Exemplo de filtro: Data atual = 16/02/2026. Caso queira filtrar do começo do mês até hoje precisará definir "DE = 01/02/2026; ATÉ = 16/02/2026".

<b><i>ATENÇÃO:</i></b> Você pode filtrar de 3 em 3 meses, não esta limitado apenas 3 meses, Janeiro até Março, depois de Abril até Junho. Este limite de 3 em 3 meses é para melhor desempenho e performance da plataforma.

</details><br>

3- ***Data "Até":***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível definir a DATA FINAL para o filtro. 
 
<br>Ao entrar na tela sempre irá puxar o dia ATUAL. Se deseja puxar informações de outros dias precisará alterar os campos "DE" e "ATÉ".
Exemplo de filtro: Data atual = 16/02/2026. Caso queira filtrar do começo do mês até hoje precisará definir "DE = 01/02/2026; ATÉ = 16/02/2026".

<b><i>ATENÇÃO:</i></b> Você pode filtrar de 3 em 3 meses, não esta limitado apenas 3 meses, Janeiro até Março, depois de Abril até Junho. Este limite de 3 em 3 meses é para melhor desempenho e performance da plataforma.

</details><br>

4- ***Pesquisa "Lupa":***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Após preencher os campos "DE" e "PARA" é necessário clicar na LUPA para atualizar as informações e aplicar o filtro do período incluído.
</details><br>

5- ***Média Avaliação:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Calculo da média de avaliações realizadas no estabelecimento dentro do período "DE" e "PARA" incluído.
</details><br>

6- ***Total Solicitações:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Calculo do total de solicitações que foram realizadas no estabelecimento dentro do período "DE" e "PARA" incluído. 

<br><em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Todos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>

</details><br>

7- ***% Sol. Concluídas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Calculo em % de todas as solicitações que foram CONCLUÍDAS (finalizadas) no estabelecimento dentro do período "DE" e "PARA" incluído. 

O calculo de % é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente concluídas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos porém desses 10 somente 7 foram concluídas. Dessa forma será apresentado somente 70%.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Concluídos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>

</details><br>

8- ***Qtde. Concluídas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram CONCLUÍDAS (finalizadas) no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente concluídas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 7 foram concluídas. Dessa forma será apresentado a informação de "7" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Concluídos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details><br>

9- ***Qtde. Canceladas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram CANCELADAS no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente canceladas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 4 foram cancelados. Dessa forma será apresentado a informação de "4" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Canceladas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details><br>

10- ***Qtde. Pedidos Recusados:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram RECUSADAS no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente recusadas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 2 foram recusados. Dessa forma será apresentado a informação de "2" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Recusados" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details><br>

11- ***Qtde. Solic. de Entregas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Este campo somente é apresentado caso o estabelecimento esteja com a opção de "Habilitado Entrega" selecionado pelo administrador da PLATAFORMA nas configurações do Estabelecimento.

<br>Informação referente a QUANTIDADE de solicitações de ENTREGA que foram feitas no estabelecimento dentro do período "DE" e "PARA" incluído.

As solicitações de Entrega são referente as entregas feitas pelos motoristas da PLATAFORMA.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Entregas > Todas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details><br>


12- ***Qtde. Solic. Entregas Finalizadas:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Este campo somente é apresentado caso o estabelecimento esteja com a opção de "Habilitado Entrega" selecionado pelo administrador da PLATAFORMA nas configurações do Estabelecimento.

<br>Informação referente a QUANTIDADE de solicitações de ENTREGA que foram FINALIZADAS (status "Viagem Finalizada") no estabelecimento dentro do período "DE" e "PARA" incluído.

As solicitações de Entrega são referente as entregas feitas pelos motoristas da PLATAFORMA.

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente FINALIZADAS. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações de Entregas, porém desses 10 somente 8 foram FINALIZADOS. Dessa forma será apresentado a informação de "8" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Entregas > Concluídas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details><br>

13- ***Indicadores Financeiros:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Neste campo é possível verificar detalhadamente as receitas geradas no Estabelecimento de cordo com os pedidos.

<img src="https://github.com/user-attachments/assets/638abee0-c307-4bfe-bb26-b00a07d40f85" />

<br>1- ***Receita Total:*** O valor apresentado neste campo é referente a soma GERAL do valor TOTAL (somando o valor do pedido, frete etc) de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<b><i>Por exemplo:</i></b> Caso tenham tido 1 pedido no valor total de R$50,00 irá apresentar somente R$50,00 no campo, porém caso possua 3 solicitações dentro do período onde uma teve o valor de R$50,00 a segunda teve o valor de R$30,00 e a terceira o valor de R$20,00 irá apresentar a RECEITA TOTAL = R$100,00.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

<br>2- ***Receita Estabelecimento:*** O valor apresentado neste campo é referente ao valor que será destinado ao estabelecimento DESCONTANDO o REPASSE que é necessário passar para a PLATAFORMA (configurado pelo administrador da PLATAFORMA) de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<b><i>Por exemplo:</i></b> Caso tenham tido 1 pedido no valor total de R$50,00 e possua um repasse de 10% configurado irá apresentar somente R$45,00 no campo [R$50,00 - R$5,00 (10%) = R$45,00)], porém caso possua 3 solicitações dentro do período onde uma teve o valor de R$50,00 (-> R$45,00) a segunda teve o valor de R$30,00 (-> R$27,00) e a terceira o valor de R$20,00 (-> R$18,00) irá apresentar a RECEITA ESTABELECIMENTO = R$90,00 (R$45 + R$27 + R$18).

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

<br>3- ***Receita Plataforma:*** O valor apresentado neste campo é referente ao valor que será destinado a PLATAFORMA (ou seja o REPASSE da PLATAFORMA calculado nos pedidos, configurado pelo administrador da PLATAFORMA) de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<b><i>Por exemplo:</i></b> Caso tenham tido 1 pedido no valor total de R$50,00 e possua um repasse de 10% configurado irá apresentar somente R$5,00 no campo (R$50,00 * 10% = R$5,00), porém caso possua 3 solicitações dentro do período onde uma teve o valor de R$50,00 * 10% = R$5,00) a segunda teve o valor de R$30,00 * 10% = R$3,00) e a terceira o valor de (R$20,00 * 10% = R$2,00) irá apresentar a RECEITA ESTABELECIMENTO = R$10,00 (R$5,00 + R$3,00 + R$2,00).

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

<br>4- ***Total Mercadoria:*** O valor apresentado neste campo é referente ao valor do PRODUTO (sem considerar frete) de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<b><i>Por exemplo:</i></b> Caso tenham tido 1 pedido no valor total de R$50,00 porém deste valor está sendo calculado R$4,00 de FRETE, no campo de TOTAL MERCADORIA irá apresentar o valor de R$46,00 (R$50,00 - R$4,00 do frete). Mas caso tenham tido 3 pedidos onde o primeiro foi de R$50,00 o segundo R$30,00 e o terceiro R$20,00 e em todas cobrou R$4,00 de frete irá apresentar o TOTAL MERCADORIA = R$88,00 (R$46,00 + R$26,00 + R$16,00).

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

<br>5- ***Total Frete:*** O valor apresentado neste campo é referente ao valor do FRETE (sem considerar o valor do PRODUTO/MERCADORIA) de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<b><i>Por exemplo:</i></b> Caso tenham tido 1 pedido no valor total de R$50,00 porém deste valor somente foi cobrado R$4,00 de frete e o restante é do pedido (R$46,00), no campo de TOTAL FRETE irá apresentar o valor de R$4,00 (R$50,00 - R$46,00 do produto). Mas caso tenham tido 3 pedidos onde o primeiro foi de R$50,00 o segundo R$30,00 e o terceiro R$20,00 e em todas cobrou R$4,00 de frete irá apresentar o TOTAL MERCADORIA = R$12,00.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

<br>6- ***Total Desconto:*** O valor apresentado neste campo é referente ao valor de DESCONTO de todos os pedidos feitos pelos clientes dentro do período "DE" e "PARA" incluído.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Relatórios > Pedidos Delivery" somente com o filtro da DATA ATUAL</em>

</details><br>


14- ***Pedidos X Status:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details><br>

15- ***Pedidos X Tipo Pagto:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details><br>

16- ***Qtde Vencido X Categoria Produto:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details><br>


17- ***Valor Vendido X Categoria Produto:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details><br>


18- ***Pedidos X Estabelecimentos:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details><br>

19- ***Gráfico Totais de Pedidos:***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>X
</details>

# Cadastros

O menu Lateral "CADASTROS" é o local onde o administrador poderá verificar as informações do seu estabelecimento, realizar a inclusão das configurações do Estabelecimento como os locais de atendimento, valores dos fretes, a configuração geral de todos os PRODUTOS que serão disponibilizados para que os usuários possam comprar e também o complementos que será possível incluir junto dos pedidos.


## Meu Cadastro

Neste menu é possível visualizar as informações referente ao cadastro do administrador, porém sendo apresentado informações diferentes para cada tipo de acesso (Administrador da EMPRESA / Administrador do ESTABELECIMENTO)

***Acesso como:***
<details>
<summary>📌 Administrador Empresa</summary>
<br>No administrador EMPRESA possui informações e ícones DIFERENTES do administrador de ESTABELECIMENTO, pois no acesso da EMPRESA é possível visualizar as informações SEPARADAS, sendo um menu destinado aos Administrador da EMPRESA e o outro para os Estabelecimentos.

<br><img src="https://github.com/user-attachments/assets/34d03383-937c-4d96-a66d-e59c56580b90" />

<br>1- ***Meu Cadastro***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br>Com o acesso de Administrador EMPRESA é possível visualizar as informações detalhadas sobre o SEU administrador da Empresa que está acessando, realizar alterações caso desejar e também criar novos administrador.

<details>
<summary>🔻Gravar Empresa Delivery:</summary>
<br><img src="https://github.com/user-attachments/assets/18557a50-f43d-4e5e-b5d2-59a5e2959164" />

1- **Ativo:** Caso marcado este campo o administrador está ATIVO, podendo realizar o acesso normalmente, caso deixe desmarcado o mesmo não conseguirá realizar o acesso ao painel.

2- **Nome:** Nome do Administrador que irá apresentar no menu lateral e também na listagem de administradores.

3- **Documento:** CPF ou CNPJ do administrador.

4- **E-mail:** E-mail utilizado para realizar o acesso ao painel.

5- **Telefone:** Telefone do administrador.

6- **Filial:** Neste campo é possível incluir o filtro de Filial ao administrador assim ele tendo acesso limitado as informações da Filial especifica. Por exemplo: Caso possua 2 filiais separando a operação (franquias) e o administrador da empresa tenha este filtro de Filial ele terá acesso somente as informações referente a uma das Filiais.

7- **Região:** Neste campo é possível incluir o filtro de Região ao administrador assim ele tendo acesso limitado as informações da Região (que possui vinculado a ela uma ou mais cidades) especifica. Por exemplo: Caso possua 4 regiões separando a operação e o administrador da empresa tenha este filtro de Região ele terá acesso somente as informações referente a uma das Regiões e as cidades vinculadas nela.

8- **Foto:** Local para incluir a imagem do administrador (recomendado a imagem no padrão 256x256px ou 512x512px em .png ou .jpg) 

</details>

<details>
<summary>🔻Administradores:</summary>
<br>Na parte inferior do menu é possível verificar a lista de administradores presentes na empresa, juntamente a opção para criar um novo administrador (1) ou editar o administrador já existente (2).
<img src="https://github.com/user-attachments/assets/65973530-3387-4691-9007-5b42ba6d40f9" />


<br>Novo Administrador/Editar:
Ao selecionar qualquer uma das opções será apresentado as informações conforme abaixo, caso seja um NOVO ADMINISTRADOR todos os campos estarão vazios, caso seja um administrador já existente irá apresentar com os dados incluídos.
<img src="https://github.com/user-attachments/assets/2b2f5c2c-caaa-449a-b5b2-b129aec3067f" />

1- **Nome:** Nome do Administrador que irá apresentar no menu lateral e também na listagem de administradores.

2- **Documento:** CPF ou CNPJ do administrador.

3- **E-mail:** E-mail utilizado para realizar o acesso ao painel.

4- **Ativo:** Caso marcado este campo o administrador está ATIVO, podendo realizar o acesso normalmente, caso deixe desmarcado o mesmo não conseguirá realizar o acesso ao painel.

5- **Senha:** Telefone do administrador.

6- **Operador:** Ao marcar ou estar com a flag marcada o administrador em questão o usuário terá acesso limitado as informações do Painel Estabelecimento, não tendo a visualização de diversos menus do sistema.

</details>

</details>

<br>2- ***Estabelecimento***
<details>
<summary>📌Clique aqui para mais informações.</summary>
<br> Neste menu é possível realizar o cadastro de um NOVO ESTABELECIMENTO ou também verificar e editar todos os ESTABELECIMENTOS que possuem configurados na EMPRESA.

~Incluir aqui a parte da wiki "estabelecimento"~
</details><br>

</details><br>

<details>
<summary>📌 Administrador Estabelecimento</summary>
<br>

<img width="237" height="70" alt="image" src="https://github.com/user-attachments/assets/42e78b07-0aec-46a9-860b-717318ecabe4" />

~Incluir aqui a parte da wiki "estabelecimento"~

</details><br>

## Área Estabelecimento
## Cardápio
## Categoria Produtos
## Grupo de Complementos
## Complementos
## Produtos
## Destacar Produtos
## Pesquisas Produtos

# Pedidos Delivery
## Recebidos
## Comandas
## Novo Pedido

# Pedidos Histórico
## Todos
## Concluídos
## Em Andamento
## Cancelados
## Recusados
## Com Ocorrência
## Em Aberto

# Financeiro
## Pix - Histórico
## Hist. Saldo Estabelecimento
## Saldo Devedor

# Relacionamentos
## Ocorrências
## Avaliações
## BlackList

# Relatórios
## Pedidos Delivery
## Pedidos Produtos
## Pedidos Complementos
## Geração Excel