
# ⏱️ Espera na origem (antes do embarque)

A configuração de Espera na origem permite definir se haverá cobrança pelo tempo que o prestador aguarda o cliente no local de embarque antes do início da viagem.

É possível ativar ou desativar a cobrança, configurar um período de tolerância gratuito e definir o valor cobrado por minuto excedente.

## ⚙️ Configuração

Para realizar a configuração de Espera na origem acesse o menu **"Configurações > Serviços e Tarifas > Serviços por região"**

<img alt="image" src="https://github.com/user-attachments/assets/81552cc1-0b28-43b4-a675-8a8ea70d4437" />

Localize o serviço que deseja aplicar a espera na origem e acesse o serviço clicando em **"Ações > Alterar"** 

<img alt="image" src="https://github.com/user-attachments/assets/8f3093b5-59a1-495e-8432-b4e78dc2eff4" />

Dentro da aba **"Geral"** você terá acesso aos campos de configuração:

<img alt="image" src="https://github.com/user-attachments/assets/f6fe7655-a8cf-48a9-bafd-3423ef0ef38f" />


## 🔄 Cobrar a espera na origem

No campo Cobrar a espera na origem, existem duas opções:

- **Automático:** ativa a cobrança da espera. A contagem acontece a partir do aviso de chegada do prestador na origem até o início da viagem.
- **Não cobrar:** desativa a cobrança pelo tempo de espera.

Para viagens agendadas, a contagem considera o horário marcado.

Quando a opção Automático estiver selecionada, o sistema realizará o cálculo conforme a tolerância e o preço por minuto configurados.

**Importante:**

- A cobrança aparece separadamente no recibo da viagem.
- O valor não é cobrado via PIX pelo aplicativo nem pelo cartão através do gateway de pagamento.
- O valor é adicionado ao saldo devedor do cliente para pagamento em uma próxima corrida.

## ⏳ Tolerância na origem

O campo Tolerância na origem define quantos minutos o prestador poderá aguardar sem gerar cobrança para o cliente.

Após ultrapassar o período configurado, o sistema considera somente o tempo excedente para realizar o cálculo.

O cálculo considera também os minutos fracionados.

**Exemplo:**

Considerando uma tolerância de 2 minutos:

- Tempo total de espera: 5 minutos.
- Tolerância gratuita: 2 minutos.
- Tempo excedente: 3 minutos.

Nesse cenário, somente os 3 minutos excedentes serão cobrados.

## 💰 Preço por minuto na origem

Define o valor cobrado por minuto excedente de espera.

Esse campo é obrigatório para que a cobrança seja realizada.

**Exemplo de cálculo:**

Considerando os seguintes parâmetros:

- Preço por minuto: R$ 1,00.
- Tempo total de espera: 5 minutos.
- Tolerância: 2 minutos.
- Tempo excedente: 3 minutos.

Cálculo:

`(5 - 2) × R$ 1,00 = R$ 3,00`

O valor de R$ 3,00 será adicionado ao saldo devedor do cliente.

**Importante:** A tabela dinâmica não multiplica o preço por minuto da espera. O valor configurado nesse campo é utilizado diretamente no cálculo.

## 🧾 Cobrança e saldo do cliente

O valor referente à espera na origem não é processado automaticamente pelo gateway de pagamento.

Quando houver cobrança:

- O valor será apresentado separadamente no recibo da viagem.
- Não haverá cobrança automática via PIX pelo aplicativo.
- Não haverá cobrança automática no cartão pelo gateway.
- O valor será adicionado ao saldo devedor do cliente.
- O cliente poderá realizar o pagamento em uma próxima corrida.

## 💡 Exemplo de utilização

Imagine que o prestador chegou ao local de embarque e precisou aguardar 5 minutos até o início da viagem.

Considerando uma configuração de R$ 1,00 por minuto e tolerância de 2 minutos:

1. O prestador registra sua chegada na origem.
2. O sistema inicia a contagem do tempo de espera.
3. Os primeiros 2 minutos são considerados como tolerância gratuita.
4. Os 3 minutos excedentes são considerados para cobrança.
5. O sistema calcula o valor de R$ 3,00.
6. O valor é apresentado separadamente no recibo e adicionado ao saldo devedor do cliente.

Dessa forma, o cliente poderá quitar o valor referente à espera em uma próxima corrida.
