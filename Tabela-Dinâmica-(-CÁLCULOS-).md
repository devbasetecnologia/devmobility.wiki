- [**Cálculos da Tabela Dinâmica**](#cálculos-da-tabela-dinâmica)
  * [**Exemplo de como criar um Cálculo para Tabela Dinâmica**](#exemplo-de-como-criar-um-cálculo-para-tabela-dinâmica)

- **Atenção:** Para utilizar e consultar essa tela, primeiramente é necessário ter criado uma "Tabela de Tarifa Dinâmica", através da opção cadastrar. Consulte o tópico [**Tabela   Tarifa Dinâmica**](https://github.com/devbasetecnologia/devmobility/wiki/Tabela-Din%C3%A2mica-(-Cadastrar-Tarifa-)) para mais informações.

# **Cálculos da Tabela Dinâmica**

O sistema permite que seja consultado os cálculos realizados por uma Tabela Dinâmica, assim como cadastrar um cálculo "manualmente" para um determinada região (por um período) caso seja necessário.

- **ATENÇÃO 1:** Caso possua 2 dinâmicas ativas de "ORIGEM" e a flag de "**Soma Dinâmica de Origem**" presente no menu "Tabela Dinâmica > Cadastrar" esteja **ATIVA**, irá realizar a soma das dinâmicas de origem. Mas caso esteja **DESMARCADA** irá apenas identificar uma dinâmica de ORIGEM para a soma.
OBS: Dinâmica de DESTINO não soma com outra de DESTINO.

- **ATENÇÃO 3:** Caso possua 2 dinâmicas ativas sendo uma de "ORIGEM" e outra de "DESTINO" e a solicitação estiver dentro do raio da verificação da dinâmica de "ORIGEM" e com o endereço de destino referente a uma dinâmica de "DESTINO" configurado neste endereço, será somada o fator da dinâmica. (Origem / Destino).

- 🛑 Dentro do sistema possui uma Limpeza automática nas dinâmicas criadas, está limpeza ocorre caso a Tabela Dinâmica (tanto criada de forma Automática quanto Manual) esteja configurada com um TEMPO DE DURAÇÃO diferente de 0 e também caso a DATA/HORA dela seja maior que 1 mês. 

Para consultar esse cálculos (ou cadastrar um novo), acesse o Menu "Configurações > Tabela Dinâmica > Cálculos".

<img src="./.attachments/image-2121fa8d-005e-4deb-9a66-f16eb3ebda65.png" width="200">

Após acessar esse menu, o sistema apresentará a tela de "Gravar Tabela Dinâmica Cálculos", e mais abaixo a lista de "Cálculos" (item 11) que já foram cadastradas. Conforme imagen abaixo:

![image](https://github.com/user-attachments/assets/3863180c-45d9-49a3-8414-9d7a6fdfc792)  

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Tabela Dinâmica**: Escolha nesse campo a "Tabela Dinâmica" que será utizada, caso esteja criando um "novo" cálculo. Se estiver apenas consultando um calculo já existente, esse campo apresentará qual tabela foi utilizada nesse cálculo.

3- **Região**: Campo preenchido automaticamente pelo sistema, conforme "Tabela Dinâmica" escolhida no campo anterior.

4- **Raio de Verificação**: Raio onde a verificação de demanda ou quantidade deverá pesquisar para aplicar as regras da tabela em questão. Se estiver apenas consultando um calculo já existente, esse campo apresentará qual raio foi utilizado nesse cálculo.

5- **Tempo de Duração**: Tempo de Duração (em minutos) que esse cálculo ficará ativo, após o horário e dia informados no campo "Data/Hora". Se estiver apenas consultando um calculo já existente, esse campo apresentará qual tempo ele ficou ativo, baseado na "Data/hora", que foi utilizado nesse cálculo. **Atenção:** o tempo informado nesse campo deve somente ser **informado em minutos.**. Caso esteja preenchido com valor "0" (zero), o fator ficará sendo aplicado para sempre (a partir da data definida), até que seja excluído definitivamente. 

6- **Fator**: Trata-se do fator que será aplicado em cima dos valores já definidos dentro de cada serviço por região. Se estiver apenas consultando um calculo já existente, esse campo apresentará o fator que foi utilizado nesse cálculo.

7- **Data / Hora**: A partir de qual data e hora que o fator será aplicado. Se estiver apenas consultando um calculo já existente, esse campo apresentará a Data/Hora que o fator foi aplicado.

8- **Endereço Cálculo**: Endereço de referência para que o cálculo seja aplicado. É através desse endereço, que o sistema encontrará a "Latitude e Longitude" para que o cálculo seja efetuado. Se estiver apenas consultando um calculo já existente, esse campo apresentará o endereço que fez com que o cálculo fosse realizado e o fator aplicado.  

9- **Endereço de Destino**: Marque esse campo para que o Fator seja aplicado nas solicitações que tiverem o ENDEREÇO (informado no campo ao lado) como DESTINO. Caso desmarcado será considerado o campo de endereço como ORIGEM nas solicitações. Lembrando que o fator será aplicado, a partir deste destino, no "raio de verificação" que foi definido.  Exemplo, se o raio estiver com "1 km", todo endereço que estiver no raio de 1km do destino configurado, será considerado esse fator definido.  

10- **Latitude e Longitude**: Também preenchido automaticamente pelo sistema, baseando-se no Endereço que estiver no campo anterior (Endereço Cálculo).

11- **Descrição**: Pode adicionar uma descrição para melhor identificar a tabela dinâmica entre as outras, este campo não altera o funcionamento. 

12- **Gravar**: Após informar os campos necessários, clique em "Gravar", para salvar as informações e assim cadastrar (ou alterar) o cálculo em questão.

13- **Tabela Dinâmica Cálculos**: Aqui é apresentada a lista de cálculos já cadastrados no sistema, seja de forma manual ou automaticamente pelo sistema (se houver uma tabela cadastrada). Além de consultá-las, é possível também editá-las ou exclui-las.

14- **Descrição**: Pode utilizar esse filtro para localizar mais rapidamente uma dinâmica, apenas informando sua descrição.  

15- **Editar**: Caso queira alterar as informações de um cálculo, ou apenas consultar todos os detalhes dele, clique nesse ícone que representa uma "pequena caneta", na linha da Cálculo desejado.

16- **Excluir**: Caso queira excluir uma Cálculo existente, clique nesse ícone que representa uma "lixeira", na linha da Cálculo desejado.

## **Exemplo de como criar um Cálculo para Tabela Dinâmica**

É possível criar uma cálculo "manualmente" para que o sistema aplique um fator de precificação dinâmico, por um derteminado período, em determinada data e endereço específico.
Isso pode ser utilizado, por exemplo, quando sabemos que em um determinado endereço terá um "evento" (ou por outro motivo qualquer), ou seja, uma maior demanda, e queremos que os prestadores se "desloquem" para essa área. 

<img src="./.attachments/image-411000b5-f255-423a-81ff-ce145ae3abdc.png">

No exemplo acima, escolhemos primeiramente:
- a **tabela dinâmica** que será utilizada (lembrando que ela deve ser previamente cadastrada, conforme explicado no tópico [**Tabela   Tarifa Dinâmica**](https://github.com/devbasetecnologia/devmobility/wiki/Tabela-Din%C3%A2mica-(-Cadastrar-Tarifa-)).

- A **Região** será preenchida automáticamente, conforme a região que a tabela escolhida pertence. Lembrando que o endereço que será escolhido, deve pertencer a essa região.

Depois escolhemos:

- Um **"Raio de Verificação"**, que queremos utilizar, baseado no endereço que será informado, ex.: "2 kms";
- o **"Tempo de Verificação"**, ex.: "30 mins";
- O **Fator** que será utilizado nesse período, ex.: "1,50", ou seja, 50% adicional;
- A **Data/Hora** de início que o fator será aplicado;
- e o **"Endereço Cálculo"** que será utilizado. É através desse endereço que o sistema consultará a "Latitude" e "Longitude", e aplicará o calculo baseado nessas informações;
- Por ultimo, clicar em **"Gravar"**.

Pronto, dessa forma o sistema aplicará o fator informado, durante o tempo e na data que foi definida, no raio escolhido desse endereço.


