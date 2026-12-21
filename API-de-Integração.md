- [**API de Integração**](#api-de-integração)
- [**Calcular Valores de Solicitação de Viagem**](#calcular-valores-de-solicitação-de-viagem)
- [**Calcular Valores de Solicitação de Entrega**](#calcular-valores-de-solicitação-de-entrega)
- [**Criação de Solicitação de Viagem**](#criação-de-solicitação-de-viagem)
- [**Criação de Solicitação de Entrega**](#criação-de-solicitação-de-entrega)
- [**Consultar Solicitação**](#consultar-solicitação)
- [**Cancelar Solicitação**](#cancelar-solicitação)
- [**Consultar Status da Solicitação**](#consultar-status-da-solicitação)
- [**Consultar Agrupamentos de Veículo**](#consultar-agrupamentos-de-veículo)
- [**Consultar Formas de Pagamento**](#consultar-formas-de-pagamento)
- [**Consultar Forma de Pagamento por ServicoItem**](#consultar-forma-de-pagamento-por-servicoitem)
- [**Consultar Forma de Pagamento por Serviço e Região**](#consultar-forma-de-pagamento-por-serviço-e-região)
- [**Consultar Cliente**](#Consultar-Cliente)
- [**Consultar Prestador**](#Consultar-Prestador)
- [**Consultar Empresa**](#Consultar-Empresa)
- [**Cadastrar Pré-Cliente**](#Cadastrar-Pré-Cliente)
- [**Excluir Vínculo do Cliente Com a Empresa**](#Excluir-Vínculo-do-Cliente-Com-a-Empresa)
- [**Status Localização**](#Status-Localização)
- [**Status Solicitação por Etapas**](#status-solicitação-por-etapas)
- [**Consultar Valor Final Solicitacão**](#Consultar-Valor-Final-Solicitacão)
- [**Consultar Configurações**](#Consultar-Configurações)
- [**Avaliar Motorista**](#Avaliar-Motorista)
- [**Datas da Solicitação de Entrega**](#Datas-da-Solicitação-de-Entrega)
- [**Status da Solicitação de Entrega**](#Status-da-Solicitação-de-Entrega)
- [**Histórico Status da Solicitação de Entrega**](#Histórico-Status-da-Solicitação-de-Entrega)
- [**Compartilhar Link**](#Compartilhar-link)
- [**Referência**](#referência)
- [**Códigos de Erros da API**](#códigos-de-erros-da-api)

# **API de Integração**

Este é o manual para que você possa integrar sua empresa à Plataforma Digital da DevBase.

Sugerimos que este documento seja lido com atenção, e usado como guia de referência para quaisquer dúvidas não somente no momento da implementação da integração de sua plataforma com a API da DevBase, mas para quaisquer mudanças nos sistemas.

O conteúdo deste Manual de Integração se destina a programadores e desenvolvedores de plataformas de mobilidade urbana e/ou entregas que desejam realizar a criação de solicitações por integração via API no sistemas da família DevMobility e DevEntregas.

Neste documento o desenvolvedor/analista terá acesso a todos os passos e processos referentes à integração via as funcionalidades da API.

Sugerimos também que, periodicamente e sempre que for iniciar um desenvolvimento relacionado à criação de solicitações, utilize este portal para acompanhamento de mudanças e versionamento dos produtos de nossa plataforma.

# Autenticação da WebApi

Todo consumo da webapi deve ser realizado acompanhando do envio das credenciais de autenticação. O sistema de autenticação utilizado é o Basic Authentication (Basic Auth), e deve ser feito em uma requisição segura HTTPS (TLS 1.2).

<IMG  src="https://i.stack.imgur.com/8B6Dh.png"/>

# Limite de requisições (Rate limiting)
Endpoints que contenham *SolicitacaID* como parâmetro estão sujeitos a um limite de requisições de 1 consumo a cada 15 segundos, por SolicitacaoID. Porém, não há restrição para o acionamento do mesmo endpoint com diferentes códigos de SolicitacaoID.

Se esse limite não for respeitado e for realizado consumo para um mesmo endpoint e SolicitacaoID em um intervalo menor que 15 segundos, será retornado o código 401 - Unauthorized ou código 500 - Internal Server Error.

# Obtenção de chaves de autenticação
Suas credencias de autenticação para o ambiente de produção devem ser solicitadas diretamente para o administrador da plataforma.

# Obtenção de parâmetros internos
- **"ServicoItemID"**: ID do Serviço por região (solicitar ao administrador da plataforma);
- **"TipoPagamentoID"**: ID da forma de pagamento (solicitar ao administrador da plataforma);
- **"CategoriaMercadoriaID"** (Somente para solicitação de entregas): ID da categoria de mercadoria (solicitar ao administrador da plataforma);


# **Calcular Valores de Solicitação de Viagem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CalcularValoresViagem](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CalcularValoresViagem)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CalcularValoresViagem HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID":"1",
    "EnderecoOrigem":"R. Tv. 1, 61 - Leblon, Catalão - GO, Brasil",
    "ListaDestinoCidade":[
    {
                "Latitude": "-18.164714",
                "Longitude": "-47.94141800000001"
    }]
}
```

## ParamCalculoValores

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Não	|	O código do serviço desejado (opcional, se não informado, serão listados todos os serviços disponíveis.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
EnderecoOrigem	|	Texto	|	300	|	Sim	|		
ListaDestinoCidade	|	List\<EnderecoDestino\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino, exceto quando o sistema estiver com a funcionalidade **PermiteInformarDestinoDepois** habilitada; neste caso, a lista pode ser enviada vazia.	
TipoPagamentoID	|	Inteiro	|		|	Não	|	ID do tipo de pagamento. Somente para tipos de pagamento de Viagem. Caso o tipo de pagamento não seja para viagem e não esteja vinculado no serviço por região, será retornado um erro.


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.									

## EnderecoDestino									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "RetornoCalculoValores": {
        "Latitude": "-18.1498",
        "Longitude": "-47.93871",
        "EnderecoOrigem": "Travessa Um, Residencial Leblon, Catalão - GO, 75703-490, Brasil",
        "ListaDestinoCidade": [
            {
                "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
                "Peso": null,
                "AlturaCM": null,
                "LarguraCM": null,
                "ComprimentoCM": null,
                "Latitude": "-18.16493",
                "Longitude": "-47.9415"
            }
        ],
        "ListaServicoValor": [
            {
                "ServicoItemID": 1,
                "ServicoNome": "X",
                "Valor": 7.99
            }
        ]
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "message": "Endereço de origem não econtrado. Por favor, informe um endereço de origem válido."
}
```

# **Calcular Valores de Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CalcularValoresEntrega](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CalcularValoresEntrega)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CalcularValoresEntrega HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID":"1",
    "ServicoItemID":"201",
    "EnderecoOrigem":"R. Tv. 1, 61 - Leblon, Catalão - GO, Brasil",
    "AgrupamentoVeiculoID":"2",
    "ListaDestinoCidade":[
    {
        "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
        "Peso":"1",
        "AlturaCM":"1",
        "LarguraCM":"1",
        "ComprimentoCM":"1"
    }]
}
```

## ParamCalculoValores

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente).
ServicoItemID	|	Inteiro	|		|	Não	|	O código do serviço desejado (opcional, se não informado, serão listados todos os serviços disponíveis).	
AgrupamentoVeiculoID	|	Inteiro	|		|	Sim	|	O código do agrupamento de veículos.	
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
EnderecoOrigem	|	Texto	|	300	|	Sim	|		
ListaDestinoCidade	|	List\<EnderecoDestino\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	
TipoPagamentoID	|	Inteiro	|		|	Não	|	ID do tipo de pagamento. Somente para tipos de pagamento de Entrega. Caso o tipo de pagamento não seja para entrega não esteja vinculado no serviço por região, será retornado um erro.	


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.									

## EnderecoDestino									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Peso	|	Decimal	|	15,3	|	Sim	|	Peso da mercadoria	
AlturaCM	|	Inteiro	|		|	Sim ²		|	Altura da mercadoria	
LarguraCM	|	Inteiro	|		|	Sim ²		|	Largura da mercadoria	
ComprimentoCM	|	Inteiro	|		|	Sim ²		|	Comprimento da mercadoria	

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

² Obrigatórios caso o serviço esteja parametrizado para exigir informação das medidas.




Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "RetornoCalculoValores": {
        "Latitude": "-18.1498",
        "Longitude": "-47.93871",
        "EnderecoOrigem": "Travessa Um, Residencial Leblon, Catalão - GO, 75703-490, Brasil",
        "ListaDestinoCidade": [
            {
                "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
                "Peso": 1.0,
                "AlturaCM": null,
                "LarguraCM": null,
                "ComprimentoCM": null,
                "Latitude": "-18.16483",
                "Longitude": "-47.94152"
            }
        ],
        "ListaServicoValor": [
            {
                "ServicoItemID": 201,
                "ServicoNome": "Entrega Agora",
                "Valor": 24.67
            }
        ]
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "message": "Veículos não compatíveis com a carga definida. Por favor verifique os volumes (tamanho/peso/quantidade) e tente novamente."
}
```


# **Criação de Solicitação de Viagem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CriarSolicitacaoViagem](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CriarSolicitacaoViagem)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CriarSolicitacaoViagem HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID": 3,
    "ServicoItemID": 5,
    "TipoPagamentoID": 4,
    "Valor": 12.54,
    "enderecoOrigem": {
        "Endereco": "Rua da Padroeira, 200 - Centro",
        "CEP": "13218230",
        "Cidade": "Jundiaí ",
        "EstadoSigla": "SP",
        "Observacao": "Próximo à padaria"
    },
    "lstDestino": [
        {
            "Endereco": "R. Euclídes da Cunha, 70 - Centro, Jundiaí - SP, 13201-833",
            "CEP": "13201-833",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "Observacao": "PA Unimed"
        },
        {
            "Endereco": "R. Onze de Junho, 169 - Centro",
            "CEP": "13201-038",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP"
        }
    ]
}
```

## Solicitacao

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Sim	|	O código do serviço desejado.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
enderecoOrigem	|	EnderecoSolicitacao	|		|	Sim	|		
lstDestino	|	List\<EnderecoSolicitacao\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino, exceto quando o sistema estiver com a funcionalidade **PermiteInformarDestinoDepois** habilitada; neste caso, a lista pode ser enviada vazia.	
DataHoraAgendamento	|	Datahora	|		|	Não	|	Data/hora para agendamento da solicitação. Opcional. Se não informado, a solicitação será executada imediatamente.	
Valor	|	Decimal	|	15,2	|	Não	|	Se o campo "Valor" não for informado, será calculado automaticamente pelo sistema com base nos parâmetros de preço do serviço.	
TipoPagamentoID	|	Inteiro	|		|	Sim	|	ID do tipo de pagamento.	
									
									
									
## EnderecoSolicitacao									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
CEP	|	Texto	|	9	|	Sim	|	CEP do endereço.
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Cidade	|	Texto	|	100	|	Sim	|	Cidade do endereço.
EstadoSigla	|	Texto	|	100	|	Sim	|	Sigla do estado (SP, RJ, MG, etc)
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Observacao	|	Texto	|	300	|	Não	|		

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

Ex. de retorno bem sucedido:

## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Solicitação criada com sucesso.",
        "resultado": {
            "SolicitacaoID": 2086,
            "DataHoraCriacao": "2020-05-22T18:33:24.1178131"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 131,
            "mensagemErro": "enderecoOrigem não pode ser nulo."
        }
    }
}
```

# **Criação de Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CriarSolicitacaoEntrega](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CriarSolicitacaoEntrega)
Método: POST

Ex. de consumo:

Header:
```
POST /api/External/CriarSolicitacaoEntrega HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID": 10,
    "ServicoItemID": 201,
    "TipoPagamentoID": 25,
    "Valor": 16.14,
    "enderecoOrigem": {
        "Endereco": "Rua do Rosário, 100 - Centro",
        "CEP": "13218230",
        "Cidade": "Jundiaí ",
        "EstadoSigla": "SP",
        "Observacao": "Portão cinza",
        "NomeContato": "João",
        "CelularContato": "11937732528",
        "EmailContato": "joao@teste.com.br"
    },
    "lstDestino": [
        {
            "Endereco": "Avenida Antônio Frederico Ozanan, 6000, Vila Rio Branco",
            "CEP": "13215900",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "Observacao": "Casa dos fundos",
            "NomeContato": "José",
            "CelularContato": "11937362598",
            "EmailContato": "jose@gmail.com",
            "lstMercadoria": [
                {
                    "CategoriaMercadoriaID": 1,
                    "Quantidade": 1,
                    "Peso": 1.35,
                    "Valor": 1200.35,
                    "Altura": 65,
                    "Largura": 112,
                    "Comprimento": 15,
                    "Descricao": "Televisão"
                }
            ]
        },
        {
            "Endereco": "Rua Coronel Boaventura Mendes Pereira, 45 - Vila Boaventura",
            "CEP": "13201-801",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "lstMercadoria": [
                {
                    "CategoriaMercadoriaID": 1,
                    "Quantidade": 1,
                    "Peso": 0.45,
                    "Valor": 750.99,
                    "Altura": 20,
                    "Largura": 10,
                    "Comprimento": 1,
                    "Descricao": "Celular"
                },
                {
                    "CategoriaMercadoriaID": 2,
                    "Quantidade": 2,
                    "Peso": 0.312,
                    "Valor": 35,
                    "Altura": 2,
                    "Largura": 2,
                    "Comprimento": 20,
                    "Descricao": "Cabos"
                }
            ]
        }
    ]
}
```
## Solicitacao

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Sim	|	O código do serviço desejado.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
enderecoOrigem	|	EnderecoSolicitacao	|		|	Sim	|		
lstDestino	|	List\<EnderecoSolicitacao\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	
DataHoraAgendamento	|	Datahora	|		|	Não	|	Data/hora para agendamento da solicitação. Opcional. Se não informado, a solicitação será executada imediatamente.	
Valor	|	Decimal	|	15,2	|	Não	|	Se o campo "Valor" não for informado, será calculado automaticamente pelo sistema com base nos parâmetros de preço do serviço.	
TipoPagamentoID	|	Inteiro	|		|	Sim		|	ID do tipo de pagamento.	
									
									
									
## EnderecoSolicitacao									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
CEP	|	Texto	|	9	|	Sim	|	CEP do endereço.
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Cidade	|	Texto	|	100	|	Sim	|	Cidade do endereço.
EstadoSigla	|	Texto	|	100	|	Sim	|	Sigla do estado (SP, RJ, MG, etc)
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Observacao	|	Texto	|	300	|	Não	|		
NomeContato	|	Texto	|	150	|	Não	|		
EmailContato	|	Texto	|	100	|	Não	|		
CelularContato	|	Texto	|	20	|	Não	|		
lstMercadoria	|	List\<Mercadoria\>	|		|	Sim *	|	Obrigatoriedade definida de acordo com a parametrização do Serviço. Se não obrigatório, será desconsiderado.	

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.
									
## Mercadoria									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
Descricao	|	Texto	|	150	|	Sim	|	Descrição da mercadoria.	
Altura	|	Inteiro	|		|	Sim ¹		|	Altura da mercadoria	
Largura	|	Inteiro	|		|	Sim ¹		|	Largura da mercadoria	
Comprimento	|	Inteiro	|		|	Sim ¹		|	Comprimento da mercadoria	
Quantidade	|	Inteiro	|		|	Sim	|	Quantidade de itens.	
Peso	|	Decimal	|	15,3	|	Sim	|	Peso da mercadoria	
Valor	|	Decimal	|	15,2	|	Sim	|	Valor da mercadoria.	
CategoriaMercadoriaID	|	Inteiro	|	|	Sim		|	ID da categoria de mercadoria.	

¹ Obrigatórios caso o serviço esteja parametrizado para exigir informação das medidas.

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Solicitação criada com sucesso.",
        "resultado": {
            "SolicitacaoID": 2087,
            "DataHoraCriacao": "2020-05-22T18:36:48.1178131"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 102,
            "mensagemErro": "lstMercadoria - ServicoItemID exige que sejam informadas as medidas (Altura, Largura e Comprimento) das mercadorias."
        }
    }
}
```

# **Consultar Solicitação**
URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Solicitacao?solicitacaoID={id}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Solicitacao)
Método: GET

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID	|	Inteiro	|		|	Sim 	|	


Ex. de consumo:

Header: 
```
GET /api/External/Solicitacao?solicitacaoID=4 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "Solicitacao": [
        {
            "crd_numero": 26083,
            "crd_nome_motorista": "Julio Camposilvan",
            "crd_placa_veiculo": "AAA1A11",
            "crd_inicio": "2024-11-13T18:47:35.88",
            "crd_final": "2024-11-13T18:47:38.28",
            "crd_valor_por_tempo": 0.30,
            "crd_valor_por_distancia": 1.10,
            "crd_tempo": 0.04,
            "crd_distancia": 1.08,
            "crd_valor": 10.50,
            "crd_status": 4,
            "ServicoID": 51,
            "ServicoNome": "Executivo",
            "ServicoItemID": 349
        }
    ]
}
```

**ServicoID** e **ServicoNome**: serviço da solicitação (ex.: Carro, Executivo, Moto).  
**ServicoItemID**: item do serviço usado na solicitação (o serviço na região). É o mesmo `ServicoItemID` informado na criação da solicitação e devolvido no cálculo de valores.

Solicitação ainda sem motorista ou cancelada antes do aceite também é retornada: nesse caso, `crd_nome_motorista`, `crd_placa_veiculo`, `crd_inicio`, `crd_final`, `crd_tempo` e `crd_distancia` vêm nulos. `crd_placa_veiculo` é a placa do veículo usado na solicitação.

A consulta só retorna solicitações do cadastro de integração: o cadastro de uma empresa vê as solicitações da empresa; o de um cliente, as do cliente.

Ex. de retorno com erro (solicitação inexistente ou de outra empresa ou cliente):
## Status: <font color="red">404</font> Not Found
```
{
    "message": "Solicitação não encontrada"
}
```

# **Cancelar Solicitação**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CancelarSolicitacao?solicitacaoID={id}&tipo={string}&cancEngano={boolean}&cliNaoEncontrado={boolean}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CancelarSolicitacao)
Método: POST

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID	|	Inteiro	|		|	Sim 	|	
tipo	|	String	|	1	|	Sim 	|	Indica se o cancelamento foi por iniciativa do Cliente ("C") ou do prestador ("P"). Valores aceitos: "C" ou "P".
cancEngano	|	Boolean	|		|	Não	|	Indica se o cancelamento foi feito devido ao aceite da solicitação por engano. Considerado apenas em cancelamentos por iniciativa do prestador. Default: false.
cliNaoEncontrado	|	Boolean	|		|	Não	|	Indica se o cancelamento foi feito devido ao cliente não ter sido encontrado no endereço informado. Considerado apenas em cancelamentos por iniciativa do prestador.Default: false.


Ex. de consumo:

Header: 
```
POST /api/External/CancelarSolicitacao?solicitacaoID=4&tipo=P&cancEngano=false&cliNaoEncontrado=true HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "message": "OK"
}
```

Ex. de outros retornos:
## Status: <font color="red">404</font> Not Found
```
{
    "message": "Solicitação não encontrada"
}
```

# **Consultar Status da Solicitação**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/SolicitacaoStatus?solicitacaoID={id}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/SolicitacaoStatus={id})
Método: GET

Ex. de consumo:

Header: 
```
GET /api/External/SolicitacaoStatus?solicitacaoID=67563 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "SolicitacaoStatus": {
        "SolicitacaoID": 10,
        "TipoSolicitacaoID": 4,
        "TipoSolicitacaoDesc": "Entrega",
        "StatusSolicitacaoID": 4,
        "StatusSolicitacaoDesc": "Solicitação Finalizada"
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Message": "The request is invalid.",
    "MessageDetail": "The parameters dictionary contains a null entry for parameter 'solicitacaoID' of non-nullable type 'System.Int64' for method 'System.Net.Http.HttpResponseMessage GetSolicitacaoStatus(Int64)' in 'WebApi.Controllers.ExternalController'. An optional parameter must be a reference type, a nullable type, or be declared as an optional parameter."
}
```

# **Consultar Agrupamentos de Veículo**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/AgrupamentoVeiculo](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/AgrupamentoVeiculo)
Método: GET

Ex. de consumo:

Header: 
```
GET /api/External/AgrupamentoVeiculo HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "AgrupamentoVeiculo": [
        {
            "AgrupamentoVeiculoID": 1,
            "AgrupamentoVeiculoDesc": "Moto",
            "ImagemAgrupamento": "https://sacluber.blob.core.windows.net/imagens/moto-de-entrega-preto.png",
            "Ativo": true,
            "Mensagem": "Entrega Expressa (mesmo dia). Pequenos volumes de até 40 x 30 x 30 cm e 20 kg.",
            "InformaMedidas": false,
            "InformaPeso": false,
            "FatorCubagem": 300,
            "InformaProdutos": false,
            "ProdutoUnico": false
        },
        {
            "AgrupamentoVeiculoID": 2,
            "AgrupamentoVeiculoDesc": "Cargas",
            "ImagemAgrupamento": "https://sacluber.blob.core.windows.net/imagens/truck-preto.png",
            "Ativo": true,
            "Mensagem": "Entregas de cargas e pacotes de maior volume/dimensão. Serviços de entrega no mesmo dia, ou dia seguinte (consultar disponibilidade na cidade de origem).",
            "InformaMedidas": true,
            "InformaPeso": true,
            "FatorCubagem": 300,
            "InformaProdutos": true,
            "ProdutoUnico": false
        }
    ]
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Formas de Pagamento**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/FormaPagamento?clienteID={id}&servicoItemID={id}&valor={decimal}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/FormaPagamento)
Método: GET

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
clienteID	|	Inteiro	|		|	Sim 	|	
servicoItemID	|	Inteiro	|		|	Não 	|	Se informado, lista as formas de pagamento disponíveis para o serviço específico. Se não informado, lista todas as formas de pagamento de todos os serviços.
valor	|	Decimal	|	15,2	|	Não	|	Se informado, só lista a forma de pagamento Saldo em Carteira comportar o valor (i.e., se o valor do saldo for igual ou superior o valor informado).	

Ex. de consumo:

Header: 
```
GET /api/External/FormaPagamento?clienteID=314&servicoItemID=213&valor=10.23 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "FormaPagamento": [
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 4,
            "TipoPagamentoDesc": "Maquina de Cartão",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 5,
            "TipoPagamentoDesc": "Dinheiro",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 25,
            "TipoPagamentoDesc": "Boleto",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 26,
            "TipoPagamentoDesc": "Transferência",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 27,
            "TipoPagamentoDesc": "Maquina de Cartão (pagamento na coleta)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 29,
            "TipoPagamentoDesc": "Faturado (sem retorno)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 30,
            "TipoPagamentoDesc": "Faturado (com retorno)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        }
    ]
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Forma de Pagamento por ServicoItem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/PagamentoPorServicoItem?tipoPagamentoID={id}&servicoItemID={id}&valor={decimal}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/PagamentoPorServicoItem)
Método: GET

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
tipoPagamentoID	|	Inteiro	|		|	Sim 	|	
servicoItemID	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para o servicoItem informado. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada para pelo menos um serviço.
valor	        |	Decimal	|	15,2	|	Não	|	Se informado, só lista a forma de pagamento Saldo em Carteira comportar o valor (i.e., se o valor do saldo for igual ou superior o valor informado).	

Ex. de consumo:

Header: 
```
GET /api/External/PagamentoPorServicoItem?tipoPagamentoID=4&servicoItemID=213&valor=10.23 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "TipoPagamento": {
        "RecargaAtiva": true,
        "TipoPagamentoID": 4,
        "TipoPagamentoDesc": "Maquina de Cartão",
        "Ativo": true,
        "DependePrestador": true,
        "TaxaFixa": 0.00,
        "TaxaPorcentagem": null,
        "PossePagamento": null,
        "Viagem": true,
        "Entrega": true,
        "ReceberColetaOuEntrega": "E",
        "CalcularRetorno": false
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Forma de Pagamento por Serviço e Região**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/PagamentoPorServicoERegiao?tipoPagamentoID={id}&servicoID={id}&regiaoID={id}&clienteID={id}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/PagamentoPorServicoERegiao)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
tipoPagamentoID	|	Inteiro	|		|	Sim 	|	
servicoID   	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para o serviço informado. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada para pelo menos um serviço.
regiaoID    	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para a região informada. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada em pelo menos uma região.
clienteID    	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver disponível para o cliente informado. Caso contrário, lista os detalhes se a forma de pagamento estiver disponível para pelo menos um cliente.

Ex. de consumo:

Header: 
```
GET /api/External/PagamentoPorServicoERegiao?tipoPagamentoID=4&servicoID=1&regiaoID=1&clienteID=314 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "TipoPagamento": {
        "RecargaAtiva": true,
        "TipoPagamentoID": 4,
        "TipoPagamentoDesc": "Maquina de Cartão",
        "Ativo": true,
        "DependePrestador": true,
        "TaxaFixa": 0.00,
        "TaxaPorcentagem": null,
        "PossePagamento": null,
        "Viagem": true,
        "Entrega": true,
        "ReceberColetaOuEntrega": "E",
        "CalcularRetorno": false
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```
	
# **Consultar Cliente**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Cliente?documento={documento}&telefone={telefone}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Cliente)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
documento	|	String  |		|	Não 	|	
telefone        |	String	|		|	Não 	|	

Ex. de consumo:

Header: 
```
GET /api/External/Cliente?telefone=19997298312 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> OK
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Cliente",
        "resultado": {
            "ClienteID": 311,
            "ClienteNome": "Cliente Teste 311",
            "Documento": "36677705889",
            "DataCadastro": "2022-01-03T22:56:14.3",
            "Email": "syldyska2002@hotmail.com",
            "Status": "Ativo",
            "Plataforma": "Android",
            "Genero": "Masculino",
            "Versao": "b193-v5.1.2",
            "Saldo": 0.00,
            "QuantidadeCorridas": 15
        }
    }
}
```

**QuantidadeCorridas**: quantidade total de solicitações do cliente, em qualquer status (finalizadas, canceladas, em andamento etc.) e de qualquer empresa.

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 127,
            "mensagemErro": "Não foi encontrado cliente cadastrado com os dados informados."
        }
    }
}
```

Erros possíveis:

Código	|	Mensagem	|	Quando
|-----------|:-----------|:-----------|
127	|	Não foi encontrado cliente cadastrado com os dados informados.	|	Nenhum cliente com o documento ou o telefone informado.
122	|	ClienteID informado não está vinculado à empresa.	|	O cadastro de integração é de uma empresa e o cliente não está vinculado a ela.
—	|	O número do celular deve ser composto por 11 dígitos, sendo: (ddd: 2 dígitos)+(número: 9 dígitos).	|	Telefone com menos de 10 ou mais de 11 dígitos. Nesse caso o `resultado` vem nulo e a mensagem fica em `descricao`.

# **Consultar Prestador**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Prestador?documento={documento}&telefone={telefone}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Prestador)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
documento	|	String  |		|	Não 	|	
telefone        |	String	|		|	Não 	|	

Ex. de consumo:

Header: 
```
GET /api/External/Prestador?documento=49492128004 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Prestador",
        "resultado": {
            "PrestadorID": 311,
            "PrestadorNome": "Prestador Teste 311",
            "Documento": "36677705889",
            "DataCadastro": "2022-01-03T22:56:14.3",
            "Email": "syldyska2002@hotmail.com",
            "Status": "Ativo",
            "Plataforma": "Android",
            "Genero": "Masculino",
            "Versao": "b193-v5.1.2",
            "Saldo": 0.00
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 121,
            "mensagemErro": "PrestadorID informado não foi encontrado no cadastro."
        }
    }
}
```

# **Consultar Empresa**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Empresas?empresaID={empresaID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Empresas)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
empresaID       |	Integer |		|	Não 	|

Ex. de consumo:

Header: 
```
GET /api/External/Empresas?empresaID=60 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> Ok
```
{
    "Empresas": [
        {
            "EmpresaID": 60,
            "EmpresaNome": "Empresa Várzea",
            "CNPJ": "12.312.312/3123-12",
            "FilialID": 1,
            "FilialNome": "Matriz",
            "RegiaoID": 1,
            "RegiaoNome": "Central",
            "EstadoDesc": "SÃO PAULO",
            "CidadeDesc": "VÁRZEA PAULISTA",
            "LimiteQtdeCorridas": 1000,
            "LimiteValor": 1000.00,
            "Ativo": "Sim",
            "DTHCadastro": "2021-03-03T16:42:47.913",
            "TipoCliente": "Não Faturado",
            "IDClientePadrao": 422,
            "NomeClientePadrao": "Anderson 422",
            "UtilizaMobilidade": "Sim",
            "UtilizaEntrega": "Sim",
            "LimitarPedidoCidade": "Não",
            "UtilizaApp": "Sim",
            "ListaServicoComum": "Sim",
            "EnderecoID": 942,
            "EstadoID": 26,
            "EnderecoEstadoDesc": null,
            "CidadeID": 9921,
            "EnderecoCidadeDesc": null,
            "Logradouro": "Rua Tabajara",
            "Numero": "123",
            "Complemento": null,
            "CEP": "13221361",
            "Bairro": "Jardim America II",
            "Latitude": "-23.1997142",
            "Longitude": "-46.8286573"
        }
    ]
}
```
	
# **Cadastrar Pré-Cliente**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CadastrarPreCliente?clienteNome={clienteNome}&celular={celular}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CadastrarPreCliente)
Método: POST
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
clienteNome     |	String  |		|	Sim 	|	
celular         |	String	|		|	Sim 	|	

Ex. de consumo:

Header: 
```
POST /api/External/CadastrarPreCliente?clienteNome=Cliente Teste&celular=19997298312 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "gravado com sucesso!",
        "resultado": {
            "ClienteID": 311,
            "ClienteNome": "Cliente Teste"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Ocorreu um problema para gravar.",
        "resultado": null
    }
}
```
	
# **Excluir Vínculo do Cliente Com a Empresa**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/RemoverVinculoEmpresa?clienteID={clienteID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/RemoverVinculoEmpresa)
Método: POST
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
clienteID       |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
POST /api/External/RemoverVinculoEmpresa?clienteID=392 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Vinculo removido com sucesso!",
        "resultado": null
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 122,
            "mensagemErro": "ClienteID informado não está vinculado à empresa."
        }
    }
}
```
			
# **Status Localização**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/StatusLocalizacao?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/StatusLocalizacao)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/StatusLocalizacao?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Última Localização",
        "resultado": {
            "Latitude": "-22.9948747",
            "Longitude": "-47.505513"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
     "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 161,
            "mensagemErro": "SolicitacaoID informado não pertence à empresa."
        }
    }
}
```

# **Status Solicitação por Etapas**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/EtapaSolicitacao?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/EtapaSolicitacao)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Endpoint para consulta aos dados da solicitação em andamento. 

model de retorno:

    public class EtapaSolicitacao
    {
        int Etapa;
        string StatusSolicitacao;
        string NomePrestador;
        string Veiculo;
        string Cor;
        string Placa;
        string PrevisaoChegadaOrigem;
        DateTime DataHoraChegouOrigem;
        string PrevisaoChegadaDestino;
        bool ViagemFinalizada;
        bool ViagemFinalizada;
        decimal? DistanciaTotal;
    }

Ex. de consumo:

Header: 
```
GET /api/External/EtapaSolicitacao?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> OK
```
{
    "EtapaSolicitacao": {
        "Etapa": 2,
        "StatusSolicitacao": "Seu motorista já está a caminho.",
        "NomePrestador": "Ester Cilene Da Silva Fagundes",
        "Veiculo": "VW - Gol",
        "Cor": "Cinza",
        "Placa": "ITU0E68",
        "PrevisaoChegadaOrigem": "2 minutos",
        "DataHoraChegouOrigem": null,
        "PrevisaoChegadaDestino": "",
        "ViagemFinalizada": false,
        "DistanciaTotal": null
    }
}
```

Outros exemplos dos possíveis retornos deste método:

1 - localizando motorista:

Etapa - 1  
StatusSolicitacao - "Localizando motorista."  
NomePrestador - null  
Veiculo - null  
Cor - null  
Placa - null  
PrevisaoChegadaOrigem - null  
DataHoraChegouOrigem - null  
PrevisaoChegadaDestino - null  
ViagemFinalizada - false  
DistanciaTotal - null  
--

2 - aceitou:

Etapa - 2  
StatusSolicitacao - "Seu motorista já está a caminho."  
NomePrestador - "João"  
Veiculo - "Celta"  
Cor - "Vermelho"  
Placa - "DNU5060"  
PrevisaoChegadaOrigem - "5 minutos"  
DataHoraChegouOrigem - null  
PrevisaoChegadaDestino - null  
ViagemFinalizada - false  
DistanciaTotal - null  
--

3 - chegou origem:

Etapa - 3  
StatusSolicitacao - "O motorista chegou ao local de embarque."  
NomePrestador - "João"  
Veiculo - "Celta"  
Cor - "Vermelho"  
Placa - "DNU5060"  
PrevisaoChegadaOrigem - null  
DataHoraChegouOrigem - 15/09/2021 12:05:00  
PrevisaoChegadaDestino - null  
ViagemFinalizada - false  
DistanciaTotal - null  
--

4 - Iniciou Viagem:

Etapa - 4  
StatusSolicitacao - "Em viagem."  
NomePrestador - "João"  
Veiculo - "Celta"  
Cor - "Vermelho"  
Placa - "DNU5060"  
PrevisaoChegadaOrigem - null  
DataHoraChegouOrigem - null  
PrevisaoChegadaDestino - 15/09/2021 12:05:00  
ViagemFinalizada - false  
DistanciaTotal - null  
--

5 - Finalizou:

Etapa - 5  
StatusSolicitacao - "Viagem finalizada"  
NomePrestador - "João"  
Veiculo - "Celta"  
Cor - "Vermelho"  
Placa - "DNU5060"  
PrevisaoChegadaOrigem - null  
DataHoraChegouOrigem - null  
PrevisaoChegadaDestino - null  
ViagemFinalizada - true  
DistanciaTotal: 5.53  
--

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "errors": {
        "solicitacaoID": [
            "The value 'x' is not valid."
        ]
    },
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-6aa60e18f3760fa8aeb3d3e77bd52b4f-e5aae9442b7d5472-00"
}
```
	
# **Consultar Valor Final Solicitacão**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/ValorSolicitacao?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/ValorSolicitacao)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/ValorSolicitacao?solicitacaoID=4103 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Valor",
        "resultado": {
            "Valor": 8.03,
            "TipoPagamento" : "Dinheiro"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 161,
            "mensagemErro": "SolicitacaoID informado não pertence à empresa."
        }
    }
}
```

# **Consultar Configurações**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Configuracoes](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Configuracoes)
Método: GET

Ex. de consumo:

Header: 
```
GET /api/External/Configuracoes HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> OK
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Configuracoes",
        "resultado": {
            "PermiteInformarDestinoDepois": true
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 200,
            "mensagemErro": "Ocorreu um erro no processamento da requisição. ID do log: 12834"
        }
    }
}
```


# **Avaliar Motorista**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/Avaliacao?solicitacaoID={solicitacaoID}&nota={nota}&comentario={comentario}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/Avaliacao)
Método: POST
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		
nota            |	Integer |		|	Sim 	|
comentario      |	String  |		|	Não 	| Caso a nota seja menor que 5 este campo se torna obrigatório.

Ex. de consumo:

Header: 
```
POST /api/External/Avaliacao?solicitacaoID=4102&nota=4&comentario=teste HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Avaliação Gravado com sucesso!",
        "resultado": null
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 170,
            "mensagemErro": "Avaliação não pertence ao cliente e prestador da SolicitacaoID informada."
        }
    }
}
```

# **Datas da Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/DatasSolicitacaoEntrega?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/DatasSolicitacaoEntrega)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/DatasSolicitacaoEntrega?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> Ok
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Datas",
        "resultado": {
            "DataHoraCriacao": "2024-11-13T16:20:53.693",
            "DataHoraInicio": "2024-11-13T16:21:17.087",
            "DataHoraColeta": "2024-11-13T16:22:31.127",
            "DataHoraFim": "2024-11-13T16:22:53.433"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 160,
            "mensagemErro": "SolicitacaoID informado não foi encontrado na base de dados."
        }
    }
}
```


## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 161,
            "mensagemErro": "SolicitacaoID informado não pertence à empresa."
        }
    }
}
```

# **Status da Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/StatusSolicitacaoEntrega?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/StatusSolicitacaoEntrega)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/StatusSolicitacaoEntrega?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> Ok
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Status",
        "resultado": {
            "Status": [
                {
                    "Status": "Entregue com sucesso",
                    "Mercadoria": ""
                }
            ]
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 160,
            "mensagemErro": "SolicitacaoID informado não foi encontrado na base de dados."
        }
    }
}
```

# **Histórico Status da Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/HistoricoStatusEntrega?solicitacaoID={solicitacaoID}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/HistoricoStatusEntrega)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/HistoricoStatusEntrega?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> Ok
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Hitorico Status",
        "resultado": {
            "HitoricoStatus": [
                {
                    "Mercadoria": "",
                    "Status": "Pedido Criado",
                    "DataHora": "2024-11-13T16:20:53.723"
                },
                {
                    "Mercadoria": "",
                    "Status": "Aguardando Coleta",
                    "DataHora": "2024-11-13T16:21:16.6"
                },
                {
                    "Mercadoria": "",
                    "Status": "Em rota de coleta",
                    "DataHora": "2024-11-13T16:21:17.087"
                },
                {
                    "Mercadoria": "",
                    "Status": "Aguardando entrega",
                    "DataHora": "2024-11-13T16:22:31.113"
                },
                {
                    "Mercadoria": "",
                    "Status": "Em rota de entrega",
                    "DataHora": "2024-11-13T16:22:31.67"
                },
                {
                    "Mercadoria": "",
                    "Status": "Chegada na entrega",
                    "DataHora": "2024-11-13T16:22:53.98"
                }
            ]
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 160,
            "mensagemErro": "SolicitacaoID informado não foi encontrado na base de dados."
        }
    }
}
```

# **Compartilhar Link**

URL: [https://webapiexterna.azurewebsites.net/{NOMEAPP}/api/external/LinkCompartilhamento?solicitacaoID={solicitacaoID}](https://webapiexterna.azurewebsites.net/{NOMEAPP}/api/external/LinkCompartilhamento)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID   |	Integer |		|	Sim 	|		

Ex. de consumo:

Header: 
```
GET /api/External/LinkCompartilhamento?solicitacaoID=4102 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:
## Status: <font color="green">200</font> Ok
```
{
    "Resultado": {
        
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "",
        "resultado": {
            "codigo": ,
            "mensagemErro": ""
        }
    }
}
```


# Referência

## StatusSolicitacaoID (Viagem)

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição**</font>
|-----------|:-----------|
|<font color="#25396C">**1**</font>   |Pedido criado
|<font color="#25396C">**2**</font>   |Aguardando Motorista
|<font color="#25396C">**3**</font>   |Em Viagem
|<font color="#25396C">**4**</font>   |Viagem Finalizada
|<font color="#25396C">**5**</font>   |Cancelado pelo Motorista
|<font color="#25396C">**6**</font>   |Cancelado pelo Cliente
|<font color="#25396C">**7**</font>   |Excedeu Tentativas
|<font color="#25396C">**8**</font>   |Excedeu Raio de atendimento
|<font color="#25396C">**9**</font>   |Cancelado pelo Administrador
|<font color="#25396C">**10**</font>  |Cancelado pelo Sistema

## StatusSolicitacaoID (Entregas)

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição**</font>
|-----------|:-----------|
|<font color="#25396C">**1**</font>   |Pedido Criado
|<font color="#25396C">**2**</font>   |Aguardando Coleta
|<font color="#25396C">**3**</font>   |Em Andamento
|<font color="#25396C">**4**</font>   |Solicitação Finalizada
|<font color="#25396C">**5**</font>   |Cancelado pelo Motorista
|<font color="#25396C">**6**</font>   |Cancelado pelo Cliente
|<font color="#25396C">**7**</font>   |Buscando Motorista
|<font color="#25396C">**8**</font>   |Procurando Motorista
|<font color="#25396C">**9**</font>   |Cancelado pelo Administrador
|<font color="#25396C">**10**</font>  |Cancelado pelo Sistema
|<font color="#25396C">**11**</font>  |Aguardando Confirmação
|<font color="#25396C">**12**</font>  |Aguardando Pagamento
|<font color="#25396C">**13**</font>  |Coleta Não Realizada
|<font color="#25396C">**14**</font>  |Entrega Não Realizada
|<font color="#25396C">**15**</font>  |Excluída


# Códigos de Erros da API

Códigos retornados em caso de erro, identificando o motivo do erro e suas respectivas mensagens.

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição do erro**</font>
|-----------|:-----------|
|<font color="#25396C">**100**</font> |ServicoItemID não pode ser nulo.
|<font color="#25396C">**101**</font> |ServicoItemID informado não foi encontrado no cadastro.
|<font color="#25396C">**102**</font> |enderecoOrigem não pode ser nulo.
|<font color="#25396C">**103**</font> |Não foi possivel recuperar as informações detalhadas com base no endereço de origem informado.
|<font color="#25396C">**104**</font> |Não foi possivel definir a latitude/longitude com base no endereço de origem informado.
|<font color="#25396C">**105**</font> |lstDestino não pode ser nulo.
|<font color="#25396C">**106**</font> |lstDestino deve possuir ao menos um endereço.
|<font color="#25396C">**107**</font> |Não foi possivel recuperar as informações detalhadas com base no endereço de destino informado.
|<font color="#25396C">**108**</font> |Não foi possivel definir a latitude/longitude com base no endereço de destino informado.
|<font color="#25396C">**110**</font> |TipoPagamentoID informado não foi encontrado no cadastro.
|<font color="#25396C">**111**</font> |TipoPagamentoID informado não pode ser 0 (zero) ou nulo.
|<font color="#25396C">**112**</font> |TipoPagamentoID informado não aceito pelo serviço.
|<font color="#25396C">**113**</font> |TipoPagamentoID informado não aceito por solicitação do tipo viagem.
|<font color="#25396C">**114**</font> |TipoPagamentoID informado não aceito em solicitações feitas via integração.
|<font color="#25396C">**115**</font> |TipoPagamentoID informado não aceito por solicitação do tipo entrega.
|<font color="#25396C">**120**</font> |ClienteID não pode ser nulo.
|<font color="#25396C">**121**</font> |ID informado não foi encontrado no cadastro.
|<font color="#25396C">**122**</font> |ID informado não está vinculado à empresa.
|<font color="#25396C">**123**</font> |ClienteID informado é diferente do cadastro de integração.
|<font color="#25396C">**124**</font> |ServicoItemID informado é do tipo conveniado, e não está vinculado ao cliente / empresa.
|<font color="#25396C">**125**</font> |ServicoItemID informado deve ser do tipo viagem.
|<font color="#25396C">**126**</font> |ServicoItemID informado deve ser do tipo entrega.
|<font color="#25396C">**127**</font> |Não foi encontrado cadastro com os dados informados.
|<font color="#25396C">**130**</font> |lstMercadoria - ServicoItemID exige pelo menos uma mercadoria informada em cada endereço de destino.
|<font color="#25396C">**131**</font> |lstMercadoria - ServicoItemID exige que sejam informadas as medidas (Altura, Largura e Comprimento) das mercadorias.
|<font color="#25396C">**132**</font> |lstMercadoria - ServicoItemID exige que a Quantidade seja informada (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**133**</font> |lstMercadoria - ServicoItemID exige que o Valor seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**134**</font> |lstMercadoria - ServicoItemID exige que CategoriaMercadoriaID seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**135**</font> |lstMercadoria - CategoriaMercadoriaID informado não foi encontrado no cadastro.
|<font color="#25396C">**136**</font> |lstMercadoria - Descricao deve ser informado e possuir 3 (três) ou mais caracteres.
|<font color="#25396C">**137**</font> |lstMercadoria - ServicoItemID exige que o Peso seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**140**</font> |Servico não disponível. Verifique se os parâmetros e as configurações atendem aos requisitos da solicitação.
|<font color="#25396C">**150**</font> |Este usuário não possui uma empresa definida.
|<font color="#25396C">**160**</font> |SolicitacaoID informado não foi encontrado na base de dados.
|<font color="#25396C">**161**</font> |SolicitacaoID informado não pertence à empresa.
|<font color="#25396C">**162**</font> |Não encontrado nenhum dado com esta SolicitacaoID.
|<font color="#25396C">**163**</font> |SolicitacaoID informado não pode ser 0 (zero) ou nulo.
|<font color="#25396C">**170**</font> |Avaliação não pertence ao cliente e prestador da SolicitacaoID informada.
|<font color="#25396C">**171**</font> |ServicoItemID informado não pode permitir o prestador sugerir valor.
|<font color="#25396C">**199**</font> |Model ausente ou inválido. Verifique o layout do json de request, e se o Content-Length informado no header está correto.
|<font color="#25396C">**200**</font> |Ocorreu um erro no processamento da requisição. ID do log: 
