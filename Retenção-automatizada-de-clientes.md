# Retenção automatizada de clientes

**Nesse menu é possível configurar uma maneira da sua plataforma oferecer promoções automaticamente aos clientes a partir de determinados comportamentos ou eventos.**

O objetivo é utilizar promoções como ferramenta de retenção, recuperação e ativação de clientes, sem que o gestor precise identificar esses clientes e distribuir cupons manualmente.

Por exemplo, a plataforma pode configurar uma automação para identificar um cliente que:

- Realizou uma avaliação ruim;
- Simulou uma viagem ou entrega, mas não criou a solicitação;
- Realizou seu cadastro, mas ainda não utilizou a plataforma.

Quando uma dessas situações ocorrer, o DevMobility verifica automaticamente as regras configuradas e, caso o cliente esteja elegível, disponibiliza a promoção definida pelo gestor.

**Abaixo você terá um passo a passo para realizar as configurações.**

> **Importante:** antes de realizar a configuração da Retenção Automatizada, é necessário criar um **Cupom (Promoção Modelo)**. Esse cupom será utilizado pela automação para definir qual promoção será disponibilizada ao cliente.

Para criar o cupom, acesse a wiki:

[Marketing - Promoções](https://github.com/devbasetecnologia/devmobility/wiki/Promo%C3%A7%C3%B5es)

Depois de criar e configurar o cupom, você poderá utilizá-lo como **Promoção Modelo** na Retenção Automatizada.

---

## 1. Criar o Cupom

Antes de cadastrar a Retenção Automatizada, crie o cupom que será disponibilizado automaticamente aos clientes.

O cupom deve ser configurado de acordo com a estratégia de retenção desejada.

Por exemplo:

> **R$ 3,00 de desconto nas próximas 10 viagens.**

A automação não define diretamente o valor do desconto ou a quantidade de utilizações. Essas características são definidas no **Cupom (Promoção Modelo)**.

Para saber como criar um cupom, consulte:

[Marketing - Promoções](https://github.com/devbasetecnologia/devmobility/wiki/Promo%C3%A7%C3%B5es)

Após criar o cupom, siga para a configuração da Retenção Automatizada.

---

## 2. Acessar a Retenção Automatizada

Acesse:

**Gestão de Clientes → Automação Retenção**

Nessa tela será possível cadastrar a automação que determinará **quando** o cupom será disponibilizado e **quais clientes** poderão recebê-lo.

---

## 3. Como funciona

Toda automação é baseada em três elementos:

**Gatilho → Regras → Promoção**

- **Gatilho:** define qual comportamento do cliente inicia a automação.
- **Regras:** determinam quando a promoção poderá ser enviada, quantas vezes o cliente poderá recebê-la, o intervalo entre os envios e outras condições.
- **Promoção Modelo:** define qual benefício será disponibilizado ao cliente.

> **Importante:** o fato de o gatilho acontecer não significa que a promoção será necessariamente enviada. No momento do processamento, o sistema verifica novamente se o cliente atende às regras da automação.