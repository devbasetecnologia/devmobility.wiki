# Como criar uma dinâmica em um local específico

A tela **Tabela Dinâmica — Cálculos** permite criar uma dinâmica manualmente em um **local específico**, definindo o endereço, o raio de atuação, o período e o fator de precificação.

Essa função pode ser utilizada, por exemplo, quando sabemos que haverá um **evento em determinado local** e esperamos um aumento na demanda. Dessa forma, podemos criar uma dinâmica antecipadamente para incentivar os prestadores a se deslocarem para a região.

> ⚠️ **Atenção**
>
> Para utilizar essa função, é necessário ter uma **Tabela de Tarifa Dinâmica** previamente cadastrada.
>
> Consulte a wiki [**Tabela de Tarifa Dinâmica — Cadastrar Tarifa**](https://github.com/devbasetecnologia/devmobility/wiki/Tabela-Din%C3%A2mica-%28-Cadastrar-Tarifa-%29) para saber como realizar esse cadastro.

---

## Como criar a dinâmica

Acesse a tela **Tabela Dinâmica → Cálculos**.

Na tela, preencha os campos necessários:

### 1. Tabela Dinâmica

Selecione a **Tabela Dinâmica** que será utilizada.

Essa tabela precisa ter sido cadastrada previamente.

Ao selecionar a tabela, a **Região** será preenchida automaticamente de acordo com a região vinculada à tabela escolhida.

---

### 2. Região

A **Região** é preenchida automaticamente de acordo com a Tabela Dinâmica selecionada.

Não é necessário informar a região manualmente.

---

### 3. Raio de Verificação

Informe o raio em que a dinâmica deverá ser aplicada, considerando o endereço informado.

Por exemplo:

**Raio de Verificação: 2 km**

Nesse caso, a dinâmica será considerada em uma área de até **2 km ao redor do endereço informado**.

---

### 4. Tempo de Verificação

Informe por quanto tempo a dinâmica deverá permanecer ativa.

Por exemplo:

**Tempo de Verificação: 30 minutos**

Nesse caso, o fator informado será aplicado durante **30 minutos**, a partir da data e hora definidas.

---

### 5. Fator

Informe o fator de precificação que será aplicado durante o período definido.

Por exemplo:

**Fator: 1,50**

Nesse caso, será aplicado um adicional de **50%** sobre o valor.

| Fator | Adicional |
|---|---:|
| 1,00 | 0% |
| 1,20 | 20% |
| 1,50 | 50% |
| 2,00 | 100% |

---

### 6. Data/Hora

Informe a **data e o horário em que a dinâmica deverá começar**.

Por exemplo:

**13/08/2020 20:00**

A partir desse momento, o fator configurado será aplicado durante o período definido no campo **Tempo de Verificação**.

---

### 7. Endereço Cálculo

Informe o endereço onde a dinâmica deverá ser criada.

É a partir desse endereço que o sistema irá identificar a **Latitude e Longitude** utilizadas para determinar o ponto central da dinâmica.

> **Importante:** o endereço informado deve pertencer à região vinculada à Tabela Dinâmica selecionada.

---

### 8. Latitude e Longitude

A **Latitude** e a **Longitude** são obtidas a partir do endereço informado no campo **Endereço Cálculo**.

Essas informações representam a localização exata do ponto utilizado para criar a dinâmica.

Não é necessário preencher essas informações manualmente quando o endereço for informado corretamente.

---

### 9. Gravar

Depois de preencher as informações, clique em **Gravar**.

A dinâmica será criada utilizando:

- o **endereço** informado como referência;
- o **raio de verificação** definido;
- o **fator** informado;
- a **data e hora** de início;
- e o **tempo de verificação** definido.

---

## Exemplo

Imagine que haverá um evento em determinado endereço e esperamos um aumento na quantidade de solicitações.

Podemos criar uma dinâmica com:

- **Tabela Dinâmica:** Tabela previamente cadastrada;
- **Região:** preenchida automaticamente;
- **Raio de Verificação:** 2 km;
- **Tempo de Verificação:** 30 minutos;
- **Fator:** 1,50;
- **Data/Hora:** 20:00;
- **Endereço:** local do evento.

Nesse caso, o sistema aplicará um **adicional de 50%** na área definida pelo raio de **2 km ao redor do endereço**, durante **30 minutos**, a partir das **20:00**.

Dessa forma, é possível criar uma dinâmica de forma antecipada para um **local específico**, sem depender da identificação automática de aumento de demanda.

---

> 💡 **Resumo**
>
> A tela **Tabela Dinâmica — Cálculos** deve ser utilizada quando for necessário criar uma dinâmica manualmente para um **local específico**, definindo **onde**, **quando**, **por quanto tempo** e **qual fator** deverá ser aplicado.