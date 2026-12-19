
# Tipo Pagamento
---
Através do menu **Financeiro > Tipo de Pagamento**, é possível configurar quais são os tipos de pagamento aceitos pelo sistema para a realização de solicitações.
Ao acessar a função, será apresentada uma tela em modo de inclusão de novo registro, com todos os campos em branco:

![image](https://user-images.githubusercontent.com/73498763/207431269-092982f4-6c8d-447f-8056-ee9164b44c32.png) 

1- ID: Número Identificador gerado automaticamente.

2- **Descrição:** A Descrição aparecerá no aplicativo indicando qual é a forma de pagamento.

3- **Taxa Fixa:** É um valor que será **repassado para a plataforma**, adicionalmente ao já configurado no serviço. 
**Não pode ser utilizado em serviços do tipo "entrega"**.  
- **Atenção:** o valor informado nesse campo, **NÃO** será adicionado ao valor da corrida. Trata-se apenas do valor que será repassado para a plataforma, "a mais" do que o valor já configurado nos serviços que utilizem essa forma de pagamento. **O valor da corrida não será alterado.**
- **Exemplo:** Uma corrida de **R$20,00** onde o repasse é de **25%**, O valor da corrida seria dividido em **R$15,00** para o prestador e **R$5,00** para a plataforma. Ao colocar uma taxa fixa de **R$2,00**, além dos **R$5,00**, a plataforma receberá mais **R$2,00**. Ficando **R$13,00** para o prestador e **R$7,00** para a plataforma.
- O valor definido aqui é somado ao repasse que é feito para a plataforma. Caso queira que esse valor não seja repassado para a plataforma, e ao invés disso, seja "somado" ao valor do prestador, é necessário definir o valor como "negativo" (ex.: "-3,00"). 
Dessa forma a plataforma "deixará" de receber esse valor (no caso receberá "a menos"), e com isso o valor ficará para o prestador (no caso ele receberá esse valor "a mais" já que não foi para a plataforma). Veja exemplo abaixo:

![image](https://user-images.githubusercontent.com/73498763/207431961-6655a957-b2e7-4991-8606-767b658d93e9.png) 

- **OBS:** Em virtude de uma atualização do dia **25/02/2026** o valor da taxa fixa e/ou percentual será cobrado do prestador mesmo ele estando com o tipo de acerto **PRÉ PAGO PERÍODO!**

4- **Taxa Percentual**: funciona da mesma forma que a **Taxa Fixa**, porém o valor não será fixo e sim um valor percentual da corrida. Pode ser utilizado em tipos de solicitações de "Entrega".

5- **Posse Pagamento:** define quem terá a posse do pagamento (e precisará fazer o  repasse, caso ele exista) quando o cliente realizar o pagamento.

- **Exemplo:** O pagamento em **dinheiro** fica em **posse do prestador**, então quando existe repasse, o prestador que tem posse do pagamento repassa o valor da plataforma para ela. O pagamento em **cartão de crédito** fica em **posse da plataforma**, então quando o cliente paga pelo cartão de crédito através do aplicativo, a plataforma precisa repassar o valor do prestador para ele. 

6- **Ícone**: Define o ícone que irá aparecer na hora de escolher o "Tipo de Pagamento" na solicitação. Tamanho recomendado 150 px, formato quadrado em PNG.  

7- **Ativo:** define se o tipo de pagamento aparecerá ou não como opção de pagamento.

8- **Depende do Prestador:** Marcando essa opção, define se o pagamento aparece para todos os prestadores ou não.
- Se este indicador **estiver marcado**, o tipo de pagamento estará disponível apenas para os prestadores que estiverem selecionados. Se **NÃO estiver marcado**, todos os prestadores terão este tipo de pagamento ativo (desde que ele esteja marcado/definido no serviço por região).

9- **Viagem:** Marque essa opção se esse tipo de pagamento será utilizado para solicitações do tipo "viagem".

10- **Entrega:** Marque essa opção se esse tipo de pagamento será utilizado para solicitações do tipo "Entrega" (coleta x entrega). 
- **Atenção:** se o tipo de pagamento for utilizado para entrega, ele não poderá utilizar a "Taxa Fixa", somente a "Taxa Percentual" (caso queira).  

11- **Calcular retorno para pagamento:**  Utilizado para serviços do tipo "Entrega". Quando essa opção estiver Marcada, ela levará em consideração os valores que forem informados dentro do serviço por região no campo "Preço para o Retorno do Pagamento". Ou seja, caso esse tipo de pagamento estiver com a opção marcada, as solicitações do tipo ENTREGA que utilizarem esse tipo de pagamento, será feito o calculo para retorno do pagamento.
Exemplo: pode ser utilizado para que o prestador (motoboy por exemplo), volte com o pagamento até o estabelecimento que ele fez a coleta.  

12- **Exibir Valor:** Exibe o Valor total da solicitação para o prestador na tela de aceite da solicitação.

13- **Exibir Valor do Prestador:**  Exibe o valor que o prestador terá direito ou irá ganhar na solicitação na tela de aceite.

- **Atenção**: As funções **"Exibir Valor" e "Exibir Valor do Prestador"**, são referentes somente ao tipo de pagamento que está editando. 
Na tela de "Configurações > Sistema", existe os mesmo campos que podem ser definido para a plataforma toda! São os campos **"Valor Visível" e "Valor prestador Visível"**, ou seja, eles precisam estar ativos para que os campos do tipo de pagamento funcionem também caso queira apresentar.  

14- **Permite prestador desabilitar**:  Com esta flag ativa, junto com a flag "Depende do Prestador" também ativa, faz com que o prestador possa habilitar ou desabilitar um tipo de pagamento, assim ele não recebendo solicitações dos que foram desabilitados.
- **OBS:** Caso o "Depende do Prestador" estiver desativado, esta flag não terá funcionalidade.

15- **Permite Receber Gorjeta**: Permite que o prestador possa receber gorjeta em solicitações com esse tipo de pagamento.

- **OBS 1**: Caso a opção "Permite Receber Gorjeta" estiver ativada, significa que se o cliente, ao realizar a solicitação, escolher o tipo de pagamento que estiver com essa opção ativa, ao final da solicitação, aparecerá a possibilidade de enviar gorjeta ao prestador.

- **OBS 2**: Caso a opção "Permite Receber Gorjeta" estiver desmarcado, significa que se o cliente, ao realizar a solicitação, escolher o tipo de pagamento que estiver com essa opção desativada, ao final da solicitação, não aparecerá a possibilidade de enviar gorjeta ao prestador.

16- **Permite Pagar Gorjeta**: Permite que o cliente pague a gorjeta com este tipo de pagamento. Na tela de "Tipo de Pagamento da Gorjeta" aparecerá as opções que estiverem com essa flag ativa.

- **ATENÇÃO**: Só é permitido ativar essa função em "Tipos de Pagamento" com posse para a PLATAFORMA, pois o saldo irá direto para a carteira do prestador. Tipos de Pagamento com posse para o PRESTADOR não são possíveis ativar.

17- **Permite Prestador Sugerir Valor**: Habilita a função de Negociação no app do prestador. Para mais informações, verifique a wiki sobre a ["Função Negocia", clique aqui.](https://github.com/devbasetecnologia/devmobility/wiki/Funcao-Negocia)  

17- **Gravar:** Para incluir um novo registro, basta popular cada um dos campos, e **Gravar**.

## **Relação de Tipos de pagamento**
No final da tela, existe uma Grid que lista os Serviços por Região já cadastrados. 
- **Atenção:** Os registros que não tem o ícone de excluir, são obrigatórios no sistema, eles não devem ser editados, apenas inativados caso o administrador do sistema não queira utilizar esse tipo de pagamento.

![image](https://user-images.githubusercontent.com/73498763/207434061-2747191d-92be-4d20-8203-1154916cee76.png) 

1- **Editar:** Clique nesse ícone, para editar um tipo de pagamento.

2- **Excluir:** Clique nesse ícone, para excluir um tipo de pagamento. 
- **Lembrando:** Conforme informado acima, os registros que não tem o icone de excluir, não devem ser editados também, pois são obrigatórios para o funcionamento do sistema. Apenas podem ser "inativados" se necessário.

# Tipo de Pagamento Delivery.

<img width="1540" height="448" alt="image" src="https://github.com/user-attachments/assets/3bd69a1c-8552-4485-9af6-2e32e7d7873d" />

**OBS:** Para ativar os tipos de pagamentos no módulo delivery é necessário marcar a opção Delivery no tipo de pagamento desejado, caso o tipo de pagamento seja em posse do estabelecimento (Dinheiro, Máquina de cartão, etc) é necessário marcar também a opção **Depende do Estabelecimento** e caso queira permitir que o estabelecimento desabilite/inative a forma de pagamento pelo painel de estabelecimento pode desmarcar a opção **Permite Establecimento Desabilitar**.