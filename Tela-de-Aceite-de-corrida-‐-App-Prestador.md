In Progress...


- [**Tela de Aceite de corrida - App Prestador**](#tela-de-aceite-de-corrida---app-prestador)
  * [**Configurações Serviço por Região - Tela de Aceite**](#configurações-serviço-por-região---tela-de-aceite)
    + [**Tela aceitar com Mapa MARCADO**](#tela-aceitar-com-mapa-marcado)
    + [**Tela aceitar com Mapa DESMARCADO**](#tela-aceitar-com-mapa-desmarcado)

# **Tela de Aceite de corrida - App Prestador**
O administrador poderá definir como desejará que o aplicativo do motorista seja apresentado a TELA DE ACEITE da solicitação. No menu "Configurações > Sistemas" no campo **"Tela aceitar com Mapa"** sendo apresentado informações diferentes para o caso de deixar marcado ou desmarcado.

- Ao deixar *"Marcado"* a opção de **"Tela aceitar com Mapa"** a tela de aceite do motorista será apresentado algumas informações diferentes. Em principal, será apresentado a ROTA da solicitação direto na tela de aceite do motorista. Também será possível definir algumas informações extras para que seja apresentado na tela de aceite do motorista, sendo possível configurar no menu "Configurações > Serviços > Serviço por Região".

![image](https://github.com/user-attachments/assets/c8ee8fdd-3c97-4e9a-9bf2-7350c8abb451)


- Ao deixar *"Desmarcado"* a opção de **"Tela aceitar com Mapa"** a tela de aceite do motorista será apresentado as informações "Padrões", conforme print abaixo.

![image](https://github.com/user-attachments/assets/2818bef1-53a1-4cd7-9a17-128178d57c78)


# **Configurações Serviço por Região - Tela de Aceite**
No menu "Configurações > Serviço por Região" o administrador poderá definir algumas opções que serão impactadas nas informações que serão apresentados na Tela de Aceite do Motorista.

Segue print e informações sobre cada flag que irá impactar na visualização das informações na tela de aceite do motorista.

![image](https://github.com/user-attachments/assets/ca9636a8-8306-4f78-837e-c8821c155069)

1 - **Exibe Cliente**: Mostra o nome do cliente para o prestador.

2 - **Exibe Endereço**: Mostra os endereços de ORIGEM e DESTINO da corrida para o prestador.

3 - **Exibe Ao Prestador Dispositivo de Origem da Solicitação**: Com está opção ativa é possível identificar se a solicitação está sendo via web ou aplicativo. Para mais informações consulte a wiki sobre [Dispositivo de Origem](https://github.com/devbasetecnologia/devmobility/wiki/Dispositivo-de-Origem-da-Solicita%C3%A7%C3%A3o-no-App-Prestador)

4 - **Valor Prestador Visível**: Exibe o valor que o prestador terá direito ou irá ganhar na solicitação.

5 - **Valor Visível**: Valor total da solicitação que ficará visível para o prestador.

6 - **Tarifa Dinâmica na tela de Aceitar**: Com a opção marcada, a tela de aceite de solicitação do prestador será exibida o icone e o fator multiplicador da dinâmica.

7 - **Inf. Ganhos por KM e Min na tela Aceitar**: Ao marcar está flag dentro da tela de aceite do motorista, logo abaixo do valor total da corrida será apresentado o valor estimado que o motorista irá receber por Km e por Minuto com base nas informações de Endereço de Origem até Endereço de Destino. 
- O calculo de ganho por KM é: Valor do Motorista / Distancia Total = Ganho por KM.
- O calculo de ganho por Minuto é: Valor do Motorista / Tempo Total = Ganho por Minuto.

- **OBS**: Caso a opção de "Valor Visível Motorista" esteja desmarcada, está opção mesmo que marcada, deixará de ser apresentada.

- ***ATENÇÃO***: Opção exclusiva para o caso da "Tela Aceitar com Mapa" do menu "Configurações > Sistemas" esteja MARCADO.

### **Tela aceitar com Mapa MARCADO**
Imagens de como ficará com as flags ativas/desativadas.

- **Exibe Cliente** ativo/desativado:

![image](https://github.com/user-attachments/assets/ae9d757e-0454-453d-bde5-bbef6ab0d8c3)
![image](https://github.com/user-attachments/assets/ac55214b-7f87-439c-a384-e01663a47ea3)

- **Exibe Endereço** ativo/desativado:

![image](https://github.com/user-attachments/assets/342430d1-c72a-4bc3-b7ae-f20a1bac22b9)
![image](https://github.com/user-attachments/assets/f855366b-06d4-4f5c-b9de-36f51cbb19bf)

- **Exibe Ao Prestador Dispositivo de Origem da Solicitação** ativo/desativado:

![image](https://github.com/user-attachments/assets/2a30b03d-1ca8-40b7-ab88-9e22358e320f)
![image](https://github.com/user-attachments/assets/96078d1a-b630-406c-9ced-532d436ed188)

- **Valor Prestador Visível** ativo/desativado:

![image](https://github.com/user-attachments/assets/9d95b690-a1cc-4beb-b94a-d42eba4b2321)
![image](https://github.com/user-attachments/assets/ae008f93-8132-401a-90b3-45c894393a63)

- **Valor Visível** ativo/desativado:

![image](https://github.com/user-attachments/assets/2dc784ca-80f6-4a2e-b81d-a8e1ee7f782a)
![image](https://github.com/user-attachments/assets/928b9afa-c89b-48bc-a8a4-4537e30029c4)



- **Tarifa Dinâmica na tela de Aceitar** ativo/desativado:

![image](https://github.com/user-attachments/assets/c1e29c6b-9710-4cb9-a6a3-964a59927ec3)
![image](https://github.com/user-attachments/assets/4d3ece7c-13ae-415a-9142-5fd63d81873b)


- **Inf. Ganhos por KM e Min na tela Aceitar** ativo/desativado:

![image](https://github.com/user-attachments/assets/aaa6eaf5-aad8-4235-82ae-592bf0152144)
![image](https://github.com/user-attachments/assets/e9d16136-91c7-4046-8fad-02fa10e65a60)


### **Tela aceitar com Mapa DESMARCADO**
Imagens de como ficará com as flags ativas/desativadas.

- **Exibe Cliente** ativo/desativado:

![image](https://github.com/user-attachments/assets/df2c0371-1045-4ee4-815d-c95edcf97509)
![image](https://github.com/user-attachments/assets/a79dcdaf-f112-4724-81c6-865d27a6dc46)


- **Exibe Endereço** ativo/desativado:

![image](https://github.com/user-attachments/assets/3544f21e-fed5-4925-92cf-aa0fd6913607)
![image](https://github.com/user-attachments/assets/dda5b917-eba2-4680-a749-76bf0c38157b)



- **Exibe Ao Prestador Dispositivo de Origem da Solicitação** ativo/desativado:

![image](https://github.com/user-attachments/assets/6c62b59e-ca83-4511-944a-24ee02ad0adf)
![image](https://github.com/user-attachments/assets/afee1776-8765-42ae-a097-2ce7de89ba11)



- **Valor Prestador Visível** ativo/desativado:

![image](https://github.com/user-attachments/assets/8838597c-5351-4f02-8df7-ea9b58afd1cd)
![image](https://github.com/user-attachments/assets/b9585663-7e40-473f-a9cd-25926642d6d4)




- **Valor Visível** ativo/desativado:

![image](https://github.com/user-attachments/assets/93902216-26af-406a-949e-0f13bbbcbf79)
![image](https://github.com/user-attachments/assets/2e219ee0-7790-4b9b-a2bf-aea03d972ab9)




- **Tarifa Dinâmica na tela de Aceitar** ativo/desativado:

![image](https://github.com/user-attachments/assets/cf930742-9cbc-423b-9dd2-90774de4e1bc)
![image](https://github.com/user-attachments/assets/08c6c47e-ae45-44da-aa99-b13e8f227579)
