
# Tipo Pagamento
---
Através do menu **Financeiro > Tipo de Pagamento**, é possível configurar quais são os tipos de pagamento aceitos pelo sistema para a realização de solicitações.
Ao acessar a função, será apresentada uma tela em modo de inclusão de novo registro, com todos os campos em branco:

![image](https://user-images.githubusercontent.com/73498763/170780390-ad96535e-9b41-420c-9528-ad6fa11d21f1.png)


1- **Descrição:** A Descrição aparecerá no aplicativo indicando qual é a forma de pagamento.

2- **Taxa Fixa:** É um valor que será **repassado para a plataforma**, adicionalmente ao já configurado no serviço. 
**Não pode ser utilizado em serviços do tipo "entrega"**.  
- **Atenção:** o valor informado nesse campo, **NÃO** será adicionado ao valor da corrida. Trata-se apenas do valor que será repassado para a plataforma, "a mais" do que o valor já configurado nos serviços que utilizem essa forma de pagamento. **O valor da corrida não será alterado.**
- **Exemplo:** Uma corrida de **R$20,00** onde o repasse é de **25%**, O valor da corrida seria dividido em **R$15,00** para o prestador e **R$5,00** para a plataforma. Ao colocar uma taxa fixa de **R$2,00**, além dos **R$5,00**, a plataforma receberá mais **R$2,00**. Ficando **R$13,00** para o prestador e **R$7,00** para a plataforma.
- O valor definido aqui é somado ao repasse que é feito para a plataforma. Caso queira que esse valor não seja repassado para a plataforma, e ao invés disso, seja "somado" ao valor do prestador, é necessário definir o valor como "negativo" (ex.: "-3,00"). 
Dessa forma a plataforma "deixará" de receber esse valor (no caso receberá "a menos"), e com isso o valor ficará para o prestador (no caso ele receberá esse valor "a mais" já que não foi para a plataforma). Veja exemplo abaixo:

<img src="./.attachments/image-003a9015-0469-4747-a5e8-9a6f815867d1.png">

3- **Taxa Percentual**: funciona da mesma forma que a **Taxa Fixa**, porém o valor não será fixo e sim um valor percentual da corrida. Pode ser utilizado em tipos de solicitações de "Entrega".

4- **Posse Pagamento:** define quem terá a posse do pagamento (e precisará fazer o  repasse, caso ele exista) quando o cliente realizar o pagamento.

- **Exemplo:** O pagamento em **dinheiro** fica em **posse do prestador**, então quando existe repasse, o prestador que tem posse do pagamento repassa o valor da plataforma para ela. O pagamento em **cartão de crédito** fica em **posse da plataforma**, então quando o cliente paga pelo cartão de crédito através do aplicativo, a plataforma precisa repassar o valor do prestador para ele. 

5- **Ativo:** define se o tipo de pagamento aparecerá ou não como opção de pagamento.

6- **Depende do Prestador:** Marcando essa opção, define se o pagamento aparece para todos os prestadores ou não.
- Se este indicador **estiver marcado**, o tipo de pagamento estará disponível apenas para os prestadores que estiverem selecionados. Se **NÃO estiver marcado**, todos os prestadores terão este tipo de pagamento ativo (desde que ele esteja marcado/definido no serviço por região).

7- **Viagem:** Marque essa opção se esse tipo de pagamento será utilizado para solicitações do tipo "viagem".

8- **Entrega:** Marque essa opção se esse tipo de pagamento será utilizado para solicitações do tipo "Entrega" (coleta x entrega). 
- **Atenção:** se o tipo de pagamento for utilizado para entrega, ele não poderá utilizar a "Taxa Fixa", somente a "Taxa Percentual" (caso queira).  

9- **Calcular retorno para pagamento:**  

10- **Exibir Valor:** 

11- **Exibir Valor do Prestador:**  

12- **Permite prestador desabilitar:**  

13- **Ícone:**  


14- **Gravar:** Para incluir um novo registro, basta popular cada um dos campos, e **Gravar**.


## **Relação de Tipos de pagamento**
No final da tela, existe uma Grid que lista os Serviços por Região já cadastrados. 
- **Atenção:** Os registros que não tem o ícone de excluir, são obrigatórios no sistema, eles não devem ser editados, apenas inativados caso o administrador do sistema não queira utilizar esse tipo de pagamento.

<img src="./.attachments/image-89fa6060-9be8-485a-bcf4-dee5131644e3.png">

1- **Editar:** Clique nesse ícone, para editar um tipo de pagamento.

2- **Excluir:** Clique nesse ícone, para excluir um tipo de pagamento. 
- **Lembrando:** Conforme informado acima, os registros que não tem o icone de excluir, não devem ser editados também, pois são obrigatórios para o funcionamento do sistema. Apenas podem ser "inativados" se necessário.
