- [**Financeiro Prestadores**](#financeiro-prestadores)
- [**Funcionalidades**](#funcionalidades)
  * [**Realizando acertos de múltiplos prestadores**](#realizando-acertos-de-múltiplos-prestadores)

# **Financeiro Prestadores**

Nesta tela é possível ver o valor necessário a pagar ou receber de cada motorista, conforme filtrado no período selecionado.
Para acessar esta tela basta ir no menu **Prestadores > Financeiro**.

<!--ANTIGO![image](https://user-images.githubusercontent.com/73498763/138118645-2e8145ec-fcba-45d6-a9d7-53fd5d4f6a6e.png)  -->

<!--MENU FINANCEIRO PRESTADORES-->
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/7c78f450-13bf-49c7-b704-0749994aff57)

O menu "Financeiro Prestadores" é separado pelo tipo de acerto dos prestadores, sendo eles "Pós-Pago", "Pré-Pago Credito" e "Pré-Pago Período".

- **Financeiro Prestadores - Pós-Pago:** Apenas presente os prestadores que estão configurados com o Acerto "Pós-Pago".

- **Financeiro Prestadores - Pré-Pago Crédito:** Apenas presente os prestadores que estão configurados com o Acerto "Pré-Pago Crédito".

- **Financeiro Prestadores - Pré-Pago Período:** Apenas presente os prestadores que estão configurados com o Acerto "Pré-Pago Período".

- ***ATENÇÃO:*** Caso for realizado alguma EDIÇÃO DE SALDO do prestador, presente no menu "Prestadores > Listar" ao editar o valor no icone de "Lápis" será apresentado uma mensagem informando que TODAS as movimentações anteriores serão marcadas como CONFIRMADAS, isto impedirá a visualização de saldo acumulado em um período anterior, assim no menu "Prestadores > Financeiro Prestadores" irá apresentar apenas o valor incluído na edição. Caso desejar verificar a informação do saldo anterior no período será necessário verificar no menu "Financeiro > Histórico Saldo Motorista".

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/c22efa1f-c91e-475a-80bd-e0d531d28781)

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/6cb12af5-02ac-4826-a180-881070b38efa)


# **Funcionalidades**

<!--ANTIGO![image](https://user-images.githubusercontent.com/73498763/138121413-fd56c10b-28d7-4286-b108-dbb2199cef89.png)  -->

<!--FINACEIRO PRESTADOR-->
![image](https://user-images.githubusercontent.com/73498763/188932883-ede97491-49bc-45fb-a7e5-e0469aec7b7f.png)




1- **Exportar para Excel:** Esse botão permite que o relatório seja exportado para um arquivo do Excel, conforme o período e os filtros que estiverem definidos na tela.

2- **Período:** É possível utilizar o filtro de datas para filtrar quais são as movimentações que serão confirmadas como acertadas. 

3- **Selecionar Todos:** Ao marcar esse campo "Selecionar Todos", será selecionado (marcado) todos os prestadores, para que seja realizado o acerto deles. 

4- **Menor que a tolerância negativa:** Ao marcar esse campo, será mostrado apenas os prestadores que estão abaixo da tolerância negativa no período.

5- **Maior que tolerância positiva:** Ao marcar esse campo, será mostrado apenas os prestadores que estão com valor maior que a tolerância positiva no período. 
- Ambos os campos são configurados na tela [Configurar Acertos](https://github.com/devbasetecnologia/devmobility/wiki/Configurar-acertos).

6- **Utilizar Data Inicial:** É possível utilizar o filtro de data inicial (com isso irá aparecer um novo campo de data ao lado do campo 2.  
![image](https://user-images.githubusercontent.com/73498763/138122259-7da82775-9725-4d23-a0fb-12b2dff087bd.png)  

7- **Selecionar Individualmente:** Marque esse campo, caso queira selecionar individualmente cada prestador, que queria realizar o acerto, utilizando as opções no final da tela (explicado mais abaixo).

8- **Botão Ações:** Clicando no botão ações, como mostrado na imagem abaixo, será aberto um menu com as opções: 

<img src="./.attachments/image-99a47d3a-6551-41a2-88d7-ed2db14c5669.png">

- Realizar Acerto Período e Realizar Acerto Total: que direciona o administrador para a tela de **[Acerto](https://github.com/devbasetecnologia/devmobility/wiki/Acerto-Prestador)** do prestador. Lembrando que o "acerto por período", levará em consideração o período informado na tela, e o "Acerto total", ignorará o período informado, e realizará o acerto total.
- Prestador: Para analisar o detalhe do prestador; 
- Histórico do saldo: Será direcionado para a tela "Movimentações Financeiras - Motorista" (menu: Financeiro >[Histórico do Saldo do Prestador](https://github.com/devbasetecnologia/devmobility/wiki/Hist%C3%B3rico-de-Saldo#painel-do-administrador)).

## **Realizando acertos de múltiplos prestadores**

Para efetuar o Acerto de múltiplos prestadores, basta selecionar cada prestador que deseja realizar o acerto (conforme mostrado mais acima, na opção "Selecionar Individualmente"), e pressionar uma das opções, conforme imagem abaixo:

<img src="./.attachments/image-7a118221-3052-4423-b7ce-d7c6ed424fab.png">

1- **Efetuar Baixa/Acerto Período:** Utilize essa opção para efetuar o acerto conforme o período que foi informado na tela (parte superior).

2- **Efetuar Baixa/Acerto Total:** Utilize essa opção para efetuar o acerto do período total, ignorando o que foi informado na tela (parte superior).

Uma mensagem de confirmação aparecerá, para prosseguir basta confirmar que deseja realizar o acerto.

- **Acerto Total:**

<img src="./.attachments/image-c90a316e-60fe-46e6-80e0-2ad1a5299239.png">

- **Acerto por Período:**

<img src="./.attachments/image-f6811040-d81b-479e-81d8-3f89584bdde3.png">

