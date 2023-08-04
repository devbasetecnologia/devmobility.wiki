- [**Agenda Fator Tarifas Múltiplas**](#agenda-fator-tarifas-múltiplas)
	* [**Configuração da Agenda no Serviço por Região**](#agenda-fator-tarifas-múltiplas)
	* [**Funcionamento da Agenda**](#**funcionamento-da-agenda**)

# **Agenda Fator Tarifas Múltiplas**

É possivel configurar tarifas diferentes para cada dia da semana e horário, no menu "Configurações > Serviços > Serviço por Região" dentro de cada Serviço é possivel configurar fatores multiplicadores que serão aplicados no dia e horários que informar nos campos.



## **Configuração da Agenda no Serviço por Região**

**ATENÇÃO**: Os campos devem ser configurados com um "Fator Multiplicador" que serão aplicados aos seus respectivos valores e taxas, nos dias da semana e horários definidos. 

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/8f13c54e-6d02-47ad-a9a1-e06d41c21f08)


1 - **Dia**: Neste campo é selecionado o dia da semana, como "Domingo", "Segunda", "Terça", "Quarta", "Quinta", "Sexta" ou "Sábado" que a configuração que realizar irá ser aplicada.

2 - **Horário Início AM**: Neste local você pode informar o horário de inicio da parte da MANHÃ que deseja que o "Fator Multiplicado" seja aplicado. Caso configurado neste campo 02:00 será ativo o fator multiplicador as 2hrs da Manhã.

3 - **Horário Fim AM**: Neste local você pode informar o horário de fim da parte da MANHÃ que deseja que o "Fator Multiplicado" seja desativado. Caso configurado neste campo 11:00 será desativado o fator multiplicador as 11hrs da Manhã.

4 - **Horário Início PM**: Neste local você pode informar o horário de inicio da parte da TARDE/NOITE que deseja que o "Fator Multiplicado" seja aplicado. Caso configurado neste campo 13:00 será ativo o fator multiplicador as 13hrs da Tarde.

5 - **Horário Fim PM**: Neste local você pode informar o horário de fim da parte da TARDE/NOITE que deseja que o "Fator Multiplicado" seja desativado. Caso configurado neste campo 22:00 será desativado o fator multiplicador as 22hrs da Noite.

6 - **Tarifa Mínima**: O valor informado neste local será o fator multiplicado dos parâmetros configurados na "Tarifa Mínima" do Serviço por Região. Por exemplo o valor da "Tarifa Mínima" configurado no serviço por região é de R$7,00 e for configurado neste campo o fator de 1,20 a Tarifa Mínima passará a ser considerado o valor de **R$8,40**. (R$7,00 x 1,20)

7 - **Preço Base**: O valor informado neste local será o fator multiplicado dos parâmetros configurados na "Preço Base" do Serviço por Região. Por exemplo o valor do "Preço Base" configurado no serviço por região é de R$4,00 e for configurado neste campo o fator de 1,20 o Preço Base passará a ser considerado o valor de **R$4,80**. (R$4,00 x 1,20)

8 - **Preço Distância**: O valor informado neste local será o fator multiplicado dos parâmetros configurados na "Preço por Km" do Serviço por Região. Por exemplo o valor do "Preço por Km" configurado no serviço por região é de R$1,50 e for configurado neste campo o fator de 1,20 o Preço por Km passará a ser considerado o valor de **R$1,80**. (R$1,50 x 1,20)

9 - **Preço Minuto**: O valor informado neste local será o fator multiplicado dos parâmetros configurados na "Preço por Minuto" do Serviço por Região. Por exemplo o valor do "Preço por Minuto" configurado no serviço por região é de R$0,30 e for configurado neste campo o fator de 1,20 o Preço por Minuto passará a ser considerado o valor de **R$0,36**. (R$0,30 x 1,20)

10 - **Adicional Faixa Preço Cidade**: O valor informado neste local será o fator multiplicado dos parâmetros configurados no "Valor ADICIONAL entre Cidades" do Serviço por Região. Por exemplo o valor do "Valor ADICIONAL entre Cidades" configurado no serviço por região é de R$40,00 e for configurado neste campo o fator de 1,20 o Valor Adicional entre Cidades passará a ser considerado o valor de **R$48,00**. (R$40,00 x 1,20)

11 - **Fixo Faixa Preço Cidade**: O valor informado neste local será o fator multiplicado dos parâmetros configurados no "Valor FIXO entre Cidades" do Serviço por Região. Por exemplo o valor do "Valor FIXO entre Cidades" configurado no serviço por região é de R$100,00 e for configurado neste campo o fator de 1,20 o Valor Fixo entre Cidades passará a ser considerado o valor de **R$120,00**. (R$100,00 x 1,20)

12 - **Preço Espera**: O valor informado neste local será o fator multiplicado dos parâmetros configurados no "Preço Espera" do Serviço por Região. Por exemplo o valor do "Preço Espera" configurado no serviço por região é de R$0,15 e for configurado neste campo o fator de 1,20 o Preço Espera passará a ser considerado o valor de **R$0,18**. (R$0,15 x 1,20)

13 - **Ativo**: Define se as configurações que realizou ficaram ativas ou não. Caso esteja marcado, será aplicado os fatores multiplicadores no serviço nos horários configurados. Caso esteja desmarcada, não será aplicado fator multiplicadores no serviço nos horários configurados. 

- **OBS 1**: Não é possivel sobrepor uma configuração de agenda fator tarifa, dessa forma não é possivel que seja configurado duas tarifas para o mesmo horário, é apenas considerado um fator para a data e hora que configurou. Exemplo: Se configurou para "Quinta-Feira" uma Agenda Tarifa Múltipla da seguinte forma "Inicio AM: 06:00" e " Fim AM: 10:00" não é possivel configurar uma nova agenda que esteja dentro deste horário e dia. Mas se desejar criar outra "Quinta-Feira" com as configurações de horário "Início AM: 10:01" e "Fim AM: 11:00" é possivel.


## **Funcionamento da Agenda**

Quando chegar os horários que foram configurados as Tarifas da Agenda no aplicativo do Cliente será calculado com base nos novos valores. Segue abaixo de Exemplo dos Valores quando a Tarifa estiver desativada e ativa.
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/d0f7ae95-e56f-4384-b7fe-f9190533e31e)   ![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/9e12fdd5-6cdd-453f-ad31-474356979a9a)

***ATENÇÃO***: Caso o cliente realize a SIMULAÇÃO a solicitação antes do horário da agenda tarifa múltipla e realize a criação da solicitação após o horário, não irá aplicar o fator multiplicador.