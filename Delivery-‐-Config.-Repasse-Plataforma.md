- [**Configuração Repasse Plataforma**](#configuração-repasse-plataforma)
  * [**Config Repasse Plataforma - Editar**](#config-repasse-plataforma-editar)
- [**Funcionalidade**](#funcionalidade)


# Configuração Repasse Plataforma  

Dentro do menu 'Cadastros > Delivery > Config. Repasse Plataforma' é possível realizar a criação de REPASSES que serão direcionados a você "PLATAFORMA". 

<img width="344" height="102" alt="image" src="https://github.com/user-attachments/assets/79e29122-bb1a-4bee-9d53-903756e51fa4" />


Neste menu é possível realizar a criação de Repasses separados por Tipo de Estabelecimento e também para cada Estabelecimento. 

<img src="https://github.com/user-attachments/assets/36d5e6df-f03c-42ff-8a5c-7fbcfcf260db" />

1- **Tipo Estabelecimento (Obrigatório):** Este campo é definido para qual Tipo de Estabelecimento "Restaurante" ou "Mercado" que será configurado o repasse.

2- **Estabelecimento:** Este campo é definido qual Estabelecimento (Hamburgueria X, Pizzaria Y, Mercado Z etc) que será configurado o repasse, podendo possui repasses diferentes para cada estabelecimento se desejar.

3- **Lista de Configuração Repasse Plataforma:** É apresentado a lista de todos os repasses criados.
- OBS: Os repasses ID 1 e ID 2 referente ao Tipo Estabelecimento "Restaurante" e "Mercado" não podem ser excluídos, pois os Estabelecimentos precisam possuir pelo menos uma configuração de repasse plataforma definida.

4- **Editar:** Ao clicar em editar será apresentado novas opções para que possa configurar os repasses dos estabelecimento.

## Config Repasse - Editar

Nos detalhes do "Editar" será possível realizar a criação das configurações de Repasse para cada estabelecimento, a quantidade de repasses são ilimitados, podendo ter diversas "regras" de aplicação.

<img src="https://github.com/user-attachments/assets/ac25b3fe-173d-4a46-8e04-e10626c469da" />

1- **Faixas Repasse Plataforma:** Neste campo será o local para realizar a configuração de repasse que será cobrado do Estabelecimento em cada pedido.

2- **Tipo de Repasse:** Campo para definir entre "Porcentagem" (%) ou "Valor Fixo" dos repasses.

3- **Limite Valor:** Campo para definir até que valor será cobrado o repasse que está configurando. Ao definir Limite Valor = R$50,00 somente será aplicado em Pedidos com valor até R$50,00 se passar, não irá aplicar está Faixa.

4- **Valor do Repasse Plataforma:** Neste campo irá definir qual o Valor do repasse que irá mudar com base no TIPO DE REPASSE configurado. Por Exemplo, se incluir 5,00 neste campo e o Tipo Repasse for "Porcentagem" o repasse será cobrado de 5%; Se incluir 5,00 e o Tipo Repasse for "Valor Fixo" o repasse será cobrado R$5,00.

5- **Faixa Repasse Tecnologia:** Neste campo é possível visualizar o valor do Repasse Tecnologia, sendo o Repasse direcionado a DevBase conforme Termo de Uso da aplicação. Este valor será somado também junto ao repasse da Plataforma nos pedidos do Estabelecimento.

6- **Lista Faixas Repasse Plataforma:** Nele é possível visualizar todas as Faixas que configurou.


# Funcionalidade

A configuração de Faixa de Repasse permite ter uma flexibilidade com o valor a ser cobrado de cada Estabelecimento, podendo ter uma configuração GERAL que será aplicado para os Estabelecimentos que estiverem definidos no mesmo Tipo Estabelecimento, ou configurar um Repasse especifico para cada Estabelecimento utilizando do filtro de mesmo nome na criação da regra de repasse. Junto a isso também é possível criar diversas faixas de repasse para aumentar (ou diminuir) o valor que será cobrado com base no VALOR do Pedido.

**Exemplo 1:**
- Caso queira criar um repasse para os TODOS os estabelecimentos que possuem o "tipo de estabelecimento" definido como "Restaurantes" ou "Mercado", é possível definir o filtro apenas com "Tipo Estabelecimento", conforme exemplo do print abaixo:

<img src="https://github.com/user-attachments/assets/058b62a3-a5b7-473f-ac5d-fc57e56355e1" />

**Exemplo 2:**
- Caso queira criar um repasse diferente para um Estabelecimento especifico ("Burguer") é possível configurar o Tipo Estabelecimento (1) ao qual ela pertence e em seguida definir o "Estabelecimento" (2).

<img width="1527" height="245" alt="image" src="https://github.com/user-attachments/assets/f0ba1058-34da-4987-93d4-5587c464474a" />
