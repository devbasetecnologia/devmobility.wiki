- [**Cadastrar Administradores**](#cadastrar-administradores)

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/xZnmJ7118N8) :tv:

- **Menu - "Cadastros > Administradores" e "Config. Permissão > Cadastrar Perfis".**
<img width="234" height="434" alt="image" src="https://github.com/user-attachments/assets/58c8e9c4-d6a5-42d7-8267-3104e3364cd9" />


## **Cadastrar Administradores**

<img width="1920" height="600" alt="image" src="https://github.com/user-attachments/assets/f1e6e020-dd1d-483e-9f42-9835843da5bc" />

1 - **Icone:** Local para incluir um icone para identificação do administrador que será apresentado tanto ao editar o administrador tanto ao logar no acesso dele será possível verificar icone na barra lateral. Dimensões recomendadas: 512x512px ou 1024x1024px.

2 - **Nome:** Nome de Identificação do Administrador.

3 - **Documento:** Local para incluir o CNPJ do administrador. OBS: Caso não possua, é possível incluir qualquer valor nesta campo, não tendo validação se possui o registro de CNPJ ou não.

4 - **Email:** Incluir o e-mail de acesso do administrador.

5 - **Perfil:** Neste campo é possível definir o perfil do administrador e as permissões que ele terá na plataforma. Para a configuração de PERFIL é possível acessar o menu "Config. Permissões > Cadastrar Perfil", no sistema por padrão já possui alguns perfis criados com acessos limitados, veja os tópicos sobre ["Cadastrar Perfil"] (https://github.com/devbasetecnologia/devmobility/wiki/Cadastrar-Perfil) e ["Tipos de Administradores"](https://github.com/devbasetecnologia/devmobility/wiki/Tipos-de-Administradores)  

- **ATENÇÃO:** Caso não definido NENHUM perfil, o administrador não conseguirá realizar o acesso na plataforma, este campo é OBRIGATÓRIO.

6 - **Status:** Caso marcado como "ATIVO" o administrador poderá acessar a plataforma normalmente. Caso deseja que o mesmo não possa mais acessar o painel, basta alterar o status para "INATIVO".

7 - **Filial:** Ao preencher o campo de FILIAL o administrador terá o acesso as informações LIMITADAS somente a Filial definida.

8 - **Região:** Somente é possível incluir este campo após preencher a Filial. E ao preencher o campo de REGIÃO administrador terá o acesso as informações LIMITADAS somente a FILIAL/REGIÃO definidas.

9 - **Estado:** Ao preencher o campo de ESTADO administrador terá o acesso as informações LIMITADAS somente ao Estado definido.

10 - **Cidade:** Somente é possível incluir este campo após preencher o ESTADO. E ao preencher o campo de CIDADE o administrador terá o acesso as informações LIMITADAS somente ao ESTADO/CIDADE definidas. 

- **OBS:** Caso tenha definido todos os filtros de FILIAL/REGIÃO/ESTADO/CIDADE o acesso do administrador será extremamente limitado, podendo visualizar somente informações corresponde a estes filtros no painel. Ou seja, se um prestador não estiver dentro desses filtros, não será apresentado ao administrador.

11 - **Empresa:** Ao criar o administrador é possível definir ele para uma EMPRESA especifica assim ele tendo acesso exclusivamente as informações dessa empresa. Por padrão o PRIMEIRO administrador da empresa é criado juntamente no menu 'Empresas > Cadastrar' ao definir o E-MAIL na criação da empresa. Porém caso desejar possuir mais de um administrador (com permissões diferentes ou iguais) você pode criar o administrador da empresa vinculando ela neste campo.

<img width="923" height="159" alt="image" src="https://github.com/user-attachments/assets/8245e916-2388-4d25-aa9e-cd505873afe1" />

- **CENTRO DE CUSTO:** Ao definir a empresa do administrador é possível vincular ele a um Centro de Custo da propria empresa, ao realizar este vinculo o administrador terá visualização somente as informações referente a este centro de custo. (solicitações, criação de corrida etc).

12 - **Administrador Empresa:** Campo marcado de forma automática ao incluir a empresa.

13 - **Administrador Prefeitura:** Caso queira que o administrador seja um administrador da Prefeitura com permissões pré-definidas no sistema (sem poder alterar), basta marcar está flag.
