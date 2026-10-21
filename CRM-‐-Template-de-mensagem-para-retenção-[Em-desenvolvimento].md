# Template de Mensagem para Retenção

Nesse menu é possível cadastrar as mensagens que serão utilizadas na Retenção Automatizada de Clientes.

Essas mensagens podem ser enviadas por Push, SMS ou e-mail e são utilizadas para comunicar ao cliente sobre a promoção disponibilizada pela automação.

Abaixo você terá um passo a passo para realizar o cadastro.

---

# 1. Acessar o menu Template Mensagens

Para cadastrar uma mensagem, acesse o menu:

**Configurações → Template Mensagens**

Nessa tela será possível cadastrar e consultar as mensagens que poderão ser utilizadas na Retenção Automatizada.

<img alt="image" src="https://github.com/user-attachments/assets/961272ca-1b0f-4b72-8ab2-e9d8636e4253" />


---

# 2. Cadastrar uma mensagem

Ao acessar o menu, preencha os campos necessários para criar o template.

## 1- Mensagem ID

É o identificador interno da mensagem.

Esse campo é preenchido automaticamente pelo sistema.

## 2- Descrição

É o nome utilizado para identificar a mensagem no sistema.

Recomenda-se utilizar uma descrição que facilite a identificação da finalidade da mensagem.

Exemplos:
- Cadastro sem corrida
- Avaliação ruim de viagem
- Simulação sem solicitação

## 3- Assunto

Campo utilizado para informar o assunto da mensagem.

Por exemplo:

> Sua primeira viagem está esperando!

Preencha esse campo de acordo com a finalidade da comunicação.

## 4- Tipo Mensagem

Define o canal pelo qual a mensagem será enviada.

As opções disponíveis são:

- **E-mail:** mensagem enviada por e-mail.
- **Push:** notificação enviada ao aplicativo do cliente.
- **SMS:** mensagem de texto enviada ao cliente.

Selecione o tipo correspondente ao canal que será utilizado na retenção.

## 5- Conteúdo da mensagem

Nessa área é definido o texto que será enviado ao cliente.

O sistema disponibiliza duas abas:

- **HTML:** permite editar o conteúdo pelo editor visual.
- **Código:** permite visualizar ou editar diretamente o código da mensagem.

No conteúdo, você poderá inserir um texto personalizado e utilizar os códigos disponíveis para preencher automaticamente informações, como o cupom de desconto gerado para o cliente.

---

# 3. Utilizar os códigos da mensagem

Os códigos permitem que o sistema preencha automaticamente determinadas informações no momento do processamento da mensagem.

Por exemplo, ao utilizar `@Cupom`, o sistema substituirá esse código pelo cupom da promoção gerada para o cliente.

## 3.1. Códigos de cupom e desconto

| Código | Informação apresentada |
|---|---|
| `@Cupom` | Cupom da promoção gerada para o cliente. |
| `@CupomDelivery` | Cupom da promoção gerada para o cliente. |
| `@ValorDesconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@PercentualDesconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@Desconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@ValidadeDias` | Validade do cupom em dias. |
| `@ValidadeHoras` | Validade do cupom em horas. |
| `@Usuario` | Nome do cliente. |

### Como funciona o desconto?

Os códigos `@ValorDesconto`, `@PercentualDesconto` e `@Desconto` utilizam o valor parametrizado no cupom.

- Quando o desconto for percentual, será apresentado o símbolo `%`. Exemplo: `10%`.
- Quando o desconto for um valor fixo, será apresentado o símbolo da moeda. Exemplo: `R$ 10,00`.

## 3.2. Códigos de configuração do sistema

Os códigos abaixo recuperam informações cadastradas na Configuração do Sistema.

| Código | Informação apresentada |
|---|---|
| `@ImagemTemplateEmail` | Imagem do e-mail. |
| `@NomeApp` | Nome do aplicativo. |
| `@LinkAndroid` | Link para download do aplicativo do cliente para Android. |
| `@LinkiOS` | Link para download do aplicativo do cliente para iOS. |
| `@TelefoneContato` | Telefone de contato. |
| `@TelefoneContatoWhatsapp` | Telefone de contato via WhatsApp. |
| `@ContatoEmail` | E-mail de contato. |
| `@FinanceiroEmail` | E-mail do setor financeiro. |

> Importante: utilize os códigos exatamente como estão descritos nesta documentação para que o sistema possa reconhecê-los corretamente.

---

# 4. Exemplo de cadastro

Imagine que você deseja enviar uma notificação para incentivar um cliente que realizou o cadastro no aplicativo, mas ainda não fez sua primeira corrida.

Nesse caso, podemos cadastrar a mensagem da seguinte forma:

| Campo | Configuração |
|---|---|
| Descrição | Cadastro sem corrida |
| Assunto | Sua primeira viagem está esperando! |
| Tipo Mensagem | Push |

### Conteúdo da mensagem

A mensagem poderá ser cadastrada com o seguinte texto:

> Aproveite seu cupom @Cupom de boas-vindas e faça sua primeira corrida com desconto.

Nesse exemplo, o código `@Cupom` será substituído pelo cupom da promoção gerada para o cliente.

Dessa forma, a mesma mensagem poderá ser utilizada para diferentes clientes, sem a necessidade de alterar manualmente o cupom.

---

# 5. Utilizar a mensagem na Retenção Automatizada

Após cadastrar o template, acesse:

**Gestão de Clientes → Automação Retenção**

Na configuração da retenção, localize a seção correspondente ao canal desejado.

- **Configuração por Push:** marque a opção Utiliza Push e selecione a mensagem no campo Mensagem Push Utilizar.
- **Configuração por SMS:** marque a opção Utiliza SMS e selecione a mensagem no campo Mensagem SMS Utilizar.
- **Configuração por e-Mail:** marque a opção Utiliza e-Mail e selecione a mensagem no campo Mensagem e-Mail Utilizar.

A mensagem ficará disponível para seleção conforme o tipo cadastrado.

> Importante: primeiro, cadastre a mensagem no menu Template Mensagens. Depois, selecione-a na configuração da Retenção Automatizada.

Para entender como configurar os gatilhos, as regras de envio e as promoções, consulte a wiki **CRM - Retenção automatizada de clientes**.

---

# 6. Antes de finalizar

Antes de concluir o cadastro, confira:

- [ ] A descrição identifica corretamente a finalidade da mensagem.
- [ ] O assunto está preenchido de acordo com a comunicação.
- [ ] O tipo de mensagem corresponde ao canal desejado.
- [ ] O conteúdo foi revisado.
- [ ] Os códigos dinâmicos foram escritos corretamente.
- [ ] Os dados de contato e os links utilizados estão configurados no sistema.