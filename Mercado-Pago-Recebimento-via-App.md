**ATENÇÃO:**  
Abaixo segue orientação SOMENTE para clientes que utilizam o gateway de pagamento MERCADO PAGO.

# **Introdução**  

Antes de mais nada, precisamos deixar claro que o Gateway do Mercado Pago é um dos mais exigentes com as informações dos cartões que eles recebem.  
Ou seja, quando um cliente cadastra seu cartão de crédito no app, TODA informação é enviada diretamente para o Mercado Pago. Eles são extremamente rigorosos com essas informações, e tem um sistema de Antifraude bastante SEVERO. Caso qualquer dado seja informado errado, a chance de bloqueio desse usuário é bem alta.  
Qualquer dúvida que o Mercado Pago tiver com as informações (ex. informar dado inválido ou incompleto), ou qualquer atitude suspeita (ex. cadastrar muitas vezes o cartão nesse gateway) que o cliente faça (mesmo que sem intenção), terá uma grande chance de ser barrado pelo ANTIFRAUDE deles, e consequentemente esse cliente não conseguirá cadastrar novamente os mesmos dados.  
**NÃO há como mudar isso.** É uma exigência e regra do próprio Mercado Pago. **Não temos como interferir em nada nessa questão.**  
Portanto, esteja ciente que bloqueios podem ocorrer, e não há como mudar nada pela plataforma.

- **Atenção: A utilização de pagamento via PIX (tanto para "recarga" como para pagamento direto para a plataforma nas solicitações), depende de liberação das funcionalidades direto com o Gateway (Mercado Pago) para funcionar corretamente. Entre em contato com eles, ou acesse seu painel, e verifique sobre a liberação caso queira utilizar.**  
- Caso queira utilizar pagamentos via Pix (direto para a plataforma), é necessário estar ciente de todas as **particularidades e exigências dessa funcionalidade**.  
Verifique a wiki sobre **"Pagamento via Pix para viagens"** com as [orientações necessárias para utilização da função](https://github.com/devbasetecnologia/devmobility/wiki/Pagamento-via-PIX-para-viagens).  
- O Split de pagamento **NÃO está disponível na integração com Mercado Pago.** _Somente a integração com gateway da Pagar.me possui essa função (split de pagamentos)._  
- **Funcionamento dentro de uma corrida:** Caso a solicitação seja recalculada para um valor MAIOR que o estimado, não será refeito a cobrança no cartão do cliente, o valor que exceder irá entrar como saldo pendente no cliente, exemplo se estiver estimado R$30,00 e cobrar no final R$35,00 vai capturar somente R$30,00 e os R$5,00 entra como saldo pendente. Porém caso a solicitação seja recalculada para um valor MENOR que o estimado, será feito a cobrança somente do valor menor, exemplo se estiver estimado R$30,00 e cobrar no final R$25,00 vai capturar os R$25,00 e o restante é estornado pelo gateway.


## **Quais as taxas do Mercado Pago?**
R: Essa contratação é feita entre você a Mercado Pago, nesse caso a DevBase não tem interferência no valor da sua taxa, nem com outras questões relacionadas a sua conta.
Você pode verificar a taxa diretamente no site da Mercado Pago, ou com a equipe de suporte deles, **E** até mesmo tentar uma negociação para obter taxas melhores. 

## **Como faço para criar uma conta no Mercado Pago?**
R: Através do link:  
https://www.mercadopago.com.br/  
- Opção: **"Conta Negocio > CheckOut para conta Virtual"**  
- Tipo de Conta/Integração: **"CHECKOUT TRANSPARENTE"**

<img width="885" height="552" alt="image" src="https://github.com/user-attachments/assets/b57fa5fd-7d76-4feb-9bf9-a49d07aeccb9" />


**ATENÇÃO:** 
- O tipo de conta necessária para a integração (CHECKOUT TRANSPARENTE) deve ser verificado diretamente no site deles, no momento que estiver informando os dados que eles solicitarem.  

Para configurar a conta como "CHECKOUT TRANSPARENTE" caso não apresente no momento da criação da conta, você pode realizar conforme passo a passo abaixo:

<img width="224" height="228" alt="image" src="https://github.com/user-attachments/assets/415ec7fc-af5c-4900-b480-a595277e3bce" />

<img width="867" height="580" alt="image" src="https://github.com/user-attachments/assets/4672e8b8-f198-47b5-89d3-87c3f8fee2a0" />

<img width="867" height="363" alt="image" src="https://github.com/user-attachments/assets/115e5164-054c-4a55-8d35-06e4b6c9663a" />

<img width="867" height="308" alt="image" src="https://github.com/user-attachments/assets/ebc382e6-bf19-4ece-8a6d-dafaec0f1ff8" />

<img width="867" height="541" alt="image" src="https://github.com/user-attachments/assets/2e7d033f-7afe-4b40-aadd-bdb0d5c4e291" />

<img width="867" height="456" alt="image" src="https://github.com/user-attachments/assets/0f4a9609-1654-4838-a1f1-b928e41b4efb" />

<img width="867" height="416" alt="image" src="https://github.com/user-attachments/assets/d1afb329-abab-46f6-a574-8a0badb225fc" />


- Caso tenha alguma dúvida, é possível contactar a equipe do Mercado Pago pelo Whatsapp. Provavelmente eles conseguirão auxiliar.  
Abaixo tem um print de como conversar com eles:  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/59ec0173-88b6-4458-b145-f09a4047a454)  
   

 
## **Após criar a conta o que devo fazer?**
R: O Mercado Pago pode levar alguns dias para aprovar sua conta. Quando aprovada você precisa acessar o painel deles, com seu Login e Senha e coletar os dados necessários para configuração em sua plataforma. São apenas duas chaves que precisa nos enviar para configurarmos em sua plataforma. Envie as direto para nosso email suporte@devbase.com.br
- Basta acessar o menu: **"Configurações > Credenciais"** do painel da sua conta Mercado Pago, e copiar as duas chaves necessárias para configuração: **"Public Key" e "Access Token"**.

- **ATENÇÃO:** Você deverá encaminhar todos os dados somente através do e-mail **suporte@devbase.com.br**  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/8d4456db-d8a5-45cf-b721-f2153bf1042d)  


Ao receber o e-mail, a equipe da DevBase fará a configuração dessas chaves da conta no sistema (plataforma), e ele passará a aceitar pagamento em cartão de crédito via App E Pix caso tenha liberado.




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


## **ATENÇÃO**
Para mais detalhes sobre algumas particularidades sobre o funcionamento do Gateway recomendamos que veja o tópico [Particularidades sobre o funcionamento dos Gateways](https://github.com/devbasetecnologia/devmobility/wiki/Particularidades-sobre-o-funcionamento-dos-Gateways)
