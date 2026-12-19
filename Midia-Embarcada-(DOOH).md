# Mídia Embarcada (DOOH) — DevMobility

## 1. O que é a Mídia Embarcada?

O módulo **Mídia Embarcada (DOOH)** é uma funcionalidade do DevMobility que permite às plataformas de mobilidade urbana exibir anúncios publicitários em tablets instalados nos veículos dos motoristas.

Com essa solução, o gestor da plataforma pode comercializar espaços publicitários para empresas e estabelecimentos da sua região, criando uma **nova oportunidade de faturamento além das corridas realizadas**.

Toda a gestão de anúncios, programação e tablets é feita pelo painel administrativo do DevMobility, no menu **DevBase Mídia**. Nos tablets roda o aplicativo **DevBase Mídia** (Android).

## 2. Como funciona?

O funcionamento é dividido em cinco etapas:

1. **Cadastro dos anúncios:** a plataforma cadastra as peças publicitárias (imagem ou vídeo) e o período em que cada uma pode ser exibida.
2. **Organização dos veículos:** cada tablet corresponde a um ponto de exibição, que pode ser vinculado a um motorista e a um grupo de exibição (grupo de veículos).
3. **Programação:** o administrador define qual grupo de anúncios cada grupo de exibição recebe e em qual período, manualmente ou por rotação.
4. **Geração da playlist:** para cada ponto de exibição é gerada uma playlist com tudo o que o tablet deve exibir nos próximos 14 dias.
5. **Reprodução automática:** o tablet baixa a playlist e os arquivos e reproduz os anúncios continuamente, sem intervenção do motorista.

Os tablets usam a internet para sincronizar, mas continuam reproduzindo os arquivos já baixados quando ficam temporariamente sem conexão.

## 3. Principais funcionalidades

### 3.1. Cadastro de anúncios

Tela **DevBase Mídia > Anúncios**. Cada anúncio tem:

- **Origem:**
  - **Plataforma:** anúncio comercial, vinculado a um anunciante (cadastro de anunciantes em Marketing > Publicidade > Anunciantes).
  - **Motorista:** anúncio próprio do motorista (ver item 3.6).
  - **Mídia padrão:** exibida quando não há nenhum anúncio para o momento (ver item 3.7).
- Nome do anúncio.
- Arquivo de imagem ou vídeo (ver formatos aceitos no item 4.1).
- Período de exibição (início e fim).
- **Tempo de exibição:**
  - Imagem: quantos segundos fica na tela (obrigatório).
  - Vídeo: em branco, toca até o fim; preenchido, é cortado no tempo informado.
- Situação: aguardando análise, aprovado, reprovado ou cancelado.
- Ativo ou inativo.

Ao escolher o arquivo, o sistema mostra o tipo, as dimensões, a duração (vídeo) e o tamanho, e avisa se o mesmo arquivo já é usado em outro anúncio.

Anúncios cadastrados pelo painel já nascem **aprovados**. A tela também tem as ações de aprovar, reprovar (com motivo) e cancelar.

Somente anúncios **aprovados, ativos e dentro do período** entram na playlist. Ao editar um anúncio já cadastrado, é possível alterar nome, anunciante, período, tempo de exibição e situação ativa. O arquivo não pode ser trocado: para usar outra peça, cadastre um novo anúncio.

### 3.2. Grupos de anúncios

Tela **DevBase Mídia > Grupos de anúncios**. Os anúncios da plataforma são organizados em grupos, numa ordem definida pelo administrador. É essa ordem que o tablet segue.

**Exemplo:** um grupo pode conter publicidades de uma pizzaria, uma farmácia, um supermercado e uma loja de roupas.

Somente anúncios de origem **plataforma** entram em grupos. Um grupo pode ter muitos anúncios, mas em cada período **entram na playlist no máximo 7**: os 7 primeiros da ordem do grupo que estiverem aprovados, ativos e dentro do período. O excedente é descartado e o aviso fica registrado na playlist gerada.

### 3.3. Grupos de exibição

Tela **DevBase Mídia > Grupos de exibição**. Os pontos de exibição (tablets) podem ser organizados em grupos de veículos, para distribuir campanhas diferentes entre eles.

**Exemplo:** uma plataforma com 300 veículos pode organizar a operação em três grupos:

- Grupo A: 100 veículos.
- Grupo B: 100 veículos.
- Grupo C: 100 veículos.

Cada ponto pertence a **um grupo por vez**. Ao incluir um ponto em outro grupo, ele sai do grupo anterior a partir daquele momento, e o histórico fica registrado.

Um grupo de exibição inativo deixa de receber os anúncios da plataforma. Os pontos dele continuam exibindo os anúncios do motorista e a mídia padrão.

### 3.4. Programação

Tela **DevBase Mídia > Programação**. A programação define **qual grupo de anúncios será exibido em determinado grupo de exibição e durante qual período**.

Existem dois tipos:

- **Manual:** criada nesta tela. O administrador escolhe o grupo de exibição, o grupo de anúncios e o período.
- **Automática:** gerada pelas rotações (item 3.5). Nesta tela, ela só pode ser ativada ou desativada; para mudá-la, altere a rotação.

Quando houver programações sobrepostas para o mesmo grupo de exibição, **a manual tem prioridade sobre a automática**. Entre programações do mesmo tipo, vale a de início mais recente.

### 3.5. Rotação

Tela **DevBase Mídia > Rotações**. A rotação distribui automaticamente os grupos de anúncios entre os grupos de exibição e troca essa distribuição a cada intervalo de dias definido.

O administrador informa:

- O período da rotação e a periodicidade (por exemplo, a cada 7 dias).
- Uma lista ordenada de itens, cada um com um grupo de exibição e o grupo de anúncios que ele recebe no primeiro período.

A cada novo período, os grupos de anúncios avançam uma posição na lista.

**Exemplo prático** (periodicidade de 7 dias):

| Período | Grupo A | Grupo B | Grupo C |
|---|---|---|---|
| Semana 1 | Campanha 1 | Campanha 2 | Campanha 3 |
| Semana 2 | Campanha 2 | Campanha 3 | Campanha 1 |
| Semana 3 | Campanha 3 | Campanha 1 | Campanha 2 |

Cada grupo de exibição aparece uma única vez na rotação, mas o mesmo grupo de anúncios pode aparecer em mais de um item. Assim, uma campanha pode ficar com mais veículos que outra.

Antes de gravar, o botão **Ver prévia** mostra os primeiros períodos e o que cada grupo vai receber. Ao gravar, o sistema cria as programações automáticas da rotação. Se a rotação for alterada depois, essas programações são apagadas e criadas novamente.

### 3.6. Anúncios dos motoristas

O módulo permite que o motorista tenha anúncios próprios, exibidos **somente no tablet do ponto vinculado a ele**.

- Nesta versão, esses anúncios são cadastrados pela plataforma no painel, com origem **Motorista**. O motorista ainda não envia anúncios pelo aplicativo.
- Possuem período de exibição, como os demais.
- São exibidos depois dos anúncios da plataforma e não ocupam as 7 posições comerciais.
- Em cada período entram **no máximo 3 anúncios do motorista**. Se houver mais, ficam os aprovados há mais tempo.
- Só são exibidos enquanto o cadastro do motorista estiver aprovado. Motorista suspenso deixa de ter os anúncios exibidos.

Assim, cada período da playlist pode ter até **10 anúncios: 7 da plataforma e 3 do motorista**.

### 3.7. Mídia padrão

A mídia padrão é um anúncio com origem **Mídia padrão**, exibido quando o tablet não tem nenhum outro anúncio para o momento. Por exemplo: fora de qualquer programação, ou quando os arquivos ainda não terminaram de baixar.

Existe **uma mídia padrão ativa por vez**. Ao aprovar uma nova, a anterior é desativada automaticamente.

### 3.8. Pontos de exibição e tablets

Tela **DevBase Mídia > Pontos de exibição**. Cada tablet deve estar vinculado a um ponto de exibição cadastrado no painel.

- O ponto tem login e senha próprios, criados pelo administrador. O app não tem cadastro público.
- Após 5 senhas erradas seguidas, o login do ponto fica bloqueado por 15 minutos. O painel tem o botão **Desbloquear login** e a opção de trocar a senha.
- O ponto pode ser vinculado a um motorista e a um grupo de exibição. As trocas valem a partir do momento em que são feitas e ficam no histórico.
- Apenas **um tablet autenticado por ponto** por vez. Se um novo tablet entrar com o login do ponto, ele substitui o anterior automaticamente, e o antigo deixa de exibir.
- A aba **Aparelhos** mostra o histórico dos tablets e, de cada um: modelo, versão do app, último contato (heartbeat), playlist em exibição, espaço livre e último erro. O botão **Desativar** desconecta o tablet, por exemplo em caso de perda ou roubo.
- A aba **Playlists** mostra a situação da geração, as playlists geradas e qual delas o tablet informou estar exibindo. O botão **Ver anúncios** lista os anúncios de cada período, na ordem de exibição.

### 3.9. Geração da playlist

A playlist de cada ponto reúne, já calculado, tudo o que o tablet vai exibir:

- **14 dias de programação**, com os anúncios da plataforma e os do motorista.
- **Mais 30 dias somente com os anúncios do motorista**, como reserva caso o tablet fique muito tempo sem atualizar.
- A **mídia padrão**.

**Nesta versão, a geração da playlist é manual:** botão **Gerar playlist agora**, na aba **Playlists** da tela do ponto. Se nada mudou desde a última geração, a playlist atual é mantida.

Pontos importantes enquanto a geração for manual:

- Alterações em anúncios, grupos, programações, rotações ou vínculos de motorista/grupo **só chegam ao tablet depois que a playlist do ponto for gerada novamente**. A lista de pontos mostra a situação **pendente** para os pontos que precisam de nova geração.
- A programação comercial da playlist cobre 14 dias a partir da geração. Gere novamente pelo menos uma vez por semana para que o tablet não fique só com os anúncios do motorista e a mídia padrão.

## 4. Aplicativo DevBase Mídia

Aplicativo para tablets Android, dedicado à reprodução dos anúncios.

- Reprodução em tela cheia, somente na horizontal.
- Imagens e vídeos sempre **sem áudio**.
- Reprodução contínua: em cada período, os anúncios tocam em sequência e em loop. A troca de período ou de playlist acontece ao fim do anúncio que está na tela, sem cortar vídeos no meio.
- Sincronização automática com o servidor a cada 15 minutos.
- Download dos arquivos com conferência de integridade. A playlist nova só passa a valer quando todos os arquivos dela estão completos.
- Funcionamento offline com o que já foi baixado.
- Usa a hora do servidor para seguir a programação, mesmo que o relógio do tablet esteja errado.

**Configuração do tablet** (feita uma vez, com internet):

1. Informar o **cliente** e o **token**, fornecidos pela DevBase. Com eles, o app descobre sozinho o servidor da plataforma.
2. Informar o **login e a senha do ponto de exibição**, criados no painel.

**Administração no tablet:** 5 toques rápidos no canto superior esquerdo da tela abrem a área de administração, que pede a senha do ponto. Ela mostra a situação do tablet (sincronização, downloads, playlist, espaço livre, último erro) e tem as opções:

- Sincronizar agora.
- Voltar ao player.
- Sair do ponto e trocar de cliente.
- Abrir as configurações do Android.
- Sobre, com a política de privacidade e as licenças.

**Inicialização automática:** o app pode ser definido como **tela inicial do Android**. Assim ele abre sozinho quando o tablet liga e volta para a tela caso seja fechado. A opção fica na área de administração.

**Desconexão pelo servidor:** se o tablet for desativado no painel, ou outro tablet assumir o ponto, o aplicativo para de exibir e volta para a tela de login.

### 4.1. Formatos aceitos

- **Imagem:** JPG ou PNG, até 5 MB.
- **Vídeo:** MP4 com codec H.264, até 50 MB. Vídeos em outros codecs, como H.265/HEVC, comum em iPhones, são recusados e precisam ser convertidos antes do envio.
- Somente mídias **horizontais** (largura maior ou igual à altura). Fotos e vídeos gravados com o celular em pé são recusados.

Os tablets usam rede móvel na maioria das vezes. Arquivos menores baixam mais rápido e consomem menos dados.

## 5. Funcionamento offline

Os anúncios são baixados antecipadamente e ficam armazenados no tablet. Se o veículo passar por uma região sem cobertura, o aplicativo continua reproduzindo normalmente o que já está disponível.

Quando a conexão volta, o tablet verifica na sincronização seguinte se existe playlist nova e baixa o que for necessário.

Se o tablet passar muito tempo sem conseguir atualizar, ele segue a playlist que tem:

- Terminados os 14 dias de programação, passa a exibir só os anúncios do motorista, por até mais 30 dias.
- Depois disso, ou quando não houver anúncio do motorista, exibe a mídia padrão.

## 6. Exemplo de utilização comercial

Imagine uma plataforma de mobilidade com 100 veículos equipados com tablets.

O gestor pode oferecer espaços publicitários para empresas da cidade, como restaurantes, supermercados, farmácias, academias e lojas. Cada anunciante contrata a divulgação da sua marca por um período, conforme as condições comerciais da própria plataforma.

**Exemplo ilustrativo:** uma empresa contrata publicidade durante 30 dias.

1. O gestor cadastra o anúncio com esse período.
2. Inclui o anúncio num grupo de anúncios que está programado para os grupos de exibição desejados.
3. Gera a playlist dos pontos afetados.

Durante a vigência, os tablets reproduzem a publicidade conforme a programação. Encerrado o período, o anúncio sai das playlists nas gerações seguintes.

O modelo de cobrança dos anunciantes, os valores e as condições comerciais são definidos pela própria plataforma de mobilidade.

## 7. Como começar a utilizar

1. **Ativação do módulo:** solicitar a liberação da Mídia Embarcada ao **comercial da DevBase pelo WhatsApp (11) 93399-0344**, onde são apresentadas as condições comerciais. Após a contratação, a DevBase libera o módulo, que passa a aparecer no menu **DevBase Mídia** do painel, e fornece o cliente e o token para configurar os tablets.
2. Providenciar os tablets Android e instalar o aplicativo **DevBase Mídia**.
3. Cadastrar os anunciantes (Marketing > Publicidade > Anunciantes) e os anúncios, incluindo uma mídia padrão.
4. Montar os grupos de anúncios.
5. Cadastrar os grupos de exibição e os pontos de exibição, vinculando cada ponto ao seu grupo e ao motorista.
6. Configurar a programação manual ou as rotações.
7. Em **Configurações do Sistema**, marcar **Utiliza DevBase Mídia**.
8. Configurar cada tablet com cliente, token e login do ponto. Se desejar, definir o app como tela inicial do Android.
9. Gerar a playlist de cada ponto (**Gerar playlist agora**).
10. Conferir no tablet se os anúncios estão sendo reproduzidos e, no painel, se o tablet informa a playlist atual.

Sempre que a programação mudar, gere novamente a playlist dos pontos afetados (item 3.9).

## 8. Perguntas frequentes

**O tablet precisa estar conectado à internet o tempo todo?**

- R: Não. A internet é necessária para a configuração inicial, a sincronização e o download de novos anúncios. Depois que os arquivos são baixados, a reprodução continua offline.

**Posso definir anúncios diferentes para grupos de veículos?**

- R: Sim. Os pontos de exibição são organizados em grupos de exibição, e cada grupo pode ter sua própria programação.

**Posso programar anúncios para começar em uma data futura?**

- R: Sim. Anúncios, programações e rotações possuem início e fim, permitindo agendar campanhas antecipadamente.

**É possível exibir imagens e vídeos?**

- R: Sim: imagens JPG/PNG e vídeos MP4 (H.264), sempre na horizontal. Veja o item 4.1.

**Os anúncios possuem áudio?**

- R: Não. A reprodução é sempre sem áudio, para não interferir nas viagens.

**O motorista pode divulgar o próprio negócio?**

- R: Sim. A plataforma cadastra os anúncios do motorista no painel, e até 3 deles entram em cada período da playlist do tablet vinculado a ele.

**Depois que altero uma programação ou um anúncio, quando o tablet passa a exibir?**

- R: Nesta versão, depois de gerar novamente a playlist do ponto (**Gerar playlist agora**). Em seguida, o tablet recebe a playlist nova na próxima sincronização (até 15 minutos) ou na hora, pela opção **Sincronizar agora** da administração do tablet.

**O que acontece quando uma campanha termina?**

- R: O anúncio deixa de ser exibido ao fim do seu período, e a programação do período seguinte passa a valer. Se não houver nada programado, o tablet exibe os anúncios do motorista ou a mídia padrão.

**Posso substituir um tablet sem perder o cadastro do ponto de exibição?**

- R: Sim. O ponto de exibição é independente do aparelho: basta entrar com o login do ponto no novo tablet, e o anterior é desconectado automaticamente.

**O que acontece se o módulo for desativado?**

- R: Se a opção **Utiliza DevBase Mídia** for desmarcada (ou a liberação for suspensa), os tablets param de exibir e mostram "indisponível". Quando o módulo é reativado, eles voltam a exibir sozinhos, sem novo login.

**Existe relatório de exibições (comprovação de veiculação)?**

- R: Não nesta versão. O painel mostra a playlist de cada ponto e qual delas o tablet está exibindo, mas não há relatório de quantas vezes cada anúncio foi exibido.

**Como contratar a Mídia Embarcada? Há custo?**

- R: Sim. A utilização do módulo é cobrada por ponto de exibição ativo. Para conhecer as condições e solicitar a liberação, entre em contato com o comercial da DevBase pelo WhatsApp **(11) 93399-0344**.

**A DevBase comercializa os espaços publicitários?**

- R: Não. A funcionalidade oferece a estrutura tecnológica para que a própria plataforma de mobilidade gerencie e comercialize seus espaços publicitários.

**O módulo garante um valor de faturamento?**

- R: Não. A receita depende da estratégia comercial da plataforma, da contratação de anunciantes e da operação dos equipamentos.

## 9. Considerações importantes

A utilização do módulo depende de tablets Android compatíveis, instalação adequada nos veículos, conexão de internet para sincronizar e configuração correta das campanhas.

A plataforma é responsável pela comercialização dos espaços, pelo conteúdo dos anúncios e pela obtenção das autorizações necessárias à sua divulgação.

A Mídia Embarcada é uma funcionalidade adicional do DevMobility, desenvolvida para ampliar as possibilidades comerciais das plataformas de mobilidade urbana. Sua liberação depende de contratação, com cobrança por ponto de exibição ativo; as condições são tratadas com o comercial da DevBase pelo WhatsApp (11) 93399-0344.

---

**DevBase Tecnologia — DevMobility**

Para contratar e liberar a Mídia Embarcada: comercial pelo WhatsApp **(11) 93399-0344**.
Para orientações sobre configuração e utilização: entre em contato com nossa equipe de suporte.
