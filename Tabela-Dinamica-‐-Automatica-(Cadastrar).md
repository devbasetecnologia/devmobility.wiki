- [**Tabela Dinâmica**](#tabela---tarifa-dinâmica)
* [**Introdução**](#introdução)
* [**Introdução**](#introdução)
- [**Configuração**](#configuração)
- [**Funcionamento Oferta X Demanda**](#funcionamento-oferta-x-demanda)
- [**Exemplo aplicativo do cliente/passageiro**](#exemplo-aplicativo-do-clientepassageiro)
- [**Exemplo aplicativo do prestador/motorista**](#exemplo-aplicativo-do-prestadormotorista)
- [**Funcionamento Tabela Dinâmica Automatica**](#funcionamento-tabela-dinâmica-automatica)

# 🚦 Tabela Dinâmica

A Tabela Dinâmica é uma funcionalidade que permite aumentar temporariamente o preço dos serviços em determinadas localidades, de acordo com a procura por solicitações.

O sistema verifica a quantidade de solicitações realizadas em uma região e, conforme as regras configuradas, aplica um fator multiplicador ao preço do serviço.

**Exemplo:**

Se um serviço custa R$ 20,00 e estiver sujeito a um fator multiplicador de 1,50, o valor passará para R$ 30,00.

A Tarifa Dinâmica pode ser aplicada de duas maneiras:

- **Automática:** o sistema identifica locais com maior procura e aplica os fatores configurados na tabela dinâmica.
- **Manual:** um usuário cadastra diretamente uma tarifa para uma localização, definindo o fator, o início e o período de duração.

A funcionalidade permite trabalhar com áreas circulares, definidas por um raio, ou áreas personalizadas, desenhadas no mapa por meio de cercas.

## Como funciona?

O cálculo automático é realizado quando um usuário consulta os serviços e seus respectivos preços no aplicativo.

Nesse momento, o sistema verifica as solicitações existentes próximas ao endereço de origem, considerando o raio e o tempo de verificação configurados.

Quando a quantidade de solicitações atinge um dos fatores cadastrados, uma dinâmica é criada para aquela localização e permanece ativa durante o período definido.

Enquanto houver uma dinâmica ativa no mesmo local, o sistema não cria outra dinâmica automática naquela localização.

**Importante:** a verificação considera as solicitações criadas dentro do período configurado, inclusive aquelas que foram canceladas posteriormente.

## ⚙️ Preparando a plataforma

Antes de configurar a Tarifa Dinâmica, é necessário que a funcionalidade esteja disponibilizada para a plataforma.

As telas da funcionalidade são:

- **Tabela Dinâmica:** permite configurar as regras e os fatores utilizados nos cálculos automáticos.
- **Cálculos da Tabela Dinâmica:** permite consultar as tarifas em vigor e cadastrar aplicações manuais.

A disponibilidade dessas telas depende da liberação da funcionalidade para a plataforma.

Além disso, usuários vinculados a uma filial ou região possuem acesso somente às tabelas e aos cálculos correspondentes ao seu local de atuação.

## Serviços que utilizarão a Tarifa Dinâmica

A tabela dinâmica é configurada por região, e não individualmente por serviço.

Entretanto, isso não significa que todos os serviços da região terão seus preços alterados.

Para que um serviço utilize a Tarifa Dinâmica, é necessário habilitar a opção **Usar tabela dinâmica** em seu cadastro de Serviço por Região.

Dessa forma, é possível utilizar a mesma tabela para diferentes serviços, mantendo determinados serviços sem alteração de preço.

Acesse:

**Configurações > Serviços > Serviços por Região**

Consulte também a documentação de [Serviços por Região](https://paineladmin4.azurewebsites.net/cluber/ajuda/servicos-por-regiao).

---

# 📈 Configurando Tabela Dinâmica

A configuração das regras automáticas é realizada na tela **Tabela Dinâmica**.

Acesse:

[**Configurações > Tabela Dinâmica > Tabela Dinâmica**](https://paineladmin4.azurewebsites.net/cluber/tabeladynamicas)

Cada região pode possuir somente uma tabela dinâmica.

A tabela define as condições utilizadas pelo sistema para identificar a procura e determinar quando um fator multiplicador deverá ser aplicado.

## Cadastro da tabela

Ao cadastrar uma tabela, são definidos os seguintes campos:

| Campo | Descrição |
|---|---|
| Região | Região à qual a tabela dinâmica estará vinculada. |
| Raio de verificação | Distância, em quilômetros, utilizada para identificar as solicitações próximas ao endereço de origem. Deve ser maior que zero e pode chegar a 4 km. |
| Tempo de verificação | Período, em minutos, utilizado para contabilizar as solicitações realizadas dentro do raio configurado. Aceita valores de 1 a 30 minutos. |
| Tempo de duração | Tempo, em minutos, durante o qual o fator multiplicador permanecerá ativo. Aceita valores de 1 a 30 minutos. |
| Raio de visão | Distância, em quilômetros, utilizada para determinar até onde os prestadores conseguem visualizar a dinâmica no aplicativo. Deve ser maior que zero e pode chegar a 15 km. |
| Quantidade de solicitações base | Define se os fatores serão aplicados pela quantidade de solicitações ou pelo percentual de aumento em relação a uma quantidade base. |
| Calcular pela procura e oferta | Quando habilitado, considera também a quantidade de prestadores disponíveis na região para realizar o cálculo. |
| Somar as dinâmicas de origem | Quando habilitado, permite somar os fatores das dinâmicas de origem que se sobrepõem. |

## Entendendo os campos de distância e tempo

**Raio de verificação**

Determina a área ao redor do endereço de origem na qual o sistema contabilizará as solicitações.

Por exemplo, configurando um raio de 2 km, serão consideradas as solicitações realizadas dentro dessa distância.

**Tempo de verificação**

Determina o período utilizado para contabilizar as solicitações.

Por exemplo, configurando 5 minutos, o sistema considerará as solicitações criadas nos últimos 5 minutos.

**Tempo de duração**

Define por quanto tempo o fator multiplicador permanecerá ativo após sua aplicação.

**Raio de visão**

Determina a distância a partir da qual o prestador poderá visualizar a dinâmica no mapa do aplicativo.

Por exemplo, se o raio de visão estiver configurado em 15 km:

- Um prestador a 7 km da dinâmica conseguirá visualizá-la.
- Um prestador a 16 km da dinâmica não conseguirá visualizá-la.

O raio de visão não altera a área utilizada para calcular a tarifa. Ele controla apenas a distância de visualização pelo prestador.

## Quantidade de solicitações base

Esse campo determina como o sistema utilizará os fatores cadastrados.

Existem duas possibilidades:

**1. Quantidade de solicitações base igual a zero**

Quando configurado com zero, os fatores são aplicados diretamente de acordo com a quantidade de solicitações identificadas dentro do raio e do tempo de verificação.

Exemplo:

| Quantidade de solicitações | Fator |
|---|---|
| 3 | 1,10 |
| 6 | 1,20 |
| 10 | 1,30 |

Nesse cenário:
- Com 3 solicitações, será aplicado o fator 1,10.
- Com 7 solicitações, será aplicado o fator 1,20.
- Com 12 solicitações, será aplicado o fator 1,30.

**2. Quantidade de solicitações base maior que zero**

Quando configurado com um valor maior que zero, o sistema considera o percentual de solicitações acima da quantidade base.

Exemplo:

Se a quantidade base for 10 e forem identificadas 15 solicitações, o aumento será de 50% em relação à quantidade base.

Esse percentual será utilizado para identificar o fator correspondente na configuração de fatores.

## Calcular pela procura e oferta

Quando essa opção estiver habilitada, o sistema considera tanto a quantidade de solicitações quanto a quantidade de prestadores disponíveis na região.

O cálculo utiliza a quantidade de solicitações dividida pela quantidade de prestadores disponíveis, obtendo uma média que será utilizada na identificação do fator.

**Exemplo:**

- Solicitações identificadas: 15.
- Prestadores disponíveis: 3.
- Resultado: 15 ÷ 3 = 5.

O resultado será utilizado como referência para o cálculo dos fatores.

**Atenção:** recomendamos testar essa configuração antes de utilizá-la em produção. O resultado pode variar bastante conforme a quantidade de prestadores disponíveis. Além disso, prestadores localizados na extremidade do raio podem entrar e sair da área de verificação, alterando constantemente o cálculo.

## Somar as dinâmicas de origem

Quando essa opção estiver habilitada, os fatores das dinâmicas de origem sobrepostas poderão ser somados.

**Exemplo:**

- Dinâmica de uma área maior: 1,20.
- Dinâmica de uma área menor: 1,30.
- Resultado combinado: 1,50.

Nesse exemplo, são somados os aumentos de 20% e 30%, resultando em um fator de 1,50.

Caso o destino também esteja em uma região com dinâmica ativa, poderá ser considerado o fator correspondente ao destino. Nesse caso, será considerada apenas uma dinâmica de destino.

Quando a opção estiver desabilitada, será considerada somente uma dinâmica de origem, sem somar os fatores sobrepostos.

### Configuração dos fatores

Depois de preencher os dados da tabela, é necessário cadastrar os fatores que poderão ser aplicados automaticamente.

Os fatores determinam qual multiplicador será utilizado de acordo com a quantidade ou o percentual de solicitações identificado.

| Campo | Descrição |
|---|---|
| Quantidade de solicitações | Quantidade mínima de solicitações para aplicação do fator. Utilizado quando a quantidade base está configurada como zero. |
| Percentual de solicitações | Percentual de aumento em relação à quantidade base para aplicação do fator. Utilizado quando a quantidade base é maior que zero. |
| Fator multiplicador | Multiplicador aplicado ao preço do serviço. Deve ser maior que zero e permite duas casas decimais. |

**Regras para o cadastro dos fatores:**

- A quantidade ou o percentual deve ser um número inteiro maior que zero.
- Não é permitido repetir a mesma quantidade ou percentual dentro da tabela.
- O fator multiplicador deve ser maior que zero.
- O fator permite duas casas decimais.

**Exemplo de configuração sem quantidade base:**

| Quantidade de solicitações | Fator multiplicador |
|---|---|
| 3 | 1,10 |
| 6 | 1,20 |
| 10 | 1,30 |

Com essa configuração, quando o sistema identificar 7 solicitações dentro das condições definidas, será aplicado o fator 1,20.

Quando identificar 12 solicitações, será aplicado o fator 1,30.

**Importante:** se a tabela não possuir fatores cadastrados, não haverá alteração automática dos preços por meio dessa configuração.

## Gravando a tabela

Após preencher as configurações e cadastrar os fatores desejados, clique em **Gravar**.

A tabela ficará vinculada à região selecionada e poderá ser utilizada nos cálculos automáticos.

---

##📍 Cerca Virtual

Além dos raios circulares, a Tarifa Dinâmica permite configurar áreas personalizadas por meio de cercas.

As cercas são áreas desenhadas diretamente no mapa e podem representar locais específicos, como:

- Aeroportos.
- Centros de eventos.
- Estádios.
- Regiões comerciais.
- Outros locais que necessitem de uma regra de cobrança específica.

Quando o endereço de origem estiver dentro de uma cerca ativa, o sistema utilizará a área desenhada para identificar as solicitações, em vez de utilizar o raio de verificação da tabela.

Quando o endereço estiver fora de uma cerca, continuará sendo considerada a configuração por raio.

## Cadastrando uma cerca

Para cadastrar uma cerca:

1. Acesse a tabela dinâmica da região desejada.
2. Localize a seção **Cercas**.
3. Cadastre um nome para identificar a cerca.
4. Informe a prioridade.
5. Defina se a cerca estará ativa.
6. Desenhe a área desejada no mapa.
7. Clique em **Gravar cerca**.

## Campos da cerca

| Campo | Descrição |
|---|---|
| Nome | Nome utilizado para identificar a cerca. Também aparece nos avisos e na lista de cercas. |
| Prioridade | Define a prioridade da cerca quando houver sobreposição com outras áreas. Aceita valores de 0 a 999. |
| Cerca ativa | Determina se a cerca será considerada nos cálculos e exibida no aplicativo dos prestadores. |
| Desenho | Área delimitada no mapa por meio de pontos conectados. |

**Regras para o desenho:**

- A cerca deve possuir entre 3 e 500 pontos.
- O desenho não deve possuir linhas cruzadas.
- Os pontos podem ser movimentados diretamente no mapa.
- Também é possível inserir, editar ou remover pontos manualmente.

## Editando o desenho

O mapa permite ajustar o formato da cerca após sua criação.

- **Mover um ponto:** arraste o ponto desejado para outra posição.
- **Adicionar um ponto:** utilize o meio de uma linha para criar um novo ponto.
- **Remover um ponto:** utilize o botão direito do mouse ou dois toques sobre o ponto.
- **Editar coordenadas:** utilize a lista de pontos do desenho para alterar latitude e longitude.

Também é possível adicionar um ponto informando suas coordenadas:

1. Informe a latitude.
2. Informe a longitude.
3. Selecione a posição em que o ponto será inserido.
4. Clique em **Adicionar ponto**.

É possível colar as coordenadas no campo de latitude utilizando o formato `latitude, longitude`.

As alterações somente serão salvas após clicar em **Gravar cerca**.

## Prioridade entre cercas sobrepostas

Quando uma localização estiver dentro de mais de uma cerca, o sistema utilizará os seguintes critérios, nesta ordem, para determinar qual dinâmica será considerada:

1. **Prioridade informada pelo usuário:** prevalece a cerca com maior prioridade configurada.
2. **Fator multiplicador:** se as prioridades forem iguais, prevalece a cerca com maior fator.
3. **Área da cerca:** se a prioridade e o fator forem iguais, prevalece a cerca com menor área.
4. **ID:** se todos os critérios anteriores forem iguais, prevalece a cerca com menor ID.

Essa ordem garante que o sistema consiga determinar qual cerca deverá prevalecer quando houver sobreposição de áreas.

## Opções adicionais das cercas

Existem opções que alteram o comportamento das dinâmicas quando há sobreposição entre áreas.

**Dentro de uma cerca, vale o círculo se a dinâmica dele for maior**

Quando habilitada, uma dinâmica automática criada por raio poderá prevalecer sobre uma cerca caso seu fator seja maior.

Quando desabilitada, a dinâmica da cerca seguirá a regra de seleção aplicável às cercas.

**Entre várias dinâmicas no mesmo local, vale a de maior fator**

Quando habilitada, entre cercas sobrepostas será considerada a dinâmica com maior fator, em vez de utilizar a prioridade para essa escolha.

Essa opção também altera o critério utilizado para dinâmicas de destino, considerando o maior fator em vez da dinâmica mais próxima.

## Exclusão de cercas

Ao excluir uma cerca, todas as dinâmicas vinculadas a ela também serão excluídas, incluindo dinâmicas automáticas e manuais.

**Atenção:** a exclusão da cerca não remove apenas o desenho do mapa. Ela também remove os cálculos associados àquela área.

## Visualização das cercas nos aplicativos

A visualização depende da versão do aplicativo utilizada pelo prestador.

- Aplicativos mais recentes apresentam o desenho real da cerca.
- Aplicativos antigos podem apresentar uma representação aproximada da cerca por meio de um círculo.

---

# ⚠️ Cuidados e regras importantes

- Uma região pode possuir somente uma tabela dinâmica.
- A tabela dinâmica é configurada por região, não individualmente por serviço.
- Somente os serviços configurados para utilizar a tabela dinâmica terão seus preços alterados.
- Usuários vinculados a uma filial ou região visualizam e alteram somente os dados correspondentes ao seu local.
- A verificação automática considera solicitações criadas dentro do período configurado, inclusive solicitações canceladas.
- Enquanto uma dinâmica automática estiver ativa no mesmo local, o sistema não criará outra dinâmica automática naquela localização.
- Sem fatores cadastrados, a tabela não realizará alterações automáticas de preço.
- O cálculo por procura e oferta pode apresentar variações conforme a quantidade de prestadores disponíveis.
- As cercas devem possuir entre 3 e 500 pontos e não podem apresentar linhas cruzadas.
- A exclusão de uma cerca também remove as dinâmicas vinculadas a ela.