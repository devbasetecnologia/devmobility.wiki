**ATENÇÃO:**  
Abaixo segue orientação SOMENTE para clientes que utilizam o gateway de pagamento MERCADO PAGO.**

# **Introdução**  

Antes de mais nada, precisamos deixar claro que o Gateway do Mercado Pago é um dos mais exigentes com as informações dos cartões que eles recebem.  
Ou seja, quando um cliente cadastra seu cartão de crédito no app, TODA informação é enviada diretamente para o Mercado Pago. Eles são extremamente rigorosos com essas informações, e tem um sistema de Antifraude bastante SEVERO. Caso qualquer dado seja informado errado, a chance de bloqueio desse usuário é bem alta.  
Qualquer dúvida que o Mercado Pago tiver com as informações (ex. informar dados inválidos), ou qualquer atitude suspeita (ex. cadastrar muitas vezes o cartão nesse gateway) que o cliente faça (mesmo que sem intenção), terá uma grande chance de ser barrado pelo ANTIFRAUDE deles, e consequentemente esse cliente não conseguirá cadastrar novamente os mesmos dados.  
**NÃO há como mudar isso.** É uma exigência e regra do próprio Mercado Pago. **Não temos como interferir em nada nessa questão.**  
Portanto, esteja ciente que bloqueios podem ocorrer, e não há como mudar nada pela plataforma.

- **Atenção: A utilização de pagamento via PIX (tanto para "recarga" como para pagamento direto para a plataforma nas solicitações), depende de liberação das funcionalidades direto com o Gateway (Mercado Pago) para funcionar corretamente. Entre em contato com eles, ou acesse seu painel, e verifique sobre a liberação caso queira utilizar.**  
- Caso queira utilizar pagamentos via Pix (direto para a plataforma), é necessário estar ciente de todas as **particularidades e exigências dessa funcionalidade**.  
Verifique a wiki sobre **"Pagamento via Pix para viagens"** com as [orientações necessárias para utilização da função](https://github.com/devbasetecnologia/devmobility/wiki/Pagamento-via-PIX-para-viagens).  


## **Quais as taxas do Mercado Pago?**
R: Essa contratação é feita entre você a Mercado Pago, nesse caso a DevBase não tem interferência no valor da sua taxa, nem com outras questões relacionadas a sua conta.
Você pode verificar a taxa diretamente no site da Mercado Pago, ou com a equipe de suporte deles, **E** até mesmo tentar uma negociação para obter taxas melhores. 

## **Como faço para criar uma conta no Mercado Pago?**
R: Através do link:  
https://www.mercadopago.com.br/  
Opção: **"Abrir conta grátis"**  
**ATENÇÃO:** 
- O tipo de conta necessária para a integração deve ser verificado diretamente no site deles, no momento que estiver informando os dados que eles solicitarem. 
 
## **Após criar a conta o que devo fazer?**
R: O Mercado Pago pode levar alguns dias para aprovar sua conta. Quando aprovada você pode nos enviar seu Login e Senha dessa conta para coletarmos os dados necessários e assim configurar em sua plataforma. Envie direto para nosso email suporte@devbase.com.br
- Se preferir, pode apenas nos informar as duas chaves necessárias para configuração: **"Public Key" e "Access Token"**, que ficam dentro do menu _**"Configurações > Credenciais"**_.

- **ATENÇÃO:** Você deverá encaminhar todos os dados somente através do e-mail **suporte@devbase.com.br**

Ao receber o e-mail, a equipe da DevBase fará a configuração dessas chaves da conta no sistema (plataforma), e ele passará a aceitar pagamento em cartão de crédito via App E pix caso tenha liberado.

## **Como faço para calcular o saldo do prestador levando em consideração recebimentos em cartão e dinheiro?**
R: Você não precisa calcular o saldo, o sistema faz este cálculo. O prestador poderá verificar o seu saldo no menu do aplicativo **Menu > Finaceiro > Saldo**. 

**Saldo** = Diferença entre os valores para receber da plataforma e os valores para repassar para a plataforma

O relatório financeiro do painel adm apresenta o saldo utilizando o mesmo conceito.


E como administrador você poderá encontrar este mesmo saldo no painel administrativo pela tela **Menu > Prestadores > Financeiro Prestadores**:

<img src="./.attachments/image-974bdd2d-9597-4ca6-9d1b-4d8ef6af3495.png">

Este relatório calcula o saldo de acordo com o filtro exibido na tela (todos os campos). Ex: se o período **DE** dia 01/09 **ATÉ** 25/09 for selecionado, o valor do saldo por prestador será somente deste período.

Obs: o saldo negativo significa que o prestador deve repasses à plataforma (por corridas feitas em dinheiro ou outro meio de pagamento que ficou sob os cuidados do prestador). O saldo positivo significa que a plataforma deve repasses ao prestador (por corridas feitas em cartão de crédito via APP ou Faturado).

Para efetuar uma baixa do saldo, selecione o período que deseja acertar, o motorista ou qualquer outro filtro que desejar e pressione o botão **Efetuar Baixa/Acerto** localizado abaixo da Grid nesta mesma tela (canto inferior esquerdo):
<img src="./.attachments/image-eb22d8bf-41aa-4c25-ba04-54e529454c42.png">


## **Mensagem "Credenciais Inválidas" ao usar pagamento Cartão de Crédito**

Caso o app do passageiro, apresente a seguinte mensagem **"Credenciais Inválidas"** (veja imagem abaixo), ao tentar usar a forma de pagamento Cartão de Crédito, trata-se de algum bloqueio por parte do Mercado Pago. É necessário entrar em contato com eles e verificar o que houve, ou mesmo pelo painel deles talvez seja possível ver o real motivo.


## **Mensagem "Autorização Negada" ao usar pagamento Cartão de Crédito**

Caso o app do passageiro, apresente a seguinte mensagem **"Autorização Negada"**, isso pode ser por vários motivos. Os principais são: "Mercado Pago não autorizou a transação", Cliente com "saldo insuficiente", ou até a própria operadora do cartão do cliente que não autorizou a transação.  
Nesse caso, o ideal é entrar em contato com eles, ou até com a operadora do cliente se precisar.  


## **Caso o Mercado Pago solicite algum "Comprovante de Transação" e/ou "Autorização de Pagamento"**

Caso isso aconteça, sugerimos montar um documento word, com o print do "detalhe da solicitação", um print do conteúdo do "análisar rota realizada" dessa solicitação, e o print do "orderID" da mesma solicitação (dentro dos detalhes da solicitação, parte "Pagamento", veja mais abaixo o exemplo)

Além disso, um print da "consulta desse OrderID" direto do painel da Mercado Pago, também pode ser necessário e ajudar.

**Como pegar a "Order ID" de uma solicitação** 
Dentro do detalhe da solicitação, no campo "Pagamento", tem uma coluna "Order ID" que registra essa informação para chamadas em cartão de crédito. 
Com essa "Order ID" é possível ver/consultar essa transação dentro de sua conta.

<img src="./.attachments/image-a10a3c35-c143-4339-8079-79ed0aa92d0a.png">

## **Orientação para o Mercado Pago sobre o funcionamento do sistema.**

Caso eles solicitem alguma explicação, sobre como o sistema funciona, segue algumas orientações abaixo com um exemplo:

- Trata-se de um sistema de Mobilidade Urbana, portanto realiza muitas transações de autorização sem e com captura, e a maiorias das nossas transações são de valores monetários baixos e muitas vezes repetidos, por conta da tarifagem mínima, e quando o cliente solicita o cancelamento de um serviço, será realizado a devolução do valor para ele.

### Segue uma explanação básica de como funciona o sistema de cobrança do aplicativo:

- O usuário pede a corrida, informa o pagamento, o sistema faz a transação de autorização, aí se ocorrer o cancelamento pelo lado do motorista ou do cliente, temos que cancelar a autorização, para sumir da fatura da pessoa. Essa pré-autorização é só para ver se o cartão tem fundos e liberar a corrida.

- Se a corrida for finalizada, faz a captura (cobrança efetiva). Pode ocorrer também o cancelamento da autorização e a criação de outra, quando no final da corrida o valor for maior que o estimado.
Por exemplo: fazemos uma autorização de R$ 10,00, mas no final da corrida o valor é de R$ 15,00. O sistema cancela a autorização de R$ 10,00 e faz uma nova de R$ 15,00.
