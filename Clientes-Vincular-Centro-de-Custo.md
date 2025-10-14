- [**Vincular Centros de Custo ao Cliente**](#vincular-centros-de-custo-ao-cliente)
- [**Funcionamento**](#funcionamento)

# **Vincular Centros de Custo ao Cliente**

O sistema permite Vincular um Centro de Custo ao Cliente. Para realizar o Vínculo, clique no menu "Clientes > Vincular Centros de Custos".

<img width="241" height="282" alt="image" src="https://github.com/user-attachments/assets/1a67fa21-9271-49d1-ad7a-f49b2f6264cc" />



Para fazer esse procedimento, é necessário possuir alguns parametros já definidos/configurados no sistema.

- 1º -> É necessário ter uma Empresa cadastrada no menu "Empresas > Cadastrar" ([Empresas Cadastrar](https://github.com/devbasetecnologia/devmobility/wiki/Empresas-Cadastrar))

- 2º -> Possuir o cliente vinculado na Empresa no menu "Empresas > Vincular Clientes" ([Empresas Vincular Clientes](https://github.com/devbasetecnologia/devmobility/wiki/Empresas-Vincular-Clientes))

- 3º -> Possuir um Centro de Custo vinculado nesta Empresa no menu "Empresas > Centros de Custo" ([Empresas Centros de Custo](https://github.com/devbasetecnologia/devmobility/wiki/Empresas-Centros-de-Custo)).


<img width="1481" height="300" alt="image" src="https://github.com/user-attachments/assets/2ae54af3-3c5e-47df-9c22-f83e82709539" />


1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Empresa**: Todas as empresas listadas na plataforma no menu "Empresas > Cadastrar" serão apresentadas neste campo.

4- **Cliente**: Campo para definir qual o Cliente que será feito o vinculo. Ao selecionar a Empresa será liberado o campo para ser selecionado. Caso nenhum cliente esteja vinculado na empresa selecionada será necessário acessar o menu 'Empresas > Vincular Clientes' e realizar o vinculo.

5- **Centro de Custo**: Campo para definir qual o Centro de Custo que será vinculado no cliente. Após selecionar o Cliente será liberado o campo para selecionar. Caso nenhum Centro de Custo esteja vinculado na empresa na empresa selecionada será necessário acessar o menu 'Empresas > Centros de Custos' e realizar o vinculo.


# **Funcionamento**

Após vincular o Cliente no Centro de Custo da Empresa o administrador ao realizar a criação de corrida (menu "Solicitações > Novo Pedido") com o cliente em questão, caso desejar incluir um centro de custo na corrida, somente poderá selecionar o centro de custo vinculado neste cliente.

Abaixo segue configuração de exemplo:

Menu "Empresas > Centros de Custo" possui 3 centros de custo criados para a empresa.
<img width="1481" height="200" alt="image" src="https://github.com/user-attachments/assets/14cec179-a9a5-4180-8ba2-d5b97f1f2a81" />    


Menu "Clientes > Vincular Centro de Custo" foi realizado o vinculo de 2 desses centros de custo no cliente.
<img width="1478" height="200" alt="image" src="https://github.com/user-attachments/assets/e1957804-7667-4ddf-8121-328f83b65a5f" />    

Ao realizar a criação de uma corrida no menu 'Solicitações > Novo Pedido' selecionar a EMPRESA e indicar o Cliente em questão as opções de Centro de Custo será limitadas apenas aos 2 centros de custo vinculados no cliente.

<img width="752" height="272" alt="image" src="https://github.com/user-attachments/assets/23748a0e-5f66-4149-bdbf-c27998d51b45" />    

<img width="749" height="276" alt="image" src="https://github.com/user-attachments/assets/a52b226c-76c6-4f5b-a5b0-c232f7aac43b" />


