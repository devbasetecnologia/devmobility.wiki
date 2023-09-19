- [**Sobre o Acerto Pré-Pago "Período**](#sobre-o-acerto-pré-pago-período)
- [**Configurar o Acerto Pré-Pago "Período"**](#configurar-o-acerto-pré-pago-período)
- [**Funcionamento no aplicativo do Prestador**](#funcionamento-no-aplicativo-do-prestador)

# Sobre o Acerto Pré-Pago "Período"
 

Além dos tipos de acertos "Pós-Pago" e "Pré-Pago - Crédito", também é possível utilizar um terceiro tipo de acerto, o "Pré-Pago - PERÍODO".
Essa funcionalidade permite aos motoristas (e administradores) escolherem opções de pagamento semanais, quinzenais ou mensais para utilizar o aplicativo. Popularmente conhecido por "Mensalidade", porém é possível escolher outros tipos de periodicidade do acerto de pagamento do prestador (diário, semanal, etc).  
Essa opção facilita o planejamento financeiro e oferece mais controle sobre os ganhos.   

***Pré-Pago "Período"***: Com este tipo de acerto os prestadores poderão pagar um valor para poder utilizar o aplicativo durante o periodo que esta configurado. Cada periodo terá uma quantidade de dias e valor necessário a ser pago, de acordo com a configuração.
- **Exemplo**: Caso o Prestador esteja com o periodo definido como "Semanal" (7 dias) o prestador primeiramente terá que realizar o pagamento referente a este periodo para poder começar a utilizar o aplicativo. Após estes 7 dias, o prestador será bloqueado, tendo que realizar a renovação para voltar a realizar corridas.

- **OBS**: O prestador poderá realizar o pagamento do Periodo com o saldo que ele possui em conta, ou com tipos de pagamento configurados no menu "Financeiro > Tipo Pagamento Acerto".

- ***ATENÇÃO!!***: Caso o Prestador esteja configurado com este tipo de acerto, TODAS as solicitações que ele realizar NÃO será cobrado nenhum valor de REPASSE. Ou seja, TODO o valor será direcionado para o prestador.

# **Configurar o Acerto Pré-Pago "Período"**  

1º **Menu: "Financeiro > Periodicidade - Pré Pago"**:
Neste menu você pode configurar os dias que deseja que cada periodo disponibilize acesso ao prestador.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/d175bf8c-3233-4ca4-8e42-d133d9c3bec0)

2º **Lista de Periodicidade**:
Neste local você pode verificar todas as periodicidades e suas definições. Pode editar cada uma delas conforme desejar, alterando a descrição, dias e valores

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/945dd3fd-5200-4515-9e3c-a6b8f4e1563b)

3º **Editar Periodicidade**:
Ao editar a periodicidade você poderá alterar as informações do periodo correspondente.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/02d6c721-a0f8-4417-9238-931ccd482016)

1 - **Descrição**: A descrição do Periodo, para identificação do administrador.

2 - **Tipo**: É possivel definir 3 tipos diferentes de "Acerto Pré-Pago Periodo" dentre eles "Quantidade Dias", "Dia da Semana" e "Dia do Mês", com estas configurações você pode definir que dia ou quanto tempo o prestador poderá ter acesso ao aplicativo após pagar a periodicidade.

- **Quantidade Dias**: Com esta configuração o administrador poderá configurar quantos dias o prestador poderá ter acesso ao aplicativo, caso configure 14, o prestador, após pagar, ficará 14 dias com o acesso ao aplicativo, no dia seguinte será bloqueado.

- **Dia da Semana**: Com esta configuração o administrador poderá configurar qual dia da SEMANA o prestador terá que realizar o pagamento do período, caso configure 5 (Quinta-Feira), o prestador, terá que realizar o pagamento do Acerto Pré-Pago Periodo toda Quinta-Feira, assim ficando com acesso até a próxima Quinta-Feira. OBS: 1 (Domingo), 2 (Segunda), 3 (Terça), 4 (Quarta), 5 (Quinta), 6 (Sexta), 7 (Sábado).

- **Dia do Mês**: Com esta configuração o administrador poderá configurar qual dia do MÊS o prestador terá que realizar o pagamento do período, caso configure 30, o prestador, terá que realizar o pagamento do Acerto Pré-Pago Periodo todo dia 30 do mês, assim ficando com acesso até o próximo dia 30.

- ***ATENÇÃO***: Nas configurações de "Dia da Semana", caso esteja configurado para que o vencimento do periodo seja toda Quinta-Feira, porem o mesmo realiza o pagamento na "Terça-Feira" o prestador terá apenas 2 dias com o aplicativo disponível, antes que seja bloqueado novamente. E nas configurações de "Dia do Mês", caso esteja configurado para que o vencimento do periodo seja todo dia 30 do mês, porem o mesmo realiza o pagamento no dia 19 o prestador terá apenas 11 dias com o aplicativo disponível, antes que seja bloqueado novamente. Porem vale ressaltar que é possivel o administrador alterar as datas de vencimento no perfil do prestador "Prestador > Listar" conforme explicado mais abaixo.

3 - **Quantidade Dias**: É definido os dias que o prestador poderá ter acesso ao aplicativo ao realizar o pagamento. Após estes dias será suspenso, tendo que realizar o pagamento novamente. OBS: Este campo irá alterar com base na configuração de "TIPO" que o administrador informar.

4 - **Valor**: É definido o valor que o prestador terá que pagar para ser ativo novamente na plataforma.

5 - **Ativo**: Caso marcado este periodo será apresentado no perfil do prestador ao definir o tipo de acerto.

# **Funcionamento no aplicativo do Prestador**  

No perfil do prestador, dentro da plataforma, o administrador poderá configurar o tipo de acerto do prestador como "Pré-Pago Periodo" e definir o periodo desejado, conforme imagem abaixo. 
Ao lado possui o campo "Expiração", este campo significa o dia que irá expirar o acesso do prestador ao aplicativo, não podendo mais receber solicitações até que realize o pagamento.
- *ATENÇÃO*: Quando foi definido pela primeira vez no perfil do prestador, o dia que irá aparecer será o mesmo, pois o prestador precisará pagar antes para poder acessar.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/b62b0da6-f0b8-4a57-b673-1b556ca4769f)

1º No aplicativo do prestador, ao entrar no aplicativo, será possivel verificar que possui uma notificação em vermelho no topo. (Caso não apareça, basta fechar e abrir o aplicativo novamente).

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/f9957f8c-d347-4c99-8bb8-25be181eb447)

2º Ao acessar o menu "Financeiro" do aplicativo, o prestador poderá verificar a data que encerra o periodo (1) e caso desejar comprar mais periodo (2).

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/e11e0243-0af3-49f0-a8db-4a9d168c98ba)

3º Após acessar o campo de "Adicionar Período" o prestador poderá verificar a quantidade de dias que esta comprando (1) e a próxima data que irá encerrar o periodo.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/cf0136a7-61c5-4fdf-9530-6c0f07ad4703)
- **OBS**: Caso o prestador não queira renovar o período mas possui um saldo negativo, ele pode selecionar a opção "Períodos > Não selecionar nenhum período"

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/4c6c6170-4367-4ef6-86db-3370c9ffa6bc)
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/36cf63bf-1cff-43e5-955a-289206c71e7a)
 
4º Após realizar a compra de um período o prestador poderá voltar para aba "mapa" e ficar online para receber solicitações.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/10f229b1-1302-4fcd-a1a9-55bda8815aae)

Caso o prestador volte ao menu "Financeiro" do aplicativo, poderá verificar que o dia de encerramento do período foi alterado. Assim como dentro do perfil do prestador na plataforma.

Aplicativo:

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/94c8163c-5a41-454c-97d4-fa6c4cf65998)

Plataforma:

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/476a4e4f-4400-4aa7-b982-45eae787d2e4)