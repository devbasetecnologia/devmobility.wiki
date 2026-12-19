## Importante sobre o funcionamento da Integração com WhatsApp:

Atualmente, o recurso é utilizado para:
* Envio de códigos para confirmação de cadastro;
* Notificações e avisos gerais (como promoções);
* Alertas aos prestadores sobre alta demanda e locais com tarifa dinâmica.
 
**Ressaltamos que esta integração funciona exclusivamente como um canal de notificações automáticas (apenas envio), não sendo um canal de atendimento ou interação com o cliente.**  

## Valores para Contratação da integração e liberação de recursos nos servidores

• Mensalidade fixa: R$ 100,00  
• Consumo: R$ 0,19 por mensagem enviada no mês  
• Número próprio (opcional): US$ 11,00/mês (caso não contrate este adicional, os envios serão realizados por um número padrão da Devbase).  
Observação: Todos os valores acima serão cobrados diretamente no boleto da sua mensalidade Devbase.  
- **ATENÇÃO 1**: O número próprio é necessário forneça um número que NÃO TENHA vínculo com o WhatsApp. Caso possua vínculo com o whatsapp precisará excluir esse vínculo. Também precisará possuir o acesso a este número pois precisará realizar algumas validações de SMS.
- **ATENÇÃO 2**: Com o número próprio a ativação é mais demorada, sendo necessário a aprovação do número, e aprovação dos templates de mensagem pela META, podendo levar mais do que 72hrs.

### Para a solicitação de Mensagem via Whatsapp precisamos que formalize o pedido por e-mail (suporte@devbase.com.br) conforme mensagem abaixo:
 
"Eu [NOME DO PROPRIETÁRIO], portador(a) do CPF [NÚMERO] proprietário da plataforma [NOME DA PLATAFORMA] desejo utilizar a funcionalidade de Envio de Mensagem via Whatsapp estando ciente do valor adicional na mensalidade, definido inicialmente em R$ 100,00 , com custo adicional de R$ 0,19 centavos por mensagem."  

⚠️**Atenção: Caso queira ter o número próprio favor informar no email: "Desejo opcional de número próprio."**  
- Lembrando que para número próprio terá o valor adicional de **US$ 11,00 (dolares) mensais.**"   

---
 
# 📱 Funcionamento das Notificações por WhatsApp

Com a API do WhatsApp configurada e ativa na plataforma, é possível enviar diferentes tipos de notificações diretamente pelo WhatsApp dos usuários.

A seguir, estão os principais recursos que permitem utilizar esse canal de comunicação e as respectivas configurações necessárias.

## 🔐 Código de Validação de Cadastro

Permite que o código de validação do cadastro seja enviado diretamente pelo WhatsApp do usuário.

Para habilitar essa funcionalidade, acesse:

**Configurações > Sistemas**

Marque a opção **"Utiliza Validação por WhatsApp"**.

<img alt="Configuração de validação por WhatsApp" src="https://github.com/user-attachments/assets/1fe9e280-bc62-4d63-9fcb-dc8819b6a7a5" />

<br>
<img alt="image" src="https://github.com/user-attachments/assets/4c346542-49b3-4709-92e3-66843a339c5a" />


**Importante:** Não é necessário manter a opção "Validação por SMS" habilitada caso deseje utilizar exclusivamente a validação por WhatsApp.

---

## 💰 Mensagem de Tarifa Dinâmica

Permite enviar notificações aos prestadores quando houver uma tarifa dinâmica na região, utilizando o WhatsApp como canal de comunicação.

Para habilitar, acesse:

**Configurações > Tabela Dinâmica > Aviso aos Prestadores**

Marque a opção **"Utiliza WhatsApp"** e selecione o template de mensagem que será utilizado.

Recomendamos selecionar o template cuja descrição corresponda à finalidade da notificação, conforme os exemplos abaixo.

<img alt="Configuração de notificação por WhatsApp" src="https://github.com/user-attachments/assets/30be2acd-0c8e-4e6e-b103-64c3ffad81f4" />

<img alt="Seleção de template de mensagem" src="https://github.com/user-attachments/assets/0a673da8-7823-41f8-a3da-f41ea91ba512" />

---

## 🔄 Automação de Retenção

Permite utilizar o WhatsApp no envio de mensagens automáticas aos clientes, conforme os gatilhos configurados na automação de retenção.

Para habilitar, acesse:

**Gestão de Clientes (CRM) > Automação Retenção**

No gatilho desejado, marque a opção **"Utiliza WhatsApp"** e selecione o template correspondente à mensagem que será enviada.

<img alt="Configuração de WhatsApp no gatilho" src="https://github.com/user-attachments/assets/13776822-0256-4207-ace9-368fa8f9185b" />

<img alt="Seleção de template para automação" src="https://github.com/user-attachments/assets/0f68d6f4-a335-437f-8e29-28a1c4ed68a4" />

---

## 🔔 Notificações em Geral

Também é possível habilitar o envio de notificações gerais pelo WhatsApp.

Para configurar, acesse:

**Configurações > Tipos de Alertas**

Na lista de alertas disponíveis, marque a opção **"WhatsApp"** para os avisos que deseja enviar por esse canal.

<img alt="Configuração de alertas por WhatsApp" src="https://github.com/user-attachments/assets/58c6227f-422a-4c86-b2fc-029c0e3476b0" />

**Atenção:** Algumas opções de alerta não permitem habilitar o envio por WhatsApp.

---

# 📝 Templates de Mensagens

No painel, é possível consultar os templates de mensagens cadastrados para utilização na API do WhatsApp, incluindo o conteúdo das mensagens que serão enviadas.

Cada template possui uma descrição previamente definida, facilitando a identificação da finalidade da mensagem e sua associação à funcionalidade correspondente.

**Importante:** Os templates disponíveis no painel são apenas para consulta e seleção. Não é possível criar novos templates ou editar os existentes diretamente pela plataforma.

## Variáveis das Mensagens

Os templates podem conter variáveis identificadas por números entre chaves, como `{1}`, `{2}` e `{3}`.

Essas variáveis representam informações que serão preenchidas no momento do envio da mensagem.

Ao selecionar um template durante a configuração de algumas funcionalidade, o painel permite definir o conteúdo correspondente a cada variável, de acordo com as informações que deverão ser enviadas.

Dessa forma, uma mesma estrutura de mensagem pode incluir informações diferentes conforme a funcionalidade e os dados disponíveis no momento do envio.

**ATENÇÃO**: No preenchimento possui um "exemplo" de variável APROVADA (e ideal) para o campo, tendo que selecionar manualmente.

<img alt="image" src="https://github.com/user-attachments/assets/796afc70-da33-4e3f-ace3-5dea9f5bd191" />
