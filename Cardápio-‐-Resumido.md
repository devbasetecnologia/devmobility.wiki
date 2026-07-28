# Cardápio

**O que é?**

O menu **Cadastros > Cardápio** é responsável por toda a organização dos produtos do estabelecimento.

<img src="https://github.com/user-attachments/assets/52d05c88-ac00-41fc-9113-0616460e36c8" />

Nele é possível:

- Criar categorias e subcategorias;
- Cadastrar produtos;
- Definir a ordem de exibição;
- Configurar complementos;
- Definir disponibilidade dos produtos;
- Aplicar promoções;
- Configurar controle de estoque (Mercado).

>💡 Embora existam menus específicos para algumas configurações (Complementos, Categorias, etc.), todas elas também podem ser realizadas diretamente pelo menu Cardápio.



Ao acessar o menu pela primeira vez ele estará vazio. Para montar seu cardápio siga esta ordem:

```
Criar Categoria
      ↓
Criar Categoria Filho / Subcategoria (Opcional)
      ↓
Cadastrar Produto
      ↓
Adicionar Complementos (Opcional)
      ↓
Configurar Disponibilidade
```

<details>
<summary>📁 Entenda como funciona a organização das categorias</summary>

O sistema organiza o cardápio em até 3 níveis.
```
Categoria Pai
│
├── Categoria Filho
      │
      ├── SubCategoria
```

Podendo dentro de cada uma possuir um PRODUTO.

Exemplo:

```text
📁 Hambúrguer (Categoria Pai)
│
├── 📁 Carne (Categoria Filho)
│   ├── 🍔 X-Burguer (Produto)
│   ├── 🍔 X-Salada (Produto)
│   └── 🍔 X-Bacon (Produto)
│
└── 📁 Frango (Categoria Filho)
    ├── 🍔 Chicken Bacon (Produto)
    └── 🍔 Chicken Salada (Produto)
```

>💡 A Categoria Secundária é opcional. Os produtos também podem ser cadastrados diretamente na Categoria Principal.

</details>

## ✏️ Criando uma Categoria

Clique em **Adicionar Categoria**.

<img src="https://github.com/user-attachments/assets/680437d4-e8fa-463a-995e-81611a4ed7b2"  width="800"/>

Após clicar será aberta a tela de cadastro.

<img src="https://github.com/user-attachments/assets/e5fa9f0c-7744-4d31-9a6e-74fedc94209c" width="800"/>
<br>
<table>
    <tr>
        <th width="60">#</th>
        <th width="220">Campo</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td align="center">1</td>
        <td><b>Descrição</b></td>
        <td>Nome da categoria.</td>
    </tr>
    <tr>
        <td align="center">2</td>
        <td><b>Observação</b></td>
        <td>Informação interna para o administrador.</td>
    </tr>
    <tr>
        <td align="center">3</td>
        <td><b>Categoria Pai</b></td>
        <td>Define que esta categoria ficará dentro de outra categoria.</td>
    </tr>
    <tr>
        <td align="center">4</td>
        <td><b>Ativo</b></td>
        <td>Exibe ou oculta a categoria no aplicativo.</td>
    </tr>
    <tr>
        <td align="center">5</td>
        <td><b>Promoção</b></td>
        <td><i>Exclusivo Mercado.</i> Inclui automaticamente os produtos em promoção.</td>
    </tr>
    <tr>
        <td align="center">6</td>
        <td><b>Foto</b></td>
        <td><i>Exclusivo Mercado.</i> Imagem exibida no topo do aplicativo.</td>
    </tr>
</table>

## ✏️ 2. Adicionando Produtos

Após criar uma categoria basta expandi-la e clicar em Adicionar Item.

<img alt="image" src="https://github.com/user-attachments/assets/3d57dd95-7542-4735-9187-ede54f7113c9" />

Será aberta a tela de cadastro do produto, composta pelas seguintes abas:

- Produto
- Classificação
- Complemento
- Disponibilidade

> 💡 As próximas seções explicam cada uma dessas abas.

### 📦 Produto

Dados do Produto:

<img alt="image" src="https://github.com/user-attachments/assets/8b2f5343-7e44-4eac-ad3b-cd88e9d61d48" />

<table>
<tr>
<th width="60">#</th>
<th width="220">Campo</th>
<th>Descrição</th>
</tr>

<tr>
<td align="center">1</td>
<td><b>Categoria</b></td>
<td>Categoria onde o produto será cadastrado.</td>
</tr>

<tr>
<td align="center">2</td>
<td><b>Foto</b></td>
<td>Imagem do produto. Recomenda-se utilizar imagens de até <b>512 KB</b>.</td>
</tr>

<tr>
<td align="center">3</td>
<td><b>Nome</b></td>
<td>Nome que será exibido para o cliente.</td>
</tr>

<tr>
<td align="center">4</td>
<td><b>Descrição</b></td>
<td>Ingredientes, características ou qualquer informação adicional sobre o produto.</td>
</tr>

</table>

Valores: 

<img alt="image" src="https://github.com/user-attachments/assets/8b6a760b-5f8f-447a-8825-d5269995f4b3" />

<table>
<tr>
<th width="60">#</th>
<th width="220">Campo</th>
<th>Descrição</th>
</tr>

<tr>
<td align="center">5</td>
<td><b>Preço de Venda</b></td>
<td>Valor cobrado do cliente.</td>
</tr>

<tr>
<td align="center">6</td>
<td><b>Valor de Custo</b></td>
<td>Valor interno utilizado apenas pelo estabelecimento.</td>
</tr>

<tr>
<td align="center">7</td>
<td><b>Percentual de Desconto</b></td>
<td>Percentual de desconto aplicado sobre o preço de venda.</td>
</tr>

<tr>
<td align="center">8</td>
<td><b>Qtde. Produtos Desconto</b></td>
<td>Limite de produtos que poderão ser aplicado esse desconto</td>
</tr>

<tr>
<td align="center">9</td>
<td><b>Quantidade Por Pedido</b></td>
<td>Limite de produto com o desconto para o mesmo pedido</td>
</tr>

</table>

> 💡 Exemplo de desconto: Preço de Venda = R$ 20,00 || Desconto = 10% || Preço Final = R$ 18,00


Exibição: 

<img src="https://github.com/user-attachments/assets/66d7f21e-ef67-419f-835b-d380df556d61" />

<table>
<tr>
<th width="60">#</th>
<th width="220">Campo</th>
<th>Descrição</th>
</tr>

<tr>
<td align="center">10</td>
<td><b>Ativo</b></td>
<td>Define se o produto ficará visível para o cliente.</td>
</tr>

<tr>
<td align="center">11</td>
<td><b>Exibe Observação</b></td>
<td>Permite que o cliente escreva observações durante o pedido.</td>
</tr>

<tr>
<td align="center">12</td>
<td><b>Sugerir no Carrinho</b></td>
<td>Permite sugerir este produto durante a finalização do pedido.</td>
</tr>

<tr>
<td align="center">13</td>
<td><b>Tamanho da Fome</b></td>
<td>Define para quantas pessoas o produto serve.</td>
</tr>

</table>

Controle de Estoque (Exclusivo Mercado):

<img width="1204" height="110" alt="image" src="https://github.com/user-attachments/assets/5f15a1cf-37d6-4e24-8ddd-0cf836eba6be" />


<table>
<tr>
<th width="60">#</th>
<th width="220">Campo</th>
<th>Descrição</th>
</tr>

<tr>
<td align="center">14</td>
<td><b>Aviso de Estoque</b></td>
<td>Ativa o controle de estoque para o produto.</td>
</tr>

<tr>
<td align="center">15</td>
<td><b>Quantidade em Estoque</b></td>
<td>Quantidade disponível atualmente.</td>
</tr>

<tr>
<td align="center">16</td>
<td><b>Estoque Mínimo</b></td>
<td>Quantidade que gera aviso ao administrador.</td>
</tr>

</table>


### 🏷️ Aba Classificação

Incluir a classificação do produto para auxiliar o cliente no momento do pedido. As classificações já são pré-definidas, não sendo possível criar novas. Caso não marque nenhuma opção, não será apresentado no aplicativo do cliente.

<br><img src="https://github.com/user-attachments/assets/a54f6338-ae17-4ff3-8af7-38a2122727b2" width="700"/>

Ao marcar uma (ou mais) opções será possível o cliente verificar logo abaixo do nome do produto

<img src="https://github.com/user-attachments/assets/ccfe4ab9-0395-42a4-8dc0-d0de4b14a43f" width="500"/>

### 🧀 Aba Complementos

A aba Complementos é utilizada para permitir que o cliente personalize o produto durante o pedido.

Alguns exemplos de complementos são:

🥬 Alface || 🍅 Tomate || 🧀 Cheddar || 🥓 Bacon || 🥤 Bebidas || 🍟 Adicionais || 🍕 Sabores || 🥫 Molhos

>💡 Antes de vincular um complemento ao produto, ele precisa estar previamente cadastrado no sistema.

<img alt="image" src="https://github.com/user-attachments/assets/f70308af-306c-4275-9371-ac119ade2419" />

### ❓ Como adicionar complementos?

Existem duas formas de adicionar complementos ao produto.

📁 Opção 1 — Utilizando um Grupo de Complementos (Recomendado)

Esta opção é ideal quando vários produtos utilizam os mesmos complementos.

- Exemplo: Grupo de Complementos Hambúrguer

```
Hambúrguer
│
├── Alface
├── Tomate
├── Bacon
└── Cheddar
```

Após selecionar o grupo, clique em **Vincular Complementos** para adicioná-lo ao produto.

>💡 Essa é a forma mais rápida de cadastrar vários complementos de uma única vez.

📁  Opção 2 — Adicionando um Complemento Individual

Caso deseje adicionar apenas um complemento específico, basta selecioná-lo na lista.

- Exemplo: Catupiry

Depois clique em **Vincular Complementos**.

### 🕒 Aba Disponibilidade

<img alt="image" src="https://github.com/user-attachments/assets/e4c81ba9-728c-4b2b-b771-a5939119e185" />

A aba Disponibilidade permite definir em quais dias e horários um produto poderá ser vendido.

Ela é muito utilizada para produtos sazonais ou vendidos apenas em determinados períodos do dia.

### **Produto Sempre Disponível**

- Quando esta opção estiver ativada, o produto poderá ser comprado a qualquer momento.

- **Exemplo**: Hambúrguer Tradicional
- **Disponível**:
✅ Segunda a Domingo
✅ 24 horas

### **Produto com Horário Configurado**

Caso a opção Produto Sempre Disponível esteja desativada, será possível definir:

📅 Mês
📆 Dia da Semana
🕘 Horário Inicial
🕙 Horário Final

Assim o produto ficará disponível apenas nesses períodos.

💡 Exemplo Prático

Desejo vender Açaí apenas nos finais de semana.

<table>
    <tr>
        <th width="60">Dia</th>
        <th width="220">Horário</th>
    </tr>
    <tr>
        <td align="center">Sexta-feira</td>
        <td><b>18:00 às 23:00</b></td>
    </tr>
    <tr>
        <td align="center">Sábado</td>
        <td><b>10:00 às 23:00</b></td>
    </tr>
    <tr>
        <td align="center">Domingo</td>
        <td><b>10:00 às 18:00</b></td>
    </tr>
</table>

Fora desses horários o produto não aparecerá para o cliente.

## ⚠️ Problemas mais comuns
O produto não aparece no aplicativo

Confira:

☐ O produto está ativo?

☐ A disponibilidade está marcada como Ativa?

☐ O dia da semana está configurado corretamente?

☐ O horário atual está dentro do período configurado?

☐ O mês configurado corresponde ao mês atual?
