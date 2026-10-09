- [**Configurações do Sistema**](#configurações-do-sistema)
  * [**Conta de E-mail SMTP:**](#conta-de-e-mail-smtp)
  * [**Campos diversos**](#campos-diversos)
  * [**Configurações Agendamento**](#configurações-agendamento)
  * [**Carros apresentados no Mapa do cliente**](#carros-apresentados-no-mapa-do-cliente)
  * [**Parâmetros para aplicar a Taxa de Cancelamento**](#parâmetros-para-aplicar-a-taxa-de-cancelamento)
  * [**Valores Gorjeta**](#valores-gorjeta)
  * [**Visibilidade das Avaliações no Aplicativo**](#visibilidade-das-avaliações-no-aplicativo)
  * [**Checks diversos**](#checks-diversos)
    + [**Fluxo de consulta na abertura dos aplicativos (Splash)**](#fluxo-de-consulta-na-abertura-dos-aplicativos-splash)

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/UGdwUs8b5W8)

# **Configurações do Sistema**

O sistema possui uma tela para configurar inúmeras funcionalidades e parâmetros que tem impacto a nível de sistema (**Menu > Configurações > Sistema**). São configurações diversas, para diferentes situações, finalidades e funcionalidades.

## **Conta de E-mail SMTP:**
O sistema envia alguns e-mails automaticamente, como recibo, e-mail de redefinição de senha e etc.
A conta utilizada para este envio deve ser configurada nos campos abaixo:
![image](https://user-images.githubusercontent.com/73498763/214594904-0f86a87c-84e6-4961-b57d-4cb5f4059f6a.png)

Na parte inferior da tela é possível efetuar um teste se as informações informadas acima estão corretas e o e-mail está funcionando no sistema:
![image](https://user-images.githubusercontent.com/73498763/214594937-c9fa3b00-28f4-4dea-857b-93c69dd12381.png)


Obs: Para um envio de e-mails massivo indicamos a contratação da plataforma transacional de envio de E-mail SMTP da [SendinBlue](https://pt.sendinblue.com/). O envio de e-mail massivo feito diretamente por um servidor comum de e-mails pode causar bloqueio do e-mail e até mesmo do domínio, por isso a indicação do SendinBlue pode ser em alguns casos a única maneira de evitar tal transtorno.

## **Campos diversos**
<img width="1461" height="400" alt="image" src="https://github.com/user-attachments/assets/79f47f5f-315e-48f1-9844-137b1524efd2" />

1- **E-mail Contato:** Email para contato com a plataforma, exibido em "Templates de E-mail" enviados;

2- **E-mail SAC:** Email para contato com a plataforma, utilizado pelo sistema para informar qual conta deve receber os e-mail de ocorrências e atendimento (menu "Fale Conosco" no aplicativo);

3- **E-mail Financeiro:** Email para contato com o financeiro da plataforma;

4- **Tentativas Solicitação:** Quantidade de vezes em que o Serviço de envio de solicitações chama um (ou mais) prestador(es), a quantidade que configurar neste campo representa quantas vezes o sistema deve enviar a solicitação até que algum prestador atenda, ou até atingir o status "Excedeu Tentativas". Caso seja chamada individual, será chamado essa quantidade de vezes "um a um", e caso esteja configurado para utilizar a "chamada multipla de prestadores", será acionado os prestadores conforme a quantidade definida (na primeira, segunda e demais seguintes) essa quantidade de tentativas.   

5- **Timeout Aceite Solicitação:** Tempo (em segundos) em que a solicitação aguarda uma resposta (se aceita ou rejeita) do prestador. Depois deste período, a solicitação é enviada para outro. OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 15 SEGUNDOS;

6- **TimeOut Aceite Proposta:** Tempo (em segundos) em que o Cliente precisa Aceitar ou Recusar a proposta de negociação e os Motoristas precisam aguardar após enviar sua proposta. Depois desse período sem ter a proposta aceita do motorista, é recusada e enviada para outro motorista.
 
7- **Tempo Serviço WebJob:** Tempo (em segundos) em que o servidor verifica as solicitações existentes e as envia para os prestadores. OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 10 SEGUNDOS;  

7.1- **Fator Máximo para Dinâmicas:** Defina nesse campo o valor máximo para uma dinâmica quando existir tanto dinâmica de origem e destino ativas na região. Exemplificando: Caso tenha ambas dinâmicas (origem e destino) ativadas em uma mesma região, se a somatória de ambos fatores (origem + destino) for superior ao valor informado nesse campo, o sistema considerará o valor que for informado (e não a somatória). Resumindo, funcionará como um limitador do valor da dinâmica.  

8- **Aceitar Solicitação em Viagem KM:** Distância (em KM) que o prestador deve estar para finalizar a solicitação atual para poder receber novas solicitações. Exemplo, com o valor "1" nesse campo, quando faltar 1 km (ou menos) de distancia para finalizar a corrida em andamento, o prestador estará apto a atender outras solicitações. Acima do KM informado, o sistema não enviará outras solicitações. Recomendamos deixar o valor desse campo sempre baixo;

![image](https://github.com/user-attachments/assets/37f7fca3-9432-4bcf-a7ba-92da2767cc29)


9- **Quantidade Dias Avaliação Obrigatória:** Quantidade de dias em que o aplicativo obriga o passageiro a avaliar uma solicitação. (Ex: Se o campo estiver com 5, durante os 5 dias seguintes da solicitação o aplicativo irá solicitar a avaliação da última solicitação logo quando o aplicativo for aberto, não sendo possível efetuar nova solicitação caso o passageiro não avalie. No sexto dia a avaliação deixa de ser obrigatória). Esse campo deve estar preenchido pelo menos com "1" (dia), não deixe o valor "0" (zero). Caso não queria obrigar a avaliação, desmarque a opção "Avaliação Obrigatória" nos "Checks diversos" conforme explicado mais abaixo;

10- **Cliente Padrão:** Usuário padrão do sistema, utilizado pela tela de Novo Pedido para efetuar chamadas a partir do painel web pelo administrador. Ver documentação completa na wiki "Inclusão de Solicitações via Painel" "https://github.com/devbasetecnologia/devmobility/wiki/Inclusão-de-Solicitações-via-Painel-Adm"

11- **Administrador Padrão (Chat Web):** É definido qual o Administrador que estará aparecendo o nome nas mensagens para os Clientes e Prestadores nas solicitações. 

12- **Telefone de Contato:** Número do telefone para contato com o serviço de atendimento ao cliente da plataforma, que será disponibilizado na opção Fale Conosco;

13- **Telefone de Contato Whatsapp:** Número do telefone para contato com o serviço de atendimento ao cliente da plataforma, que será disponibilizado na opção Fale Conosco na opção de "Enviar Mensagem Whatsapp" neste menu;

14- **Link App Android:** Link do Aplicativo Android (Passageiro) para preencher o e-mail de comunicado de mudança de aplicativo e indicação;

15- **Link App iOS:** Link do Aplicativo iOS (Passageiro) para preencher o e-mail de comunicado de mudança de aplicativo e indicação;

16- **Link App Android Prestador:** Link do Aplicativo Android (Motorista) utilizado em indicação;

17- **Nome do App:** Nome do aplicativo utilizado para preencher os e-mails enviados pelo Sistema;

18- **Assinatura/Foto:** Nesta campo define qual o tipo de comprovante será utilizado em solicitações de Entrega;

19- **Imagem Template E-mail:** Imagem exibida nos templates de e-mail que são enviados para os clientes e prestadores: recibo, redefinição de senha e etc;

- **Atenção:** Não existe tamanho exato definido. Porém, recomendamos que a imagem não seja muito grande (tanto em Dimensão, como em tamanho), e assim evitar que ela não seja "carregada" no e-mail enviado ao cliente.
- O ideal é que as **dimensões tenha aproximadamente 300x300 ou 400x400** (se for imagem quadrada). Se for uma imagem retangular, **tente evitar que ela passe essas dimensões** na altura, ou na largura.
- **Além das dimensões, é muito importante evitar usar imagens "pesadas"**, ou seja, com muitos KB (KBytes) ou MB (MegaBytes), pois isso também pode causar demora ao carregar para o cliente. **Utilize imagens com poucos "KBs"** (KBytes). Veja imagens de exemplo abaixo: *(quadrada e retangular)*
- O texto da imagem enviada não pode ter "espaço" entre uma palavra e outra. Deve ser "tudo junto". Exemplo: não usar "imagem email.jpg", pois não vai funcionar, **precisa ser "imagememail.jpg" (tudo junto), assim funcionará.**

<img width="480" height="200" alt="image" src="https://github.com/user-attachments/assets/79430547-050f-4a2c-92ac-c2a3d6c0a693" />


## **Configurações Agendamento**

<img width="1338" height="200" alt="image" src="https://github.com/user-attachments/assets/9d2a95b9-a12a-4357-ae6e-67723cf9eb55" />     

Configuração Assumir Agendamento:

1- **Não Permite o Prestador assumir um agendamento:** Neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, o sistema escolherá automaticamente o prestador apto para atender a solicitação e o enviará a solicitação como uma corrida normal;


2- **Permite a um prestador assumir agendamento:** Neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, a solicitação será listada para todos os prestadores em condições de atender a solicitação, e um deles poderá assumir a responsabilidade por essa solicitação agendada;


3- **Prestador pode iniciar diretamente a corrida agendada sem precisa antes assumir o agendamento:** Neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, a solicitação será listada para todos os prestadores em condições de atender a solicitação, e um deles poderá iniciar a solicitação a partir da tela de agendamento, mesmo sem tê-la assumido;
- **OBS:** Caso o prestador tenha sido VINCULADO a solicitação agendada pelo ADMINISTRADOR o mesmo poderá INICIAR a corrida sem a necessidade de aguardar o horário de agendamento, independente do tipo de configuração de ASSUMIR AGENDAMENTO for definida.


4- **Minutos de tolerância para iniciar corrida após o horário agendado:** Tempo (em minutos) após o horário agendado, que o prestador poderá iniciar a corrida diretamente pela tela de agendamento. Este tempo configurado impacta nas 3 opções anteriores. Nas opções 1 e 2 caso o prestador seja o responsável pela solicitação tendo sido escolhido pelo criador da solicitação ou tendo assumido posteriormente, e na opção 3 independentemente de ser o responsável;

5- **Máximo de Dias para Agendamento:** Neste campo é definido até quantos dias pode ser criado o agendamento. Por exemplo, se definido como "30" (30 dias) o cliente/administrador pode criar um agendamento para daqui a no máximo 30 dias, mais que isso não será possível. 

## **Carros apresentados no Mapa do cliente**

É possivel definir a quantidade de carros que será apresentado no mapa do cliente, quando ele for realizar uma solicitação.

<img width="795" height="131" alt="image" src="https://github.com/user-attachments/assets/577d404f-7aff-42ff-ba03-ab94b1500e96" />

- **Quantidade de prestadores próximos:** O número informado nesse campo, representa a quantidade máxima de imagens de veículos que aparecerão próximos da origem da solicitação, caso haja essa quantidade de prestadores online. 
Se o número de prestadores online nessa região e raio informado for menor do que o valor que consta nesse campo, o sistema mostrará o valor real de motoristas online.
(Recomendamos não definir um valor muito alto nesse campo, para não gerar lentidão nos aparelhos dos passageiros ao consultar. Lembre-se, quanto mais informações geradas na tela do celular, maior o consumo de memória).  
**Sugerimos utilizar por volta de 10 prestadores nesse campo, para evitar lentidão conforme informado acima. Nunca ultrapasse 20.**  

- Algumas considerações:  
1 - O app exibe os motoristas disponíveis, online, no raio (conforme mais abaixo);  
2 - O app exibe apenas motoristas que não estão na blacklist do cliente;  
3 - O app exibe apenas motoristas em dia, e com saldo acima do limite negativo permitido.  

<img width="795" height="106" alt="image" src="https://github.com/user-attachments/assets/ab574f0e-1023-49ea-8b45-d41c816cbe48" />

- **Raio prestadores Próximos:** O número informado nesse campo, representa o raio de distancia em KMs, baseado na origem da solicitação, que as imagens dos veículos serão apresentados no mapa do aplicativo do passageiro.
(Novamente recomendamos não definir um valor muito alto nesse campo, para não gerar lentidão nos aparelhos dos passageiros ao consultar).
**Sugerimos não ultrapassar de 5 kms.**

**Exemplo de como é apresentado no app do passageiro.**

<img width="350" height="688" alt="image" src="https://github.com/user-attachments/assets/993c6735-1239-467e-a373-121fa6dae108" />


## **Parâmetros para aplicar a Taxa de Cancelamento**

![image](https://user-images.githubusercontent.com/73498763/117462679-474fe080-af25-11eb-8442-946a9c43e641.png)  

- **Cancelamento Distância que o Prestador Deve Andar Até Passageiro:** Informe nesse campo a distância em KMs, que o prestador deve se locomover em relação ao passageiro, para que a Taxa de cancelamento, por parte do passageiro, seja aplicada. O prestador precisa se locomover (percorrer) no mínimo a distância informada nesse campo, EM DIREÇÃO AO PASSAGEIRO, para que a taxa de cancelamento seja aplicada no passageiro, caso o passageiro cancele a solicitação.  
Caso o passageiro cancele, e o prestador não percorreu a distância informada (em sua direção), a taxa não será aplicada.  
Essa configuração visa minimizar os casos de taxa que são aplicadas, quando o motorista "não foi até o passageiro", ou mesmo esteja demorando para ir até ele.  
- Lembrando que o prestador precisar percorrer essa distância, em sentido ao ponto de origem (baseado no momento em que ele aceito), se ele não andar, ou andar "em sentido oposto" por exemplo, a taxa não será aplicada também.  
**Atenção:** Além disso, também deve ser considerado o TEMPO para aplicar a taxa no cliente, que é configurado dentro de cada serviço por região. Ou seja, o sistema considera o a DISTANCIA desse campo e o TEMPO do serviço por região, para aplicar (ou não) a taxa de cancelamento.


![image](https://user-images.githubusercontent.com/73498763/117462978-8ed66c80-af25-11eb-9a87-11d5b8381fec.png)  

- **Distância Máxima Prestador Até Passageiro Exibe Cliente Não Encontrado:** Informe nesse campo a distância máxima em KMs, que o prestador precisa estar em relação a origem da solicitação (local de embarque do passageiro), para que seja exibido a opção "cliente não encontrado" ao prestador, quando ele cancelar a solicitação, evitando assim que ele (prestador) receba a taxa por cancelamento.  

![image](https://user-images.githubusercontent.com/73498763/155314757-49373eca-60b1-491b-8819-115cc1029f79.png)  

- **Distância mínima que o Prestador deve estar para Iniciar a Viagem:** Defina nesse campo a distância mínima (em "KMs") que o prestador deve estar do ponto de origem, para iniciar a corrida. Se ao iniciar a corrida, o prestador estiver acima da distância informada (ou seja, mais longe do local de embarque), será gerado uma ocorrência e um alerta na plataforma. Ex.: 0,30 são 300 metros "de tolerância" do local de embarque (ponto de origem da solicitação).  

**Exemplo de Alerta/Notificação na plataforma para o Adm, caso o prestador esteja "além" da distância informada, e inicie a corrida:**  

![image](https://user-images.githubusercontent.com/73498763/222245826-9d53fa96-6c22-4b29-b94c-ac48e4663c92.png)  
![image](https://user-images.githubusercontent.com/73498763/222246109-0d188b16-8602-49bf-ab04-3928c7410678.png)  


**Exemplo de Alerta no app do prestador, caso o prestador esteja "além" da distância informada, e inicie a corrida:**  
![image](https://user-images.githubusercontent.com/73498763/222245419-8328dae8-fc4c-4f8b-b46a-7811de8eb7ea.png)

## **Chamada a múltiplos prestadores**
![image](https://github.com/user-attachments/assets/36f7ff96-8ed2-486f-9028-ca7e50e729c0)

1- **Habilita chamada a múltiplos prestadores:** Com essa flag marcada ficará ativo a chamada a múltiplos prestadores, Para mais informações consulte a wiki sobre [Chamada a múltiplos prestadores](https://github.com/devbasetecnologia/devmobility/wiki/Chamada-multipla-Prestadores)

2- **Utiliza Lista de Solicitações Pendentes:** Com essa flag marcada ficará ativo a Lista de Solicitações Pendentes, Para mais informações consulte a wiki sobre [Lista de Solicitações Pendentes](https://github.com/devbasetecnologia/devmobility/wiki/Solicita%C3%A7%C3%B5es-Pendentes)




## **Valores Gorjeta**

Neste campo é possível pré-definir até 4 valores que irão aparecer para o cliente enviar gorjeta para o prestador.

![image](https://user-images.githubusercontent.com/73498763/207427212-4b6cc75f-da1b-455c-bcbe-008d757fd2e8.png)  

Dessa forma que irá aparecer na tela do cliente:

![image](https://user-images.githubusercontent.com/73498763/207427544-6f05345f-4baf-49f7-a5be-124f70d8b1f9.png)  

## **Visibilidade das Avaliações no Aplicativo**

O administrador poderá alterar a forma que será apresentado a avaliação no aplicativo do prestador ou cliente, podendo definir de forma diferente para cada aplicativo. Dentre as opções poderá escolher entre: "Esconder Tudo", "Exibir somente as notas" ou "Exibir Tudo"
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/d9244044-1a27-41dd-8674-1d0aa275a65e)

Para mais detalhes verifique na wiki de "Avaliações" ([Veja mais orientações aqui](https://github.com/devbasetecnologia/devmobility/wiki/Avaliações#alterar-exibição-no-aplicativo-do-prestadorcliente));

## **Checks diversos**
  
![image](https://github.com/user-attachments/assets/1ac68d69-3193-4e64-b274-b28452f8a4ae)
     


1- **Serviço Feminino:** Informa que o sistema possui serviço feminino para o aplicativo do prestador com gênero feminino ter a opção de atender somente serviços femininos ou não (ver documentação mais detalhada em [Serviço Feminino](/SERVIÇOS/Serviço-Feminino));
- **Atenção:** Deixar essa opção **desmarcada**, NÃO afeta os serviços femininos (Ex.: Pink, Mulheres, etc). Somente não será apresentado na tela das prestadoras, a opção de atender "Apenas mulheres", conforme imagem abaixo.

<img width="350" height="688" alt="image" src="https://github.com/user-attachments/assets/c12b6a14-50dd-4e0c-bed3-a0faf6d60be1" />


2- **Valor Visível Andamento**: Com está flag ativa é possivel o prestador verificar o Valor Total da solicitação nos detalhes durante a corrida. Com esta flag ativa também irá aparecer quando prestador iniciar a solicitação logo acima do campo "finalizar viagem". Caso esteja desativado não irá aparecer o Valor Total nos detalhes da solicitação e nem na parte superior durante a viagem.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/7b2c9125-47a6-43e3-ab0d-308136a123c4)

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/64342b4f-fd62-4b9a-b9cb-6329b6764380)

3- **Avaliação Obrigatória:** Exige avaliação obrigatória após o término de uma solicitação. Esta opção está interligada e também utiliza a configuração "8" (***Qtde dias avaliação obrigatória***) dos [campos diversos](https://github.com/devbasetecnologia/devmobility/wiki/Configura%C3%A7%C3%B5es-Sistema#campos-diversos), veja mais acima;

4- **Tela Encontrar passageiro:** No app do motorista, isso decide se mostra os botões "Encontrar o passageiro" e "Cheguei no local de origem" antes do botão "Iniciar viagem";

5- **Abrir rota automático:** Quando aperta no botão "Iniciar corrida" ou de chegou ao destino de parada, abre o app de mapa direto ou janela para escolher entre eles (de acordo com config do aparelho). Se não tiver marcado, não faz nada;

6- **Exibe botão rota:** Exibe o botão redondo para abrir app de mapa ou janela para escolher entre eles (de acordo com config do aparelho);

7- **Exibe celular do cliente:** Durante uma chamada, através do detalhe da solicitação em andamento, permite ao motorista ter acesso ao número de telefone do passageiro (veja abaixo);  
<img width="333" height="667" alt="image" src="https://github.com/user-attachments/assets/30d6e953-4675-4a18-885e-55884e8c2aee" />
<img width="325" height="633" alt="image" src="https://github.com/user-attachments/assets/4be602bd-245f-458f-918f-8c6bd00c9e92" />  


**Atenção:** Após a atualização 7.8 o prestador também poderá ter acesso ao número de telefone do passageiro ao assumir um agendamento (veja abaixo):

<img width="439" height="688" alt="image" src="https://github.com/user-attachments/assets/9cf24623-f5d0-4dc4-8bf6-c957e4262971" />

8- **Foto do cliente Obrigatória:** No aplicativo do cliente, durante o cadastro é obrigatório informar uma imagem para o perfil para completar o cadastro;

9- **Conta bancária obrigatória:** Exige o preenchimento da conta bancária do prestador durante o cadastro pelo aplicativo;

10- **Endereço prestador obrigatório:** Exige o preenchimento do endereço do prestador durante o cadastro pelo aplicativo;

11- **Documento prestador obrigatório:** Exige o envio dos documentos do prestador durante o cadastro pelo aplicativo;

12- **Permite informar destino depois:** No aplicativo do passageiro, exibe a opção de informar o destino depois. Nesse caso, clicando nessa opção é possível iniciar uma solicitação sem informar o endereço de destino. (Veja imagem abaixo)

- **Atenção 1:** Caso este campo esteja DESATIVADO e o campo de informar destino depois configurado no menu "Cadastros > Regiões" da região estiver ATIVO, não irá funcionar, é necessário que este campo esteja ATIVO para que o da Região funcione corretamente.

- **Atenção 2:** Esse campo **não pode ser usado quando a opção "Valor Pré calculado" esteja marcada** dentro do Serviço por Região. Pois o serviço com "valor pré calculado", utilizará o valor que foi estimado, conforme o destino informado na hora que é feita a solicitação. 
Se o passageiro marcar "Informar destino depois", não haverá destino informado, e com isso o valor da distância ficará "0" (zero).
  **Resumindo**, para o funcionamento correto do sistema, o admin precisa escolher:
=> Deixar como "NÃO pre-calculado" (Opção "Valor pré calculado" DESMARCADA), ou;
=> NÃO informar destino depois (Opção "Permite informar destino depois" DESMARCADO).

- A opção **"Valor pré calculado"** fica em "Configurações > Serviços > Serviços por Região", dentro de cada serviço. Veja o tópico [Serviços por Região](/SERVIÇOS/Serviços-Por-Região).

<img width="420" height="688" alt="image" src="https://github.com/user-attachments/assets/734964f7-a0c6-4d0a-a6bb-31dee1d44bf3" />

13- **Exibir tipo serviço horizontal:** Exibe as categorias horizontalmente, criando uma scroll bar caso ultrapasse os limites da tela. Caso não esteja marcado, todas as categorias são exibidas de forma empilhadas na tela, com no máximo 3 serviços por linha;

- **Exibir Tipo Serviço Horizontal: Marcado**

<img width="357" height="781" alt="image" src="https://github.com/user-attachments/assets/389c062b-07ac-4515-9087-4d3b656fcabd" />  


- **Exibir Tipo Serviço Horizontal: Desmarcado**

<img width="420" height="688" alt="image" src="https://github.com/user-attachments/assets/9a10bc48-dcb1-4d64-84ae-d6fc284b4a69" />

Obs: Caso existam mais de 6 serviços ativos e o sistema esteja com a opção Exibir Tipo Serviço Horizontal: Desmarcada, também será exibido um scroll para acessar o restante dos serviços.

<img width="310" height="581" alt="image" src="https://github.com/user-attachments/assets/41f9b8bb-741d-4b97-8b04-87597ffc1f8b" />


14- **Exibe Chat**: Exibe botão de chat para prestador e cliente durante a solicitação;

15- **Exibe Tipo de pagamento**: Marque essa opção para exibir o tipo de pagamento na tela de aceite da corrida para o prestador. Caso a opção esteja desmarcada, o tipo de pagamento que o cliente escolheu na hora de realizar a solicitação não aparecerá na tela de aceite, somente no final da corrida, quando o prestador for encerrar a solicitação.  

16- **Utiliza Validação por SMS:** Validação de número de celular através do envio de um código de validação por SMS.
Obs: Antes de ativar essa validação, verifique se o cadastro no serviço Marktel está correto e se existe pacote de créditos SMS, ativar a validação sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!

17- **Utiliza Login por Facebook no app** (DESCONTINUADO por burocracias do Facebook): Define se o botão de login por Facebook, estará disponível nos apps do cliente e do prestador. (Obs: Antes de ativar essa funcionalidade, verifique se os dados necessários já foram fornecidos e devidamente configurados na plataforma; ativar sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!)

18- **Utiliza Login pelo Google no app:** Define se o botão de login pelo Google, estará disponível nos apps do cliente e do prestador. (Obs: Antes de ativar essa funcionalidade, verifique se os dados necessários já foram fornecidos e devidamente configurados na plataforma; ativar sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!)

- Tela com as opções de login Facebook e Google:

<img width="420" height="688" alt="image" src="https://github.com/user-attachments/assets/333f628f-505a-4ed7-8b99-c2e569d6a806" />

19- **Utiliza Parcerias:** Marque esse campo para utilizar o menu de Parcerias nos APPs (cliente e prestador). Veja mais sobre o assunto na wiki referente a ["Parcerias"](https://github.com/devbasetecnologia/devmobility/wiki/Parcerias).  

20- **Valida CPF na Receita:** Valida o CPF do cliente e do prestador na receita federal.

- **Obs:** Antes de ativar essa validação, é necessário que seja contratado o serviço de Validação de CPF na receita. Não ative antes de efetivar a contratação.  
A validação é feita por empresa terceira (NewDbase), mas a contratação é diretamente com nossa equipe DevBase. Veja o [tópico dos "itens entregáveis"](https://github.com/devbasetecnologia/devmobility/wiki/2.-Entreg%C3%A1veis-Para-Customiza%C3%A7%C3%A3o#valida%C3%A7%C3%A3o-de-cpf-opcional). 



21- **Lista serviço comum para cliente conveniado:** Um cliente conveniado a uma empresa por padrão não tem acesso a visualizar e fazer pedidos para outros serviços (categoria). Quando esta opção está marcada, o cliente vinculado a uma empresa conveniada terá acesso aos serviços comuns, como **X**, **Select** e **Black**;  

22- **Exibe chat admin no app:** Com essa função ativada, o sistema exibirá no chat dos apps (passageiro e prestador) a opção do administrador, ou seja, permitirá que o administrador da plataforma envie mensagem de diretamente nos APPs se necessário. 
Isso será possível somente durante uma corrida (solicitação), enquanto ela estiver "em andamento". 
Para que o admin envie a mensagem, ele precisará acessar o ícone dentro da plataforma, na parte superior direita (símbolo de dois "balõezinhos". Ao clicar, será exibido as corridas em andamento e a opção de enviar a mensagem via chat tanto para o cliente como para o prestador. Veja print abaixo para ajudar no entendimento:  
<img width="933" height="310" alt="image" src="https://github.com/user-attachments/assets/48ea1757-a966-4b6e-ad9d-ccb875a26be9" />
   

23- **Utiliza Tarifa Dinâmica:**  Para poder utilizar Tabela Dinamica é necessário estar com esta opção ativa, caso esteja desativada qualquer configuração de tabela dinamica realizado não será levado em consideração.

24- **Janela Tarifa Dinâmica:**  Com a opção marcada, será apresentada para o cliente um aviso referente ao fator da dinamica que será aplicado.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/ab068fa1-a428-4d18-998b-b7881eb72cc8)


25- **Utiliza Itens Perdidos:**  Com está flag ativa será possivel os clientes utilizarem o serviço de "Itens Perdidos".


26- **Utiliza Viagem:**  Com está flag ativa será possível configurar um serviço de "Viagem" e os clientes utilizarem o serviço de "Viagem" no aplicativo. E no painel administrativo terá acesso ao menu "Solicitações > Viagem".

27- **Utiliza Entrega:**  Com está flag ativa será possível configurar um serviço de "Entrega" e os clientes utilizarem o serviço de "Entrega" no aplicativo. E no painel administrativo terá acesso ao menu "Solicitações > Entrega". Para mais informações consulte a wiki sobre [Serviço de Entrega](https://github.com/devbasetecnologia/devmobility/wiki/Serviço-de-Entregas)

28- **Utiliza Entrega Cliente:** Com essa flag marcada é liberado a opção de menu entregas no app de cliente.

 
29- **Utiliza Entrega Expressa:** Com esta flag marcada seria possível criar serviços do tipo entrega expressa. Para mais informações consulte a wiki sobre [Serviço de Entrega Expressa](https://github.com/devbasetecnologia/devmobility/wiki/Entrega-Expressa)

30- **Exibe chat Entrega:**


31- **Exibe chat Admin Entrega no APP:**  

32- **Utiliza Suspensão:**  Responsável por ativar a configuração/Menu de "Punição" dos prestadores, no menu "Prestadores > Punição". Para mais informações consulte a wiki sobre [Punição](https://github.com/devbasetecnologia/devmobility/wiki/Punição)

33- **Utiliza Blacklist:**  Permite com que um prestador inclua um passageiro, assim como o passageiro inclua um prestador, em uma lista, para que não ocorra mais solicitações entre ambos (prestador X cliente). Isso é feito através de uma avaliação ao final da corrida, com nota baixa (uma estrela), e marcando a opção que é apresentada. Para mais informações consulte a wiki sobre [BlackList](https://github.com/devbasetecnologia/devmobility/wiki/Blacklist)

34- **Utiliza Validação por Email:** Ao ativar essa opção, o sistema exigirá a validação do e-mail para novos cadastros de CLIENTES (passageiro) via aplicativo. Será enviado para o cliente um e-mail com link de verificação, para que o cadastro seja possível.

- **OBS: Limite de até "3 envios por dia" por cliente. Essa funcionalidade está disponível somente para cadastro de CLIENTES (Passageiros). Não ocorre em cadastro de prestador (motorista).**    

35- **Utiliza Indicação:**  Trata-se da funcionalidade para possibilitar a indicação de novos usuários para os aplicativos, permitindo oferecer incentivos em forma de benefícios/prêmios para os envolvidos, tanto para quem indicou, quanto para quem foi indicado. Para mais informações consulte a wiki sobre [Indicação](https://github.com/devbasetecnologia/devmobility/wiki/Indicação)

36- **Utiliza Serviço de Venda:**  Com está flag ativa será possível configurar um serviço de "Venda" e os clientes utilizarem o serviço de "Produtos e Serviços" no aplicativo. E no painel administrativo terá acesso ao menu "Solicitações > Vendas". Para mais informações consulte a wiki sobre [Serviço de Vendas](https://github.com/devbasetecnologia/devmobility/wiki/Serviços-de-venda-(Exemplo-Água-e-Gás))

37- **Utiliza Método de finalizar Off-line:** Com esta opção ativa será possível os prestadores finalizarem as solicitações mesmo com a internet desligada. Para mais informações consulte a wiki sobre [Finalizar em Modo Off-Line](https://github.com/devbasetecnologia/devmobility/wiki/Finalizar-corridas-em-modo-off-line)

38- **Exige Selfie:** Exige uma foto do rosto do cliente/motorista tirada no momento do cadastro. Caso está flag estiver desativada, os clientes/motoristas poderão utilizar uma foto da galeria (mesmo que não seja do rosto). Para mais informações consulte a wiki sobre [Exige Selfie](https://github.com/devbasetecnologia/devmobility/wiki/Obrigar-foto-no-cadastro---Exigir-Selfie)

39- **Ocorrêcia Valor Não Pago:** Com a opção ativada nas configurações, ao finalizar a viagem, motorista pode abrir ocorrência informando que não recebeu ou recebeu parcialmente o pagamento da solicitação. Nesses casos, ao verificar a ocorrência o administrador pode alterar as informações de pagamento, fazendo com que o sistema altere as movimentações financeiras e inclua o valor faltante como saldo negativo para o cliente - função disponibilizada através do botão "Cliente Não Pagou Corretamente" na tela de detalhe da solicitação. Para mais informações consulte a wiki sobre [Cliente não pagou corretamente](https://github.com/devbasetecnologia/devmobility/wiki/Cliente-não-pagou-corretamente)

40- **Permite utilizar PIX:** Permite o motorista incluir/editar/visualizar as informações do pix nos dados bancários

41- **Chave PIX Obrigatória:** Torna obrigatório o preenchimento dos dados de pix pelo prestador. Caso a opção "Permite utilizar PIX" estiver desmarcada, nem mesmo será apresentado a opção do PIX nos dados bancários. 

42- **Permite cadastro com CNPJ para Clientes:**

43- **Permite cadastro com CNPJ para Prestadores:**

44- **Utiliza Audio no Chat:** Com está opção ativa é possivel os clientes e motoristas enviarem mensagem de Áudio no Chat da solicitação. Para mais informações consulte a wiki sobre [Áudio no Chat](https://github.com/devbasetecnologia/devmobility/wiki/Áudio-no-chat)

45- **Utiliza Saldo Parcial:** Disponibiliza a utilização do Saldo Parcial nas solicitações. Para mais informações consulte a wiki sobre [Saldo Parcial](https://github.com/devbasetecnologia/devmobility/wiki/Pagamento-com-saldo-parcial)

46- **CashBack Master:** Com esse campo marcado, no serviço por região apenas mostrará os demais campos de configuração de cashback para os "admin" com perfil master e sem filial e região. Ou seja, se estiver marcado, perfis que tenham filtro de Filial/Região não poderão alterar.

47- **Cliente informa motivo de cancelamento:** O sistema permite que o cliente informe o motivo do cancelamento após cancelar uma solicitação. Para mais informações consulte a wiki sobre [Motivo Cancelamento](https://github.com/devbasetecnologia/devmobility/wiki/Motivos-de-Cancelamento)

48- **Prestador informa motivo de cancelamento:** O sistema permite que o prestador informe o motivo do cancelamento após cancelar uma solicitação. Para mais informações consulte a wiki sobre [Motivo Cancelamento](https://github.com/devbasetecnologia/devmobility/wiki/Motivos-de-Cancelamento)

49- **Agendamento pelo Aplicativo:** Permite o Cliente realizar o agendamento de uma solicitação pelo aplicativo. Para mais informações consulte a wiki sobre [Agendamento App Cliente](https://github.com/devbasetecnologia/devmobility/wiki/App-Passageiro#agendamento-de-solicitações-pelo-app-do-passageiro)

50- **Permite realizar agendamento na tela principal:** Com está flag ativa, o cliente pode realizar um agendamento direto pela tela inicial do aplicativo, não sendo necessário acessar pelo menu "Agendamento" do aplicativo.

51- **Permite criar solicitação para terceiros:** Possibilita a criação de uma solicitação para uma pessoa terceira. Para mais informações consulte a wiki sobre [Viagem para Terceiros](https://github.com/devbasetecnologia/devmobility/wiki/Viagem-para-Terceiros)

52- **Altera passageiro na tela principal:** Com está flag ativa, o cliente pode realizar uma solicitação para terceiro direto pela tela inicial do aplicativo, não sendo necessário acessar pelo menu "Para outra Pessoa" do aplicativo.

53- **Exibe Recebíveis GatewayApp:** Exibe no aplicativo do prestador os dados referente as unidades recebíveis, um dado controlado pelo gateway para clientes que trabalham com SPLIT de pagamento. 

54- **Utiliza Transbordo de Serviço:** Com está flag ativa disponibiliza a funcionalidade de Trasbordo de Serviço, configurada no menu "Configurações > Serviços > Serviço por Região". Para mais informações consulte a wiki sobre [Transbordo de Serviço](https://github.com/devbasetecnologia/devmobility/wiki/Serviços-Por-Região#transbordo-de-serviço)

55-**Desativar Push delocalização:** Desativa o envio da geolocalização via notificação Push entre os Apps em tempo real, durante o atendimento da viagem.

56 - **Tela aceitar com Mapa**: Com está flag ativa será alterado a tela de aceite do motorista, apresentando mais informações detalhadas sobre a corrida, assim como a rota da corrida. Para mais informações consulte a wiki sobre [Tela de Aceite de corrida ‐ App Prestador](https://github.com/devbasetecnologia/devmobility/wiki/Tela-de-Aceite-de-corrida-‐-App-Prestador)

57 - **Permite favoritar Prestadores**: Com está flag ativa será possível os clientes realizarem a inclusão dos motoristas na Lista de Favoritos deles. Para mais informações consulte a wiki sobre [Favoritar Prestadores](https://github.com/devbasetecnologia/devmobility/wiki/Favoritar-Prestadores)

58 - **Permite Taxímetro Virtual**: Com está flag ativa será possível os motoristas na criação de solicitações pelo proprio aplicativo (Corrida Prestador/Maçaneta) utilizarem o Taxímetro, alterando o valor da corrida em tempo real. Para mais informações consulte a wiki sobre [Abrir Corrida ( Maçaneta )](https://github.com/devbasetecnologia/devmobility/wiki/Abrir-Corrida-(-Maçaneta-)#taximetro-virtual)

59 - **Utiliza Directions Simulação**: Após o ACEITE DO MOTORISTA na solicitação, ocorrerá uma consulta de Directions para definir a rota do motorista até o cliente.

- **Caso está flag esteja ATIVO**, a consulta feita inicialmente será salva e utilizada durante todo o trajeto do motorista até o cliente, assim não ocorrendo o "recalculo" da rota (linha) no aplicativo do passageiro, e também evitando CUSTOS com a API. 

- **Caso esteja DESMARCADO**, ocorrerá a consulta inicial normalmente, porém durante o caminho do motorista até o cliente ocorrerá outras consultas de Directions para redesenhar a linha presente no aplicativo do passageiro, e também o cliente poderá "forçar" a atualização da rota ao clicar no icone de "refresh", realizando outra consulta de Directions com base na posição do motorista.

60 - **Permite modo Offline para Abrir e durante corrida**: Está flag está relacionada ao botão de ONLINE/OFFLINE do aplicativo do motorista, caso esta opção esteja MARCADA, o motorista poderá ABRIR CORRIDA (Maçaneta) e também poderá ficar OFFLINE durante o andamento de uma solicitação (tanto que aceitou, quanto corridas abertas pela Maçaneta). Caso esta opção esteja DESMARCADA, o motorista não poderá ABRIR CORRIDA (Maçaneta) e ficar OFFLINE durante a solicitação, apresentando a mensagem do print abaixo:

<img width="551" height="381" alt="image" src="https://github.com/user-attachments/assets/b5257087-4cab-4ef1-89ea-bec7e41436bd" />

61- ** APP Cliente Exibe Taxa Plataforma:** Com essa flag ativa, as informações de Valor da Plataforma e Valor do Prestador (motorista), serão exibidas automaticamente aos clientes na tela de detalhes da corrida.


### **Fluxo de consulta na abertura dos aplicativos (Splash)**

>> se instalação nova ou atualização (ou sharedpreferences foi limpo) <<
- verifica se precisa atualizar -> chama config sistema e espera retorno;
- se retorno ok: continua a abrir o app;
- se erro: chama config sistema novamente (até 10 tentativas), ainda deu erro, mostra msg: **_Não foi possível carregar as configurações. Verifique sua conexão de internet._**
- tente novamente reinicia todo o fluxo;

>> se abertura da mesma versão <<
- verifica se precisa atualizar e chama config sistema em paralelo;
- não espera retorno e segue a vida;

.
