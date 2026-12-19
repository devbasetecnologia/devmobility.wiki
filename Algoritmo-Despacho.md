# 🎯 Algoritmo de Despacho

## 📖 Visão geral

O **Algoritmo de Despacho** permite que as solicitações sejam enviadas aos prestadores de acordo com uma **Pontuação (Score)** calculada para cada prestador.

Essa pontuação considera diferentes informações do prestador, como:

- Distância
- Tempo Ocioso
- Taxa de Aceitação
- Taxa de Conclusão
- Avaliação

Quanto maior for o **Score Despacho**, maior será a prioridade do prestador no envio da solicitação.

As configurações utilizadas pelo algoritmo ficam disponíveis em: **Configurações > Algoritmo Despacho**.

---

### ⚙️ Ativação do Algoritmo

Para que o Algoritmo de Despacho possa ser utilizado nas solicitações, é necessário habilitar a opção no menu 'Configurações > Sistemas' flag **Habilita Algoritmo Despacho**

Com essa opção habilitada, as configurações definidas para o Algoritmo de Despacho poderão ser aplicadas às solicitações.

### 🎯 Simulação

Por padrão, a configuração do algoritmo possui a opção Simulação habilitada (Menu 'Configurações > Algoritmo Despacho > Configuração Algoritmo')

Quando a Simulação está habilitada, o cálculo do Score é realizado apenas para análise. Nesse modo, a solicitação continua sendo enviada considerando a distancia do motorista mais próximo em relação ao cliente, sem utilizar o Score Despacho para definir a prioridade.

A simulação permite visualizar como o algoritmo se comportaria caso estivesse ativo no envio das chamadas, sem alterar a forma como as solicitações são distribuídas.

---

### 🧮 Como funciona o cálculo?

O Score Despacho é calculado a partir de cinco critérios:
***OBS:*** As estatísticas dos prestadores são atualizadas sempre que realizam uma corrida, assim como no sistema roda periodicamente a atualização dos dados.

<table>
    <thead>
        <tr>
            <th align="center">Critério</th>
            <th align="center">Como é obtido</th>
            <th align="center">Como é transformado em Score</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>📍 <strong>Distância</strong></td>
            <td>Distância do prestador até o cliente, em KM</td>
            <td>Utiliza uma <strong>Faixa de Pontuação</strong></td>
        </tr>
        <tr>
            <td>⏱️ <strong>Tempo Ocioso</strong></td>
            <td>Tempo, em minutos, desde a última corrida</td>
            <td>Utiliza uma <strong>Faixa de Pontuação</strong></td>
        </tr>
        <tr>
            <td>✅ <strong>Taxa de Aceitação</strong></td>
            <td>Percentual de solicitações aceitas</td>
            <td>O percentual é utilizado diretamente como Score</td>
        </tr>
        <tr>
            <td>🏁 <strong>Taxa de Conclusão</strong></td>
            <td>Percentual de solicitações concluídas</td>
            <td>O percentual é utilizado diretamente como Score</td>
        </tr>
        <tr>
            <td>⭐ <strong>Avaliação</strong></td>
            <td>Avaliação do prestador, de 0 a 5 estrelas</td>
            <td>Convertida para uma pontuação de 0 a 100</td>
        </tr>
    </tbody>
</table>

Os Scores de Distância e Tempo Ocioso são definidos pelas faixas cadastradas em: **Configurações > Algoritmo Despacho > Faixas Pontuação**.
Já os Scores de Aceitação, Conclusão e Avaliação são calculados diretamente a partir dos dados do prestador.

---

### 📊 Scores individuais
Antes de calcular o Score Despacho, o algoritmo calcula individualmente a pontuação de cada critério.

📍 **Distância**

A distância entre o prestador e o cliente é utilizada para encontrar a faixa correspondente.
- Exemplo: 0,30 km → Faixa de 0,00 até 0,50 km → Score Distância = 100

⏱️ **Tempo Ocioso**

O tempo em que o prestador está sem realizar corridas também é comparado com as faixas cadastradas.
- Exemplo: 5 minutos → Faixa de 2,00 até 5,00 minutos → Score Tempo Ocioso = 25

✅ **Taxa de Aceitação**

A taxa percentual é utilizada diretamente como Score.
- Exemplo: 76% de aceitação → Score Aceitação = 76

🏁 Taxa de Conclusão

A taxa percentual também é utilizada diretamente como Score.
- Exemplo: 80% de conclusão → Score Conclusão = 80

⭐ Avaliação

A avaliação do prestador é convertida de uma escala de 0 a 5 estrelas para uma escala de 0 a 100 pontos. A conversão é realizada através da seguinte fórmula: **Score Avaliação = (Avaliação × 100) ÷ 5**
- Exemplo: (4,30 × 100) ÷ 5 = 86

---

### ⚖️ Aplicação dos Pesos

Após calcular os cinco Scores individuais, cada Score é multiplicado pelo respectivo Peso definido no menu 'Configurações > Algoritmo Despacho > Configuração Algoritmo'


<table>
    <thead>
        <tr>
            <th align="center">Critério</th>
            <th align="center">Peso</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>📍 Distância</td>
            <td>40%</td>
        </tr>
        <tr>
            <td>⏱️ Tempo Ocioso</td>
            <td>20%</td>
        </tr>
        <tr>
            <td>✅ Aceitação</td>
            <td>10%</td>
        </tr>
        <tr>
            <td>🏁 Conclusão</td>
            <td>10%</td>
        </tr>
        <tr>
            <td>⭐ Avaliação</td>
            <td>20%</td>
        </tr>
        <tr>
            <td><strong>Total</strong></td>
            <td><strong>100%</strong></td>
        </tr>
    </tbody>
</table>

---

### 🧮 Fórmula

**Score Despacho*** = (Score Distância × Peso Distância) + (Score Tempo Ocioso × Peso Tempo Ocioso) + (Score Aceitação × Peso Aceitação) + (Score Conclusão × Peso Conclusão) + (Score Avaliação × Peso Avaliação)

---

## 👤 Exemplo de cálculo

Identificação de 2 prestadores:

<table>
    <thead>
        <tr>
            <th>Critério</th>
            <th colspan="2">👤 Prestador 1</th>
            <th colspan="2">👤 Prestador 2</th>
        </tr>
        <tr>
            <th></th>
            <th>Informação</th>
            <th>Score</th>
            <th>Informação</th>
            <th>Score</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>📍 <strong>Distância</strong></td>
            <td>0,30 km</td>
            <td><strong>100</strong></td>
            <td>1,30 km</td>
            <td><strong>70</strong></td>
        </tr>
        <tr>
            <td>⏱️ <strong>Tempo Ocioso</strong></td>
            <td>5 minutos</td>
            <td><strong>25</strong></td>
            <td>22 minutos</td>
            <td><strong>85</strong></td>
        </tr>
        <tr>
            <td>✅ <strong>Aceitação</strong></td>
            <td>76%</td>
            <td><strong>76</strong></td>
            <td>70%</td>
            <td><strong>70</strong></td>
        </tr>
        <tr>
            <td>🏁 <strong>Conclusão</strong></td>
            <td>80%</td>
            <td><strong>80</strong></td>
            <td>70%</td>
            <td><strong>70</strong></td>
        </tr>
        <tr>
            <td>⭐ <strong>Avaliação</strong></td>
            <td>4,30 estrelas</td>
            <td><strong>86</strong></td>
            <td>5,00 estrelas</td>
            <td><strong>100</strong></td>
        </tr>
    </tbody>
</table>

Aplicação dos **PESOS**:
<table>
    <thead>
        <tr>
            <th>Critério</th>
            <th>Prestador 1</th>
            <th>Prestador 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>📍 Distância</td>
            <td>100 * 40%</td>
            <td>70 * 40%</td>
        </tr>
        <tr>
            <td>⏱️ Tempo Ocioso</td>
            <td>25 * 20%</td>
            <td>85 * 20%</td>
        </tr>
        <tr>
            <td>✅ Aceitação</td>
            <td>76 * 10%</td>
            <td>70 * 10%</td>
        </tr>
        <tr>
            <td>🏁 Conclusão</td>
            <td>80 * 10%</td>
            <td>70 * 10%</td>
        </tr>
        <tr>
            <td>⭐ Avaliação</td>
            <td>86 * 20%</td>
            <td>100 * 20%</td>
        </tr>
        <tr>
            <td><strong>🏆 Score Despacho</strong></td>
            <td><strong>77,8</strong></td>
            <td><strong>79,0</strong></td>
        </tr>
    </tbody>
</table>


---

# 🗂️ Menus do Algoritmo de Despacho

O Algoritmo de Despacho possui quatro telas principais:

1. **Configuração Algoritmo**
2. **Faixas de Pontuação**
3. **Estatísticas Prestadores**
4. **Análise Algoritmo**

### ⚙️ Configuração Algoritmo

**Acesso:**

`Configurações → Algoritmo Despacho → Configuração Algoritmo`

[Configuração Algoritmo](https://github.com/devbasetecnologia/devmobility/wiki/Algoritmo-Despacho-‐-Configuração-Algoritmo)

---

### 📊 Faixas de Pontuação

**Acesso:**

`Configurações → Algoritmo Despacho → Faixas de Pontuação`

[Faixas de Pontuação](https://github.com/devbasetecnologia/devmobility/wiki/Algoritmo-Despacho-‐-Faixas-de-Pontuação)

---

### 👤 Estatísticas Prestadores

**Acesso:**

`Configurações → Algoritmo Despacho → Estatísticas Prestadores`

[Estatísticas Prestadores](https://github.com/devbasetecnologia/devmobility/wiki/Algoritmo-Despacho-‐-Estatisticas-Prestadores)

---

### 🔎 Análise Algoritmo

**Acesso:**

`Configurações → Algoritmo Despacho → Análise Algoritmo`

[Análise Algoritmo](https://github.com/devbasetecnologia/devmobility/wiki/Algoritmo-Despacho-‐-Analise-Algoritmo)

---

# 📚 Resumo do funcionamento
```
Configuração Algoritmo -> Define os pesos e configurações.
        ↓
Faixas de Pontuação -> Define as pontuações dos critérios.
        ↓
Estatísticas Prestadores -> Fornece os dados que estão sendo utilizados pelo algoritmo.
        ↓
Análise Algoritmo -> Analise do resultados da priorização em cada solicitação.
```
