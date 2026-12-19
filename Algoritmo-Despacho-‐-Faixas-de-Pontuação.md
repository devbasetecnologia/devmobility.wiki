# 2️⃣ Faixas de Pontuação

Nesta tela é possível configurar as **Faixas de Pontuação** utilizadas pelo Algoritmo de Despacho.

As faixas são configuradas com base nos critérios **Distância** e **Tempo Ocioso** e são responsáveis por transformar os valores obtidos para esses critérios em uma **pontuação** que será utilizada no cálculo do Score Despacho.

- **Distância:** utiliza a distância em quilômetros (km).
- **Tempo Ocioso:** utiliza o tempo ocioso em minutos.

## 📋 Seleção do Critério

Ao acessar a tela, são apresentadas as opções de critérios disponíveis para configuração:

<img alt="image" src="https://github.com/user-attachments/assets/15e530b4-5e9c-42fb-a149-e5c9003faa14" />

- **Distância**
- **Tempo Ocioso**

Cada opção apresenta uma breve descrição do critério e a quantidade de **faixas de pontuação cadastradas**. Ao selecionar uma das opções, é possível visualizar, cadastrar e editar as faixas de pontuação correspondentes ao critério escolhido.

---

## ⚙️ Configuração das Faixas

<img alt="image" src="https://github.com/user-attachments/assets/a60fa6b3-0399-4179-b269-19771d4c2e53" />

As faixas definem quais valores serão considerados para cada critério e qual pontuação será atribuída a cada intervalo.

### 1 - Valor Inicial

Define o valor inicial da faixa. A unidade utilizada depende do critério selecionado:

- **Distância:** quilômetros (km).
- **Tempo Ocioso:** minutos.

O valor inicial determina a partir de qual valor a faixa será considerada.

---

### 2 - Valor Final

Define o valor final da faixa. A unidade utilizada depende do critério selecionado:

- **Distância:** quilômetros (km).
- **Tempo Ocioso:** minutos.

O valor final determina até qual valor a faixa será considerada.

---

### 3 - Pontuação

Define a quantidade de **pontos atribuída ao valor que estiver dentro da faixa configurada**.

A pontuação deve ser configurada considerando a característica de cada critério:

- **Distância:** recomenda-se atribuir **mais pontos para menores distâncias** entre o prestador e o local da solicitação.
- **Tempo Ocioso:** recomenda-se atribuir **mais pontos para maiores tempos sem receber uma corrida**.

A pontuação definida nas faixas será posteriormente utilizada no cálculo do **Score Distância** e **Score Tempo Ocioso**, em seguida atribuídos ao **Score Despacho** de acordo com o peso configurado para cada critério.

---

### 4 - Ordem

Define a ordem em que as faixas serão apresentadas na tela. O preenchimento da ordem é **obrigatório**.

A ordem é utilizada para organizar a exibição das faixas de pontuação no menu, assim como o Cálculo interno do sistema das pontuações.

Cada faixa deve possuir uma ordem diferente das demais faixas cadastradas para o mesmo critério.

---

## 💡 Exemplo de configuração

### Distância

Uma possível configuração pode considerar:

<table>
    <thead>
        <tr>
            <th align="center">Valor Inicial</th>
            <th align="center">Valor Final</th>
            <th align="center">Pontuação</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>0,00km</td>
            <td>1,00km</td>
            <td>100 pontos</td>
        </tr>
        <tr>
            <td>1,01km</td>
            <td>3,00km</td>
            <td>80 pontos</td>
        </tr>
        <tr>
            <td>3,01km</td>
            <td>5,00km</td>
            <td>60 pontos</td>
        </tr>
        <tr>
            <td>5,01km</td>
            <td>10,00km</td>
            <td>40 pontos</td>
        </tr>
    </tbody>
</table>

Nesse exemplo, quanto **menor a distância**, maior será a pontuação atribuída ao prestador.

---

### Tempo Ocioso

Uma possível configuração pode considerar:

<table>
    <thead>
        <tr>
            <th align="center">Valor Inicial</th>
            <th align="center">Valor Final</th>
            <th align="center">Pontuação</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>0,00 minutos</td>
            <td>5,00 minutos</td>
            <td>40 pontos</td>
        </tr>
        <tr>
            <td>5,01 minutos</td>
            <td>10,00 minutos</td>
            <td>60 pontos</td>
        </tr>
        <tr>
            <td>10,01 minutos</td>
            <td>20,00 minutos</td>
            <td>80 pontos</td>
        </tr>
        <tr>
            <td>20,01 minutos</td>
            <td>30,00 minutos</td>
            <td>100 pontos</td>
        </tr>
    </tbody>
</table>

Nesse exemplo, quanto **maior o tempo ocioso**, maior será a pontuação atribuída ao prestador.

---

# ⚠️ Atenção

- Não é permitido deixar os campos de "Valor Inicial / Final", "Pontuação" e "Ordem" vazios, precisa pelo menos possuir 0 ou mais definido.
- Não é permitido configurar pontuação maior que 100.
- Não é permitido cadastrar **faixas sobrepostas**.
- Não é permitido cadastrar **ordens sobrepostas**.

