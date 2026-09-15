# Estrutura Inicial para Entendimento e Aplicação do Sistema

## 📖 O que é?

Para que a plataforma funcione corretamente, algumas configurações precisam ser realizadas seguindo uma determinada ordem.

Esta Wiki apresenta os **principais pontos de configuração do sistema**, começando pelos cadastros básicos e avançando até as configurações financeiras.

A ideia é facilitar o entendimento de **como as partes da plataforma se relacionam** e orientar qual configuração deve ser realizada primeiro.

---

# 🧭 Visão geral do fluxo

De forma simplificada, o funcionamento pode ser entendido através do seguinte fluxo:

```text
1️⃣ Filial / Região
        ↓
2️⃣ Prestadores
        ↓
3️⃣ Serviços
        ↓
4️⃣ Serviços por Região
        ↓
5️⃣ Financeiro da Plataforma
```
Cada etapa possui uma função específica e, em muitos casos, uma configuração depende da etapa anterior.

---

# 1️⃣ Filial / Região

## 📖 O que é?

A **Filial** e a **Região** são utilizadas para definir **onde a plataforma irá funcionar**.

A **Filial** seria referente a ADMINISTRAÇÃO (franquia etc).

A **Região** seria referente a PRECIFICAÇÃO.

### Em resumo:

📍 **Filial = Quem irá Administrar?**

📍 **Região = Quais cidades a operação irá funcionar?**

---

💡 ***Por que essa é a primeira etapa?***

Antes de configurar serviços e valores, é importante definir **onde esses serviços estarão disponíveis**. Por padrão durante a etapa de CUSTOMIZAÇÃO já é criado a primeira Filial "Matriz" e a Região da plataforma (com base na Cidade do contrato).

Por exemplo:

**Região Jundiaí**

→ Cidade vinculada: Jundiaí

**Região Campinas**

→ Cidade vinculada: Campinas

Dessa forma, posteriormente será possível configurar os serviços de maneira diferente para cada região. A **Região** permite organizar a área de atendimento da operação e determinar quais serviços poderão ser disponibilizados naquele local, podendo vincular CIDADES que estarão dentro dessa configuração de valores (valores definidos posteriormente no SERVIÇO POR REGIÃO).

⚠️ ***Atenção***: Antes de avançar para as próximas etapas, confira se:

- A Filial está cadastrada corretamente.
- As Regiões necessárias foram cadastradas.
- As cidades estão vinculadas à Região correta.

---

# 2️⃣ Cadastros de Prestadores

## 📖 O que é?

Os **Prestadores** são as pessoas responsáveis por realizar as corridas ou prestar os serviços disponibilizados pela plataforma.

Nesta etapa são realizados os cadastros e as configurações necessárias para que o prestador possa utilizar o sistema.

### Em resumo:

👤 **Prestador = Quem irá realizar o atendimento?**

---

## ✅ Aprovação do Prestador

O cadastro de um prestador não significa necessariamente que ele já esteja apto a realizar corridas.

Dependendo das regras da operação, o prestador deverá passar pelo processo de **aprovação** antes de começar a operar.

### Fluxo:

```text
Prestador cadastrado
        ↓
Análise / Conferência
        ↓
Prestador aprovado
        ↓
Pode operar na plataforma
```
⚠️ ***Atenção***: Antes de verificar problemas relacionados ao recebimento de corridas, confirme se o prestador está:

- Cadastrado.
- Aprovado.
- Ativo.
- Próximo ao Cliente.
- Flag de Ativo/Habilitado Prestador marcados para o Serviço.
- Flag de Ativo/Habilitado Prestador marcados para o Tipo de Pagamento.

---

## 💰 Tipo de Acerto Prestador

O **Tipo de Acerto** define como será realizado o tratamento financeiro entre o prestador e a plataforma.

Essa configuração é importante porque pode determinar como os valores serão movimentados e como o acerto com o prestador será realizado.

Em Resumo:

Os 3 tipos de acerto são "Pré-Pago Crédito", "Pré-Pago Período" e "Pós-Pago".

- ***Pré-Pago Crédito:*** Define um limite negativo que o prestador poderá ter no saldo.
- ***Pré-Pago Período:*** Prestador pode comprar uma "Mensalidade" para poder operar na plataforma (dias definidos pelo próprio administrador na configuração da periodicidade)
- ***Pós-Pago:*** Define uma data que os prestadores terão para realizar o acerto antes de ficar Inadimplentes.

---

# 3️⃣ Serviços

## 📖 O que é?

Os **Serviços** representam as categorias ou modalidades que estarão disponíveis na plataforma.

É nesta etapa que definimos **o que será oferecido ao passageiro**.

🚗 Exemplos

Uma operação pode possuir serviços como:

* 🚗 Carro Econômico.
* 🚘 Carro Executivo.
* 🏍️ Moto.
* 🚐 Van.
* 🚕 Táxi.

***Observação:*** Os serviços disponíveis dependem da configuração e das necessidades de cada operação.

---

## 🎯 O que é configurado nesta etapa?

Dependendo da operação, podemos configurar:

* Nome do serviço.
* Tipo de veículo.
* Características da categoria. (Mobilidade / Entrega)
* Status do serviço.
* Regras específicas. (Serviço Conveniado / Feminino / Guincho etc)

💡 Exemplo

**1 - Serviço: Econômico**

Tipo de veículo: **Carro**

**2 - Serviço: Moto**

Tipo de veículo: **Moto**

Cada serviço representa uma categoria diferente que poderá ser disponibilizada na plataforma com base nos prestadores e os veículos que cadastrem.

⚠️ ***Atenção:*** Criar um serviço não significa necessariamente que ele já estará disponível para todos os usuários. Ainda será necessário realizar as configurações ao **Serviço por Região** e liberação no **Prestador**.

---

# 4️⃣ Serviços por Região

## 📖 O que é?

Depois de criar os **Serviços** e definir as **Regiões**, é necessário determinar **como cada serviço irá funcionar em cada região**.

É nesta etapa que são configuradas grande parte das regras de funcionamento e precificação.

### Em resumo:

⚙️ **Serviço por Região = Como o serviço irá funcionar naquele local?**

---

## 💰 O que pode ser configurado?

Entre as principais configurações estão:

* Tarifa mínima.
* Preço base.
* Valor por KM.
* Valor por minuto.
* Paradas adicionais.
* Taxas.
* Regras de funcionamento.
* Disponibilidade por região.
* Configurações relacionadas aos prestadores.

---

## 🧮 Exemplo

Imagine que exista o serviço:

**🚗 Econômico**

E duas regiões:

**📍 Região A**

**📍 Região B**

Podemos configurar valores diferentes para cada uma delas:

<table>
  <tr>
    <th align="center">Serviço</th>
    <th align="center">Região</th>
    <th align="center">Valor por KM</th>
  </tr>
  <tr>
    <td align="center">Econômico</td>
    <td align="center">Região A</td>
    <td align="center">R$2,00</td>
  </tr>
  <tr>
    <td align="center">Econômico</td>
    <td align="center">Região B</td>
    <td align="center">R$2,50</td>
  </tr>
</table>

Dessa forma, o mesmo serviço pode funcionar com **valores e regras diferentes dependendo da região**.

---

## 🔗 Como as configurações se relacionam?

Podemos entender da seguinte maneira:

**📍 Região**

Define **ONDE** a operação funciona.

⬇️

**🚗 Serviço**

Define **O QUE** será oferecido.

⬇️

**⚙️ Serviço por Região**

Define **COMO** aquele serviço irá funcionar naquela região.

---

# 5️⃣ Financeiro da Plataforma

## 📖 O que é?

O **Financeiro da Plataforma** reúne as configurações e processos relacionados aos valores movimentados dentro da operação.

Depois que as regiões, prestadores e serviços estão configurados, é necessário definir e acompanhar **como os valores serão tratados financeiramente**.

### Em resumo:

💰 **Financeiro = Como os valores serão tratados?**

---

## 💵 O que pode fazer parte deste fluxo?

Dependendo da configuração da plataforma, podemos ter:

* Valores das corridas.
* Taxas da plataforma.
* Repasses.
* Saldo dos prestadores.
* Tipos de acerto.
* Créditos.
* Débitos.
* Movimentações financeiras.

---

## 🔗 Como o financeiro se relaciona com as outras configurações?

Podemos visualizar o fluxo da seguinte maneira:

**Serviço por Região**

⬇️

Define o **valor da corrida**

⬇️

**Corrida realizada**

⬇️

Valor recebido

⬇️

**Taxas / Repasses**

⬇️

Movimentação financeira

⬇️

**Saldo / Acerto do Prestador**

---

# 🧩 Entendendo todo o fluxo

Agora podemos visualizar as principais configurações da plataforma de forma simplificada:

<table>
  <tr>
    <th align="center">Etapa</th>
    <th align="center">Pergunta principal</th>
  </tr>
  <tr>
    <td align="center">1️⃣ Filial / Região</td>
    <td align="center">📍 Onde irá funcionar?</td>
  </tr>
  <tr>
    <td align="center">2️⃣ Prestadores</td>
    <td align="center">👤 Quem irá operar?</td>
  </tr>
  <tr>
    <td align="center">3️⃣ Serviços</td>
    <td align="center">🚗 O que será oferecido?</td>
  </tr>
  <tr>
    <td align="center">4️⃣ Serviços por Região</td>
    <td align="center">⚙️ Como irá funcionar?</td>
  </tr>
  <tr>
    <td align="center">5️⃣ Financeiro</td>
    <td align="center">💰 Como os valores serão tratados?</td>
  </tr>
</table>

---

# 📋 Checklist da configuração inicial

Antes de considerar a configuração inicial concluída, recomendamos verificar:

## 1️⃣ Filial / Região

☐ Filial cadastrada.

☐ Região cadastrada.

☐ Cidades vinculadas corretamente.

---

## 2️⃣ Prestadores

☐ Prestador cadastrado.

☐ Prestador aprovado.

☐ Tipo de veículo configurado.

☐ Tipo de acerto definido.

☐ Prestador apto a operar.

---

## 3️⃣ Serviços

☐ Serviço cadastrado.

☐ Tipo de veículo correto.

☐ Serviço ativo.

---

## 4️⃣ Serviços por Região

☐ Serviço vinculado à região.

☐ Precificação configurada.

☐ Regras configuradas.

☐ Serviço disponível para a operação.

---

## 5️⃣ Financeiro

☐ Regras financeiras conferidas.

☐ Taxas conferidas.

☐ Repasses conferidos.

☐ Tipos de acerto conferidos.

---

# ⚠️ Atenção

As configurações apresentadas nesta Wiki possuem relação entre si.

Uma configuração incorreta em uma etapa inicial pode afetar o funcionamento das etapas seguintes.

Por isso, recomendamos seguir a ordem:

**Filial / Região → Prestadores → Serviços → Serviços por Região → Financeiro**

---

# 💼 Boas práticas

✔ Realize primeiro as configurações estruturais da operação.

✔ Cadastre as Regiões antes de configurar os Serviços por Região.

✔ Cadastre e aprove os Prestadores antes de realizar os testes de distribuição.

✔ Configure os Serviços antes de configurar suas regras por Região.

✔ Após realizar as configurações, faça testes utilizando o fluxo completo.

✔ Evite realizar várias alterações ao mesmo tempo quando estiver investigando um problema.

✔ Mantenha um registro das configurações importantes realizadas na plataforma.

---

# 📚 Próximas páginas

Cada uma das etapas apresentadas nesta Wiki poderá possuir uma documentação própria e mais detalhada.

### 📍 1. Filial / Região

Cadastro e configuração das regiões de atendimento.

### 👤 2. Cadastros de Prestadores

Cadastro, aprovação, veículos e tipos de acerto.

### 🚗 3. Serviços

Criação e configuração das categorias disponíveis.

### ⚙️ 4. Serviços por Região

Precificação e regras de funcionamento dos serviços.

### 💰 5. Financeiro da Plataforma

Repasses, taxas, saldos e movimentações financeiras.

---

# 📞 Precisa de ajuda?

Caso tenha dúvidas durante a configuração da plataforma, entre em contato com o **Suporte DevBase**.
