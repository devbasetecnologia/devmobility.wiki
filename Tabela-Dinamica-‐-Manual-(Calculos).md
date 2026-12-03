# 📍 Cálculos da Tabela Dinâmica

A tela de Cálculos da Tabela Dinâmica permite consultar as tarifas em vigor e cadastrar aplicações manuais para uma região, definindo o fator multiplicador, a localização e o período de aplicação.

Por exemplo, é possível criar uma dinâmica para um evento, aeroporto ou centro comercial, aumentando temporariamente o preço dos serviços naquela área.

Para utilizar essa funcionalidade, é necessário possuir uma [Tabela Dinâmica previamente cadastrada](https://github.com/devbasetecnologia/devmobility/wiki/Tabela-Din%C3%A2mica-(-Cadastrar-Tarifa-)).

Acesse:

**Configurações > Tabela Dinâmica > Cálculos da tabela dinâmica**

**Importante:** 
- Dinâmicas de origem podem ser somadas quando a opção **Somar as dinâmicas de origem** estiver habilitada na Tabela Dinâmica.
- Dinâmicas de destino não são somadas entre si.
- Uma dinâmica de ORIGEM e outra de DESTINO podem ter seus fatores somados quando a solicitação atender às duas condições.

# ➕ Cadastrando um cálculo

Selecione a Tabela Dinâmica desejada e configure os parâmetros para aplicação do fator multiplicador.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/ef3ff2b8-8bc6-4803-8289-045b95d5b550" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/4c6a8156-0c7c-4170-97c2-0f524da1fcad" />


| Campo | Descrição |
|---|---|
| **Tabela Dinâmica (Região)** | Tabela utilizada no cálculo. A região é preenchida automaticamente. |
| **Cerca** | Permite utilizar uma cerca existente ou criar uma nova vinculada à Tabela Dinâmica. |
| **Fator** | Multiplicador aplicado ao preço dos serviços. Exemplo: 1,50 representa um aumento de 50%. |
| **Data/Hora** | Data e horário de início da aplicação. |
| **Tempo de duração** | Período durante o qual o cálculo permanecerá ativo, em minutos. |
| **Aplicar no endereço de destino** | Define se a dinâmica será aplicada à origem ou ao destino da solicitação. |
| **Endereço de cálculo** | Endereço utilizado como referência para aplicação da dinâmica. |
| **Latitude e Longitude** | Coordenadas da localização, preenchidas automaticamente pelo endereço ou informadas manualmente. |
| **Descrição** | Identificação opcional para facilitar a localização do cálculo. |

## 📍 Selecionando ou criando uma cerca

No campo **Cerca**, existem três opções:

- **Nenhuma:** utiliza um endereço como referência e o raio de verificação da Tabela Dinâmica.
- **Selecionar:** utiliza uma cerca já cadastrada na Tabela Dinâmica escolhida.
- **Criar:** permite desenhar uma nova cerca diretamente no cadastro do cálculo, vinculando-a à Tabela Dinâmica selecionada.

Ao utilizar uma cerca, o cálculo considera sua área desenhada, dispensando o preenchimento de endereço e coordenadas.

**Importante:**
- Para criar uma cerca, é necessário possuir permissão para alterar a Tabela Dinâmica.
- A cerca criada ficará disponível na seção **Cercas** da tabela para futuras consultas e edições.
- Caso o cálculo não seja gravado, por exemplo, devido a um fator inválido, a cerca poderá permanecer criada. Corrija as informações e grave novamente, sem precisar desenhá-la outra vez.

## 🗺️ Endereço e aplicação

Quando nenhuma cerca for selecionada, informe o endereço completo, incluindo número, cidade e estado.

O sistema utilizará o endereço para localizar as coordenadas. Caso não consiga identificá-lo, será necessário informar latitude e longitude. Quando preenchidas manualmente, as coordenadas têm prioridade sobre o endereço.

A opção **Aplicar no endereço de destino** define onde o fator será considerado:

- **Desmarcada:** aplica a dinâmica considerando o endereço de origem.
- **Marcada:** aplica a dinâmica considerando o endereço de destino.

Quando utilizada uma cerca, será considerada a área desenhada para identificar a localização da dinâmica.

**Atenção:** ao alterar o endereço de um cálculo existente, remova as coordenadas anteriores para que o sistema realize uma nova localização.

### ⏱️ Duração do cálculo

O campo **Tempo de duração** define por quanto tempo o fator permanecerá ativo após a data e horário informados.

- **Maior que 0:** encerra o cálculo após o período informado. Limite de 44.640 minutos (30 dias).
- **Igual a 0:** permanece ativo até ser excluído.
- **Em branco:** utiliza o tempo de verificação configurado na Tabela Dinâmica.

### 🔔 Notificação aos prestadores

Na inclusão de um cálculo manual, é possível habilitar a opção **Notificar prestadores da região**.

Quando ativada, os prestadores aprovados poderão receber notificações pelos canais configurados na plataforma, como Push, In-App ou WhatsApp.

O envio depende da configuração de **Aviso de Dinâmica** e respeita o intervalo definido para as notificações.

Essa opção não é exibida quando a dinâmica é aplicada ao endereço de destino.

### 💾 Gravando o cálculo

Após preencher as informações, clique em **Gravar** para cadastrar a dinâmica.

## 📋 Consultando os cálculos cadastrados

A seção **Cálculos** apresenta as dinâmicas cadastradas, tanto automáticas quanto manuais.

| Campo/Ação | Descrição |
|---|---|
| **ID** | Identificador gerado automaticamente pelo sistema. |
| **Tabela Dinâmica** | Tabela utilizada no cálculo. |
| **Região** | Região vinculada à tabela. |
| **Descrição** | Identificação informada no cadastro. |
| **Editar** | Permite consultar ou alterar um cálculo. |
| **Excluir** | Remove o cálculo selecionado. |

Utilize os filtros disponíveis para localizar os registros por região, tipo de aplicação, data de inclusão ou ID. Os cálculos mais recentes são apresentados primeiro.

## 🧹 Limpeza automática

O sistema remove automaticamente os cálculos com mais de um mês, desde que possuam tempo de duração diferente de 0.

Essa regra vale para dinâmicas automáticas e manuais. Cálculos com duração igual a 0 permanecem ativos até serem excluídos manualmente.

## 💡 Exemplo de utilização

Imagine que haverá um evento em determinado local e você deseja aumentar temporariamente o preço dos serviços naquela área.

1. Selecione a **Tabela Dinâmica** da região desejada.
2. Escolha uma cerca existente, crie uma nova ou utilize endereço e raio.
3. Informe o **Fator**, por exemplo, 1,50 para aplicar um aumento de 50%.
4. Defina a **Data/Hora** de início e o **Tempo de duração**.
5. Escolha se a aplicação será na origem ou no destino.
6. Informe o endereço, caso não utilize uma cerca.
7. Clique em **Gravar**.

Pronto! O fator será aplicado na localização e durante o período definidos.