- [**Tabela Dinâmica**](#-tabela-dinâmica)
  * [**Preparando a plataforma**](#%EF%B8%8F-preparando-a-plataforma)
- [**Configurando Tabela Dinâmica**](#-configurando-tabela-dinâmica)
  * [**Cadastro da tabela**](#cadastro-da-tabela)
- [**Cerca Virtual**](#-cerca-virtual)
  * [**Cadastrando uma cerca**](#cadastrando-uma-cerca)

# 🚦 Tabela Dinâmica

A Tabela Dinâmica permite aplicar aumentos temporários nos preços dos serviços conforme a procura por solicitações, utilizando fatores multiplicadores.

A aplicação pode ser **automática**, conforme as regras configuradas, ou **manual**, por meio de um cálculo cadastrado pelo usuário.

As tarifas podem considerar áreas circulares (raios) ou áreas personalizadas (cercas virtuais).

### Como funciona?

No cálculo automático, o sistema verifica as solicitações próximas ao endereço de origem, considerando o raio e o tempo de verificação configurados.

Ao atingir um dos fatores cadastrados, uma dinâmica é criada e permanece ativa durante o período definido. Enquanto houver uma dinâmica automática ativa no mesmo local, outra não será criada.

**Importante:** a verificação considera as solicitações criadas dentro do período configurado, inclusive aquelas que foram canceladas posteriormente.

## ⚙️ Preparando a plataforma

Antes de utilizar a funcionalidade, é necessário que ela esteja liberada para o administrador com as permissões de aceso das telas. Assim como a ativação da funcionalidade no Serviço por Região.

As telas disponíveis são:

- **Tabela Dinâmica:** configuração das regras e dos fatores dos cálculos automáticos.
- **Cálculos da Tabela Dinâmica:** consulta das tarifas em vigor e cadastro de aplicações manuais.

Ativar no Serviço por Região acesse:

- **Configurações > Serviços > Serviços por Região** e marque "**Usar tabela dinâmica**"

> Usuários vinculados a uma filial ou região visualizam e alteram somente os dados correspondentes ao seu local de atuação.

---

# 📈 Configurando a Tabela Dinâmica

A configuração das regras automáticas é realizada na tela **Tabela Dinâmica**.

Cada região pode possuir somente uma tabela dinâmica.

A tabela define as condições utilizadas pelo sistema para identificar a procura e determinar quando um fator multiplicador deverá ser aplicado.

<img alt="image" src="https://github.com/user-attachments/assets/9bb7cb3a-b5f9-4e26-830a-bfb285c86e0b" />


## ⚙️ Cadastro da tabela

Na configuração da tabela dinâmica, defina os parâmetros que serão utilizados pelo sistema para identificar a procura e aplicar os fatores multiplicadores.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d0b2f044-36c4-46a3-b733-99c55d529945" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7a19357e-7238-46e2-85bc-ba7d1dbb9d17" />


| Campo | Descrição |
|---|---|
| **Região** | Região à qual a tabela dinâmica estará vinculada. |
| **Raio de verificação** | Área, em quilômetros, utilizada para contabilizar as solicitações próximas ao endereço de origem. Deve ser maior que 0 e permite até 4 km. |
| **Tempo de verificação** | Período utilizado para contabilizar as solicitações dentro do raio configurado. Permite de 1 a 30 minutos. |
| **Tempo de duração** | Período durante o qual o fator multiplicador permanecerá ativo. Permite de 1 a 30 minutos. |
| **Raio de visão** | Distância máxima, em quilômetros, para que os prestadores visualizem a dinâmica no mapa. Deve ser maior que 0 e permite até 15 km. |
| **Quantidade de solicitações base** | Define se os fatores serão aplicados pela quantidade de solicitações ou pelo percentual acima de uma quantidade base. |
| **Calcular pela procura e oferta** | Considera a quantidade de solicitações em relação aos prestadores disponíveis na região. |
| **Somar as dinâmicas de origem** | Permite somar os fatores de diferentes dinâmicas de origem sobrepostas. |
| **Dentro de uma cerca, vale o círculo se a dinâmica dele for maior** | Faz com que mesmo que possua uma dinâmica de "Cerca" configurada puxe a dinâmica de "raio" (circulo) caso o Fator Multiplicador for maior. |
| **Entre várias dinâmicas no mesmo local, vale a de maior fator** | Caso possua varias dinâmicas pegando em um mesmo ponto priorize a dinâmica de maior Fator Multiplicador. |

**Entenda alguns comportamentos:**

- **Raio de visão:** não altera a área de cálculo da tarifa. Por exemplo, com 15 km configurados, um prestador a 7 km visualizará a dinâmica, enquanto outro a 16 km não conseguirá visualizá-la.
- **Somar as dinâmicas de origem:** quando habilitada, permite combinar os fatores de origem sobrepostos. Por exemplo, uma dinâmica de 1,20 com outra de 1,30 resulta em um fator combinado de 1,50 (20% + 30%). Se desabilitado, será considerada somente a dinâmica de origem com ponto mais próximo do cliente. Se desabilitada, mas com a "Entre várias dinâmicas no mesmo local, vale a de maior fator" marcado considera a dinâmica de maior valor.  Para o destino, será considerada apenas uma dinâmica.

## Configuração dos fatores

Os fatores determinam qual multiplicador será aplicado conforme a quantidade ou o percentual de solicitações identificado.

Os campos utilizados dependem da **Quantidade de solicitações base** configurada anteriormente:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9e9fff71-2545-4259-9517-f96bd6dcb8fc" />

| Campo | Descrição |
|---|---|
| **Quantidade de solicitações** | Quantidade mínima de solicitações para aplicar o fator. Utilizado quando a quantidade base é 0. |
| **Percentual de solicitações** | Percentual de aumento em relação à quantidade base. Utilizado quando a quantidade base é maior que 0. |
| **Fator multiplicador** | Multiplicador aplicado ao preço do serviço. Deve ser maior que 0 e permite duas casas decimais. |

---

**Exemplo 1 — Sem quantidade base (0)**

| Quantidade de solicitações | Fator |
|---|---|
| 3 | 1,10 |
| 7 | 1,20 |
| 12 | 1,30 |

Nesse cenário:
- 3 solicitações: fator 1,10.
- 7 solicitações: fator 1,20.
- 12 solicitações: fator 1,30.

**Exemplo 2 — Com quantidade base (10)**

A quantidade base define a referência utilizada para calcular a procura:

- **Quantidade base maior que 0:** o sistema considera o percentual de aumento em relação à quantidade base.

**Exemplo:**

Considerando uma quantidade base de 10 solicitações:

- 10 solicitações: 0% de aumento.
- 15 solicitações: 50% de aumento.
- 20 solicitações: 100% de aumento.

Nesse cenário, os fatores cadastrados serão identificados pelo percentual de aumento, e não pela quantidade total de solicitações.

Se a quantidade base for 10 e o sistema identificar 15 solicitações, haverá um aumento de 50% em relação à base. O sistema utilizará esse percentual para identificar o fator correspondente cadastrado.

---

**Regras para os fatores:**
- A quantidade ou o percentual deve ser um número inteiro maior que 0.
- Não é permitido repetir a mesma quantidade ou percentual na tabela.
- O fator multiplicador deve ser maior que 0 e permite duas casas decimais.
- Sem fatores cadastrados, não haverá alteração automática dos preços.

💡 **RECOMENDAÇÃO:** Na configuração de Tabela Dinâmica para ativação automática, deixe definido com a quantidade base = 0 e com a flag de "Oferta X Demanda" desmarcado.

## 📊 Oferta x Demanda

Essas configurações determinam como o sistema interpreta a procura por serviços e identifica qual fator multiplicador deve ser aplicado à dinâmica.

### Calcular pela Oferta x Demanda

Quando essa opção está habilitada, o sistema considera a relação entre a quantidade de solicitações e a quantidade de prestadores disponíveis na região.

Por exemplo:

- 15 solicitações e 3 prestadores disponíveis: média de 5 solicitações por prestador.
- 15 solicitações e 5 prestadores disponíveis: média de 3 solicitações por prestador.

Isso significa que a dinâmica passa a considerar não apenas o volume de solicitações, mas também a disponibilidade de prestadores para atendê-las.

**Atenção:** a quantidade de prestadores disponíveis pode variar conforme eles entram ou saem da área de verificação. Por isso, recomendamos testar essa configuração antes de utilizá-la em produção.

### Como essas configurações afetam a dinâmica?

| Configuração | Comportamento |
|---|---|
| Quantidade base igual a 0 | Os fatores são definidos pela quantidade de solicitações. |
| Quantidade base maior que 0 | Os fatores são definidos pelo percentual acima da quantidade base. |
| Oferta x Demanda desabilitada | A análise considera a quantidade de solicitações, respeitando a quantidade base configurada. |
| Oferta x Demanda habilitada | A análise considera a relação entre solicitações e prestadores disponíveis, respeitando a quantidade base configurada. |

Essas configurações influenciam diretamente o momento em que um fator multiplicador é atingido e, consequentemente, quando uma dinâmica automática é criada ou atualizada.

Exemplo:  
(**{Contagem de Solicitações}** / **{Quantidade de Prestadores Disponíveis}**) = **{Quantidade de Solicitações MÉDIA}**  

- **Contagem de Solicitações** = **15**;
- **Quantidade de Prestadores Disponíveis** = **3**;
(**15** / **3**) = **5**;
Portando Chegamos no resultado **"5"**

Agora, com esse cenário, e levando em consideração que o campo **Quantidade de Solicitações BASE** esteja preenchido com o valor "3", o cálculo seria o seguinte:  
(({Quantidade de Solicitações MÉDIA} * 100) / {Quantidade de Prestadores Disponíveis}) - 100   
 
Sendo assim, usamos os seguintes valores no exemplo:  
- ((**5** * 100) / **3**) - 100 **=** 66.666%  


---

# 📍 Cerca Virtual

A Tarifa Dinâmica permite criar áreas personalizadas no mapa por meio de cercas virtuais, utilizadas para aplicar regras de cobrança em locais específicos, como aeroportos, estádios e centros de eventos.

Quando a origem estiver dentro de uma cerca ativa, o sistema utilizará o desenho da área em vez do raio de verificação da tabela. Fora das cercas, continuará utilizando o raio configurado.

## Cadastrando uma cerca

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1c5153d0-7234-497f-a2d8-3e7604cdb420" />

Acesse a tabela dinâmica da região, localize a seção **Cercas** e configure:

| Campo | Descrição |
|---|---|
| **Nome** | Identificação da cerca, exibida nos avisos e na lista. |
| **Prioridade** | Prioridade em caso de sobreposição. Aceita valores de 0 a 999. |
| **Cerca ativa** | Define se a área será considerada nos cálculos e exibida no aplicativo dos prestadores. |
| **Desenho** | Área delimitada no mapa por pontos conectados. |

**Regras do desenho:**
- Deve possuir entre 3 e 500 pontos, sem linhas cruzadas.
- É possível mover pontos, adicionar novos pelo meio das linhas ou removê-los com o botão direito ou dois toques.
- As coordenadas podem ser editadas na lista de pontos. Também é possível adicionar pontos informando latitude e longitude.
- As alterações são salvas ao clicar em **Gravar cerca**.

## ⚙️ Prioridade e comportamento das cercas

Quando houver sobreposição de cercas, o sistema utiliza os seguintes critérios, nesta ordem:

1. Maior prioridade configurada.
2. Maior fator multiplicador.
3. Menor área.
4. Menor ID.

**Opções adicionais:**

- **Dentro de uma cerca, vale o círculo se a dinâmica dele for maior:** permite que uma dinâmica automática por raio prevaleça sobre a cerca quando possuir fator maior.
- **Entre várias dinâmicas no mesmo local, vale a de maior fator:** considera o maior fator entre cercas sobrepostas, em vez da prioridade. Para dinâmicas de destino, considera o maior fator em vez da dinâmica mais próxima.

## Exclusão de cercas

Ao excluir uma cerca, todas as dinâmicas vinculadas a ela, automáticas ou manuais, também serão excluídas.

## Visualização das cercas nos aplicativos

- **Aplicativos recentes:** exibem o desenho real da cerca.
- **Aplicativos antigos:** exibem uma representação aproximada em formato de círculo.

## Exemplo

Abaixo um exemplo de cadastro de cerca virtual no Shopping.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fd04c8c4-aaee-445a-ac46-b8bd61bdce93" />

Nele é possível realizar a inclusão dos pontos manualmente pelo mapa, ou realizar a inclusão de cada ponto de LATITUDE e LONGITUDE.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6775b662-0be8-48ab-9fd5-ae4664607a16" />

No aplicativo de motorista será apresentado conforme abaixo:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e83e4525-3e9a-4111-905a-74da7df5eb17" />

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