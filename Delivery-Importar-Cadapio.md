- [**Importação Cardápio**](#importação-cardápio)
  * [**Importação - Produto (1)**](#importação---produto-1)
  * [**Importação - Categoria (2)**](#importação---categoria-2)
  * [**Importação - Grupo de Complemento (3)**](#importação---grupo-de-complemento-3)
  * [**Importação - Complemento (4)**](#importação---complemento-4)
  * [**Importação - Carregar Imagens (5)**](#importação---carregar-imagens-5)


# Importação Cardápio

Dentro do Painel Estabelecimento no menu **"Cadastros > Importações Cardápio"**, assim como no Painel Admin no menu **"Cadastros > Delivery > Cardápio > Importações Cardápio"** é possível realizar a importação de **Produtos**, **Categoria**, **Grupo de Complemento** e **Complementos** através de um Excel.

No próprio menu possui exemplo de Excel para cada tipo de importação, podendo baixar o relatório com exemplo de preenchimento já feito.

<img alt="image" src="https://github.com/user-attachments/assets/132fc058-f035-43c9-a2c1-6a0f006e1a18" />

Após baixar e preencher as informações basta incluir o arquivo e clicar em "CARREGAR PLANILHA".

<img alt="image" src="https://github.com/user-attachments/assets/3e9fabd8-4c75-4f9f-b29c-db88ae10e20e" />

Em seguida será carregado a planilha importada e as informações para que possa revisar, podendo clicar em "SALVAR ALTERAÇÕES" para que fique salvo para poder editar em outro momento, ou "IMPORTAR" para assim realizar o registro das informações.

<img alt="image" src="https://github.com/user-attachments/assets/20ff1d8f-db02-4102-846c-cb61dcb7c5c8" />


## Importação - Produto (1)

Ao baixar a planilha de exemplo do "Tipo Importação = Produto" será possível visualizar algumas colunas e informações já "pré-preenchidas" de exemplo.

<img src="https://github.com/user-attachments/assets/ea6a02e9-c884-4fa0-a0d2-62892ed0a2b0" />

<table>
    <tr>
        <th width="220">Campo</th>
        <th>Explicação</th>
    </tr>
    <tr>
        <td><b>Tipo Registro</b></td>
        <td>Informa qual o Tipo de Importação, sendo 1 = Produto. NÃO ALTERAR!</td>
    </tr>
    <tr>
        <td><b>Nome/Desc. (Obrigatório)</b></td>
        <td>Nome do Produto.</td>
    </tr>
    <tr>
        <td><b>Descrição (Obrigatório)</b></td>
        <td>Define a descrição do produto.</td>
    </tr>
    <tr>
        <td><b>Preço Venda (Obrigatório)</b></td>
        <td>Define o valor do produto.</td>
    </tr>
    <tr>
        <td><b>% Desconto</b></td>
        <td>Define se o produto terá desconto no seu valor</td>
    </tr>
    <tr>
        <td><b>Ativo</b></td>
        <td>Define com "Sim" ou "Não" se o produto será exibido no aplicativo.</td>
    </tr>
    <tr>
        <td><b>Exibe Obs.</b></td>
        <td>Define com "Sim" ou "Não" se irá apresentar a Observação do produto no aplicativo.</td>
    </tr>
    <tr>
        <td><b>Categoria (Obrigatório)</b></td>
        <td>Informa o "NOME" ou o "ID" da categoria que o produto será vinculado.</td>
    </tr>
    <tr>
        <td><b>Nome Imagem</b></td>
        <td>Informa o NOME DA IMAGEM que será vinculado ao produto (mesmo nome do arquivo que possui, exemplo: "X-Salada.png").</td>
    </tr>
    <tr>
        <td><b>Link da Imagem</b></td>
        <td>Neste campo é possível incluir o Link que a imagem é direcionada em seu dispositivo/computador.</td>
    </tr>
</table>

***💡 OBS 1: Caso não lembre da Categoria, será listado na REVISÃO da importação todas as categorias para inclusão.***

***💡 OBS 2: Se não localizar o LINK DA IMAGEM, pode apenas deixar o "NOME IMAGEM" que depois conseguirá incluir separadamente no produto pela "Importação - Carregar Imagem".***

## Importação - Categoria (2)

Ao baixar a planilha de exemplo do "Tipo Importação = Categoria" será possível visualizar algumas colunas e informações já "pré-preenchidas" de exemplo.

<img src="https://github.com/user-attachments/assets/ea6a02e9-c884-4fa0-a0d2-62892ed0a2b0" />

<table>
    <tr>
        <th width="220">Campo</th>
        <th>Explicação</th>
    </tr>
    <tr>
        <td><b>Tipo Registro</b></td>
        <td>Informa qual o Tipo de Importação, sendo 2 = Categoria. NÃO ALTERAR!</td>
    </tr>
    <tr>
        <td><b>Nome/Desc. (Obrigatório)</b></td>
        <td>Nome da Categoria.</td>
    </tr>
    <tr>
        <td><b>Obs.</b></td>
        <td>Define a Observação da Categoria.</td>
    </tr>
    <tr>
        <td><b>Nome Cat. Pai</b></td>
        <td>Define o NOME ou ID da Categoria Pai dessa nova categoria, assim registrando como uma Categoria Filho ou SubCategoria.</td>
    </tr>
    <tr>
        <td><b>Ativo</b></td>
        <td>Define com "Sim" ou "Não" se a Categoria será exibida no aplicativo.</td>
    </tr>
    <tr>
        <td><b>Nome Imagem</b></td>
        <td>Informa o NOME DA IMAGEM que será vinculado ao produto (mesmo nome do arquivo que possui, exemplo: "X-Salada.png").</td>
    </tr>
    <tr>
        <td><b>Link da Imagem</b></td>
        <td>Neste campo é possível incluir o Link que a imagem é direcionada em seu dispositivo/computador.</td>
    </tr>
</table>

***🚨 ATENÇÃO: **NÃO É POSSÍVEL** realizar a importação de uma nova CATEGORIA e já definir ela como CATEGORIA PAI de outra na mesma planilha!!!.***

***💡 OBS: Se não localizar o LINK DA IMAGEM, pode apenas deixar o "NOME IMAGEM" que depois conseguirá incluir separadamente no produto pela "Importação - Carregar Imagem".***

## Importação - Grupo de Complemento (3)

Ao baixar a planilha de exemplo do "Tipo Importação = Grupo de Complemento" será possível visualizar algumas colunas e informações já "pré-preenchidas" de exemplo.

<img src="https://github.com/user-attachments/assets/2c52ca97-1090-4faf-babe-71b29b552a0f" />

<table>
    <tr>
        <th width="220">Campo</th>
        <th>Explicação</th>
    </tr>
    <tr>
        <td><b>Tipo Registro</b></td>
        <td>Informa qual o Tipo de Importação, sendo 3 = Grupo Complemento. NÃO ALTERAR!</td>
    </tr>
    <tr>
        <td><b>Nome/Desc. (Obrigatório)</b></td>
        <td>Nome da Categoria.</td>
    </tr>
    <tr>
        <td><b>Qtde. Minima</b></td>
        <td>Define a Quantidade Mínima de complementos que o usuário poderá adicionar/remover nesse Grupo de Complemento</td>
    </tr>
    <tr>
        <td><b>Qtde. Maxima</b></td>
        <td>Define a Quantidade Máxima de complementos que o usuário poderá adicionar/remover nesse Grupo de Complemento</td>
    </tr>
    <tr>
        <td><b>Ativo</b></td>
        <td>Define com "Sim" ou "Não" se o Grupo de Complemento será exibido no aplicativo.</td>
    </tr>
    <tr>
        <td><b>Obrigatório</b></td>
        <td>Define com "Sim" ou "Não" se o Grupo de Complemento será Obrigatório selecionar algo.</td>
    </tr>
    <tr>
        <td><b>Remover Ingrediente</b></td>
        <td>Define com "Sim" ou "Não" se o Grupo de Complemento será para REMOVER complemento.</td>
    </tr>
    <tr>
        <td><b>Substitui Valor</b></td>
        <td>Define com "Sim" ou "Não" se o complemento desse Grupo de Complemento irá Substituir o valor do Produto.</td>
    </tr>
</table>

## Importação - Complemento (4)

Ao baixar a planilha de exemplo do "Tipo Importação = Complemento" será possível visualizar algumas colunas e informações já "pré-preenchidas" de exemplo.

<img src="https://github.com/user-attachments/assets/57e4229d-8a42-444d-8b12-16f68c817085" />

<table>
    <tr>
        <th width="220">Campo</th>
        <th>Explicação</th>
    </tr>
    <tr>
        <td><b>Tipo Registro</b></td>
        <td>Informa qual o Tipo de Importação, sendo 4 = Complemento. NÃO ALTERAR!</td>
    </tr>
    <tr>
        <td><b>Nome/Desc. (Obrigatório)</b></td>
        <td>Nome da Categoria.</td>
    </tr>
    <tr>
        <td><b>Grupo (Obrigatório)</b></td>
        <td>Define o NOME ou ID do Grupo de Complemento que este complemento será vinculado.</td>
    </tr>
    <tr>
        <td><b>Descrição (Obrigatório)</b></td>
        <td>Define a Descrição do complemento</td>
    </tr>
    <tr>
        <td><b>Preço Venda</b></td>
        <td>Define o valor do Complemento</td>
    </tr>
    <tr>
        <td><b>% Desconto</b></td>
        <td>Define uma porcentagem (%) que o complemento terá de desconto, aplicado em cima do Preço Venda dele.</td>
    </tr>
    <tr>
        <td><b>Qtde. Limite</b></td>
        <td>Define a Quantidade Limite que será possível adicionar o Complemento no pedido.</td>
    </tr>
    <tr>
        <td><b>Ativo</b></td>
        <td>Define com "Sim" ou "Não" se o complemento será exibido no aplicativo.</td>
    </tr>
    <tr>
        <td><b>Nome Imagem</b></td>
        <td>Informa o NOME DA IMAGEM que será vinculado ao produto (mesmo nome do arquivo que possui, exemplo: "X-Salada.png").</td>
    </tr>
    <tr>
        <td><b>Link da Imagem</b></td>
        <td>Neste campo é possível incluir o Link que a imagem é direcionada em seu dispositivo/computador.</td>
    </tr>
</table>

***💡 OBS: Se não localizar o LINK DA IMAGEM, pode apenas deixar o "NOME IMAGEM" que depois conseguirá incluir separadamente no produto pela "Importação - Carregar Imagem".***

## Importação - Carregar Imagens (5)
