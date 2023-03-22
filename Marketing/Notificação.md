- [**Notificação**](#notificação)
  * [**Tela Notificação**](#tela-notificação)
    + [**Filtros**](#filtros)
  * [**Utilização**](#utilização)
  * [**Notificação Push**](#notificação-push)  

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/6Fqcd0smYro)


# **Notificação**

Tela destinada a envio de notificação por e-mail, SMS e push (mensagens clicáveis enviadas por um site) para clientes e motoristas. Após envio o sistema grava o que foi enviado e grava o alcance desta notificação.

## **Tela Notificação** 

Acesse essa tela através do Menu "Marketing > Notificação"

![image](https://user-images.githubusercontent.com/73498763/226901048-868f35f3-9b37-4d93-8462-a3c35139b1df.png)

Após acessar o menu, será apresentada uma tela conforme a imagem abaixo:

![image](https://user-images.githubusercontent.com/73498763/226901332-22c83cba-e514-41c0-b4eb-d3c747f11328.png)

1- "Nova Notificação" - Clique neste botão para criar uma nova notificação para "Cliente" ou "Prestador".

2- "Notificações Enviadas" - Histórico das notificações que já foram criadas.

### **Filtros**

![image](https://user-images.githubusercontent.com/73498763/226901933-8370f086-3695-46ae-a768-8158891085c0.png)

Ao clicar em "Nova Notificação" será necessário escolher para quem deseja enviar a notificação, sendo "Cliente" ou "Prestador".

![image](https://user-images.githubusercontent.com/73498763/226902210-8fd6f7c6-5457-441d-97f8-abd57174173e.png)

- Os campos de filtro acima são utilizados para especificar o envio da notificação e os mesmos possuem uma sequencia para uso e seus preenchimentos não são obrigatórios. Caso queira filtrar somente filial não necessita selecionar demais filtros porém para que seja selecionado uma região necessário o preenchimento da filial e para selecionar cidade necessário preenchimentos dos filtros de filial e região.

- Se quiser, você pode filtrar para que o sistema envie as notificações somente para clientes/prestadores que possuem solicitações ou somente para os que não possuem, para isso marque a opção "Sem solicitações" ou "Com Solicitações". 
*Ex.: se marcar a opção "Sem solicitações" a tela irá mandar a notificação somente para os clientes/prestadores cadastrados que nunca fizeram uma solicitação.*

*OBS:* Caso não marque essas opções, o envio abrangerá todos os clientes/prestadores independente de terem ou não realizado solicitações.


## **Utilização**

![image](https://user-images.githubusercontent.com/73498763/226904907-75d77fcb-cbf9-45e6-b55c-bbc8ff952029.png)

Após preenchimento do filtro, deverá ser selecionado o tipo de notificação que deseja enviar (**Atenção**: selecionar apenas UM tipo por vez).  

*Funcionamento:* Digite uma descrição e o titulo da notificação. Selecione a "aba" correspondente ao tipo de envio que deseja. (ex.: se for usar o tipo SMS, selecione a aba "SMS" antes de digitar o texto).  
- **OBS:** Para notificações em Push recomendamos a utilização da flag "Gravar Alerta", assim também será apresentado no aplicativo do cliente/prestador no local de alertas.

Ao enviar o sistema ira gravar esta notificação e o mesmo aparecerá no Grid ("Notificações Enviadas") no final da tela e lá mostrará o alcance da notificação, ou seja, para quantos clientes/prestadores foi enviado essa notificação com base nos filtros.

1- **Descrição**: Informe nesse campo a descrição dessa notificação. Ela ficará salva no histórico das "notificações enviadas" que fica mais abaixo na tela.

2- **Título**: Digite nesse campo o título da Mensagem. (veja a imagem de exemplo mais abaixo)

3- **Push**: Essa opção, enviará a mensagem somente por Push. Veja mais abaixo as explicações. **Não tem custo de envio.**

4- **E-mail**: Caso queira que o sistema envie a notificação por e-mail, conforme consta no cadastro do usuário (cliente/prestador). Essa opção, utilizará a cota de envios de e-mails conforme seu servidor de e-mails disponibiliza, conforme foi contratado com eles. 
**Atenção**: antes de enviar e-mails "em lote", é muito importante verificar essas informações com a empresa que foi contratada com Servidor de e-mails, para saber se permitem e se estão preparados.

5- **SMS**: Caso queira que o sistema envie a notificação por mensagem SMS. Será enviado o SMS conforme o número do celular, que consta no cadastro do usuário (cliente/prestador). Essa opção tem custo com a empresa contratada (Marktel ou Otimatel), e utilizará a cota de envios de SMS conforme foi contratado com essa empresa. O máximo de caracteres permitido pela operadora, no texto da mensagem, **são 140 caracteres**.

6- **Mensagem**: Digite nesse campo o texto da Mensagem. (veja a imagem de exemplo mais abaixo)

7- **Grava Alerta ?**: Essa opção permite que envie um "Alerta" para o usuário (cliente ou prestador). O alerta fica gravado e pode ser visualizado posteriormente na tela do aplicativo (no simbolo do "sininho"). **Não tem custo de envio.**

- **OBS:** Presente apenas em envios de notificação "Push".

8- **Enviar**: Clique nesse botão após informar os dados acima, para "disparar" (enviar) as notificações, conforme os filtros que foram definidos.

## **Notificação Push**

A Notificação Push é um tipo de mensagem enviada para aplicativos de celular ou aplicativos gerais. Ela deve proporcionar conteúdo pertinente ao seu usuário com o intuito de engajamento.

Exemplo de uma notificação Push para enviar a todos os Clientes.

![image](https://user-images.githubusercontent.com/73498763/226907298-e5a48c49-52ca-4088-b8d3-92af539c0793.png)

Exemplo de recebimento da notificação Push no celular.
Obs.: a aparência pode variar para cada tipo/modelo e configurações de cada celular.

<img src="./.attachments/image-dcda02ca-ad2f-4860-b2c5-c137eca241d4.png" width="350">

Ao tocar na notificação, o app será aberto automaticamente, e a notificação push sairá da área de mensagens do celular. (como qualquer outra notificação push)

**Atenção:** Caso você utilize a opção "Envia Push e Grava Alerta" (conforme explicado mais acima), além na notificação Push, o sistema enviará a mesma mensagem através de um alerta, e com isso, o usuário (prestador ou cliente) conseguirá visualizar a mensagem dentro do app, no ícone de "Alerta" (o simbolo do "sininho" no app).

<img src="./.attachments/image-110df3c0-3bbc-49c5-b9af-ff37abd3b5b0.png" width="300">

<img src="./.attachments/image-3b972a42-9eab-42e5-8d2b-83854ad6a986.png" width="300">

## Informações sobre o Push

O Push é um serviço gratuito oferecido pelo Google. Portanto, não temos controle sobre isso.    
É raro, mas pode ocorrer de não chegar a notificação Push nos aparelhos. Justamente por isso foi incluido a opção de "Enviar Push e Alerta" (como explicado acima), caso o push não seja recebido, o alerta estará dentro do app do usuário com a informação enviada.

Outra informação que importante, é que cada aparelho tem a opção de "bloquear" o recebimento de push dos apps, independente do sistema (ou google) enviar a notificação, o próprio dono do aparelho celular tem a opção de "desligar" o recebimento desses push´s.  
Isso para qualquer app do celular. Então. esse também pode ser um "impeditivo" para o recebimento, e não há como interferir nessa configuração se o dono do aparelho definir que não quer receber.  
