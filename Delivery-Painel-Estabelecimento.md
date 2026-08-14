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
  * [**Categoria Produtos**](#categoria-produtos)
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

> ***ATENÇÃO:*** NESTA WIKI POSSUI DIVERSAS EXPLICAÇÕES QUE PRECISA EXPANDIR PARA APRESENTAR, BASTA CLICAR NA LINHA DO ICONE "📌" OU "🔻".

# Painel Estabelecimento Delivery  

Toda EMPRESA criada pode acessar o PAINEL ESTABELECIMENTO para verificar as informações de cada um dos Estabelecimentos vinculados a ela e também criar novos estabelecimento, tudo isso com os dados de LOGIN e SENHA criado na EMPRESA.

Todo Estabelecimento também possui seu próprio acesso, limitado a visualizações somente do Estabelecimento em questão, assim terá acesso ao PAINEL ESTABELECIMENTO do sistema para administrar toda a operação do Delivery, podendo configurar o cardápio, complementos e administrar os pedidos recebidos.

- Exemplo: Se uma empresa tiver 3 estabelecimentos, com o acesso da EMPRESA poderá visualizar os 3 estabelecimentos com seu login e senha. Porém cada um dos 3 estabelecimentos terão um administrador que terá acesso separado, visualizando somente as informações do seu respectivo estabelecimento.

Nesta wiki possui todas as informações sobre os menus do Painel Estabelecimento, assim como uma visão de como ficará no aplicativo de cliente certas configurações realizadas.

<img src="https://github.com/user-attachments/assets/d0c3c046-8673-41e7-a246-398c9611f542" />

Dentro do Painel Estabelecimento é possível verificar na parte superior esquerda alguns campos conforme prints abaixo:

No acesso será possível verificar a informação referente a "Serviço de Impressão", este sendo necessário para que possa imprimir as informações dos pedidos.

<img src="https://github.com/user-attachments/assets/ae3d6fc4-450d-4532-8656-d6741c126bf1" width="400"/>

<details>
<summary>📌Abaixo segue mais orientações sobre a configuração</summary>
<br> No inicio o status irá apresentar como "CLOSED" sendo necessário realizar o download de um aplicativo no computador para que ocorra o funcionamento adequando das impressões. Ao clicar no serviço de impressão ou tentar realizar uma impressão irá apresentar o aviso abaixo:

<br><img src="https://github.com/user-attachments/assets/e8a47036-81d6-48ae-8649-a07d9b0afe57" width="500"/>

Sendo necessário realizar o download do programa "JSPrintManager Client App", localizado também no link ([JSPrintManager](https://www.neodynamic.com/downloads/jspm/))

Após isso será apresentado conforme imagem abaixo:
<br><img src="https://github.com/user-attachments/assets/17e6046c-497c-41f6-91ac-e6b54816b048" width="500"/>

- <i><b>ATENÇÃO</b></i>: Caso mesmo com o aplicativo baixado no computador ainda estiver com a informação "CLOSED" recomendamos que resete o aplicativo, na aba de aplicativos abertos em segundo plano do Windows ou Mac você pode localizar e fechar o aplicativo, em seguida realizar a busca do mesmo e executa-lo novamente.

<br>

~~
</details>

Caso esteja acessando o PainelEstabelecimento com um administrador de EMPRESA poderá verificar a informação de "Lojas Vinculadas" podendo visualizar se estão abertas ou fechadas:

<img src="https://github.com/user-attachments/assets/a88887c8-c883-4660-be6a-3d36be445211" />
<br>

Caso esteja acessando o PainelEstabelecimento com um administrador de ESTABELECIMENTO poderá visualizar as informações conforme abaixo:

<img src="https://github.com/user-attachments/assets/fa5fb46e-4587-47b6-9ab9-c22de5b6f29f" /><br>


<details>
<summary>📌Abaixo segue mais orientações sobre a configuração</summary>
<br>

<details>
<summary>🔻1/2 - Tempo Pedido Mínimo/Máximo:</summary>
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

</details>

<details>
<summary>🔻3 - Editar Tempo Pedido:</summary>
<br>Neste campo é possível clicar para editar o tempo Mínimo e Máximo do pedido.
</details>

<details>
<summary>🔻4 - Status Estabelecimento:</summary>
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
</details>

<details>
<summary>🔻5 - Alertas:</summary>
<br>Neste campo é apresentado todos os alertas gerados para o Estabelecimento.
</details>

<details>
<summary>🔻6 - Chat:</summary>
<br>Neste campo é possível o Estabelecimento entrar em contato com o Cliente que realizou o pedido assim como receber mensagens do usuário.
</details>

<details>
<summary>🔻7 - Logout:</summary>
<br>Nesta opção o Estabelecimento consegue deslogar do painel estabelecimento, voltando para tela inicial de login, para incluir o E-mail e Senha de acesso.
</details> 


</details>


# Meus Dados

Este menu contem as informações dos dados de Nome, Documento e E-mail do administrador do estabelecimento, podendo ser alterado e também sendo possível a inclusão de uma nova senha ao acessar o campo de "Alterar Senha", basta incluir a senha atual e a nova senha desejada, em seguida clicar em "Alterar Senha".

<img src="https://github.com/user-attachments/assets/de5be6b1-e61f-467a-9726-5664544ca23a" />

<img src="https://github.com/user-attachments/assets/5df9c0e1-0060-44f5-948c-a12a3c0ea217" />


# Dashboards

<img src="https://github.com/user-attachments/assets/d937ecc0-f2c9-4705-80bd-d0b20def3ecb" />

<img src="https://github.com/user-attachments/assets/6558057d-783d-4ce8-8ec4-7f272258a065" /><br>


<details>
<summary>📌Abaixo segue mais orientações sobre a configuração</summary>
<br>

<details>
<summary>🔻1 - Estabelecimento:</summary>
<br><i><b>ATENÇÃO:</b> Campo exclusivo para ADM EMPRESA.</i>  
 
<br>Caso seja um administrador de EMPRESA realizando o acesso ao menu "PainelEstabelecimento" será possível selecionar qual o filtro de Estabelecimento, assim tendo a informação especifica somente desse estabelecimento. Caso não inclua nenhum filtro, a informação que será apresentada será baseada no calculo de TODOS os estabelecimentos.
</details>

<details>
<summary>🔻2 - Data "De":</summary>
<br>Neste campo é possível definir a DATA INICIAL para o filtro. 
 
<br>Ao entrar na tela sempre irá puxar o dia ATUAL. Se deseja puxar informações de outros dias precisará alterar os campos "DE" e "ATÉ".
Exemplo de filtro: Data atual = 16/02/2026. Caso queira filtrar do começo do mês até hoje precisará definir "DE = 01/02/2026; ATÉ = 16/02/2026".

<b><i>ATENÇÃO:</i></b> Você pode filtrar de 3 em 3 meses, não esta limitado apenas 3 meses, Janeiro até Março, depois de Abril até Junho. Este limite de 3 em 3 meses é para melhor desempenho e performance da plataforma.

</details>


<details>
<summary>🔻3 - Data "Até":</summary>
<br>Neste campo é possível definir a DATA FINAL para o filtro. 
 
<br>Ao entrar na tela sempre irá puxar o dia ATUAL. Se deseja puxar informações de outros dias precisará alterar os campos "DE" e "ATÉ".
Exemplo de filtro: Data atual = 16/02/2026. Caso queira filtrar do começo do mês até hoje precisará definir "DE = 01/02/2026; ATÉ = 16/02/2026".

<b><i>ATENÇÃO:</i></b> Você pode filtrar de 3 em 3 meses, não esta limitado apenas 3 meses, Janeiro até Março, depois de Abril até Junho. Este limite de 3 em 3 meses é para melhor desempenho e performance da plataforma.

</details>


<details>
<summary>🔻4 - Pesquisa "Lupa":</summary>
<br>Após preencher os campos "DE" e "PARA" é necessário clicar na LUPA para atualizar as informações e aplicar o filtro do período incluído.
</details>


<details>
<summary>🔻5 - Média Avaliação:</summary>
<br>Calculo da média de avaliações realizadas no estabelecimento dentro do período "DE" e "PARA" incluído.
</details>


<details>
<summary>🔻6 - Total Solicitações:</summary>
<br>Calculo do total de solicitações que foram realizadas no estabelecimento dentro do período "DE" e "PARA" incluído. 

<br><em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Todos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>

</details>


<details>
<summary>🔻7 - % Sol. Concluídas:</summary>
<br>Calculo em % de todas as solicitações que foram CONCLUÍDAS (finalizadas) no estabelecimento dentro do período "DE" e "PARA" incluído. 

O calculo de % é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente concluídas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos porém desses 10 somente 7 foram concluídas. Dessa forma será apresentado somente 70%.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Concluídos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>

</details>


<details>
<summary>🔻8 - Qtde. Concluídas:</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram CONCLUÍDAS (finalizadas) no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente concluídas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 7 foram concluídas. Dessa forma será apresentado a informação de "7" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Concluídos" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details>

<details>
<summary>🔻9 - Qtde. Canceladas:</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram CANCELADAS no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente canceladas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 4 foram cancelados. Dessa forma será apresentado a informação de "4" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Canceladas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details>


<details>
<summary>🔻10 - Qtde. Pedidos Recusados:</summary>
<br>Informação referente a QUANTIDADE de solicitações que foram RECUSADAS no estabelecimento dentro do período "DE" e "PARA" incluído. 

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente recusadas. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações/Pedidos, porém desses 10 somente 2 foram recusados. Dessa forma será apresentado a informação de "2" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Recusados" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details>


<details>
<summary>🔻11 - Qtde. Solic. de Entregas:</summary>
<br>Este campo somente é apresentado caso o estabelecimento esteja com a opção de "Habilitado Entrega" selecionado pelo administrador da PLATAFORMA nas configurações do Estabelecimento.

<br>Informação referente a QUANTIDADE de solicitações de ENTREGA que foram feitas no estabelecimento dentro do período "DE" e "PARA" incluído.

As solicitações de Entrega são referente as entregas feitas pelos motoristas da PLATAFORMA.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Entregas > Todas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details>



<details>
<summary>🔻12 - Qtde. Solic. Entregas Finalizadas:</summary>
<br>Este campo somente é apresentado caso o estabelecimento esteja com a opção de "Habilitado Entrega" selecionado pelo administrador da PLATAFORMA nas configurações do Estabelecimento.

<br>Informação referente a QUANTIDADE de solicitações de ENTREGA que foram FINALIZADAS (status "Viagem Finalizada") no estabelecimento dentro do período "DE" e "PARA" incluído.

As solicitações de Entrega são referente as entregas feitas pelos motoristas da PLATAFORMA.

A verificação é feita com base em todas as solicitações já criadas e a quantidade de solicitações que foram realmente FINALIZADAS. 

<b><i>Por exemplo:</i></b> Caso tenham tido 10 Solicitações de Entregas, porém desses 10 somente 8 foram FINALIZADOS. Dessa forma será apresentado a informação de "8" no campo.

<em>Ao clicar no campo "Mais info" é direcionado para o menu "Pedidos Histórico > Entregas > Concluídas" já com o filtro "DE" e "PARA" selecionados no DASHBOARD onde é apresentado todas as solicitações realizadas.</em>
</details>


<details>
<summary>🔻13 - Indicadores Financeiros:</summary>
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

</details>

<details>
<summary>🔻14- Pedidos X Status:</summary>
<br> Ao expandir este campo será apresentado um gráfico em circulo mostrando a Quantidade de Pedidos em comparação ao Status do Pedido.

<img src="https://github.com/user-attachments/assets/cbe1bf86-2ea1-4563-ac00-01855330758e" width="500"/>

Por exemplo: Neste gráfico é possível verificar 4 status diferentes, entre eles "Cancelado pela Plataforma", "Cancelado pelo Estabelecimento", "Pedido Concluído" e "Pedido em Preparação". Ao colocar o indicador do mouse em cima da opção irá apresentar a quantidade de pedidos neste status.

</details>


<details>
<summary>🔻15 - Pedidos X Tipo Pagto:</summary>
<br> Ao expandir este campo será apresentado um gráfico em circulo mostrando a Soma dos valores dos Pedidos comparação ao Tipo de Pagamento utilizado.

<img src="https://github.com/user-attachments/assets/2cbc295d-3991-47c2-b7b7-abad5d078e18" width="500"/>

Por exemplo: Caso tenha Pedidos utilizando Dinheiro, outro com Cartão de Credito, serão apresentados neste gráfico. Ao colocar o indicador do mouse em cima de uma das opções irá apresentar a soma do valor de todos os pedidos neste tipo de pagamento.

</details>


<details>
<summary>🔻16 - Qtde Vendido X Categoria Produto:</summary>
<br> Ao expandir este campo será apresentado um gráfico em circulo mostrando a Quantidade de Produtos Vendidos em pedidos "FINALIZADOS" em comparação com a Categoria do Produto.

<img src="https://github.com/user-attachments/assets/0060097f-4cb7-4114-8d27-e315c63721ec" width="500"/>

Por exemplo: Neste gráfico é possível verificar apenas uma categoria sendo ela CARNE, porém caso tivesse no estabelecimento uma categoria de FRANGO que ocorreu venda no período, iria ser listado. Ao colocar o indicador do mouse em cima da opção irá apresentar a quantidade de produtos vendidos nesta categoria, no caso 4.
</details>



<details>
<summary>🔻17 - Valor Vendido X Categoria Produto:</summary>
<br> Ao expandir este campo será apresentado um gráfico em circulo mostrando o Valor SOMADO dos Produtos em pedidos "FINALIZADOS" em comparação com a Categoria do Produto.

<img src="https://github.com/user-attachments/assets/d30dc84a-3546-4b7a-a861-a4516c39fc7a" width="500"/>

Por exemplo: Neste gráfico é possível verificar apenas uma categoria sendo ela CARNE, porém caso tivesse no estabelecimento uma categoria de FRANGO que ocorreu venda no período, iria ser listado. Ao colocar o indicador do mouse em cima da opção irá apresentar o Valor SOMADO dos Produtos nesta categoria, no caso R$80,00 (R$20,00 por 4 produtos vendidos neste valor).
</details>



<details>
<summary>🔻18 - Pedidos X Estabelecimentos:</summary>
<br> Ao expandir este campo será apresentado um gráfico em circulo mostrando a Quantidade de Pedidos em de cada Estabelecimento.
<br><br> - <i><b>ATENÇÃO:</b></i> Este campo somente irá apresentar em caso do acesso estar sendo de uma ADMINISTRADOR DA EMPRESA.

<br><img src="https://github.com/user-attachments/assets/4370c95a-39e4-4e26-adf8-c94b97d28f5f" width="500"/>

</details>


<details>
<summary>🔻19 - Gráfico Totais de Pedidos:</summary>
<br> ~Em Desenvolvimento~
</details>

</details>


# Cadastros

O menu Lateral "CADASTROS" é o local onde o administrador poderá verificar as informações do seu estabelecimento, realizar a inclusão das configurações do Estabelecimento como os locais de atendimento, valores dos fretes, a configuração geral de todos os PRODUTOS que serão disponibilizados para que os usuários possam comprar e também o complementos que será possível incluir junto dos pedidos.


## Meu Cadastro

Neste menu é possível visualizar as informações referente ao cadastro do administrador, porém sendo apresentado informações diferentes para cada tipo de acesso:

<br><img src="https://github.com/user-attachments/assets/34d03383-937c-4d96-a66d-e59c56580b90" />
- ***Administrador da EMPRESA:*** No campo "Meu Cadastro" é apresentado as informações da EMPRESA. No campo "Estabelecimentos" é possível criar novos estabelecimentos ou editar os estabelecimentos criados nessa Empresa.

- ***Administrador do ESTABELECIMENTO:*** No campo "Meu Cadastro" é apresento as informações do próprio ESTABELECIMENTO.

⚠️ Nas configurações do estabelecimento é possível definir funcionalidades para AUTOMAÇÃO conforme wiki [Automação Estabelecimento](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-Automatização-Estabelecimento).

<details>
<summary>📌 Meu Cadastro 'Empresa'</summary>
<br>No administrador EMPRESA possui informações e ícones DIFERENTES do administrador de ESTABELECIMENTO, pois no acesso da EMPRESA é possível visualizar as informações SEPARADAS, sendo um menu destinado aos Administrador da EMPRESA e o outro para os Estabelecimentos.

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

</details><br>

</details>

<details>
<summary>📌Estabelecimento</summary>
<br>

Ao acessar o menu Cadastros > Estabelecimento, o administrador da EMPRESA terá acesso a cadastrar os estabelecimentos desejados ou ter acesso a lista de estabelecimentos já cadastrados, para editar as informações desejadas. Caso seja um administrador de Estabelecimento somente poderá editar as informações do seu próprio estabelecimento.

<details>
<summary>🔻Gravar Estabelecimento:</summary>

Para que o estabelecimento seja devidamente cadastrado o primeiro passo é preencher as informações dos campos abaixo conforme indicado na imagem/índice. 
  
<img src="https://github.com/user-attachments/assets/d512bad4-56f1-42fe-8491-b618b3d178b3" width="800"/>

1 - **Nome**: Informe aqui o Nome do estabelecimento que está sendo cadastrada.

2 - **Documento**: Informe o CNPJ referente ao estabelecimento que está sendo cadastrado.

3 - **E-mail**: Digite o e-mail do estabelecimento ou contato responsável por ele. O e-mail incluído neste campo será criado o primeiro administrador para o painel do estabelecimento.

4 - **Telefone**: Informe o Telefone referente ao estabelecimento.

5 - **Valor Mínimo Pedido**: Nesse campo é informado o valor mínimo para que o cliente possa realizar o pedido no estabelecimento.

6 - **Tempo Mínimo Pedido**:  Nesse campo é informado o tempo mínimo para que um pedido desse estabelecimento fique pronto para entrega.

7 - **Tempo Máximo Pedido**: Nesse campo é informado o tempo máximo para que um pedido desse estabelecimento fique pronto para entrega.

8 - **Tipo Estabelecimento**: Nesse campo é informado o tipo do estabelecimento, restaurante ou mercado.

9 - **Valor Limite Negativo Repasse**: Nesse campo será informado o valor limite que o estabelecimento pode ter em sua posse. Após ultrapassar o limite, o estabelecimento não conseguirá receber pedidos nos tipos de pagamento em posse do estabelecimento(dinheiro, pix para o estabelecimento etc).

10 - **Status**: Apresenta o status do estabelecimento.

11 - **Permite Retirar Pedido Balcão**: Nessa flag definimos se o estabelecimento aceita retirada ou somente entrega.

12 - **Validar/Habilitar**: (Campo exclusivo para ADM EMPRESA) Ao marcar informa que este estabelecimento está habilitado para receber pedidos.

13 - **Aberto?**: Nessa flag se o estabelecimento já está aberto. Caso desmarcado o mesmo está "fechado".

14 - **Foto**: Aqui definimos o logotipo do estabelecimento no aplicativo.

15 - **Banner**: Aqui definimos o banner do estabelecimento no aplicativo.

16- **Utiliza Alerta para Novo Pedido?**: Nessa flag definimos se ao receber um novo pedido o painel estabelecimento irá emitir um aviso sonoro.

</details>

<details>
<summary>🔻Conta Bancária:</summary>

<img src="https://github.com/user-attachments/assets/c912194e-a36e-4e9e-93f7-2473a715e097" width="600"/>


1 - **ID do Recebedor**: No caso de utilização do gateway de pagamento PAGARME por parte do estabelecimento, aqui iremos inserir o ID do Recebedor do estabelecimento ao realizar sua configuração.

2 - **Renda Média Mensal**: Aqui você pode inserir a Renda média mensal do estabelecimento caso queira ter essa informação para controle interno.

3 - **Status**: No caso de utilização do gateway de pagamento PAGARME por parte do estabelecimento, aqui teremos o status do recebedor (Aprovado ou não).

4 - **Nome Favorecido**: Informe aqui o nome do favorecido da conta vinculada ao estabelecimento.

5 - **CPF/CNPJ**: Informe o documento referente a conta bancária que está sendo cadastrada.

6 - **Banco**: Informe o banco da conta vinculada estabelecimento (Caso o banco não esteja na lista, é possível cadastrar o banco no menu Financeiro > Banco).

7 - **Agência**: Informe a agência da conta vinculada estabelecimento.

8 - **Núm. Conta**: Informe o número da conta vinculada estabelecimento.

9 - **Dígito**: Informe o dígito da conta vinculada estabelecimento

10 - **Tipo de Conta Bancária**: Informe o tipo da conta vinculada estabelecimento.

</details>

<details>
<summary>🔻Sócio Diretor:</summary>

<img src="https://github.com/user-attachments/assets/aacbd44b-5482-4581-b3ef-7fd77d93495d" width="700"/>

1 - **Nome**: Informe aqui o nome do responsável pelo estabelecimento.

2 - **CPF**: Informe o CPF do responsável pelo estabelecimento.

3 - **E-mail**: Digite o e-mail do responsável pelo estabelecimento.

4 - **Data de Nascimento**: Informe a data de nascimento do responsável pelo estabelecimento.

5 - **Telefone**: Informe o Telefone do responsável pelo estabelecimento.

</details>

<details>
<summary>🔻Administradores:</summary>

<img src="https://github.com/user-attachments/assets/44d420a4-7570-40b2-801b-284d2113aa38" width="700"/>

1 - **Nome**: Informe aqui o Nome do administrador que está sendo cadastrado.

2 - **Documento**: Informe o CPF/CNPJ do administrador que está sendo cadastrado.

3 - **E-mail**: Digite o e-mail do administrador que está sendo cadastrado. (Este e-mail será o login do administrador no painel do estabelecimento).

4 - **Status**: Informe aqui o Status do administrador, Ativo ou Inativo.

5 - **Senha**: Informe aqui a senha do administrador que está sendo cadastrado(Ao criar o cadastro, o administrador recebe um e-mail para criação da senha).

6 - **Operador**: Informe aqui se esse administrador terá acesso "Master" ou acesso somente de "Operador" no painel estabelecimento. 
O perfil de Operador é somente para visualização e funções básicas do painel estabelecimento. Já caso não marque essa opção, o administrador terá acesso para visualizar e alterar diversas informações no painel estabelecimento.

</details>

<details>
<summary>🔻Tipo de Pagamentos:</summary>

<img src="https://github.com/user-attachments/assets/ec6d2357-4354-44fc-bca5-6cfbf5a11bbd" width="700"/>

Nesse campo você deve selecionar quais são os tipos de pagamento aceitos pelo **estabelecimento**.

Após selecionar os tipos de pagamento, clique no botão **Gravar** para salvar as alterações. Caso esteja marcado como "Cinza", significa que o tipo de pagamento não foi habilitado pelo administrador do sistema para que o estabelecimento possa selecionar.

</details>

<details>
<summary>🔻Categorias:</summary>

Nesse menu você deve selecionar em qual ou quais categorias o estabelecimento se enquadra (Pizzaria, hamburgueria, farmácia, etc).

Após selecionar as categorias, clique no botão **Gravar** para salvar as alterações.

<img src="https://github.com/user-attachments/assets/1b81eac8-57e7-4655-92ee-63fdfdd9cba5" />
<img src="https://github.com/user-attachments/assets/dd2a85f1-0fde-47d8-80e4-b18def36f277" />

**OBS: Caso não localize o tipo de estabelecimento desejado, isso ocorre pois o administrador da plataforma não cadastrou esta Categoria, sendo necessário entrar em contato com o dono da plataforma para verificar a respeito.**

</details>

<details>
<summary>🔻Agenda:</summary>

<img  src="https://github.com/user-attachments/assets/c7871211-cd1b-4610-8a26-27072caeab41" />

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Dia da Semana**: Neste campo é selecionado o dia da semana, como "Domingo", "Segunda", "Terça", "Quarta", "Quinta", "Sexta" ou "Sábado" no qual será definido horário de funcionamento (ou se irá funcionar nesse dia)

3- **Ativo**: Nessa flag você define se o estabelecimento estará ativo naquele dia da semana.

4- **Hora Início**: Neste campo você define se o dia da semana será ativo ou não. Deixando o campo ativo em branco, você define que o estabelecimento não abre neste dia da semana.

5- **Hora Fim**: Digite o e-mail do administrador que está sendo cadastrado. (Este e-mail será o login do administrador no painel do estabelecimento).

6 - **Gravar**: Após informar os campos necessários, clique em "Gravar".

</details>

<details>
<summary>🔻Endereço:</summary>

Neste menu você deve inserir o endereço do estabelecimento. Ao realizar a busca pelo campo "Pesquisar Endereço" o sistema irá preencher automaticamente os campos assim que selecionar o endereço. Caso o sistema não encontre o endereço e/ou estejam faltando informações, você pode alterar manualmente os campos.(Exceto o ID e o Data/Hora Cadastro que são gerados automaticamente).

Após selecionar as categorias, clique no botão **Gravar** para salvar as alterações.

<img src="https://github.com/user-attachments/assets/f2f96e85-5124-4bf5-b185-ce6f4f20aa42" />

</details>


</details><br>

## Área Estabelecimento

<img src="https://github.com/user-attachments/assets/02b6f5c2-0964-473f-998a-f05450a63547" />

Aqui será o local onde poderá definir o local de atividade do estabelecimento (verde) e também o Raio de Entrega (circulo vermelho). Ao acessar o menu será apresentado duas informações, sendo a opção para criar uma "NOVA ÁREA ESTABELECIMENTO" (1) e a LISTA DE ÁREA ESTABELECIMENTO (2), podendo editar a já criada.

- ***OBS:*** Se já tiver uma ÁREA ESTABELECIMENTO criado a opção de "NOVA ÁREA ESTABELECIMENTO (1) não irá mais ser apresentado, podendo somente editar a já criada.

<img src="https://github.com/user-attachments/assets/ec0ab79b-f8b3-494f-9a0c-6fa8f97522a9" width="500" />
<img src="https://github.com/user-attachments/assets/c11cc437-ac10-481c-857c-e4a68956de6e"/>
<br>
<details>
<summary>📌Abaixo segue mais orientações sobre a configuração</summary>
<br>
Ao acessar a opção de "Nova Área Estabelecimento" será possível criar a Área de atividade do estabelecimento. As mesmas informações também são apresentadas caso esteja EDITANDO uma Área Estabelecimento que já foi criada e configurada anteriormente.

<img src="https://github.com/user-attachments/assets/424fac1b-466e-4688-ba5a-d21f9aa4640a" />

<img src="https://github.com/user-attachments/assets/fc09eb41-641d-4c8f-8cd4-6224fc2da2eb" width="500" />

<details>
<summary>🔻1 - Ativo:</summary>
<br>Está flag indica se está área do estabelecimento está ativa ou não, podendo atualizar o status quando desejar.
</details>

<details>
<summary>🔻2 - Nome:</summary>
<br>Nome da Área Estabelecimento, podendo incluir o nome para alguma Região ou até mesmo tenha criado para algum evento. Este nome é apenas informativo para o administrador.
</details>

<details>
<summary>🔻3 - Reposicionar:</summary>
<br>Ao acessar o menu será possível verificar o MAPA na parte inferior da tela, nele já será "pré-definido" uma ÁREA em "VERDE" centralizada no endereço definido para o estabelecimento. Está ÁREA VERDE é referente ao local onde o ESTABELECIMENTO será apresentado nos aplicativos de cliente, podendo expandir essa área verde através dos pontos destacados como "5", "6", "7" e também os pontos nas laterais das retas (indicado com a seta)
<br>
<details>
<summary>📌Exemplo no aplicativo:</summary>
<br>
Abaixo segue exemplo de como irá apresentar ao cliente caso ele esteja localizado dentro da Área Verde do Estabelecimento PEDRO PIZZA, utilizado como ponto central o MÁXI SHOPPING JUNDIAÍ (mesma "área verde" do print mais acima)
<table>
  <tr>
    <th colspan="2" align="center">DENTRO DA ÁREA</th>
  </tr>
  <tr>
  <tr>
    <th align="center">Local Cliente</th>
    <th align="center">Aplicativo</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/6660de2b-a3b4-4cae-8691-2cfc695573c2" width="400"/>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d5e128e8-7e90-4a78-9aff-c0ad22459dad" width="400"/>
    </td>
  </tr>
</table><br>

<table>
  <tr>
    <th colspan="2" align="center">FORA DA ÁREA</th>
  </tr>
  <tr>
  <tr>
    <th align="center">Local Cliente</th>
    <th align="center">Aplicativo</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0aa6140b-369d-4e56-921e-390e0b557cca" width="400"/>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b3b98a23-0809-4f86-9556-f0e70d444155" width="400"/>
    </td>
  </tr>
</table>

</details>
<br>
</details>

<details>
<summary>🔻4 - Editar Faixa Área:</summary>
<br> Ao clicar neste campo irá ser apresentado uma nova janela de configuração sendo neste local onde irá definir a Área de Entrega do estabelecimento e também o FRETE com base na distância do endereço do cliente.
- ***ATENÇÃO:*** É necessário para o funcionamento da ÁREA que SALVE a configuração de "TAXA E TEMPO".

<img width="572" height="390" alt="image" src="https://github.com/user-attachments/assets/6c38215f-2cdd-4573-b99a-004d57532ea4" />

<br>
<details>
<summary>📌1 MINHA ÁREA:</summary>
<br> Na primeira aba será possível verificar o campo de "MINHA ÁREA", nele poderá ser configurado o RAIO de entrega do estabelecimento, tendo como ponto central o endereço cadastrado no estabelecimento, cada "circulo vermelho" representa 1km de RAIO. No exemplo abaixo foi definido 5km de raio, dessa forma apresentando 5 círculos vermelhos em volta do endereço definido no estabelecimento.
<br>
<img src="https://github.com/user-attachments/assets/2b109a24-1147-46b6-8348-d0854bf32fb8" width="600"/>
<img src="https://github.com/user-attachments/assets/5e6257a4-3b7b-4acb-ab9d-8b95e5c4e9e1" width="400"/>
</details>

<details>
<summary>📌2 TAXA E TEMPO:</summary>
<br> Na segunda aba será possível verificar o campo de "TAXA E TEMPO", nele poderá ser configurado o tempo e o valor do frete separado para cada distância (raio), tendo efeito no valor de frente que será apresentado ao cliente com base no endereço que ele está.
<br>
<img src="https://github.com/user-attachments/assets/d764f54a-ad2d-4059-88be-01b063becbf4" width="400"/>

- ***Exemplo***: Caso o cliente esteja localizado a 1km do estabelecimento o valor do frete será de R$2,00 e o tempo de entrega levará em consideração o tempo do pedido (configurado na aba superior do painel estabelecimento) + Tempo de Entrega. Ou seja, se o tempo mínimo definido para o PEDIDO for de 20 minutos e o tempo mínimo da ENTREGA for de 10 minutos irá apresentar ao cliente 30 minutos no aplicativo.

<img src="https://github.com/user-attachments/assets/5861a0fb-db9a-4b53-803c-446934b65045" width="600"/>
</details>

</details>

</details>

</details>


## Cardápio

No menu "Cadastros > Cardápio" é o local onde poderá realizar toda a criação dos produtos que ficarão disponíveis em seu Estabelecimento, podendo criar Categorias Principais, Subcategorias e organizar a apresentação dos produtos no aplicativo conforme as definições das Categorias. 

Nos menus mais abaixo é possível configurar de forma separada alguns campos presente no menu 'Cardápio', porém neste menu você consegue realizar a criação/configuração de todos os campos.

<img src="https://github.com/user-attachments/assets/52d05c88-ac00-41fc-9113-0616460e36c8" />

Ao acessar o menu pela primeira vez será apresentado um menu "vazio" somente com as informações do print abaixo, sendo necessário clicar em "Adicionar Categoria" para iniciar a criação de uma Nova Categoria.

<img src="https://github.com/user-attachments/assets/680437d4-e8fa-463a-995e-81611a4ed7b2"  width="800"/>

<img src="https://github.com/user-attachments/assets/e5fa9f0c-7744-4d31-9a6e-74fedc94209c" width="800"/>

<details>
<summary>📌Gravar Categoria dos Produtos:</summary>
<br>

<details>
<summary>🔻1 - Descrição:</summary>
<br> Campo destinado para o nome da Categoria.
</details>

<details>
<summary>🔻2 - Observação:</summary>
<br> Local para que o administrador possa colocar algumas informações sobre a categoria.
</details>

<details>
<summary>🔻3 - Categoria Produto Pai:</summary>
<br> Caso está nova categoria seja a PRINCIPAL (PAI) não precisa definir nenhuma informação neste campo. Caso queira vincular a nova categoria dentro de OUTRA, sendo essa nova a categoria SECUNDARIA (FILHO) é possível vincular ela dentro de uma categoria PAI.
OBS: No sistema é possível criar diversas categorias em até 3 níveis diferentes. Sendo: 
- "Categoria PAI" -> "Categoria FILHO" -> "SubCategoria".

Exemplo: 
- Categoria PAI = Hamburguer. 
- Categoria FILHO = Carne e Frango. Precisa definir neste campo a Categoria PAI (Hamburguer).
- SubCategoria = Carne Vegana, Carne Bovina e Carne Suína.

A distribuição e visualização das categorias no aplicativo do cliente irá seguir conforme print de exemplo abaixo:
-> CATEGORIA PAI = "HAMBURGUER" (em azul escuro).
-> CATEGORIA FILHO = "CARNE" (em azul claro).
-> SUBCATEGORIA = "CARNE VEGANA", "CARNE BOVINA" e "CARNE SUÍNA". (em verde).

<img src="https://github.com/user-attachments/assets/34e044c7-96cc-4370-92c9-23ca3d1f1992" width="530"/>
</details>

<details>
<summary>🔻4 - Ativo:</summary>
<br> Define se a categoria estará ativa e apresentará ao cliente, ou não.
</details>

<details>
<summary>🔻5 - Promoção (Exclusivo Mercado):</summary>
<br> Ao selecionar está flag não é mais necessário vincular produtos para está categoria, todos os produtos que forem criados com Promoção pelo estabelecimento será listado também nesta categoria no aplicativo do cliente..
</details>

<details>
<summary>🔻6 - Foto (Exclusivo Mercado):</summary>
<br> Neste local é possível incluir a foto referente a Categoria, sendo apresentado na parte superior do aplicativo do cliente para filtrar entre as categorias com uma imagem.
</details>

</details>
<br>
Após a criação das Categorias é possível dentro de cada categoria realizar a criação (ou não) dos PRODUTOS. Basta expandir a Categoria através da Seta em "Azul" e clicar em "Adicionar Item".

<img src="https://github.com/user-attachments/assets/ac141f9a-5095-44dd-a38f-cbe247fa8012"/>

<details>
<summary>📌Gravar Produto:</summary>
<br> Ao clicar em "Adicionar Item" será aberto uma nova tela apresentando algumas informações para o cadastro desse produto. Abaixo segue cada aba para configuração:

<details>
<summary>🔻1 - Produto:</summary>
<br><img src="https://github.com/user-attachments/assets/b0f863ac-5570-4e96-b87c-834023aa6a76" width="700"/>

1 - **Categoria:** Neste campo é apresentado a categoria que o produto será adicionado.

2 - **Foto:** Neste local é possível incluir a imagem do produto. Recomendado a inclusão de um arquivo no tamanho de 512kbytes (KB) ou 0,512megabyts (MB).

3 - **Nome:** O nome do Produto.

4 - **Descrição:** Neste campo é possível incluir as informações do produto, informando todos os ingredientes que possuem nele (por exemplo).

5 - **Preço de Venda:** Preço que será cobrado por este produto. (Este é o valor que irá apresentar no aplicativo do cliente).

6 - **Valor do Custo:** Valor que custa este produto para o estabelecimento (apenas informativo e para administração do estabelecimento).

7 - **Peso (g):** Este local é possível o estabelecimento incluir quantos gramas possui o item, apenas informativo (este campo não mostra no aplicativo do cliente)

8 - **Ativo:** Ao marcar o produto estará ativo, sendo listado no aplicativo do cliente. Ao desmarcar o produto estará inativo, não sendo mais listado no aplicativo do cliente.

9 - **Exibe Obs:** Ao deixar está opção marcada irá permitir que o CLIENTE possa incluir uma observação ao selecionar este produto, como por exemplo informar que deseja que tire algum ingrediente especifico. 

<img src="https://github.com/user-attachments/assets/5ff79914-13f0-4549-bad5-f39d9da3e622" width="500"/>

10 - **Sugerir no Carrinho:** Ao marcar este campo o produto poderá ser apresentado como sugestão para ser adicionado junto a OUTRO produto na etapa de "Carrinho" do cliente.

<img src="https://github.com/user-attachments/assets/46b13831-f2b3-48ed-b965-76a3eba275f7" width="500"/>

11 - **Aviso Sobre Estoque Mínimo (Exclusivo Mercado)**: Ao marcar está opção é possível realizar a configuração dos dois outros campos "12" e "13".

12 - ** Quantidade Estoque (Exclusivo Mercado)** Neste campo é possível informar a quantidade que possui do produto no estoque, ao definir com 10 por exemplo, significa que possui 10 produtos no estoque. Este NÃO É UM IMPEDITIVO do cliente poder ou não criar o pedido para este produto (caso já tenha acabado o estoque). Precisará que o administrador no momento de aceitar o pedido realize o Aceite ou não do pedido do cliente (caso não tenha mais estoque).

13 - **Quantidade Estoque Mínimo (Exclusivo Mercado)** Neste campo é possível definir a quantidade de estoque do produto onde irá ocorrer o aviso ao paineladmin durante o pedido. Por exemplo, caso defina neste local "5" significa que deseja que quando o produto tiver apenas 5 no estoque, gere um aviso durante o pedido do cliente para avisar que o produto ficará abaixo do estoque mínimo, assim o estabelecimento podendo se organizar a respeito.

14 - **Percentual Desconto:** Este campo é o valor de desconto que será aplicado para este produto, caso esteja com alguma promoção no momento. Ao incluir neste campo por exemplo 10,00 seria equivalente a 10%, ou seja, um produto que está configurado com "Preço de Venda = R$20,00" e tenha sido incluído um "Percentual Desconto = 10,00 (%)" o valor que será cobrado do cliente será de R$18,00 apresentando para ele que o item está com desconto.

<img src="https://github.com/user-attachments/assets/258d45d2-56ae-46cd-ae17-0f5e03f0e2a5" width="500"/>

15 - **Qual tamanho da fome desse item:** Neste campo é possível definir quantas pessoas este produto serve, podendo deixar sem informar ou também selecionar até 4 pessoas. Apresentando a informação junto aos detalhes do produto.
<br>
</details>

<details>
<summary>🔻2 - Classificação:</summary>
<br> Nesta aba é possível incluir a classificação do produto para auxiliar o cliente no momento do pedido. As classificações já são pré-definidas, não sendo possível criar novas. Caso não marque nenhuma opção, não será apresentado no aplicativo do cliente.

<br><img src="https://github.com/user-attachments/assets/a54f6338-ae17-4ff3-8af7-38a2122727b2" width="700"/>

Ao marcar uma (ou mais) opções será possível o cliente verificar logo abaixo do nome do produto

<img src="https://github.com/user-attachments/assets/ccfe4ab9-0395-42a4-8dc0-d0de4b14a43f" width="500"/>


</details>

<details>
<summary>🔻3 - Complemento (Exclusivo Restaurante):</summary>
<br> Está aba é o local onde poderá vincular os complementos que o cliente poderá adicionar no pedido.
- <b>OBS:<b> Estes complementos precisam estar previamente cadastrados no sistema.

<img src="https://github.com/user-attachments/assets/7fe5bc97-16b7-447a-a38d-617fc44c4586"/>

1 - **Possui Complemento:** Neste campo é possível definir se o produto irá possuir complemento (marcando com a informação em VERDE) ou se ele não terá complemento (marcando a informação em VERMELHO). Ao deixar ativo será apresentado as demais opções.

2 - **Grupo de Complementos:** Para o cadastro de Complementos no produto é possível incluir direto um Grupo de Complementos já criados, assim adicionando todos os complementos de uma só vez. Após selecionar o grupo de complementos precisa marcar a opção "Vincular Complementos" (8).
- Por exemplo: Caso crie um Grupo de Complementos para HAMBURGUER com "Alface", "Tomate" etc, assim ao adicionar o grupo de complementos irá incluir todos já ao produto.

3 - **Cadastrar Novo Grupo de Complementos:** Caso não possua um grupo criado, ou queira criar novos, basta clicar nesta opção será direcionado para o menu de criação de um Grupo de Complementos. Segue link para mais explicações: ([Grupo de Complementos](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-‐-Painel-Estabelecimento#grupo-de-complementos))

4 - **Recarregar Grupos:** Caso realize o cadastro de um novo Grupo de Complementos e não tenha atualizado a pagina de Cardápio poderá clicar nesta opção assim atualizando as informações.

5 - **Complementos:** Neste local é possível selecionar um Complemento especifico cadastrado no estabelecimento. Após selecionar o complemento precisa marcar a opção "Vincular Complementos" (8).

6 - **Cadastrar Novo Complementos:** Caso não possua um Complemento criado, ou queira criar novos, basta clicar nesta opção será direcionado para o menu de criação de Complementos. Segue link para mais explicações: ([Complementos](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-‐-Painel-Estabelecimento#complementos))

7 - **Recarregar Complementos:** Caso realize o cadastro de um novo Complementos e não tenha atualizado a pagina de Cardápio poderá clicar nesta opção assim atualizando as informações.

8 - **Vincular Complementos ao Produto:** Após selecionar um Grupo de Complementos ou apenas um Complemento, é necessário clicar nesta opção para assim vincular ao produto, podendo após isso definir o complemento como "Ativo" ou "Inativo".

9 - **Mudar Ordem dos Complementos:** Após possuir os complementos vinculados ao produto é possível alterar a ordem que irá apresentar ao cliente no momento do pedido, podendo definir se deseja, por exemplo, que o Alface apresente na primeira opção etc.

<img src="https://github.com/user-attachments/assets/f6844d0b-c078-4d10-bc30-86d54f30ef71"/>

<img src="https://github.com/user-attachments/assets/abe902a7-073a-4b28-b758-d433c7d6c30d" />



</details>

<details>
<summary>🔻4 - Disponibilidade:</summary>
<br> Está aba é possível definir a disponibilidade do produto, se será um produto frequente ou um produto disponível apenas por um período.

<img src="https://github.com/user-attachments/assets/e1810d1b-4718-41c5-bca2-f44cd047b557" />

1 - **Produto Sempre Disponível?:** Ao selecionar está opção o produto sempre será listado no aplicativo do cliente. Ao deixar desmarcado precisará definir o Mês, dia da Semana e horário de disponibilidade do produto.

2 - **Mês:** Neste campo é definido o mês que será configurado a disponibilidade do produto.

3 - **Dia da Semana:** Neste campo é definido o dia da Semana (Domingo, Segunda, Terça, Quarta, Quinta, Sexta e Sábado) que será configurado a disponibilidade do produto. Caso queira todos os dias da semana precisa configurar separadamente todos os dias e horários.

4 - **Horário Início AM:** Neste local você pode informar o horário de inicio da parte da MANHÃ que deseja que o produto esteja disponível. Caso configurado neste campo 02:00 e o cliente acesse as 2hrs da Manhã esse produto estará disponível.

5 - **Horário Fim AM:** Neste local você pode informar o horário de fim da parte da MANHÃ que deseja que o produto esteja disponível. Caso configurado neste campo 11:00 e o cliente acesse depois 11hrs da Manhã esse produto não estará mais disponível.

6 - **Horário Início PM:** Neste local você pode informar o horário de inicio da parte da TARDE/NOITE que deseja que o produto esteja disponível. Caso configurado neste campo 13:00 e o cliente acesse as 13hrs da TARDE/NOITE esse produto estará disponível.

7 - **Horário Fim PM:** Neste local você pode informar o horário de fim da parte da TARDE/NOITE que deseja que o produto esteja disponível. Caso configurado neste campo 18:00 e o cliente acesse depois 18hrs da TARDE/NOITE esse produto não estará mais disponível.

8 - **Ativo:** Define se está configuração de Disponibilidade será aplicada ou não.

9 - **Editar:** Ao clicar é possível editar a Disponibilidade já configurada.

10 - **Excluir:** Ao clicar é possível excluir a Disponibilidade já configurada.

</details>

</details>


<br>
<details>
<summary>📌Exemplo de configuração 1:</summary>
<br>
<img src="https://github.com/user-attachments/assets/14044498-ed96-47b7-9b35-15a3c8a994a9" width="500" />

Neste exemplo foi criado um estabelecimento de LACHES, com uma estrutura de categorias e produtos semelhante ao "mapa mental" acima, nele foi criado 3 Categorias principais (Categorias Pai):

- ***"Hamburguer", "Lanche Natural" e "Bebidas"***.

Essas sendo as categorias de destaque que irão apresentar com um texto maior e mais chamativo, em seguida dentro de cada categoria é possível configurar as categorias Filhos, no caso desse exemplo foi criado somente dentro da Categoria Pai "Hambuguer":

- ***"Carne" e "Frango"***.

Em seguida foi criado os PRODUTOS, sendo eles destinados dentro de sua respectiva CATEGORIA PAI e CATEGORIA FILHO.

- ***OBS 1:*** Como foi criado 2 CATEGORIA FILHOS (Carne e Frango) para separação dos HAMBURUGER, os PRODUTOS foram todos cadastrados somente dentro das CATEGORIAS FILHOS, não foi realizado nenhum cadastro dentro da CATEGORIA PAI.

- ***OBS 2:*** Nada impede que realize a criação de CATEGORIA FILHO para separação das BEBIDAS, por exemplo "Refrigerante", "Suco" etc. Está configuração de Categorias disponibiliza a flexibilidade de cadastro caso desejar para melhor organização e apresentação aos clientes.

<details>
<summary>🔻Exemplo da configuração dentro do PAINEL ESTABELECIMENTO:</summary>
<br>
<img src="https://github.com/user-attachments/assets/c90e97b1-6dd3-4a75-a90c-96c7121eb75c" width="1000"/><br>
<img src="https://github.com/user-attachments/assets/e3a3cf23-fc92-430f-8cbe-e63e70e226a8" width="1000"/><br>
<img src="https://github.com/user-attachments/assets/5ed61b0f-3ff2-44f3-b78a-8cde6c2eb1a4" width="1000"/><br>
<img src="https://github.com/user-attachments/assets/fb6a56ec-755a-4a4d-94e2-9537e3fc4fad" width="1000"/>
</details>

<details>
<summary>🔻Exemplo de apresentação no APLICATIVO:</summary>
<br>
<img src="https://github.com/user-attachments/assets/edcb974e-0678-4890-a00e-c140c90a9a7a" width="400"/>
<img src="https://github.com/user-attachments/assets/28d04545-49d4-4bed-9398-791d9e9dea55" width="700"/>
</details>

</details>

<br>
<details>
<summary>📌Exemplo de configuração 2:</summary>
<br> 
<img src="https://github.com/user-attachments/assets/2c5bef0c-63bf-4605-ac31-5d17abe0da69" width="700"/>

Neste exemplo foi criado um estabelecimento de PIZZA, com uma estrutura de categorias e produtos semelhante ao "mapa mental" acima, nele foi criado 1 Categoria principal (Categorias Pai) com 3 produtos:

- *** PIZZA GRANDE => "Pizza Inteira", "Pizza 2 Sabores" e "Pizza 3 Sabores"***.

Essas sendo as categorias de destaque que irão apresentar com um texto maior e mais chamativo, porém foi configurado o valor de cada categoria como R$0,00 pois o valor delas será calculado dentro dos COMPLEMENTOS configurados, assim sendo criado 3 Grupos de Complementos diferentes, com cada uma possuindo 3 complementos de mesmo nome.

- *** Grupo de Complementos = "Pizza Inteira", "Pizza 2 Sabores" e "Pizza 3 Sabores***.
- *** Complemento = "Mussarela", "Frango com Catupiry" e "Calabresa"***.

<details>
<summary>🔻Exemplo da configuração dentro do PAINEL ESTABELECIMENTO:</summary>
<br>
<img src="https://github.com/user-attachments/assets/67f4f234-8f5d-4da6-ab3a-f5ec23a143ec" width="1000"/>
<img src="https://github.com/user-attachments/assets/2cf44998-ddf3-4957-ad2c-5e8caa8b3975" width="1000"/>
<img src="https://github.com/user-attachments/assets/442b0da9-4039-44c7-9f13-830af0c0543b" width="1000"/>


</details>

<details>
<summary>🔻Exemplo de apresentação no APLICATIVO:</summary>
<br>
<img src="https://github.com/user-attachments/assets/3824b28a-79b4-4330-af73-416e2d2db1a6" width="500"/>
<img src="https://github.com/user-attachments/assets/90755fcd-ee6e-452a-9b62-31b7ee727b19" width="500"/>
<img src="https://github.com/user-attachments/assets/a24cd168-75cd-45f1-ad0b-5479a7ab2e6c" width="500"/>
<img src="https://github.com/user-attachments/assets/f54c3597-3759-4b28-9e09-e66824405af9" width="500"/>


</details>

</details>

💡 Para verificar a configuração simplificada do Cardápio basta acessar o link: LINK

## Categoria Produtos

No menu "Cadastros > Categoria Produtos" é o local onde poderá realizar a criação das categorias dos produtos que ficarão disponíveis em seu Estabelecimento. Este menu diferente do menu 'Cadastros > Cardápios' será possível somente criar as categorias, sem nenhuma outra configuração adicional, ou seja, somente "Categoria Pai", "Categoria Filho" e "SubCategoria".

<img src="https://github.com/user-attachments/assets/a4ca2f37-0c5b-4442-b8b2-17fcb355872f" />

Ao acessar o menu será possível realizar a gravação da categoria, edição ou exclusão de categorias já criadas.

<img src="https://github.com/user-attachments/assets/2d15eba5-7818-4311-8351-d871353a8572" width="900"/>

<img src="https://github.com/user-attachments/assets/fbf96049-dd98-4bc4-b32a-73b3e0bdc752" width="900"/>

<details>
<summary>📌Gravar Categoria dos Produtos:</summary>
<br> 

1 - **Descrição:** Campo destinado para o nome da Categoria.

2 - **Observação:** Local para que o administrador possa colocar algumas informações sobre a categoria.

3 - **Categoria Produto Pai:** Caso está nova categoria seja a PRINCIPAL (PAI) não precisa definir nenhuma informação neste campo. Caso queira vincular a nova categoria dentro de OUTRA, sendo essa nova a categoria SECUNDARIA (FILHO) é possível vincular ela dentro de uma categoria PAI.
OBS: No sistema é possível criar diversas categorias em até 3 níveis diferentes. Sendo: 
🔻Exemplo:
- "Categoria PAI" -> "Categoria FILHO" -> "SubCategoria"
- Categoria PAI = Hamburguer. 
- Categoria FILHO = Carne e Frango. Precisa definir neste campo a Categoria PAI (Hamburguer).
- SubCategoria = Carne Vegana, Carne Bovina e Carne Suína.

A distribuição e visualização das categorias no aplicativo do cliente irá seguir conforme print de exemplo abaixo:
-> CATEGORIA PAI = "HAMBURGUER" (em azul escuro).
-> CATEGORIA FILHO = "CARNE" (em azul claro).
-> SUBCATEGORIA = "CARNE VEGANA", "CARNE BOVINA" e "CARNE SUÍNA". (em verde).

<img src="https://github.com/user-attachments/assets/34e044c7-96cc-4370-92c9-23ca3d1f1992" width="400"/>

4 - **Ativo:** Define se a Categoria estará ativa ou não. Caso seja uma Categoria PAI e deixe DESMARCADO está opção, tanto a Categoria Filho quanto a SubCategoria deixarão de ser listadas para o cliente.

5 - **Foto:** Ao incluir uma Foto neste campo da CATEGORIA PAI irá apresentar a imagem no aplicativo para que o cliente possa selecionar e se direcionar a categoria em questão.

- ***OBS***: Somente irá apresentar as imagens caso possua uma quantidade de Categorias PAI com foto maior que Categorias PAI sem foto. Exemplo: 3 categorias configuradas, sendo apenas 1 com foto, não irá listar as imagens no aplicativo. Caso possua 2 com imagem, dessa forma irá apresentar no aplicativo do cliente.

<img src="https://github.com/user-attachments/assets/9b08361b-48ef-4b1a-9eba-3f3ccbfdf37e" width="400"/>

6 - **Lista de Categorias dos Produtos:** Neste local é possível verificar a lista de todas as categorias já criadas e também se possui o vinculo com outra categoria.

7 - **Mudar Ordem das Categorias:** Este campo é possível alterar a ordem que irá apresentar as categorias aos clientes.

8 - **Editar:** Ao clicar neste botão poderá editar uma categoria já criada no sistema.

9 - **Excluir:** Ao clicar neste botão poderá Excluir uma categoria, caso não seja identificado vínculos com outras tabelas.

</details>

## Grupo de Complementos

Neste menu é possível realizar a criação de GRUPOS DE COMPLEMENTOS que poderão ser vinculados a um produto, para que o cliente possa após escolher o produto realizar a inclusão de complementos ou retirada.

- ***ATENÇÃO 1:*** Campo exclusivo para estabelecimentos do tipo RESTAURANTE.

<img src="https://github.com/user-attachments/assets/044c3e4c-8745-4561-962c-2f7b35ead0a5" />


<img src="https://github.com/user-attachments/assets/c7073e1e-462d-4471-9df1-d4ed97cc12ee" />

<details>
<summary>📌Gravar Grupo de Complementos:</summary>
<br>

1 - **Nome:** Nome de identificação do grupo de complementos e a forma que irá apresentar no aplicativo do cliente durante o pedido.

2 - **Quantidade Mínima:** Informa a quantidade mínima de complementos que podem ser selecionadas neste grupo pelo cliente.

3 - **Quantidade Máxima:** Informa a quantidade máxima de complementos que podem ser selecionados neste grupo pelo cliente.

4 - **Ativo:** Está flag sinaliza se o grupo de complementos está ativo ou não.

5 - **Obrigatório:** Ao marcar é obrigatório que o usuário selecione algum complemento dentro do grupo para seguir com o pedido.

6 - **Remover Ingrediente:** Ao marcar indica que o grupo de complementos será listado para que o cliente possa REMOVER os complementos desejados. Exemplo: Tomate, Alface etc.

7 - **Editar:** Ao clicar neste campo será possível editar um grupo de complementos já existente.

8 - **Excluir:** Ao clicar neste campo será possível excluir um grupo de complementos já existente. Porém caso este grupo de complementos possua vinculo com outras tabelas não será possível excluir.

***Exemplo:*** Com 2 grupos de complementos, sendo:

- 1 Grupo normal, podendo incluir de 0 a 6 complementos adicionais.
- 2 Grupo com a flag de "Remover" ativo, podendo o usuário selecionar de 0 a 6 complementos, como o "Tomate", para remover.

<img src="https://github.com/user-attachments/assets/954e8fb5-4e1c-4e55-a526-d418f693ae27" />


</details><br>

## Complementos

Neste menu é possível realizar a criação dos COMPLEMENTOS que poderão ser adicionados a um produto pelo cliente.

<img src="https://github.com/user-attachments/assets/2c850cb1-b6cd-4e28-8d8e-1479624bbd25" />

- ***ATENÇÃO 1:*** Campo exclusivo para estabelecimentos do tipo RESTAURANTE.

- ***ATENÇÃO 2:*** Somente é possível realizar a criação de um COMPLEMENTO caso possua pelo menos 1 GRUPO DE COMPLEMENTO criado, não sendo possível ter um complemento sem vinculo com o grupo de complementos.

<img src="https://github.com/user-attachments/assets/c7716338-c552-4dc4-88af-ae99f68757d4" width="1000"/>
<img src="https://github.com/user-attachments/assets/892f2e80-30b2-4651-b563-0cdd2d1b4e34" width="1000"/>


<details>
<summary>📌Gravar Complementos:</summary>
<br>

1 - **Nome:** Nome do Complemento para identificação do cliente e do estabelecimento. Exemplo: "Tomate", "Hamburguer" etc.

2 - **Descrição:** Neste campo é possível descrever um pouco sobre o complemento, está informação irá ser apresentada abaixo do complemento para que o cliente possa visualizar.

3 - **Ativo:** Define se o complemento estará disponível para selecionar (caso marcado) ou indisponível para ser selecionado (caso desmarcado).

4 - **Preço:** Este será o valor de custo do complemento. Caso possua um complemento "Tomate" no valor de R$2,00 e o cliente possa incluir mais de um desse mesmo complemento irá somar, ou seja, ao selecionar um adicional de 3 tomates irá totalizar um aumento de R$6,00 no pedido.

5 - **Valor Custo:** Meramente informativo ao estabelecimento para identificar os custos que possui com este produto para verificar o preço a ser cobrado (caso desejar).

6 - **Percentual Desconto:** Este campo é o valor de desconto que será aplicado para este Complemento, caso esteja com alguma promoção no momento. Ao incluir neste campo por exemplo 10,00 seria equivalente a 10%, ou seja, um Complemento que está configurado com "Preço de Venda = R$2,00" e tenha sido incluído um "Percentual Desconto = 10,00 (%)" o valor que será cobrado do cliente será de R$1,80 apresentando para ele que o item está com desconto.

7 - **Quantidade Limite:** Neste campo é possível definir quantas vezes o cliente pode selecionar para adicionar o complemento. Caso configure no Complemento "Hamburguer" a quantidade limite de 3, o cliente somente poderá adicionar 3 hamburgueres.

8 - **Grupo Complemento:** (OBRIGATÓRIO) Para incluir o complemento é necessário definir qual o Grupo de Complementos que ele será vinculado.

9 - **Foto:** A imagem do complemento.

10 - **Editar:** Ao clicar neste campo será possível editar o complementos já existente.

11 - **Excluir:** Ao clicar neste campo será possível excluir o complementos já existente. Porém caso este complemento possua vinculo com outras tabelas não será possível excluir.


</details>

## Produtos

Neste menu "Cadastros > Produtos" semelhante ao menu 'Castros > Cardápio', é possível realizar a criação de produtos para o estabelecimento de forma separada. 

<img src="https://github.com/user-attachments/assets/c69fbae1-7fd7-409b-a753-bb04a01de5f1" />

<img src="https://github.com/user-attachments/assets/8c2cdf34-7b4b-4c5a-a609-4b61278ba27f" />

<details>
<summary>📌Gravar Produto:</summary>


<br><summary>🔻1 - Produto:</summary>

1 - **Nome:** O nome do Produto.

2 - **Preço de Venda:** Preço que será cobrado por este produto. (Este é o valor que irá apresentar no aplicativo do cliente).

3 - **Valor do Custo:** Valor que custa este produto para o estabelecimento (apenas informativo e para administração do estabelecimento).

4 - **Percentual Desconto:** Este campo é o valor de desconto que será aplicado para este produto, caso esteja com alguma promoção no momento. Ao incluir neste campo por exemplo 10,00 seria equivalente a 10%, ou seja, um produto que está configurado com "Preço de Venda = R$20,00" e tenha sido incluído um "Percentual Desconto = 10,00 (%)" o valor que será cobrado do cliente será de R$18,00 apresentando para ele que o item está com desconto.

5 - **Peso (g):** Este local é possível o estabelecimento incluir quantos gramas possui o item, apenas informativo (este campo não mostra no aplicativo do cliente)

6 - **Ativo:** Ao marcar o produto estará ativo, sendo listado no aplicativo do cliente. Ao desmarcar o produto estará inativo, não sendo mais listado no aplicativo do cliente.

7 - **Exibe Obs:** Ao deixar está opção marcada irá permitir que o CLIENTE possa incluir uma observação ao selecionar este produto, como por exemplo informar que deseja que tire algum ingrediente especifico. 

<img src="https://github.com/user-attachments/assets/5ff79914-13f0-4549-bad5-f39d9da3e622" width="500"/>

8 - **Sugerir no Carrinho:** Ao marcar este campo o produto poderá ser apresentado como sugestão para ser adicionado junto a OUTRO produto na etapa de "Carrinho" do cliente.

<img src="https://github.com/user-attachments/assets/46b13831-f2b3-48ed-b965-76a3eba275f7" width="500"/>

9 - **Aviso Sobre Estoque Mínimo (Exclusivo Mercado)**: Ao marcar está opção é possível realizar a configuração dos dois outros campos "12" e "13".

10 - ** Quantidade Estoque (Exclusivo Mercado)** Neste campo é possível informar a quantidade que possui do produto no estoque, ao definir com 10 por exemplo, significa que possui 10 produtos no estoque. Este NÃO É UM IMPEDITIVO do cliente poder ou não criar o pedido para este produto (caso já tenha acabado o estoque). Precisará que o administrador no momento de aceitar o pedido realize o Aceite ou não do pedido do cliente (caso não tenha mais estoque).

11 - **Quantidade Estoque Mínimo (Exclusivo Mercado)** Neste campo é possível definir a quantidade de estoque do produto onde irá ocorrer o aviso ao paineladmin durante o pedido. Por exemplo, caso defina neste local "5" significa que deseja que quando o produto tiver apenas 5 no estoque, gere um aviso durante o pedido do cliente para avisar que o produto ficará abaixo do estoque mínimo, assim o estabelecimento podendo se organizar a respeito.

<img src="https://github.com/user-attachments/assets/258d45d2-56ae-46cd-ae17-0f5e03f0e2a5" width="500"/>

12 - **Descrição:** Neste campo é possível incluir as informações do produto, informando todos os ingredientes que possuem nele (por exemplo).

13 - **Foto:** Neste local é possível incluir a imagem do produto. Recomendado a inclusão de um arquivo no tamanho de 512kbytes (KB) ou 0,512megabyts (MB).

14 - **Qual tamanho da fome desse item:** Neste campo é possível definir quantas pessoas este produto serve, podendo deixar sem informar ou também selecionar até 4 pessoas. Apresentando a informação junto aos detalhes do produto.

15 - **Categoria:** Neste campo é apresentado a categoria que o produto será adicionado.




<br><summary>🔻2 - Classificação:</summary>

Neste local é possível incluir a classificação do produto para auxiliar o cliente no momento do pedido. As classificações já são pré-definidas, não sendo possível criar novas. Caso não marque nenhuma opção, não será apresentado no aplicativo do cliente.

<img src="https://github.com/user-attachments/assets/a54f6338-ae17-4ff3-8af7-38a2122727b2" width="700"/>

Ao marcar uma (ou mais) opções será possível o cliente verificar logo abaixo do nome do produto

<img src="https://github.com/user-attachments/assets/ccfe4ab9-0395-42a4-8dc0-d0de4b14a43f" width="500"/>

<br><summary>🔻3 - Complemento (Exclusivo Restaurante):</summary>

Este é o local onde poderá vincular os complementos que o cliente poderá adicionar no pedido.
- <b>OBS:<b> Estes complementos precisam estar previamente cadastrados no sistema.

<img src="https://github.com/user-attachments/assets/7fe5bc97-16b7-447a-a38d-617fc44c4586"/>

1 - **Possui Complemento:** Neste campo é possível definir se o produto irá possuir complemento (marcando com a informação em VERDE) ou se ele não terá complemento (marcando a informação em VERMELHO). Ao deixar ativo será apresentado as demais opções.

2 - **Grupo de Complementos:** Para o cadastro de Complementos no produto é possível incluir direto um Grupo de Complementos já criados, assim adicionando todos os complementos de uma só vez. Após selecionar o grupo de complementos precisa marcar a opção "Vincular Complementos" (8).
- Por exemplo: Caso crie um Grupo de Complementos para HAMBURGUER com "Alface", "Tomate" etc, assim ao adicionar o grupo de complementos irá incluir todos já ao produto.

3 - **Cadastrar Novo Grupo de Complementos:** Caso não possua um grupo criado, ou queira criar novos, basta clicar nesta opção será direcionado para o menu de criação de um Grupo de Complementos. Segue link para mais explicações: ([Grupo de Complementos](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-‐-Painel-Estabelecimento#grupo-de-complementos))

4 - **Recarregar Grupos:** Caso realize o cadastro de um novo Grupo de Complementos e não tenha atualizado a pagina de Cardápio poderá clicar nesta opção assim atualizando as informações.

5 - **Complementos:** Neste local é possível selecionar um Complemento especifico cadastrado no estabelecimento. Após selecionar o complemento precisa marcar a opção "Vincular Complementos" (8).

6 - **Cadastrar Novo Complementos:** Caso não possua um Complemento criado, ou queira criar novos, basta clicar nesta opção será direcionado para o menu de criação de Complementos. Segue link para mais explicações: ([Complementos](https://github.com/devbasetecnologia/devmobility/wiki/Delivery-‐-Painel-Estabelecimento#complementos))

7 - **Recarregar Complementos:** Caso realize o cadastro de um novo Complementos e não tenha atualizado a pagina de Cardápio poderá clicar nesta opção assim atualizando as informações.

8 - **Vincular Complementos ao Produto:** Após selecionar um Grupo de Complementos ou apenas um Complemento, é necessário clicar nesta opção para assim vincular ao produto, podendo após isso definir o complemento como "Ativo" ou "Inativo".

9 - **Mudar Ordem dos Complementos:** Após possuir os complementos vinculados ao produto é possível alterar a ordem que irá apresentar ao cliente no momento do pedido, podendo definir se deseja, por exemplo, que o Alface apresente na primeira opção etc.

<img src="https://github.com/user-attachments/assets/f6844d0b-c078-4d10-bc30-86d54f30ef71"/>

<img src="https://github.com/user-attachments/assets/abe902a7-073a-4b28-b758-d433c7d6c30d" />


<br><summary>🔻4 - Disponibilidade:</summary>

Neste local é possível definir a disponibilidade do produto, se será um produto frequente ou um produto disponível apenas por um período.

<img src="https://github.com/user-attachments/assets/e1810d1b-4718-41c5-bca2-f44cd047b557" />

1 - **Produto Sempre Disponível?:** Ao selecionar está opção o produto sempre será listado no aplicativo do cliente. Ao deixar desmarcado precisará definir o Mês, dia da Semana e horário de disponibilidade do produto.

2 - **Mês:** Neste campo é definido o mês que será configurado a disponibilidade do produto.

3 - **Dia da Semana:** Neste campo é definido o dia da Semana (Domingo, Segunda, Terça, Quarta, Quinta, Sexta e Sábado) que será configurado a disponibilidade do produto. Caso queira todos os dias da semana precisa configurar separadamente todos os dias e horários.

4 - **Horário Início AM:** Neste local você pode informar o horário de inicio da parte da MANHÃ que deseja que o produto esteja disponível. Caso configurado neste campo 02:00 e o cliente acesse as 2hrs da Manhã esse produto estará disponível.

5 - **Horário Fim AM:** Neste local você pode informar o horário de fim da parte da MANHÃ que deseja que o produto esteja disponível. Caso configurado neste campo 11:00 e o cliente acesse depois 11hrs da Manhã esse produto não estará mais disponível.

6 - **Horário Início PM:** Neste local você pode informar o horário de inicio da parte da TARDE/NOITE que deseja que o produto esteja disponível. Caso configurado neste campo 13:00 e o cliente acesse as 13hrs da TARDE/NOITE esse produto estará disponível.

7 - **Horário Fim PM:** Neste local você pode informar o horário de fim da parte da TARDE/NOITE que deseja que o produto esteja disponível. Caso configurado neste campo 18:00 e o cliente acesse depois 18hrs da TARDE/NOITE esse produto não estará mais disponível.

8 - **Ativo:** Define se está configuração de Disponibilidade será aplicada ou não.

9 - **Editar:** Ao clicar é possível editar a Disponibilidade já configurada.

10 - **Excluir:** Ao clicar é possível excluir a Disponibilidade já configurada.


</details>

## Destacar Produtos

<img src="https://github.com/user-attachments/assets/df4f9774-f740-4cbe-afd4-94daf6ab2ee2" />

No menu "Cadastros > Destacar Produtos" é possível configurar para que alguns produtos fiquem "em destaque" no aplicativo do cliente apresentando assim que o cliente acessar o estabelecimento no aplicativo.

- Exemplo:
<img src="https://github.com/user-attachments/assets/fea18da2-6a7f-4bc4-b3d7-bff33eb3dd15" width="400"/>


<img src="https://github.com/user-attachments/assets/3742f051-8bed-4843-9bd4-2e6f918b4602" />

<details>
<summary>📌Gravar Destacar Produtos:</summary>
<br>

1 - **Produto:** Neste local indica qual o produto deseja realizar a configuração de Destaque.

2 - **Ordem:** A ordem é referente a como irá apresentar no aplicativo do cliente. Por exemplo, caso possua 3 destaques definidos, o configurado com a ordem 1 irá apresentar primeiro, na sequencia o 2 e depois o 3.

3 - **Data Inicio:** Este campo define a data que o destaque será iniciado, caso configurar por exemplo "19/03/2026" irá iniciar neste dia as 00:00.

4 - **Data Fim:** Este campo define a data que o destaque irá ser finalizado, caso configure por exemplo "19/03/2026" irá finalizar o destaque após as 23:59 (ou seja, irá durar até 19/03/2026 as 23:59).

5 - **Ativo:** Define se o destaque estará ativo ou inativo.

6 - **Foto:** A foto de destaque do produto, podendo ser a mesma de identificação do produto ou uma nova para o destaque.

7 - **Editar:** Ao clicar neste botão poderá editar um destaque de produto já criada no sistema.

8 - **Excluir:** Ao clicar neste botão poderá Excluir um destaque de produto, porém caso seja identificado vínculos com outra tabela do sistema não será possível, somente podendo inativar.

</details>


## Pesquisas Produtos



No menu "Cadastros > Pesquisas Produtos" é possível configurar filtros de busca para os produtos no aplicativo do cliente.

- ***ATENÇÃO:*** Campo exclusivo para estabelecimentos do tipo MERCADO.

<img src="https://github.com/user-attachments/assets/1d29b030-5f83-4c1f-b994-2729d4407e1b" width="200"/>

<img src="https://github.com/user-attachments/assets/029c6a9d-8746-4d52-b499-c5d6ad87f986" width="700"/>


Dentro do menu é possível verificar a lista de produtos que estão cadastrados no Estabelecimento que ao ser feita a busca pelo cliente com um nome semelhante, irá listar todas as opções.

- **Exemplo**: Agua.

<img src="https://github.com/user-attachments/assets/b5c75625-494b-402b-8665-2a0aa7418232" width="400"/>
<br>
<img src="https://github.com/user-attachments/assets/eac22533-c7a3-4e12-ac78-4b789da5c086" width="400"/>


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

A opção de BlackList, permite que um estabelecimento inclua um cliente, assim como o cliente inclua um estabelecimento, em uma lista, para que o cliente não tenha mais acesso a fazer pedidos no estabelecimento. 

Para o cliente, isso é feito através de uma avaliação ao final do pedido, com nota baixa (uma estrela), e marcando a opção que é apresentada (conforme explicado mais abaixo). 

<img width="297" height="183" alt="image" src="https://github.com/user-attachments/assets/f7d79c58-2986-449f-a9a9-3305160036b6" />


O menu "Relacionamentos > Blacklist" mantém o registro de todos os clientes que estão na blacklist do estabelecimento, seja ele porque: 

- O administrador do estabelecimento acessou o menu e incluiu manualmente um cliente na blacklist. 

OU

- O cliente avaliou algum pedido do estabelecimento com uma estrela e selecionou a opção "Não pedir mais nessa loja" 


<details>
<summary>📌Menu BlackList (Estabelecimento):</summary>
<br>

<img src="https://github.com/user-attachments/assets/1b47196b-c7ea-4ecd-8813-bec9e6eeb939" width="800"/>


É possível que o administrador adicione clientes na "lista negra" do estabelecimento pelo painel administrativo caso queira. 

Através do Menu: **"Relacionamentos > Blacklist "** 

A imagem abaixo mostra os campos que precisam ser preenchidos para que o cliente seja adicionado a blacklist: 

1- **Quem Solicitou**: Quem solicitou, o cliente ou o estabelecimento? 

2- **Cliente**: Campo onde deve selecionar o cliente que está sendo adicionado. 

3- **Gravar**: Após inserir as informações acima, clique no botão gravar para que o cliente seja adicionado a blacklist. 

4- **Lista de Blacklists**: Assim é mostrada a lista dos cliente já adicionados na blacklist. 
</details>

<details>
<summary>📌Aplicativo do Cliente:</summary>
<br>

<img src="https://github.com/user-attachments/assets/fbfe33ea-5597-40fe-a7fb-df7d39608ad5" width="550"/>

Ao finalizar um pedido, a tela de avaliação do pedido é exibida, mostrando as opções de estrelas para avaliar, um campo para comentários e o botão "Avaliar". Ao selecionar somente uma estrela é exibida a opção "Não pedir mais nessa loja", onde o cliente pode marcar a opção para que o estabelecimento não seja mais exibido em seu aplicativo de delivery. 

**OBS: Ao avaliar o pedido com uma estrela, será obrigatório escrever o motivo da atualização antes de finalizar a avaliação** 

</details>


# Relatórios
## Pedidos Delivery
## Pedidos Produtos
## Pedidos Complementos
## Geração Excel