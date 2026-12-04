# GUIA DE CONSULTA — PCS3213 Engenharia de Software (prova de 04/12/2026)

> Guia gerado a partir da leitura integral do `index.html` deste repositório (23 módulos + conteúdo interativo dos quizzes/treinos que está no JavaScript). Profs. Selma S. S. Melnikoff e Jorge L. Risco Becerra.
> Use **Ctrl+F** pelos termos. Itens marcados com "(nota)" são esclarecimentos, não texto da aula.
> A ordem prioriza a **P3** (matéria mais recente). Depois vem P1 e P2, para questões integradoras.

## Índice
- **PARTE 0 — PROVAS P3 ANTERIORES (2019 Lavanderia, 2025 City Tour) + RECEITAS** ← comece aqui na prova
- **PARTE A — P3** (provável matéria da prova)
  - P3·01 Integração de Modelos (boia meteorológica)
  - P3·02 Projeto de Software (4 atividades, matriz modelo×atividade, 11 guias, 6 conceitos)
  - P3·03 Projeto de Arquitetura (definição, estática/dinâmica, monolítica/serviços/microsserviços, estilo×padrão, MVC, camadas, 5 etapas)
  - P3·04 Exercício: Arquitetura do SGRB (Tabela 1 MVC, Tabela 2 camadas, Figura 1 cliente-servidor, tecnologias)
  - P3·05 Projeto da IHC (usabilidade, balanceamento, 3 regras 1a–3c, 6 orientações, guia de 9 itens)
  - P3·06 Projeto de Dados (transiente×persistente, DDL×DML, fases)
  - P3·07 Teste de Software (12 princípios, 3.170 anos, espiral, unidade/integração OO, validação, regressão, sistema)
- **PARTE B — P1**: processos, requisitos, casos de uso, SGRB (casos de uso e classes), modelo de classes, classificação, construção
- **PARTE C — P1**: diagrama de sequência + provas resolvidas 2019 (Hotel) e 2025 (City Tour)
- **PARTE D — P2**: estados, atividades, construção do modelo de atividade, processo de negócio (FlorDigi)
- **PARTE E — Complementos dos PDFs originais** (apostila de construção do DS, seção 5 na íntegra; redações exatas dos slides P2/P3)
- **PARTE F — Exercício 6 (arquitetura SGRB): enunciado-modelo e relatórios do grupo**

---

## COLA RÁPIDA P3 (as frases que mais caem)

| Tema | Resposta curta |
|---|---|
| Análise × Projeto | análise = **o quê**; projeto = **como construir** |
| Def. projeto | processo **iterativo** em que os requisitos são traduzidos para outros modelos, mais adequados para a construção; **complementa** (não substitui) os modelos da análise |
| 4 atividades de projeto | arquitetura (estrutura + distribuição das funções) · componentes (algoritmos e estruturas de dados) · interface (usuários, sistemas, equipamentos) · dados (modelo de dados → BD) |
| O que a análise não considera | partes físicas · interação com mundo externo · banco de dados |
| CU no projeto | arquitetura (subsistemas), interface (visão inicial da IHC), dados (uso de dados) — **não** em componentes |
| DS/DTE no projeto | identificam **métodos** (componentes); DS = base da IHC; DTE = **navegação de telas** |
| 6 conceitos | abstração/refinamento · arquitetura · padrão de arquitetura · modularidade · ocultamento de informação · independência funcional (coesão **alta**, acoplamento **baixo**) |
| Modularidade contribui p/ | planejamento · mudanças confinadas · teste e depuração · manutenção |
| Def. arquitetura (software-intensive) | estrutura(s) do sistema, composta(s) por **elementos de software**, **propriedades externas e visíveis** e **relação** entre estruturas e propriedades |
| Estática × dinâmica | design-time (módulos, classes, pacotes + associações) × runtime (execução, mensagens, estímulos) |
| Propriedades externas | comportamento externo (caixa preta, API) + propriedades de qualidade (não funcionais) |
| Elemento arquitetural tem | **responsabilidades, restrições e interfaces** |
| Estilo × padrão | estilo = como se estrutura (construção civil); padrão = estilo descrito por regras: **contexto, problema, solução** (solução: visão geral, elementos, relações, restrições, **pontos fracos**) |
| MVC | model (dados+funções), view (apresentação), controller (ações do usuário); ciclo invoke → modify → notify → update. Controller do MVC ≠ classe de controle do CU |
| Camadas — restrições | cada elemento em **uma só** camada; **≥ 2** camadas (em geral 3+); uso **não circular** (só a de baixo). Pontos fracos: custo/complexidade, desempenho |
| Processo de arquitetura | casos de uso → classes → sequência → **tabela MVC** → camadas |
| SGRB: tela | **ação do usuário + resposta do sistema** = 1 tela; passo só do sistema = função do Model |
| SGRB: regra 4c | 1 classe de persistência (DB) por módulo de negócio → 4 DBs (Cidadão, Buraco, OS, **Recurso**) |
| SGRB Figura 1 | cliente: 7 telas (apresentação) + 3 controladores (lógica); servidor: 4 módulos (lógica) + 4 DBs (persistência) |
| Gabarito P3 2025 (estilo do prof.) | DS: Controle→Roteiro→Agenda; Roteiro **cria** Passeio; Passeio aloca Veículo/Motorista/Guia; 2 ALT aninhados; liberar recursos nas saídas; m1/m2/m3 listadas fora. MVC: Model = módulos-função (Cadastrador, Solicitador p/ IA, Gerador); persistência = "Armazenador de X" |
| Usabilidade | RNF de facilidade de uso e aprendizagem: aprendizado, desempenho, baixa taxa de erros, satisfação, retenção |
| Balanceamento | descritível → sistema; inferência → homem; **homem não é backup** |
| 3 regras IHC | usuário no controle · não sobrecarregar memória · consistência |
| Realimentação | léxico, sintático, semântico |
| Tempo de resposta | longo: dúvida e perda de concentração; < 0,5 s: erros e falta de tempo p/ pensar |
| Persistência | entidade = persistente (BD); controle e fronteira = transientes |
| DDL × DML | definição (organização) × manipulação (operações) |
| Objetivos BD | estrutura/manipulação · segurança · compartilhamento |
| Teste | executar com a intenção de **encontrar erros**; teste bem-sucedido = achou erro; não prova ausência |
| Teste ≠ depuração | teste detecta; depuração acha a causa e remove (não determinística) |
| Exaustivo | 2 laços 1–20 + 4 if → ~10^14 caminhos; 1 ms/caso → **3.170 anos** |
| Espiral | código→unidade; projeto→integração; requisitos→validação; sistema→teste de sistema |
| OO | unidade = **classe** (DTE ajuda); integração por componentes (mais simples primeiro, vira caixa preta) ou por casos de uso (**incluídos primeiro**, base nos DS) |
| Sistema | recuperação de falhas, segurança, estresse (acima do projetado), carga/desempenho |
| Regressão | reexecutar **subconjunto** de testes após alteração, escolhido pelo impacto |

---

# PARTE 0 — PROVAS P3 ANTERIORES (2019 e 2025) — FORMATO DA PROVA DE HOJE

> Fontes: `Comentarios_P3_2019.pdf` (oficial), `Engenharia de Software - P3 2025.pdf` + **`Engenharia de Software - gabarito P3 2025.pdf` (gabarito oficial, "uma possível solução")** e os módulos "P3 · Prova 2019/2025" do index.html.

## O que as P3 cobram (padrão)
| Prova | Questões | Pesos |
|---|---|---|
| **P3 2019** (Lavanderia, 25/06/2019) | Q1.1 conjunto de classes adequado? · Q1.2 diagrama de classes · Q1.3 tabela responsabilidade/atributos · Q2 diagrama de sequência (com extensões) · Q3 qual classe merece DTE e seus estados | 1 + 2 + 2 · **4** · 1 (40% no DS) |
| **P3 2025** (City Tour) | Q1: Tabela 1 classes+responsabilidade (1,5) e **diagrama de sequência** de "Criar passeio" (3,5) · Q2: de "Cadastrar roteiro": **Tabela 1 MVC** (View/Controller/Model), **Tabela 2 camadas** (Apresentação/Lógica de Negócios/Persistência), **Figura 1** arquitetura em camadas | Q1 = 5; Q2 sem valor (guia assume 5) |

**Capa da prova (2025):** "1. Leia atentamente o enunciado. 2. Respostas claras e organizadas, sem ambiguidades. 3. **Todas as considerações sobre o enunciado e as hipóteses assumidas na solução devem ser anotadas na prova**." → SEMPRE escrever as hipóteses.

**Q1 de 2025 manda seguir a "seção 5 (Construção do Diagrama de Sequência) da apostila Construção do Modelo Interação"** e identificar as classes participantes pelo diagrama de classes parcial dado.

---

## RECEITA RÁPIDA — Questão de diagrama de sequência
1. Ler a descrição detalhada passo a passo; para cada passo perguntar "que classe guarda esse dado / faz essa ação?".
2. **Classes participantes** = classe de **controle** do caso de uso + entidades que recebem mensagens. Excluir classes do diagrama de classes que o caso de uso não toca. **Nunca "Sistema"** como classe/linha de vida ("Sistema nunca é classe dele mesmo"; "o sistema é constituído por todas as classes que realizam os casos de uso").
3. **Interface com usuário pode ser omitida** (recomendação das aulas; a solução oficial de 2019 omitiu). Se representar: ator ↔ Interface ↔ Controle → Controle comanda as demais.
4. **Ator só fala com o controle (ou interface)**, nunca com entidades.
5. Criação de objeto: mensagem «create» (ex.: criar Pedido / Passeio).
6. Repetição por item → fragmento **loop** [para cada item]. Extensões → **opt** / **alt** com condição de guarda. Caso de uso incluído/estendido → chamar o caso de uso (ex.: "Cadastrar cliente").
7. Tabela de classes: nome + responsabilidade ("Representa os …" para entidades; "Classe de controle que …").
8. **Anotar hipóteses** (inconsistências do enunciado, interface omitida, etc.). Preencher "Inclusões" (mesmo que "não há").

9. **Estilo do gabarito 2025:** o :Controle conversa com o ator e **delega à entidade "dona"** (Controle→Roteiro); dali a mensagem **segue as associações** do diagrama de classes (Roteiro→Agenda; Roteiro **cria** Passeio; Passeio→Veículo/Motorista/Guia). Não ponha o Controle falando com todo mundo se há uma cadeia natural.
10. Respostas tracejadas com resultado ("idVeiculo/não existe", "lista de datas disponíveis"). Mensagens ao ator como **"apresentar m1/m2/m3"** e listar fora do diagrama o texto de cada mX.
11. Extensões que encerram depois de algo já feito → **desfazer** (ex.: "liberar recursos") dentro do fragmento; pode usar quadro de referência (diagrama nomeado) para a sub-rotina repetida.
12. Extensões com passo inconsistente → posicione onde faz sentido e **anote a hipótese** (gabarito 2025 tratou "passo 4" depois da alocação do passo 7).

> **Convenção oficial da disciplina (apostila, seção 5):** o DS **começa no objeto de Controle**, que recebe a solicitação do ator através da Interface de Usuário, junto com os dados. Ator e Interface são **opcionais**; o diálogo Interface↔ator **não é apresentado** no diagrama. Quando o Controle precisa falar com o ator, a mensagem vai para a Interface. **No gabarito oficial de 2025** a Interface foi omitida e o GP nem tem caixa: as setas do ator entram/saem pela esquerda do :Controle (criar passeio, solicitar dados, dados, apresentar m1…). Faça assim e anote a hipótese.

## RECEITA RÁPIDA — Questão de MVC + camadas
1. **View**: uma tela por par **ação do ator + resposta do sistema**, e toda resposta exibida (ex.: "Msg de cadastro realizado"; incluir a de erro/extensão é boa hipótese). Passo interno do sistema ≠ tela.
2. **Controller**: um por caso de uso — nome genérico ("Controller 1" no gabarito 2025; "Controlador" no Ex. 6).
3. **Model** — dois estilos aceitos, **declare qual usa**:
   - **Estilo do gabarito 2025 (professor):** módulos **com nome de função** do caso de uso — "Cadastrador de roteiro", "Solicitador de roteiro para IA", "Gerador de roteiro".
   - **Estilo do Ex. 6 / roteiro da aula 17:** classes de negócio do domínio (Cidadão, Buraco, OrdemServiço, Recurso) com suas funções.
   - **Ator externo (outro sistema) NÃO é classe**: o que entra é um módulo que fala com ele ("Solicitador de roteiro para IA"; na figura, "Interface Comm. IARoteiro").
4. **Tabela 2**: View → Apresentação; Model (+ Controller) → Lógica de Negócios; Persistência = **"Armazenador de X"/"DB X" para cada módulo que guarda dados** (módulo que só repassa — ex. Solicitador — não tem).
5. **Figura** (cliente/servidor, 3 camadas cada, ligados por barramento/rede):
   - **Gabarito 2025:** Cliente = telas | Controlador + Gerador de Roteiro | Armazenador de Roteiros; Servidor = (vazia) | Cadastrador + Solicitador | Armazenador cadastrador + Interface Comm. IARoteiro.
   - **Slide 8 do Ex. 6:** Cliente = telas | controladores | (vazia); Servidor = (vazia) | módulos de negócio | DBs.
   - Qualquer dos dois, com justificativa. Sistema externo fora do SCT, com seta.
6. Cada elemento em **uma só camada**; armazenador/BD sempre na persistência; entregar **tabelas e figura**.

---

## P3 2019 — Sistema de Gerência da Lavanderia (comentários oficiais)
"A solução apresentada **não é gabarito**; é uma alternativa possível para o sistema." Cada prova corrigida individualmente.

### Enunciado (resumo fiel)
Cliente, ao ser cadastrado, recebe **cartão de identificação** (nome, RG, CPF, telefone, pelo menos; só após cadastro vira cliente). No balcão a **recepcionista** cadastra o pedido passando o cartão e informando tipos de peça e quantidades. Sistema calcula valor total, estima dia previsto de devolução, apresenta os dados do pedido (data e hora da entrega, dados do cliente, roupas com quantidade e preço unitário, valor total, previsão) e **imprime o comprovante**. Cliente consulta estado pelo site com CPF (recebe lista dos pedidos, seleciona um). Estados registrados pelos funcionários a cada tratamento: **recebido, lavando, passando, pronto, entregue**, pelo menos. Na retirada: recepcionista informa retirada, passa cartão, sistema lista pedidos, seleciona e registra (dados p/ análise de eficiência). Funcionários consultam cliente, pedido, preços por tipo de peça; mantêm cadastros. Gerente pede relatórios diários/semanais/mensais (solicitações e retiradas do período).

**Caso de uso Registrar pedido** — Ator: recepcionista · Pré: recepcionista autenticada · 1 Recepcionista solicita registro de pedido. 2 Sistema pede dados do cliente. 3 Recepcionista passa o cartão na leitora. 4 Sistema apresenta tipos de roupa e solicita preenchimento (tipos e quantidade). 5 Recepcionista preenche e confirma. 6 Sistema calcula valor total, estima prazo (consultando dados existentes) e apresenta o pedido. 7 Sistema imprime comprovante. Pós: pedido registrado e comprovante impresso. **Extensões:** 1. cliente não trouxe o cartão (passo 3): a. recepcionista fornece CPF; b. sistema verifica cadastro; c. vai para passo 4. Extensão: cliente não cadastrado → desvia para **Cadastrar cliente** e vai para passo 4.

### Q1.1 (1 pt) — "considerar Pedido, ItemPedido, Cliente, TipoRoupa, Comprovante. Verificar se o conjunto está adequado e complete se necessário"
**Resposta oficial:** adequadas; **nenhuma classe acrescentada**. Comentários:
1. "**O conjunto parece adequado**" **não é resposta correta** (precisa justificar).
2. No Diagrama de Classes **não é necessário representar classes de interface com usuário nem de controle**.
3. ItemPedido não aparece explicitamente no caso de uso, mas em provas/exercícios anteriores é a classe que fornece os itens de um pedido.
4. TipoRoupa: tipos que a lavanderia aceita lavar (camisa, terno, lençol…).
5. **Sistema não é classe**. O sistema é composto pelas classes.
6. **Recepcionista** só pode ser classe se representar o ator.

Treino "entra no diagrama de classes?": Pedido S · Sistema N · ItemPedido S · Recepcionista N · Controlador de Registrar pedido N (controle vai no DS, não no DC) · TipoRoupa S · Tela de registro N · Cliente S · Comprovante S (como controle).

### Q1.2 (2 pt) — Diagrama de classes
- **Cliente 1 —faz— 0..\* Pedido** (cliente pode ter vários ou nenhum; pedido é de um cliente).
- **Pedido 1 —contém— 1..\* ItemPedido**: composição **ou** associação.
- **ItemPedido 0..\* —é de— 1 TipoRoupa** (um tipo descreve vários itens de diversos pedidos).
- **Comprovante** «controle»: recebe os dados e gera o comprovante ("usa os dados do pedido").
Comentários: **muito importante nomear as associações**; classes acrescentadas em 1.1 devem aparecer; **se não sabe agregação/composição, use associação**; vários guardaram o Comprovante como dado — não precisa, dados do Pedido já estão armazenados.

### Q1.3 (2 pt) — Tabela 1 (atributos de associação NÃO entram)
| Classe | Responsabilidade | Atributos |
|---|---|---|
| Pedido | Representa os pedidos dos clientes | idPedido, data e hora da geração, data e hora previstas, data e hora reais |
| ItemPedido | Representa um item de pedido | idItemPedido, quantidade |
| Cliente | Representa os clientes | nome, RG, CPF, telefone |
| TipoRoupa | Representa os tipos de roupa que a lavanderia lava | idTipoRoupa |
| Comprovante | Classe de controle que gera um comprovante a partir de dados recebidos | variáveis locais necessárias para gerar comprovante |

### Q2 (4 pt) — Classes extras + diagrama de sequência com extensões
**Classes necessárias além da Tabela 1: a Classe de Controle do caso de uso**, que recebe e fornece dados à Classe de Interface (que pode ou não ser representada — na solução **não foi**, por recomendação das aulas).
**Funcionamento oficial (15 passos):**
1. Interface (não representada) envia *registrar pedido*.
2. Controle solicita os dados do cliente à Interface.
3. Interface recebe os dados do cliente pelo cartão ou pela recepcionista; **suposto que um dos dados do cartão é o CPF** → Controle recebe o CPF independentemente da forma.
4. Controle → Cliente: *buscar cliente* (CPF).
5. Cliente responde com dados do cliente ou "não achou".
6. Se não tiver cadastro, Controle aciona o caso de uso **Cadastrar cliente** (fragmento opt).
7. Controle → TipoRoupa: *listar tipos de roupa*.
8. Controle pede à Interface a apresentação do formulário de pedido + tipos de roupa.
9. Interface interage com a recepcionista e, no fim do preenchimento, envia os dados do pedido ao Controle.
10. Controle **cria** objeto Pedido e envia *armazenar pedido* (dados).
11. Pedido repete **para cada item** (loop): a. pede dados ao TipoRoupa; b. cria um ItemPedido; c. manda tipo, quantidade, valor unitário para armazenar.
12. Pedido calcula valor total e estimativa de prazo (dados do TipoRoupa).
13. Pedido envia dados do pedido ao Controle.
14. Controle envia dados do pedido à Interface.
15. Controle → Comprovante: *gerar comprovante*; Comprovante envia o comprovante (impressão).
Mensagens no desenho do guia: 1 registrarPedido() · 2 pedir dados do cliente · 3 dadosCliente(cpf) · 4 buscarCliente(cpf) · 5 dados | não achou · opt[cliente não cadastrado] 6 Cadastrar cliente (caso de uso) · 7 listarTiposRoupa() · 8 tipos · 9 formulário + tipos · 10 dadosPedido(itens) · 11 «create» armazenarPedido(dados) · loop[para cada item] 12a obterDados(tipo)→preço, prazo; 12b «create» criar(tipo, qtd, valorUnit) · 13 calcularTotal(), estimarPrazo() · 14/15 dados do pedido · 16 gerarComprovante(dadosPedido) · 17 comprovante.
Comentários: **Sistema nunca é classe dele mesmo**; vários não consideraram a classe de controle — **dificulta entender a lógica**.

### Q3 (1 pt) — Classe com DTE
**Pedido**: Recebido (acabou de ser criado, roupas na recepção) → Lavando (funcionário registra início da lavagem) → Passando (roupas começam a ser passadas) → Pronto (empacotadas, aguardando retirada) → Entregue (entregues ao cliente). Os estados estão no enunciado.

### Rubrica (autocorreção do guia, baseada nos comentários)
- 1.1: concluiu e justificou (0,4); papel de ItemPedido e TipoRoupa (0,3); não pôs Sistema/interface/controle/Recepcionista (0,3).
- 1.2: Cliente 1–0..\* Pedido (0,4); Pedido 1–1..\* ItemPedido (0,5); ItemPedido 0..\*–1 TipoRoupa (0,4); nomes nas associações (0,4); Comprovante como controle (0,3).
- 1.3: responsabilidades das 5 (0,8); atributos principais (0,8); sem atributos de associação (0,4).
- 2: controle (+interface só fala com controle) (0,8); busca por CPF (0,6); extensão Cadastrar cliente (0,6); listar tipos antes (0,4); criar Pedido + ItemPedido em laço (0,8); total, prazo, comprovante (0,5); sem "Sistema" (0,3).
- 3: Pedido (0,4); 5 estados (0,6).

### Quiz certo/errado (2019)
"Parece adequado" basta → **E** · DC precisa de interface e controle → **E** · Comprovante é controle, não depósito → **C** · Pedido–ItemPedido composição ou associação → **C** · Tabela 1 do Pedido deve ter atributo "cliente" → **E** · DS precisa da classe de controle além das da Tabela 1 → **C** · Interface obrigatória no DS → **E** · "Sistema" pode ser objeto no DS → **E** · DTE interessante é Pedido, estados no enunciado → **C**.

---

## P3 2025 — Sistema City Tour (SCT) — GABARITO OFICIAL ("Uma Possível Solução")
> Fonte: `Engenharia de Software - gabarito P3 2025.pdf`. É "uma possível solução" (não gabarito único). Nem o enunciado nem o gabarito dão valor à Q2 (guia assume 5).

### Enunciado (resumo fiel)
Agência de turismo; **roteiros** de diversos tipos (tema, duração, pontos turísticos). Cada roteiro tem **pontos turísticos** (identificação, localização, fotos, descrição sucinta, duração da visita) e **pontos de encontro** (hotéis, endereços de fácil acesso; início/fim em horários pré-estabelecidos); pontos podem estar em diversos roteiros. **Especialistas em turismo** analisam mercado e mantêm roteiros (cadastro, alteração, exclusão). **Gerentes de passeios** mantêm passeios e resolvem problemas; criam passeio a partir de roteiro existente com data e horário, alocando **um veículo** (van, automóvel, ônibus…), **um motorista e um guia**. Nº máximo de participantes depende do tipo de veículo. Após alocação, passeio liberado para reservas. **Cliente** reserva pelo site (cadastrado com CPF, RG, nome, telefone, email); escolhe roteiro e passeio (data/horário); SCT apresenta valor por pessoa, pede nome e CPF dos participantes, valor total; após confirmação pede cartão e contata a **instituição financeira**; com autorização confirma reserva e envia comprovante. Desistência até 48 h antes (devolução). Passeio cancelado se, 48 h antes, não tiver nº mínimo de reservas. No passeio, **guia confirma chegada** nos pontos de encontro pelo equipamento móvel; no fim registra os que ficam; registra incidentes, atrasos, acidentes etc. **Gerente da agência** acessa andamento e estatísticas.
Casos de uso: 1 **Cadastrar roteiro** (sistema externo **IARoteiro** analisa coerência e gera itinerário otimizado por distância) · 2 **Criar passeio** · 3 Reservar vagas · 4 Registrar chegada · 5 Registrar saída · 6 Finalizar passeio.

### Q1 (5 pt) — "Criar passeio"
Ator: Gerente de passeios (GP) · Pré: GP autenticado · 1 GP solicita criação. 2 Sistema solicita identificação do roteiro, tipos de veículo, motorista e guia. 3 GP fornece. 4 Sistema acessa a **agenda do roteiro** e apresenta a partir da primeira data com vaga (suposto que sempre há par data/horário). 5 GP seleciona data e horário. 6 Sistema **atualiza a agenda** e **cria um passeio**. 7 Sistema busca **um recurso de cada tipo**, reserva-os e apresenta. 8 Pede confirmação. 9 GP confirma. 10 Apresenta o passeio criado. Pós: passeio criado e recursos atualizados. **Extensões:** 1. tipos sem recurso disponível (**passo 4** [sic]) → apresenta tipos não disponíveis e encerra; 2. GP não confirma (passo 8) → encerra. Inclusões: (preencher).
**Diagrama de classes parcial dado:** Roteiro 1 —tem— 1 Agenda · Roteiro 1 —tem— 1..n Passeio · Passeio 1 —tem— 0..1 Veículo / 0..1 Guia / 0..1 Motorista · Roteiro 1..n —tem— 1..n Ponto encontro · Roteiro 1..n —tem— 1..n Ponto turístico.

**Q1.3 Tabela 1 (1,5) — GABARITO:** lista só **Roteiro, Agenda, Passeio, Veículo, Guia, Motorista** (coluna de responsabilidade em branco no gabarito; o :Controle aparece no DS mas não na tabela — incluí-lo não deve custar ponto). Responsabilidades (escritas pelo guia a partir das mensagens):
| Nome | Responsabilidade |
|---|---|
| Roteiro | Busca as datas disponíveis na sua agenda, ocupa a data escolhida, **cria o passeio** e pede a alocação (ou liberação) dos recursos |
| Agenda | Guarda as datas e horários do roteiro: devolve a lista de datas disponíveis e ocupa a data escolhida |
| Passeio | Representa o passeio criado; **aloca** veículo, motorista e guia e, se preciso, **libera** os recursos |
| Veículo | Aloca um veículo disponível do tipo pedido e devolve o id (ou "não existe"); libera quando pedido |
| Motorista | Aloca um motorista disponível e devolve o id (ou "não existe"); libera quando pedido |
| Guia | Aloca um guia disponível e devolve o id (ou "não existe"); libera quando pedido |
| (:Controle) | (opcional) classe de controle: recebe o pedido do GP, conversa com ele e delega ao Roteiro |
Não participam: Ponto turístico, Ponto de encontro (caso de uso usa o roteiro pronto), "Sistema", IARoteiro.

**Q1.4 Diagrama de sequência (3,5) — GABARITO (transcrito da Figura 1 "uma versão")**
Linhas de vida (esq.→dir.): **:Controle, Roteiro, Agenda, [Passeio — criado no meio], Veículo, Motorista, Guia**. O **GP não tem caixa** — só as setas entrando/saindo pela esquerda do :Controle. Respostas tracejadas.
1. (GP) → :Controle: **criar passeio**
2. :Controle → (GP): **solicitar dados** · (GP) → :Controle: **dados** (tracejada)
3. :Controle → Roteiro: **buscar data disponível** → Roteiro → Agenda: **buscar data disponível** → Agenda ⇢ Roteiro: **lista de datas disponíveis** → Roteiro ⇢ :Controle: **lista de datas disponíveis**
4. :Controle → (GP): **solicitar seleção** · (GP) ⇢ :Controle: **data selecionada**
5. :Controle → Roteiro: **criar passeio** → Roteiro → Agenda: **ocupar data** (retorno sem rótulo)
6. Roteiro → **Passeio: criar** (seta tracejada até a caixa Passeio, que nasce nessa altura = criação de objeto)
7. Roteiro → Passeio: **alocar recursos** → Passeio → Veículo: **alocar veículo** ⇢ **idVeiculo/não existe** → Passeio → Motorista: **alocar motorista** ⇢ **idMotorista/não existe** → Passeio → Guia: **alocar guia** ⇢ **idGuia/não existe** → Passeio ⇢ Roteiro (retorno sem rótulo)
8. **ALT externo** — operando **[tem recursos]**: Roteiro ⇢ :Controle **passeio criado** → :Controle → (GP) **pedir confirmação** → (GP) ⇢ :Controle **resposta**
   - **ALT interno** — **[confirma]**: :Controle → (GP) **apresentar m1**
   - **[não confirma]**: :Controle → Roteiro **não confirma** → Roteiro → Passeio **liberar recursos** → quadro **"Liberar recursos"** (cobre Passeio..Guia — referência/diagrama nomeado) → :Controle → (GP) **apresentar m2**
   - operando **[faltam recursos]** (extensão 1): Roteiro → Passeio **liberar recursos** → quadro **"Liberar recursos"** → Roteiro ⇢ :Controle **passeio sem recursos** → :Controle → (GP) **apresentar m3**
**Mensagens do sistema (listadas FORA do diagrama):** **m1**: passeio criado com sucesso · **m2**: criação do passeio cancelado pelo ator · **m3**: não existem recursos de tipos solicitados.

**Lições do gabarito para o DS:**
- **Delegação em cadeia** seguindo as associações do diagrama de classes: o :Controle fala só com o ator e com o **Roteiro**; o Roteiro fala com a Agenda e **cria** o Passeio; o **Passeio aloca** os recursos (Passeio tem Veículo/Motorista/Guia). Quem tem a associação é quem manda a mensagem.
- Quem **cria** o objeto é quem o "possui" (Roteiro 1—1..n Passeio).
- Extensões viram **ALT aninhados**; a falta de recursos é tratada **depois da alocação** (passo 7), não no passo 4 → anotar como hipótese.
- Nas saídas alternativas, **liberar os recursos já alocados** (evita recursos presos), usando um quadro de referência "Liberar recursos".
- Mensagens ao ator escritas como **"apresentar mX"** com a lista de mX à parte.
- Retornos tracejados com o resultado ("idVeiculo/não existe").

### Q2 — "Cadastrar roteiro" (MVC + camadas)
Atores: ET, IARoteiro · 1 ET solicita cadastro. 2 Sistema solicita pontos turísticos e de encontro. 3 ET fornece. 4 Sistema solicita geração ao IARoteiro. 5 IARoteiro analisa, gera e devolve. 6 Sistema apresenta resultado e pede confirmação. 7 ET confirma. 8 Sistema armazena e apresenta "cadastro realizado". Extensões: dados não configuram roteiro (passo 5) → mensagem com motivos, volta ao 2; ET não confirma (passo 7) → volta ao 2. (No gabarito a numeração saiu 9–16 e extensões 3–4 — erro de formatação.)

**Q2.1 Tabela 1 MVC — GABARITO:**
| View (IHC) | Controller | Model |
|---|---|---|
| Cadastro de roteiro com pontos turísticos e pontos de encontro | **Controller 1** | **Cadastrador de roteiro** |
| Tela de roteiro final | | **Solicitador de roteiro para IA rot** (IARoteiro) |
| Msg de cadastro realizado | | **Gerador de roteiro** |
→ **O Model do gabarito são MÓDULOS COM NOME DE FUNÇÃO** (Cadastrador, Solicitador, Gerador), **não entidades** (Roteiro, Pontos). Controller com nome genérico ("Controller 1"). Não há tela para "roteiro não gerado" (incluí-la é boa hipótese). O IARoteiro não é classe; quem fala com ele é o Solicitador.

**Q2.2 Tabela 2 — GABARITO:**
| Apresentação | Lógica de Negócios | Persistência |
|---|---|---|
| Tela de cadastro roteiro | Cadastrador de Roteiros | Armazenador do cadastrador |
| Tela de gerador de roteiro | Solicitador de roteiros | (vazio — não guarda dados) |
| | Gerador de Roteiro | Armazenador de roteiros |
→ Persistência com nome **"Armazenador de/do X"**, um por módulo que guarda dados. O Controller não aparece na Tabela 2 (só na figura).

**Q2.3 Figura 2 — GABARITO ("uma possível versão"):** dois blocos, **Cliente (Front)** e **Servidor (Backend)**, cada um com 3 faixas (Apresentação / Lógica de Negócios / Persistência), ligados por **barramento** (seta horizontal dupla embaixo, com setas verticais de cada lado).
| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | Tela de Cadastro de Roteiro; Tela de Gerador de Roteiro | (vazia) |
| Lógica de Negócios | **Controlador**; **Gerador de Roteiro** | **Cadastrador de Roteiro**; **Solicitador de Roteiro** |
| Persistência | **Armazenador de Roteiros** | **Armazenador cadastrador**; **Interface Comm. IARoteiro** |
→ Diferente do slide 8 do Ex. 6: o gabarito põe **um módulo de negócio (Gerador) e seu armazenador no cliente**, e a **interface de comunicação com o IARoteiro na persistência do servidor**. Pôr todos os módulos no servidor (como o slide 8) é alternativa justificável — anote.

### Armadilhas (2025, com o gabarito)
Extensão 1 no passo errado (gabarito trata após alocação — anotar) · "Inclusões: (preencher)" — preencher ("não há") · "Sistema" como linha de vida · ator falando com entidades · classes que não participam (pontos) · IARoteiro como classe do SCT · passo interno virando tela · elemento em duas camadas · entregar só tabelas sem figura · **esquecer de liberar recursos nas saídas alternativas** · achar que é o :Controle que cria o Passeio (no gabarito é o **Roteiro**).

### Rubrica de autocorreção (guia, a partir do gabarito)
1.3: Roteiro/Agenda/Passeio (0,5); Veículo/Motorista/Guia (0,4); responsabilidades (0,4); sem pontos/"Sistema" (0,2). 1.4: ator só fala com :Controle (0,4); Roteiro consulta Agenda e datas chegam ao GP (0,5); ocupa data e cria Passeio (0,5); alocação dos 3 recursos com id/"não existe" (0,6); fragmento faltam recursos + liberar + m3 (0,5); fragmento não confirma + liberar + m2 (0,5); confirma + m1 e hipótese da ext. 1 (0,5). 2.1: telas do ET (0,5); um Controller (0,4); Model com módulos de função sem IARoteiro como classe (0,6). 2.2/2.3: telas na apresentação, cadastrador/solicitador/gerador na lógica (0,8); armazenadores para módulos com dados (0,7); figura cliente/servidor com 3 camadas ligados (0,9); comunicação com IARoteiro representada (0,6).

### Quiz certo/errado (2025)
IARoteiro é classe do Model → **E** · extensão 1 cita passo 4 mas faz sentido no 7 → **C** · Controller e Model na lógica de negócios → **C** (no gabarito o Controlador fica na lógica do cliente) · as duas extensões aparecem como fragmentos → **C** (dois ALT aninhados) · no gabarito é o :Controle que cria o Passeio → **E** (é o Roteiro) · GP envia mensagens direto a Agenda e Passeio → **E** · pontos turísticos participam do DS → **E** · cada passo gera uma tela → **E** · BD pode ficar na lógica junto do módulo → **E** · "Inclusões" pode ficar em branco → **E**.

---

# PARTE A — P3

(Fonte: guia de estudo, módulos P3·01, P3·02, P3·03. Inclui conteúdo de elementos interativos extraído do HTML: passos dos diagramas de sequência, DTE, treinos com gabarito.)

---

## P3·01 — Integração de Modelos (13ª aula, 21/10/2026 · Selma Melnikoff, Jorge Risco Becerra)

Ideia: cada módulo anterior estudou um modelo isolado com sistema diferente; esta aula pega **um único sistema — a boia meteorológica** — e mostra os **cinco modelos básicos** lado a lado: atividades (processo de negócio), casos de uso (funções), classes (estrutura), interação (colaboração), estados (comportamento). "Mesmo sistema, cinco vistas que precisam concordar entre si."

### Os modelos básicos e o que cada um descreve
- Os principais modelos são **seis**: casos de uso, classes, interação, estados, atividades e **deployment**. O slide "Modelos Básicos" descreve cinco — o de deployment (implantação) fica fora do exemplo.

| Modelo | Descreve… | Na boia |
|---|---|---|
| Casos de Uso | as funções do sistema a partir da necessidade dos usuários | relógio, navio e náufrago; 6 casos de uso |
| Classes | a estrutura do sistema através das classes | controle no centro; sensores especializados |
| Interação | o funcionamento do sistema através da interação entre objetos das classes | "Varrer sensor" e "Enviar dados de 60 segundos" |
| Estados | o comportamento de um sistema ou de parte do sistema | repouso, TX 60seg, TX 24h, suspensa, TX SOS |
| Atividades | as operações do diagrama de sequência, quando necessário; o processo de negócio que envolve a boia | raias Ambiente · Boia · Navio · Náufrago |

### Uso dos modelos básicos da UML
- As **funções** alimentam o Modelo de Casos de Uso; as **classes**, o Modelo de Classes; os dois juntos alimentam o **Modelo Dinâmico** (interação entre objetos). **funções + classes → interação**.
- Funcionamento do sistema: a execução de uma função passa por objetos de várias classes (Classe 1 → 2 → 3 → 4). "A funcionalidade de um sistema orientado a objetos resulta da **colaboração entre objetos**" — por isso os modelos precisam ser integrados. **Uma função = uma colaboração.**

### Exemplo: a boia meteorológica (mesmo estudo de caso do P1·02)
Navios precisam de dados meteorológicos para navegação — temperatura do ar, temperatura da água, velocidade do vento e localização do ponto. O sistema do navio coleta, processa e usa. Boias distribuídas no mar, cada uma com sua área de abrangência: coletam dados da região, processam e transmitem aos navios. Também emitem **pedido de socorro** quando uma **chave** nela instalada é acionada por um **náufrago**.

**Funções da boia (6):**
1. Coleta os dados de velocidade do vento, temperaturas do ar e da água, e localização.
2. Envia para os navios a cada 60 segundos.
3. Envia dados das últimas 24 h, se solicitado pelo navio.
4. Envia mensagens de pedido de socorro, se acionada pelo náufrago.
5. Ativa ou desativa a mensagem de pedido de socorro.
6. Acende ou apaga a luz vermelha da boia.

- Quem definiu esses dados: engenheiros de sistema, especialistas em meteorologia e analistas de requisitos. O conhecimento do uso da boia e de suas funções permite elaborar os modelos do software.
- **Os modelos descrevem a solução adotada**: não existe "o" modelo da boia; outra solução teria outras classes e outros estados.

### Modelo 1 · Diagrama de atividades (processo de negócio)
- Modelo mais externo: processo de negócio que envolve a boia. Slide mostra só o esqueleto: **4 raias** — **Ambiente, Boia, Navio, Náufrago** — com "nuvens" no lugar das atividades ("Atividades do Ambiente", "da Boia", etc.).
- **Por que o Ambiente é participante**: não é ator do Modelo de Casos de Uso (não aciona função nenhuma), mas no processo de negócio é quem **produz o que é medido** (vento, temperaturas). Diagrama de atividades de negócio mostra **todos os participantes do processo**; o de casos de uso, **só quem interage com o sistema**.
- O slide não detalha as atividades de cada raia.

### Modelo 2 · Casos de uso — 3 atores, 6 casos de uso
- Cor do caso de uso = cor do ator que o dispara: **rosa = relógio**, azul = navio, amarelo = náufrago.
- **O relógio é ator** — o tempo aciona funções (como no exercício do SGRB).

| Função | Caso de uso · ator(es) |
|---|---|
| 1 · coleta os dados | **varrer sensores** · relógio |
| 2 · envia a cada 60 s | **enviar dados 60 seg** · relógio → navio |
| 3 · envia últimas 24 h | **enviar dados 24 h** · navio |
| 4 · envia pedido de socorro | **enviar mensagem SOS** · náufrago → navio |
| 5 · ativa/desativa SOS | **desligar mensagem SOS** · navio |
| 6 · acende/apaga luz | **comandar luz vermelha** · navio |

- Casos com dois atores: em "enviar dados 60 seg" **dispara o relógio, recebe o navio**; em "enviar mensagem SOS" **dispara o náufrago (pela chave), recebe o navio**.
- O slide escreve "desliga" e "desligar" mensagem SOS — é o mesmo caso de uso.

### Modelo 3 · Classes — um controle no centro de tudo
Classes: **transmissor, receptor, mensagem, controle, histórico, dado meteorológico, luz, chave, relógio, sensor** (+ subclasses **temp. ar, temp. água, veloc. vento, localiz.**).
- **controle** ligado a quase todas as outras — papel de classe de controle (módulo 07) levado ao sistema inteiro. Nomes de associações são **verbos que antecipam as mensagens** dos diagramas de sequência.

Associações (redesenho do slide):
| Associação | Entre |
|---|---|
| pede envio | mensagem — transmissor |
| recebe | receptor — mensagem |
| recebe/envia/pede | mensagem — controle |
| envia/armazena dados/pede | controle — histórico |
| comanda | controle — luz |
| aciona | controle — chave |
| aciona | controle — relógio |
| varre | controle — sensor |
| **agregação** (losango vazio no histórico) | histórico (todo) ◇— dado meteorológico (parte) |
| **herança** | temp. ar, temp. água, veloc. vento, localiz. → sensor |

- No slide cada sensor tem seu próprio triângulo (notação equivalente à seta compartilhada). **O slide não traz multiplicidades.**
- **relógio**: ator no MCU **e** classe no Modelo de Classes, acionado pelo controle (mesma distinção "Cliente ator × Cliente classe" do módulo 08).
- **chave**: o náufrago **não vira classe**; o que entra no software é a chave que ele aciona. A interface com o mundo externo é o **dispositivo, não a pessoa**.
- **transmissor, receptor, luz, sensor**: comunicação com o exterior — papel de **fronteira com dispositivos** (classe que implementa protocolo), classificação do módulo 07.

### Modelo 4 · Interação — dois diagramas de sequência (casos de uso rosa, disparados pelo relógio)
- Objetos **anônimos** (`: relógio`, `: controle`…) — **exceto o transmissor, nomeado `TX : transmissor`**. O primeiro usa quadro **`rep`** (repetição).

**"Varrer sensor"** — objetos `: relógio`, `: controle`, `: sensor`, `: histórico`:
1. Evento temporal: **fim de 10 seg** — relógio avisa o controle (relógio é ator de "varrer sensores" e aparece como objeto porque também é classe).
2. Quadro **rep**: controle → sensor **pedir dado** (associação *varre* virando mensagem).
3. controle → histórico **armazenar dado** (associação *envia/armazena dados/pede*). O histórico agrega os dados meteorológicos.
- O rep = quadro de iteração (loop do módulo 10): a cada fim de 10 s o controle repete o par pedir/armazenar — pela descrição, para cada grandeza medida.

**"Enviar dados de 60 segundos"** — objetos `: relógio`, `: controle`, `: histórico`, `: mensagem`, `TX : transmissor`:
1. relógio → controle: **fim_60seg**.
2. controle → histórico: **enviar dados 60 seg** (quem guarda os dados é o histórico).
3. histórico → mensagem: **montar mensagem**.
4. mensagem → TX: **transmitir mensagem** (associação *pede envio*). No DTE, a boia está em **TX 60seg**.
5. TX → mensagem: **fim TX da mensagem** — **não é retorno tracejado**: é mensagem nova, de aviso.
6. mensagem → histórico: **fim TX**. No DTE corresponde ao evento **fim TX 60seg**, que volta ao repouso.
- Resumo: relógio → controle → histórico → mensagem → transmissor, e o término volta.

### Modelo 5 · Estados — DTE da transmissão da boia
(O slide não nomeia a classe.) Responde o que os DS não respondem: **o que acontece quando dois pedidos se cruzam**.

Estados: **repouso, TX 24h, TX 24h suspensa, TX 60seg, TX SOS**. Eventos: pedido 60seg, fim TX 60seg, pedido 24h, fim TX 24h, pedido SOS, fim SOS.

| Estado atual | Evento | Próximo estado |
|---|---|---|
| repouso | pedido 24h | TX 24h |
| repouso | pedido 60seg | TX 60seg |
| TX 24h | fim TX 24h | repouso |
| TX 24h | pedido 60seg | TX 24h suspensa |
| TX 24h | pedido SOS | TX SOS |
| TX 24h suspensa | fim TX 60seg | TX 24h (retomada) |
| TX 24h suspensa | pedido SOS | TX SOS |
| TX 60seg | fim TX 60seg | repouso |
| TX 60seg | pedido SOS | TX SOS |
| TX SOS | fim SOS | repouso |

- **Prioridades**: pedido 60seg durante TX 24h **suspende** a de 24 h, retomada no fim TX 60seg. Pedido SOS leva a TX SOS **a partir de qualquer estado de transmissão**. De TX SOS só se sai por **fim SOS → repouso** — a transmissão de 24 h interrompida **não é retomada**.
- **Lacunas**: o slide **não desenha estado inicial** (simulação começa em repouso). **Não há transição para pedido 24h em TX 60seg, nem para pedido 60seg em TX SOS** → esses eventos não causam transição nesses estados (nada muda). Se o pedido devesse ser guardado para depois, isso teria de ser modelado — pergunta que só aparece ao desenhar o DTE. (nota: pelo simulador, também não há transição de pedido 24h em TX 24h/suspensa/SOS, nem pedido SOS em repouso.)

### A integração — uma função atravessando os cinco modelos
"Integrar os modelos é conseguir seguir uma mesma função por todos eles, **sem contradição**." Exemplo: função 2 (envia a cada 60 s):

| Modelo | Pergunta | Na função 2 |
|---|---|---|
| CU | quem e o quê | enviar dados 60 seg: disparado pelo relógio, recebido pelo navio |
| CL | com que estrutura | relógio, controle, histórico, mensagem, transmissor; associações aciona, envia/armazena/pede, recebe/envia/pede, pede envio |
| IN | em que ordem | fim_60seg → enviar dados 60 seg → montar mensagem → transmitir mensagem → fim TX da mensagem → fim TX |
| ES | em que situação | estado TX 60seg, alcançado por pedido 60seg, deixado por fim TX 60seg — prioridade sobre TX 24h |
| AT | em que processo | parte das atividades da Boia que entregam dados ao Navio; serviria para detalhar operação complexa do DS |

**As costuras entre modelos:**
- **Associação → mensagem**: se dois objetos trocam mensagens, as classes precisam estar associadas ("controle envia/armazena dados/pede histórico" permite enviar dados 60 seg).
- **Mensagem → operação**: cada mensagem recebida é uma operação da classe receptora (módulo 11): histórico precisa de *enviar dados 60 seg* e *armazenar dado*; mensagem, de *montar mensagem*.
- **Mensagem → evento**: mensagens de término (fim TX da mensagem, fim TX) não são retornos tracejados; são avisos que no DTE aparecem como **eventos de fim de transmissão**.
- **Ator → classe**: relógio, ator do caso de uso, é classe acionada pelo controle.

### Treino "Qual modelo responde?" (gabarito)
| Pergunta | Modelo | Justificativa |
|---|---|---|
| Quem, fora da boia, provoca ou recebe cada função? | Casos de Uso | atores e ligações: relógio, navio, náufrago |
| Que objetos a boia precisa ter e como se relacionam (histórico agrega dados)? | Classes | estrutura: classes, associações, agregação, herança |
| Em que ordem controle, histórico, mensagem e transmissor trocam mensagens para enviar dados de 60 s? | Interação | ordem temporal: DS "Enviar dados de 60 s" |
| O que acontece se chega pedido de 60 s enquanto transmite 24 h? | Estados | TX 24h → TX 24h suspensa |
| Como ambiente, boia, navio e náufrago participam do processo de negócio? | Atividades | raias |
| Funções da boia do ponto de vista de quem interage? | Casos de Uso | definição do MCU |
| Os 4 sensores compartilham parte comum? | Classes | herança de *sensor* |
| A cada 10 s o controle pede dado a cada sensor e armazena no histórico, repetidamente | Interação | DS com quadro de repetição "Varrer sensor" |
| Detalhar a lógica interna de operação complexa do DS | Atividades | atividades descrevem operações do DS quando necessário (detalha o foco de controle) |
| Depois de SOS, a boia volta a transmitir os dados de 24 h interrompidos? | Estados | não: fim SOS → repouso |

### Quiz — revisão ativa (P3·01)
1. **Principais modelos e o que descrevem?** Casos de uso, classes, interação, estados, atividades (+ deployment). CU: funções a partir da necessidade dos usuários; Classes: estrutura; Interação: funcionamento via interação entre objetos; Estados: comportamento de sistema ou parte; Atividades: operações do DS quando necessário e processo de negócio. Sexto = deployment.
2. **Funções da boia?** As 6 listadas acima.
3. **Atores e por que o relógio é um deles?** Relógio, navio, náufrago. Varrer sensores e enviar a cada 60 s não são pedidos por ninguém: acontecem por passagem do tempo; relógio é o agente externo que os aciona. Navio pede 24 h, comanda luz e desliga SOS; náufrago aciona SOS.
4. **Relacionamentos especiais no DC?** Herança em sensor (4 subclasses); agregação histórico ◇ dado meteorológico. Demais: associações nomeadas a partir do controle (comanda, aciona, varre, envia/armazena dados/pede, recebe/envia/pede).
5. **O que o quadro "rep" representa?** Repetição (loop): a cada fim de 10 s, repete pedir dado/armazenar dado — para cada grandeza.
6. **Sequência "Enviar dados de 60 s"?** relógio→controle fim_60seg; controle→histórico enviar dados 60 seg; histórico→mensagem montar mensagem; mensagem→TX transmitir mensagem; TX→mensagem fim TX da mensagem; mensagem→histórico fim TX.
7. **Pedido de 60 s durante 24 h? E SOS?** 60 s suspende a de 24 h (TX 24h suspensa; fim TX 60seg volta a TX 24h). SOS em TX 24h, suspensa ou TX 60seg → TX SOS; fim SOS → repouso.
8. **Por que Ambiente está no DA e não no DCU?** Participa do processo de negócio (produz grandezas medidas), mas não interage com o sistema (é medido pelos sensores, não aciona funções).
9. **O que é estarem integrados?** Uma mesma função pode ser seguida por todos, sem contradição: cada CU é realizado por objetos de classes do modelo (associadas para trocar mensagens); cada mensagem é operação do receptor; estados e eventos correspondem a mensagens/situações dos DS; processo de negócio explica de onde vêm as funções. Mesma solução de pontos de vista diferentes.

---

## P3·02 — Projeto de Software (14ª aula, 03/11/2026 · Selma Melnikoff, Jorge Risco Becerra · exemplo: Sistema de Gerência de Hotel)

Até aqui, os modelos descreveram **o que** o sistema faz. A fase de projeto pega esses modelos e acrescenta o que falta para construir: partes físicas do software, interfaces com o mundo externo e organização do banco de dados. "**análise = o quê · projeto = como construir**". Projeto = os modelos da análise, com foco na implementação: arquitetura (estrutura do software), componentes (algoritmos e estruturas de dados), interface (usuários, sistemas, equipamentos), dados (organização do BD).

### Onde estamos: 3ª das 6 atividades típicas (P1·01)
1 Levantamento de requisitos → 2 **Análise** (funções, dados e comportamento) → 3 **Projeto** (arquitetura, componentes, interfaces, BD, algoritmos, estruturas de dados) → 4 Implementação (gerar códigos) → 5 Testes → 6 Implantação.

### O que é o projeto de software (definição)
- **Um processo iterativo em que os requisitos são traduzidos para outros modelos, mais adequados para a construção do sistema.**
- **Complementa** os modelos do levantamento e da análise de requisitos **com foco na implementação — não os substitui**.
- Finalidade: chegar a **um conjunto de informação mais adequado para implementar**.
- **Entradas**: requisitos de usuários, necessidades de negócio, modelos já construídos → atividades de projeto → **saída**: o sistema (a descrição que a implementação vai seguir).

### O que os modelos de análise não consideram (3 grupos → atividades)
| Grupo | Pergunta | → Atividade |
|---|---|---|
| Estruturação do software (partes físicas) | Como é a parte física? Como distribuir as partes do modelo (classes, casos de uso) em partes físicas? | projeto de arquitetura e de componentes |
| Interação com usuário, outros sistemas e equipamentos (mundo externo) | Como definir a forma de interação — telas, mensagens, protocolos? | projeto de interface |
| Banco de dados (persistência) | Como organizar os dados para manipulação (acesso e atualização) eficiente? | projeto de dados |

### Quatro atividades de projeto e seus produtos
(Slide de atividades típicas lista 3 itens — arquitetura e componentes juntos; o seguinte separa em 4.)
| # | Atividade | Definição | Produto |
|---|---|---|---|
| 01 | Projeto de arquitetura | Define a estrutura do software e a distribuição das funções nos seus componentes | estrutura de software |
| 02 | Projeto dos componentes | Detalha o conteúdo dos componentes em descrições mais próximas da implementação | lógica (algoritmos) e estrutura de dados |
| 03 | Projeto de interface | Descreve a interação do software com usuários, outros sistemas e equipamentos | dados de entrada e saída, telas, dinâmica da interação |
| 04 | Projeto de dados | Transforma o modelo de dados da análise em estruturas de banco de dados | organização do banco de dados |

### Que modelo de análise alimenta que atividade (matriz)
| Atividade | Casos de uso | Classes | Interação (DS) | Estados (DTE) |
|---|---|---|---|---|
| Arquitetura | identificam os **subsistemas** | **preenchem os subsistemas**; definem **componentes por afinidade** | — | — |
| Componentes | — | **decompor classe de análise em classes de projeto** ou **agrupar classes em componentes** | **identificar métodos** das classes (cada mensagem recebida é operação) | **identificar métodos** (eventos e ações) |
| Interface | **visão inicial da IHC** | **classes de interface → interfaces com sistemas externos** | **base do projeto da IHC** ou **revisão** dela | **navegação de telas** |
| Dados | **entender o uso de dados** | **classes persistentes → dados do BD** (organizados para acesso/atualização eficientes) | — | — |

- Slide avisa: **não é a única forma** de associar modelos às atividades.
- Regularidades: **classes alimentam as 4 atividades**; **modelos dinâmicos (interação e estados) só entram em componentes e interface** (atividades que lidam com comportamento). Casos de uso **não** aparecem em componentes.

### Por que projetar antes de codificar
- A fase de projeto detalha os modelos de análise incorporando dados necessários para implementar: **padrão de arquitetura, ambiente de execução, gerenciador de BD, linguagens, bibliotecas, estruturas de dados, algoritmos…**
- Os modelos podem ser **avaliados antes da implementação** — **corrigir modelo é mais barato que corrigir código**.
- **Produtos gerados**: modelos que representam arquitetura, interfaces, componentes e organização de dados — **um produto por atividade**.
- **Avaliação dos modelos procura**: (1) erros, inconsistências e omissões; (2) soluções alternativas; (3) viabilidade da implementação em relação às restrições, ao tempo e ao custo.

### Características de um bom projeto
- **Requisitos**: incorporar **todos os explícitos** do modelo de análise e **acomodar os implícitos** do cliente (não escritos, ex.: "sem erros residuais", "intuitivo para uso").
- **Completude**: visão completa de **funções, dados e comportamento**, para permitir a implementação.
- **Legibilidade**: guia legível e compreensível para quem **gera código, testa e dá suporte**.

### Guias para qualidade (11) — o produto deve…
| # | O produto deve… | Liga-se a |
|---|---|---|
| 1 | ter estrutura criada com estilos ou padrões reconhecíveis (arquitetura) | padrão de arquitetura |
| 2 | ser composto por componentes com boas características de projeto | independência funcional |
| 3 | permitir implementação evolucionária | modularidade |
| 4 | ter facilidades para implementação e teste | modularidade |
| 5 | ter representações próprias para dados, arquitetura, interfaces e componentes | as quatro atividades |
| 6 | usar notações que comunicam efetivamente o seu significado | modelos (UML) |
| 7 | ter estrutura modular, com partições lógicas em elementos ou subsistemas | modularidade |
| 8 | conduzir a componentes com características funcionais independentes | independência funcional |
| 9 | resultar em estruturas de dados apropriadas para as classes e com padrões de dados reconhecidos | projeto de dados |
| 10 | apresentar soluções que reduzam as conexões entre componentes e com o ambiente externo | acoplamento baixo |
| 11 | ser derivado da análise de requisitos por um método repetível | rastreabilidade com a análise |
(A coluna "Liga-se a" é do guia; o slide diz só "vai ser explicado adiante".)

### Os seis conceitos de projeto
Vários existem na programação e são usados intuitivamente; objetivo: reconhecê-los e usá-los conscientemente. **Seis: abstração e refinamento, arquitetura, padrão de arquitetura, modularidade, ocultamento de informação, independência funcional.**

**1 · Abstração e refinamento**
- **Abstração**: definir o nível de detalhes relevantes para cada contexto considerado. A solução de um problema é obtida através de vários níveis de abstração.
- **Refinamento**: incorporar detalhes ao longo desses níveis — "descer a pirâmide".
- Pirâmide (hotel): **Funções** (visão macroscópica; ex.: "reservar quartos", "registrar as despesas da estadia"; poucos detalhes, sem estrutura interna) → **Casos de uso** (detalham funções do ponto de vista dos atores; ex.: "Reservar quarto" com eventos, pré-condições, sequência de passos atendente–sistema) → **Classes** (elementos básicos que permitem executar os CU; ex.: Cliente, Quarto, Ocupação, Boleto, Conta, Despesa, TipoDespesa — módulo P1·11).
- Os diagramas também são abstrações: cada um fornece uma visão específica (estrutura, colaboração, comportamento), deixando o resto de fora.

**2 · Arquitetura**: **a estrutura ou organização dos componentes de software, a forma de interação entre eles e a estrutura de dados que eles usam** (componentes + interação + dados). Len Bass et al.: a arquitetura é **o produto de desenvolvimento que dá o maior retorno de investimento em qualidade, cronograma e custo**.

**3 · Padrão de arquitetura**: **uma organização reconhecida de elementos de arquitetura para resolver problemas particulares**. Vêm da **experiência**: organizações que se mostraram úteis em domínios específicos. Exemplos: **camadas · cliente-servidor · MVC** (estudados no P3·03).

**4 · Modularidade**: forma como o software é organizado em **componentes separados e identificáveis, integrados para satisfazer os requisitos**. Quatro contribuições:
1. **Planejamento** — plano de desenvolvimento montado em função dos componentes.
2. **Mudanças** — com componentes bem definidos, grande parte das mudanças tende a ficar **confinada em poucos componentes**.
3. **Teste e depuração** — por componente.
4. **Manutenção** — manter = mudanças + teste + depuração; a organização por componentes ajuda as três.

**5 · Ocultamento de informação**: módulos especificados e projetados de modo que a informação contida — **algoritmo e dados** — fique **inacessível para os módulos que não precisam dela**. Exemplo do slide: **a classe**. Benefício aparece quando os módulos precisam ser **alterados durante o teste ou a manutenção**. Ilustração: classe **Conta** (− valorTotal, − despesas; + registrarDespesa(), + consultarTotal()) — quem usa vê só operações públicas; se a forma de guardar despesas mudar, nada fora da Conta muda.

**6 · Independência funcional**: obtida desenvolvendo **módulos com função única**, evitando interação excessiva com outros. Avaliada por dois critérios:
- **Coesão** — o módulo realiza uma tarefa com pouca interação com outros. **Deve ser alta.**
- **Acoplamento** — a interconexão com outros módulos. **Deve ser baixo.**
- Figura: acoplamento alto (M1–M4 todos ligados, **6 conexões**: mudar M1 pode afetar todos; nenhum testável sozinho) × coesão alta/acoplamento baixo (cada grupo faz uma coisa só e conversa com o outro por **uma única ligação**).

### Treino "Que atividade de projeto é essa?" (hotel, gabarito)
| Decisão | Atividade | Por quê |
|---|---|---|
| Subsistema de reservas e outro de faturamento | Arquitetura | CU identificam subsistemas |
| Algoritmo que calcula valor total da Conta | Componentes | algoritmo do componente |
| Telas da reserva e ordem de passagem do atendente | Interface | telas e dinâmica (navegação pode virar DTE) |
| Organizar tabelas Cliente, Quarto, Ocupação para busca rápida | Dados | acesso/atualização eficientes |
| Formato das mensagens com o sistema do banco que emite boletos | Interface | interface com outro sistema (classe de interface Boleto) |
| Decompor a classe de análise Ocupação em duas classes de projeto | Componentes | decomposição de classe de análise |
| Distribuir funções entre componentes e definir como interagem | Arquitetura | definição de projeto de arquitetura |
| Transformar classes persistentes em estruturas de BD | Dados | definição de projeto de dados |
| Escolher estrutura de dados (lista, mapa…) em que a Conta guarda despesas | Componentes | estrutura de dados interna |
| Usar DS para descobrir métodos da classe Quarto | Componentes | DS/DTE identificam métodos |

### Treino "Qual conceito está sendo aplicado?" (gabarito)
| Situação | Conceito |
|---|---|
| Atributos da Conta só alteráveis pelas operações da própria Conta | Ocultamento de informação |
| Começar pelas funções, detalhar em CU, só depois classes | Abstração e refinamento |
| Módulo de reservas só faz reservas e conversa com pouquíssimos módulos | Independência funcional |
| Adotar MVC, conhecido por funcionar bem em aplicações interativas | Padrão de arquitetura |
| Dividir em componentes separados e identificáveis para planejar e testar por partes | Modularidade |
| Definir organização dos componentes, interação e estrutura de dados que usam | Arquitetura |
| Mudança no cálculo da diária ficou confinada a um único componente | **Modularidade** (armadilha: ocultamento e independência ajudam, mas a contribuição listada é da modularidade) |
| Avaliar se cada módulo faz uma única tarefa e quantas conexões tem | Independência funcional (coesão/acoplamento) |
| Usar estrutura já útil em domínio específico em vez de inventar | Padrão de arquitetura |
| Decidir o que entra e o que fica fora de um diagrama | Abstração e refinamento |
| "Produto que dá maior retorno em qualidade, cronograma e custo" | Arquitetura (Len Bass) |

### Quiz — revisão ativa (P3·02)
1. **Papel da fase de projeto?** Traduzir requisitos em modelos adequados para construir; processo iterativo que complementa os modelos de levantamento/análise com foco na implementação; chegar a informação mais adequada para implementar (arquitetura, componentes, interfaces, BD, algoritmos, estruturas de dados).
2. **Atividades típicas?** Arquitetura (estrutura + distribuição das funções nos componentes), Componentes (algoritmos e estruturas de dados), Interface (usuários, outros sistemas, equipamentos), Dados (modelo de dados da análise → estruturas de BD).
3. **O que os modelos de análise não consideram?** Partes físicas; interação com mundo externo; banco de dados.
4. **Onde os CU são usados?** Arquitetura (subsistemas), interface (visão inicial da IHC), dados (uso de dados). **Não** em componentes.
5. **Quais modelos identificam métodos e em que atividade?** DS e DTE · projeto de componentes. Modelo de Classes permite decompor classe de análise ou agrupar em componentes.
6. **DTE no projeto de interface?** Navegação de telas: cada tela é um estado; ações do usuário são eventos. Também entram CU (visão inicial), DS (base/revisão da IHC), classes de interface (sistemas externos).
7. **Por que avaliar antes de implementar?** Corrigir modelos é mais barato; procura erros/inconsistências/omissões, alternativas, viabilidade (restrições, tempo, custo).
8. **Explícitos × implícitos?** Explícitos: no modelo de análise (incorporar todos); implícitos: do cliente, não escritos (acomodar) — ausência de erros residuais, facilidade de uso.
9. **Abstração × refinamento?** Abstração escolhe o nível de detalhe; refinamento desce de nível. Hotel: funções → CU → classes.
10. **Coesão e acoplamento?** Coesão alta, acoplamento baixo; avaliam independência funcional; confinam mudanças, facilitam teste e manutenção.
11. **Ocultamento de informação?** Esconder algoritmo e dados de quem não precisa; exemplo: classe; benefício quando módulos são alterados no teste ou manutenção.

---

## P3·03 — Projeto de Arquitetura de Software (15ª aula, 09/11/2026 · Jorge Risco Becerra, Selma Melnikoff · exemplos: Uber, locação de veículos)

Resumo: estruturas (estática e dinâmica), propriedades (externas e visíveis), tipos (monolítica → microsserviços), padrões MVC e camadas. **"estilo = como se estrutura · padrão = o estilo descrito com regras"**. Bloco de projeto tem 4 tópicos: conceitos (P3·02), arquitetura, IHC e dados.

### Por que uma arquitetura? (exemplo Uber)
- Uber como produto: página para pedir viagem e app com vários serviços (viagem, reserva, envio de itens, moto, coletivo, Teens, Seniors). Tudo isso é **função** — mas não é tudo.
- **Sete características** que o sistema precisa ter, só uma é função: **auditabilidade, desempenho, segurança, requisitos = função, dados, legalidade, escalabilidade**. "A arquitetura cuida das outras seis."
- Diagrama de system design (Uber/Lyft/Ola, canal code karle), legenda: **UI** (app do usuário, apps dos motoristas, página de ganhos do motorista); **balanceadores de carga / autenticação**; **serviços** (usuário, pedido de corrida, busca de carro, viagem, localização, mapas, motorista, pagamento, handlers de websocket…); **dados e terceiros** (clusters MySQL master + slaves, Redis, Cassandra, Kafka, Spark, Hadoop, gateway de pagamento).
- **Ambiente colaborativo centrado em arquitetura**: o **Arquiteto** decide características da arquitetura, estilo, estrutura de componentes → atravessa a "parede" → base do trabalho do **Desenvolvedor** (projeto de classes, interface de usuário, código-fonte). Por isso a arquitetura é a **base da construção**.

### Definição: arquitetura de sistema software-intensive
- Sistemas computacionais têm 3 elementos: **hardware, software e dados**.
- **A arquitetura de um sistema em que o software é predominante é a estrutura (ou as estruturas) do sistema, composta pelos elementos de software, pelas propriedades externas e visíveis desses elementos e pela relação entre as estruturas e essas propriedades.**

### Evolução da plataforma computacional (4 pilhas)
| Época | Camadas (cima → baixo) e interfaces |
|---|---|
| Passado remoto | Camada Humana / Interface Humano-Plataforma / Camada Plataforma — pessoas operavam diretamente o hardware; sem camada de software separada |
| Passado | Humana / Interface Humano-SW / **Software** / Interface SW-Plataforma / Plataforma — surge a camada de software e duas interfaces |
| Presente | **Ecossistema** / Interface ecossistema-SW / Software / Interface SW-dados / **Dados** / Interface Data-Plataforma / Plataforma — dados viram camada própria; humano dá lugar ao ecossistema (pessoas, outros sistemas, dispositivos, serviços); 4 camadas, 3 interfaces (mundo do Uber) |
| Futuro | Ecossistema / Interface Ecossistema-SW / **Software Data Business** / Interface SW-Plataforma / Plataforma (fina) — software e dados se fundem; plataforma cada vez mais abstraída (nuvem, IaaS/PaaS) |
- As explicações de época são leitura do guia; o slide traz só camadas e interfaces. A cada época aparecem novas camadas e interfaces — **cada interface é uma decisão de arquitetura**.

### Estruturas, propriedades e elementos
| Termo | Definição | Mnemônico |
|---|---|---|
| **Estrutura estática** (design-time) | elementos internos identificados na concepção do projeto — **módulos, objetos, classes, pacotes, serviços** — e formas de agrupamento: **associações, relacionamentos ou conexões** | o que existe e como se liga |
| **Estrutura dinâmica** (runtime) | elementos em execução e suas interações: como o sistema trabalha, o que acontece na execução, como responde a estímulos externos ou internos. Ex.: **fluxo de informação — um módulo envia mensagem a outro** | o que acontece quando roda |
| **Comportamento externo e visível** (propriedade externa 1) | interações funcionais entre sistema e ambiente: fluxo de entrada/saída, resposta a estímulos externos, **a API oferecida ao mundo exterior**. Modelado observando o sistema como **caixa preta** | |
| **Propriedades de qualidade** (propriedade externa 2) | **não funcionais**, externas e visíveis: desempenho, segurança, usabilidade, acessibilidade… — como as funcionalidades se comportam para um observador externo | |
| **Elementos arquiteturais** | elementos básicos para construir o sistema; natureza depende do tipo de sistema/contexto: bibliotecas de programas, subsistemas, unidades distribuídas, aplicações; componentes, módulos, serviços, microsserviços. **Todo elemento deve ter responsabilidades, restrições e interfaces** (interfaces definem os serviços oferecidos aos outros elementos) | os blocos |
| **Descrição arquitetural** | conjunto de produtos que documentam uma arquitetura, para que os **stakeholders** entendam e validem seus interesses arquiteturais. A arquitetura só melhora a comunicação **se estiver descrita** | o documento |

### Tipos: web cliente-servidor (locação de veículos)
Cliente (Front) e Servidor (Backend), cada um com 3 faixas — **apresentação, lógica de negócios, persistência & comunicação** — ligados pela **Internet**. Duas versões diferem só na faixa do meio.
- Apresentação no cliente: Avaliar pré-cadastro, Reservar e alocar veículo, Manipular catálogo. Persistência no cliente: Armazenador temporário, Comunicação.
- Apresentação no servidor: Administração do sistema, Posição do veículo. Persistência no servidor: Armazenador do sistema, Comunicação.
- **Versão 1 (negócio no servidor)**: classes de negócio — **Cliente, Veículo, Alocação, Precadastro, Contrato, Orquestrador de processamento** — no servidor; lógica do cliente se limita a **Controlador de telas** e **Acesso a dados** (front apresenta e pede; backend decide).
- **Versão 2 (negócio no cliente)**: as mesmas classes de negócio passam ao cliente; lógica do servidor fica só com o **Gestor de BD** (front processa regras; backend guarda e entrega dados). Mesmos elementos, outra distribuição — outras consequências de segurança, desempenho e atualização. (Slide não nomeia as versões.)

### Monolítica, distribuída/de serviços, microsserviços
| Tipo | Estrutura | Observação |
|---|---|---|
| **Monolítica** ("um bloco só") | client requests → camada de interface + camada de negócio da aplicação numa **única unidade**, todos os módulos dentro, **um único BD**; módulos implantados e escalam juntos | simples de construir e implantar; qualquer mudança exige reimplantar o bloco inteiro |
| **Distribuída ou de serviços** ("negócio dividido em aplicações") | interface **única**; lógica de negócio separada em **várias aplicações (serviços)**, cada uma com seus módulos e (na figura) seu BD | cada serviço ainda é grande (muitos módulos), mas pode ser implantado separadamente |
| **Microsserviços** ("muitos serviços pequenos") | **camada de API** recebe pedidos e encaminha ao serviço certo; cada microsserviço tem **poucos módulos e seu próprio banco**; serviços conversam entre si quando precisam (linha tracejada = canal de mensagens) | estilo do Uber: escalar e evoluir cada serviço sozinho, ao custo de gerenciar comunicação e distribuição |

### Software como serviço (nuvem, "X as a Service")
| Camada | O que é | Exemplos do slide |
|---|---|---|
| SaaS | a aplicação pronta | CRM, ERP, email, office, interface de usuário |
| PaaS | a plataforma para construir | design, modelagem, desenvolvimento, testes |
| IaaS | a infraestrutura | computação, armazenamento, comunicação |
| Data Centers | a base física | servidores, rede, energia |

### Estilo × padrão de arquitetura
- **Estilo**: a forma como um sistema é estruturado — conceito derivado da **construção civil** ("gótico", "colonial"), permite reconhecer a estrutura do software.
- **Padrão**: um estilo **descrito de forma padronizada, por regras pré-estabelecidas**.
- **Itens da descrição de um padrão**: 01 **Contexto** (ambiente ou domínio em que se identifica um problema); 02 **Problema** (descrição do problema — inclusive os causados por **requisitos não funcionais**); 03 **Solução** (estrutura da arquitetura que resolve o problema).
- **A solução tem 5 partes**: 1. descrição da visão geral da estrutura · 2. elementos · 3. relacionamento entre os elementos · 4. restrições · 5. **pontos fracos**.
- Um padrão bem descrito declara pontos fracos — escolher um padrão é aceitar um custo.

### Padrão MVC (Model–View–Controller)
| Item | MVC |
|---|---|
| Contexto | aplicações de negócios com IHC flexíveis |
| Problema | IHC fortemente acoplada às funções da aplicação; a mesma informação precisa ser apresentada em interfaces e formas diferentes; a IHC deve reagir imediatamente às operações realizadas com os dados; a estrutura da IHC deve ser independente das funcionalidades |
| Solução | dividir a aplicação interativa em 3 elementos: **model** (dados e funcionalidade da aplicação), **view** (apresentação), **controller** (recebe as ações do usuário) |

Passo a passo (figura: Usuário, View [display, update], Controller [update, do something] = interface de usuário | Model [notify, get data, function_1, function_2, data_1..3] = funcionalidade da aplicação):
1. **① invoke** — usuário age sobre a interface; o controller recebe o "do something" e **invoca** função do model (function_1). Não altera dados por conta própria.
2. **② modify** — a função do model **modifica os dados** (data_1…3). Dados e regras ficam do lado da funcionalidade da aplicação, independente da IHC.
3. **③ start change notification** — a mudança dispara o mecanismo de notificação do model.
4. **④ notify** — model **avisa view e controller** (setas tracejadas), sem saber como cada um apresenta — permite **várias views para a mesma informação**.
5. **⑤ update state** — view e controller pedem dados atualizados (**get data**) e a view exibe (**display**) — IHC reage imediatamente.
- Ligação com P1·07: view e controller do lado da interface (fronteira); model guarda dados e regras (entidades). **Armadilha**: o controller do MVC recebe ações do usuário na IHC — **não é a mesma coisa que a classe de controle** que coordena um caso de uso.

### Padrão em camadas
| Item | Camadas |
|---|---|
| Contexto | sistemas complexos ou distribuídos precisam tratar partes do sistema de forma independente; desenvolvedores precisam de entendimento claro e bem documentado das partes, para que módulos sejam desenvolvidos e mantidos da forma mais independente possível |
| Problema | segmentar o software para que os módulos sejam desenvolvidos e evoluídos separadamente; partes com pouca interação e com **portabilidade, modificabilidade e reusabilidade** |
| Visão geral | grupos de módulos com um conjunto coeso de serviços, alocados em camadas; **uma camada só pode usar os serviços da camada abaixo** |
| Elementos | as camadas — com descrição do conteúdo e dos serviços que cada uma fornece |
| Relações | dependência geral: uma camada usa apenas os serviços da camada abaixo; o projeto define regras mais específicas de uso e **eventuais exceções** |
| Restrições | **cada elemento de software fica em uma só camada**; existem **pelo menos 2 camadas (em geral 3 ou mais)**; a relação de uso **não pode ser circular** — a camada de baixo não solicita serviço à de cima |
| Pontos fracos | cada camada adicionada **aumenta custo e complexidade**; camadas podem **diminuir o desempenho** |

**Exemplo de 4 camadas e variações de implantação (deployment)** — apresentação → negócio → persistência → banco de dados. A divisão lógica é a mesma; muda o agrupamento em unidades físicas:
- **Visão lógica**: 4 camadas, cada uma usando só a de baixo; não diz onde cada camada roda.
- **Variação A (2 unidades)**: [apresentação + negócio + persistência] | [BD] — servidor de banco separado; arranjo mais comum com SGBD.
- **Variação B (3 unidades)**: [apresentação] (ex.: no cliente) | [negócio + persistência] | [BD] — aproxima-se da web cliente-servidor.
- **Variação C (tudo junto)**: as 4 numa única unidade, inclusive o banco — separação existe no código, não é física.

### Processo de elaboração de uma arquitetura (5 etapas)
1. **Casos de uso** — identificam os subsistemas (grandes funções a acomodar).
2. **Diagrama de classes** — preenche os subsistemas; afinidade entre classes sugere componentes.
3. **Diagrama de sequência** — mostra quem conversa com quem em cada CU (dependências entre elementos).
4. **Tabela MVC** — distribui as classes entre model, view e controller (slide só nomeia; leitura natural: tabela que atribui cada classe a um dos três papéis).
5. **Modelo em camadas** — aloca os elementos nas camadas, respeitando as restrições do padrão.

### Princípios
- **Sobre a arquitetura**: deve **mapear os requisitos** e é a **base da construção**; fornece **visão de alto nível** (estrutura e funcionamento); **evidencia as decisões de projeto** que podem impactar o desenvolvimento e o sistema; representada, **melhora a comunicação** entre participantes.
- **Sobre os elementos**: **dados** são importantes para o projeto das funções; **módulos** devem funcionar independentemente e ser **fracamente acoplados** (entre si e com o ambiente externo); **interfaces** devem ser cuidadosamente projetadas, e **as interfaces com o usuário são a chave do negócio**.

### Treino "Essa chamada respeita o padrão em camadas?" (apresentação → negócio → persistência → BD)
| Situação | Resposta | Por quê |
|---|---|---|
| Apresentação pede ao negócio que confirme reserva | Permitida | usa camada imediatamente abaixo |
| Negócio chama operação da apresentação para redesenhar tela | Viola | uso circular (baixo → cima) |
| Persistência pede ao BD que grave registro | Permitida | |
| Apresentação acessa BD direto, pulando negócio e persistência | Viola | usa apenas a camada abaixo; só aceitável como exceção definida explicitamente pelo projeto |
| Classe Contrato alocada no negócio e na persistência ao mesmo tempo | Viola | cada elemento em só uma camada |
| Negócio pede à persistência dados de um cliente | Permitida | |
| "Arquitetura em camadas" com uma camada só | Viola | pelo menos 2 camadas |
| Persistência chama negócio para validar regra antes de gravar | Viola | circular; validação deveria ocorrer no negócio antes de chamar a persistência |

### Treino "De que parte da definição se está falando?" (gabarito)
| Descrição | Termo |
|---|---|
| Classes e pacotes definidos na concepção, com associações | Estrutura estática |
| Em execução, módulo de pedidos envia mensagem ao de pagamento | Estrutura dinâmica |
| API oferecida ao mundo exterior, como caixa preta | Comportamento externo |
| Responder a uma busca em < 2 s | Propriedade de qualidade (desempenho) |
| Microsserviço de pagamento com responsabilidades, restrições e interfaces | Elemento arquitetural |
| Como reage, executando, a estímulo interno (temporizador) | Estrutura dinâmica |
| Poder ser usado por pessoas com deficiência visual | Propriedade de qualidade (acessibilidade) |
| Dados que entram e saem e como responde a cada pedido de um navio | Comportamento externo |
| Agrupamento dos módulos em pacotes, decidido em design-time | Estrutura estática |
| Biblioteca de programas usada como bloco de construção | Elemento arquitetural |

### Quiz — revisão ativa (P3·03)
1. **Estilo × padrão?** Estilo: forma como o sistema é estruturado (da construção civil; permite reconhecer a estrutura). Padrão: estilo descrito de forma padronizada, por regras pré-estabelecidas: contexto, problema, solução.
2. **Definição de arquitetura software-intensive?** Estrutura(s) do sistema, composta(s) por elementos de software, propriedades externas e visíveis desses elementos e relação entre estruturas e propriedades.
3. **Estática × dinâmica?** Estática = design-time (módulos, objetos, classes, pacotes, serviços + associações, relacionamentos, conexões). Dinâmica = runtime (elementos em execução, interações, resposta a estímulos; ex.: fluxo de mensagens entre módulos).
4. **Propriedades externas e visíveis?** Comportamento externo (caixa preta: entradas, saídas, resposta a estímulos, API) e propriedades de qualidade (não funcionais: desempenho, segurança, usabilidade, acessibilidade…).
5. **Atributos de todo elemento arquitetural?** Responsabilidades, restrições e interfaces (interfaces definem serviços oferecidos aos outros).
6. **Itens de descrição de padrão e partes da solução?** Contexto, problema, solução; solução = visão geral, elementos, relações, restrições, pontos fracos.
7. **Que problema o MVC resolve e como?** Desacopla IHC das funções: model (dados e funções), view (apresentação), controller (ações do usuário); model notifica as views quando dados mudam.
8. **Restrições e pontos fracos das camadas?** Uma camada por elemento; ≥ 2 camadas (geralmente 3+); uso não circular · custo/complexidade e desempenho.
9. **Monolítica × microsserviços?** Um bloco com um banco × camada de API + muitos serviços pequenos independentes, cada um com módulos e banco próprios, comunicando-se quando necessário. Distribuída/de serviços no meio: interface única, negócio em algumas aplicações maiores.
10. **Processo de elaboração?** Casos de uso → classes → sequência → tabela MVC → camadas.
11. **Por que no Uber "função" é só uma característica?** Auditabilidade, desempenho, segurança, dados, legalidade e escalabilidade também contam; não aparecem na tela e pedem decisões de arquitetura (dezenas de serviços, bancos replicados, filas, clusters).

### Referências do módulo
Rozanski & Woods, *Software Systems Architecture*; Buschmann et al., *Pattern-Oriented Software Architecture vol. 1* (Wiley); Richards & Ford, *Fundamentals of Software Architecture* (O'Reilly).

---
(Fim do intervalo: linhas 9842–9856 são só a abertura do P3·04 "Exercício: Modelo de Arquitetura do SGRB" — enunciado 10/11/2026, roteiro aula 17, entrega 3 relatórios por grupo; aplica o processo CU → classes → sequência → tabela MVC → camadas a 3 casos de uso do Sistema de Gerência de Reparo de Buracos, em modelo web cliente-servidor, com tecnologias no fim. Conteúdo detalhado fora deste arquivo.)

---

Fonte: guia de estudo, linhas 9857–11446 + dados dos exercícios interativos (JS do index.html). Professores: Selma S. S. Melnikoff e Jorge L. Risco Becerra.

---

## Módulo P3·04 — Exercício 6: Modelo de Arquitetura do SGRB (Sistema de Gerência de Reparo de Buracos)

Enunciado 10/11/2026 · Roteiro da aula 17 ("Procedimento do Exercício Arquitetura", Prof. Jorge Risco) · Entrega: **3 relatórios por grupo** ("cada subgrupo terá X membros"; cada relatório traz a lista de participantes (nº USP e nome) e as quatro seções). Divisão sugerida pelo guia (não está no enunciado): um caso de uso por subgrupo, juntando tudo na Figura 1 — "confirme com o professor".

### Visão geral: o que o exercício pede
Processo de elaboração da arquitetura (do módulo P3·03): casos de uso, classes e sequência → tabela MVC → camadas → modelo cliente-servidor → tecnologias.

| Etapa | Entrada / ação | Saída |
|---|---|---|
| 00 | Diagramas de sequência dos **3 casos de uso**: Cadastrar cidadão, Registrar buraco, Preencher ordem de serviço (pré-requisito; entrada da arquitetura em camadas) | — |
| 1 | Identificar elementos do MVC: **telas** a partir da sequência de eventos de cada caso de uso; **Controller e Model** a partir dos **domínios** do diagrama de sequência | **Tabela 1** · View \| Controller \| Model |
| 2 | Identificar módulos em camadas: View → Apresentação; Controller e Model → Lógica de negócios; cada módulo de negócio ganha uma classe de persistência | **Tabela 2** · Apresentação \| Lógica \| Persistência |
| 3 | Alocar os módulos da Tabela 2 no modelo padrão web **cliente-servidor** (Figura 1): cliente (front) e servidor (backend), **cada um com três camadas** | Figura 1 preenchida (item 3) |
| 4 | Consultar o **roadmap.sh**, escolher tecnologias de cada camada e escrever no mesmo modelo da Figura 1 | Figura 1 com tecnologias (item 4) |

**Relatório = 2 tabelas + 2 figuras.** Dois "patterns" arquitetônicos combinados: **MVC** (organiza as classes de cada caso de uso) e **camadas** (organiza o sistema inteiro).

### Definições do enunciado (mais estreitas que as da aula — ler ao pé da letra)

**Elementos do MVC**
- **View — as telas:** elementos ou classes que correspondem às interfaces humano-computador. **Cada tela pode estar associada a uma ou muitas classes (funções) do Model** (item 1a). Ex.: Tela de Cadastro do Cidadão.
- **Controller — a sincronização:** sincroniza View e Model: cada ação do usuário numa tela é associada a uma classe (função) do Model. **Realiza funções internas do sistema.** Nome: "Controlador" (item 2c: manter "Controller" ou chamar simplesmente "Controlador").
- **Model — o negócio:** classes processadoras ou de negócio, que executam as funções apresentadas nas telas. **Os acessos ao banco de dados ficam aqui.** **Realizam funções observáveis pelo usuário.** Classes: Cidadão · Buraco · OrdemServiço · Recurso.
- Item 2b: no diagrama de sequência, a área da esquerda (domínio do View) corresponde aos usuários externos, que é onde estão as telas.

**Camadas**
- **Apresentação — módulos que representam as telas:** recebe as classes da coluna View da Tabela 1 (mesma responsabilidade).
- **Lógica de negócios — módulos que processam as funções:** recebe as classes **Controller e Model** (item 4b). Pode receber, opcionalmente, classes complementares que operam dentro do sistema.
- **Persistência — os bancos de dados:** recebe os módulos que representam os bancos de dados usados pela lógica de negócios: **uma classe de dados para cada módulo de negócio** (regra/item **4c**).

### O que vem dos modelos parciais
Documento "Modelos Resultantes dos Exercícios Anteriores": processo simplificado, atores, tabela de funções e casos de uso, quatro descrições detalhadas (Apêndice A) e diagrama parcial de classes. Dele saem as classes do Model: **Cidadão, Buraco, OrdemServiço, Recurso**. São 4 casos de uso descritos, mas o exercício usa **só três**: **Registrar resultado do reparo fica de fora**.
Inconsistências do material: ator de Preencher OS é "Funcionário de Manutenção" no Apêndice A e "Setor de Manutenção" na tabela de atores; a seção 4 fala em "Sistema Drogaria Online" (sobra de copiar e colar).
Do diagrama de classes: Buraco é "informado por" Cidadão; **OrdemServiço possui 0..4 Recursos**.

### Os slides do roteiro (aula 17) — fazem o exercício inteiro para Cadastrar cidadão
- **Slide 2 · Buracômetro:** colagem com diagrama de casos de uso, de classes, de sequência, arquiteturas em camadas (ref. Neal Ford, *Fundamentals of Software Architecture*), cliente e servidor web trocando JSON e código HTML; telas do Buracômetro (app real de denúncia de buracos). Leitura do guia: o exercício é o caminho dos modelos até um produto assim.
- **Slide 3 · MVC (ciclo de referência):** User Action vai da View ao Controller → Controller faz **Update** no Model → Model faz **Notify** ao Controller → Controller faz **Update** na View. **View e Model nunca falam direto.**
- **Slide 4 · Casos de uso + sequência:** "Cidadão solicita seu cadastro" + "Sistema solicita os dados do cidadão" circulados, com seta para Tela de Cadastro Cidadão. **Regra: uma ação do usuário mais a resposta do sistema dão uma tela.**
- **Slide 5 · Colunas 2 e 3 da Tabela 1:** duas linhas tracejadas dividem o diagrama de sequência: **Domínio do View** (o usuário), **Domínio do Controller** (:Controle) e **Domínio do Model** (Laboratório, Medicamento — de outro exemplo). O que cai no meio → coluna Controller; o que cai à direita → coluna Model.
- **Slide 6 · Tabela 1 → Tabela 2:** View (IHC) aponta para Apresentação; Controller e Model apontam os dois para Lógica de Negócios. **Persistência não recebe seta**: é criada depois, uma classe por módulo de negócio.
- **Slides 7–8 · Modelo de referência:** cliente e servidor, três camadas cada. Exemplo preenchido (slide 8): **cliente** — Tela de Cadastro Cidadão na apresentação; Controlador do Módulo de Cadastro na lógica. **Servidor** — Módulo ou Classe Cadastro Cidadão na lógica; BD do Cadastro Cidadão na persistência. **A apresentação do servidor e a persistência do cliente ficam vazias.**

### Pré-requisito: os três diagramas de sequência (divididos em domínios)
Montados a partir do Apêndice A e do diagrama parcial de classes. Como no roteiro, o domínio do View tem **só o ator**; as telas aparecem depois, na Tabela 1, a partir dos pares ação/resposta. Nomes de mensagem são sugestão; o que importa é **em que domínio cada objeto está**.

**Cadastrar cidadão** — ator Cidadão | :Controlador «controller» | Cidadão «model»
1. solicitarCadastro() (ator→controlador) — passo 1: cidadão pede cadastro; nada vai direto do ator ao Model.
2. formulário de cadastro (→ator) — passo 2: sistema pede os dados. Ação+resposta = **Tela de Cadastro do Cidadão**; nenhuma classe do Model chamada.
3. cadastrarCidadão(dados) — passo 3: cidadão envia nome, CPF, RG, endereço e celular.
4. buscarCidadão(cpf) (controlador→Cidadão) — passo 4, inclusão Buscar cidadão: só a classe Cidadão sabe se o CPF existe. Se existir (extensão 1), "cidadão já cadastrado" e o caso de uso termina.
5. não encontrado (Model→Controller: o Notify do slide 3).
6. verificarConsistência(dados) — passo 5; com erro (extensão 2), a tela mostra os erros e o fluxo volta ao passo 3.
7. dados consistentes.
8. criar(dados) — passo 6: armazenar. É por causa desta função que o Módulo Cidadão precisa do DB Cidadão.
9. mensagem de confirmação (→ator). Passo 3 + resposta = **Tela de Confirmação do Cadastro**; Controller: Controlador; Model: Cidadão.

**Registrar buraco** — ator Cidadão | :Controlador | Buraco «model»
1. solicitarRegistroBuraco() — cidadão já autenticado (pré-condição).
2. formulário do buraco → **Tela de Registro de Buraco**.
3. registrarBuraco(dados) — endereço, dimensão aproximada, localização na via (meio ou meio-fio), nível de obstrução e, opcionalmente, foto.
4. buscarBuraco(endereço) — inclusão Buscar buraco.
5. não cadastrado. (Se estivesse — extensão — o controlador chamaria **contabilizarReclamação()** no Buraco, mostraria a mensagem e encerraria.)
6. criar(dados, cidadão) — o cidadão vai junto porque Buraco é "informado por" Cidadão.
7. confirmação do registro → **Tela de Confirmação do Registro**. Model: Buraco.

**Preencher ordem de serviço** — ator Func. Manutenção | :Controlador | OrdemServiço, Buraco, Recurso «model» (caso mais longo: 3 classes Model, 3 pares ação/resposta)
1. solicitarPreenchimentoOS()
2. listarOSsemPreenchimento() (→OrdemServiço) — inclusão Listar OS sem preenchimento.
3. OSs pendentes (se nenhuma — extensão 1 — mensagem e fim).
4. lista de OSs → **Tela de Ordens de Serviço Pendentes**.
5. selecionarOS(idOS) — passo 3.
6. buscarBuraco(idBuraco) — passo 4, inclusão Buscar buraco (mesmo Model de Registrar buraco).
7. dados do buraco.
8. OS + dados do buraco → **Tela de Preenchimento da OS**.
9. preencherOS(recursos) — passo 5: material, equipamentos, equipe e veículo.
10. verificarRecursos(recursos) (→Recurso) — passo 6: aqui Recurso entra no Model. Se faltarem (extensão 2), sistema avisa, funcionário altera a OS, volta ao passo 6.
11. recursos disponíveis.
12. alocarRecursos(recursos) (→OrdemServiço) — passo 7: armazenar a OS com recursos alocados.
13. OS preenchida → **Tela de Confirmação da OS** (associada a 2 classes Model: Recurso e OrdemServiço).

**Extensões fora do desenho** (no relatório, desenhar como fragmentos **alt**): cidadão já cadastrado; erros de preenchimento; buraco já cadastrado (conta como reclamação); nenhuma OS pendente; recursos insuficientes.

### Passo 1 — Tabela 1 (Elementos ou classes do MVC)
Regra: **existe uma tela quando há uma ação do usuário e uma resposta do sistema; o nome da tela junta as duas.** Passos só do sistema (ex.: "verifica se o cidadão está cadastrado") **não viram tela**: viram funções do Model.

Da sequência de eventos às telas:

| Caso de uso | Passos | Ação do usuário → resposta do sistema | Tela |
|---|---|---|---|
| Cadastrar cidadão | 1 → 2 | solicita cadastro → solicita os dados | Tela de Cadastro do Cidadão |
| | 3 → 4, 5, 6 | fornece os dados → verifica, armazena e confirma (ou avisa que já existe / mostra erros) | Tela de Confirmação do Cadastro |
| Registrar buraco | 1 → 2 | solicita registro → solicita dados do buraco | Tela de Registro de Buraco |
| | 3 → 4, 5 | fornece dados → verifica, armazena e confirma (ou contabiliza a reclamação) | Tela de Confirmação do Registro |
| Preencher OS | 1 → 2 | solicita preenchimento → apresenta as OSs a preencher | Tela de Ordens de Serviço Pendentes |
| | 3 → 4 | seleciona uma OS → acessa os dados do buraco | Tela de Preenchimento da OS |
| | 5 → 6, 7 | preenche os recursos → verifica, armazena e apresenta a OS (ou avisa que faltam recursos) | Tela de Confirmação da OS |

**Tabela 1 — Elementos ou Classes do MVC**

| Caso de uso | View (IHC) | Controller | Model (classe · funções) |
|---|---|---|---|
| Cadastrar cidadão | Tela de Cadastro do Cidadão | Controlador | — (só apresenta o formulário) |
| | Tela de Confirmação do Cadastro | Controlador | Cidadão · buscarCidadão(cpf), verificarConsistência(dados), criar(dados) |
| Registrar buraco | Tela de Registro de Buraco | Controlador | — (só apresenta o formulário) |
| | Tela de Confirmação do Registro | Controlador | Buraco · buscarBuraco(endereço), criar(dados, cidadão), contabilizarReclamação() |
| Preencher OS | Tela de Ordens de Serviço Pendentes | Controlador | OrdemServiço · listarOSsemPreenchimento() |
| | Tela de Preenchimento da OS | Controlador | Buraco · buscarBuraco(idBuraco) |
| | Tela de Confirmação da OS | Controlador | Recurso · verificarRecursos(recursos); OrdemServiço · alocarRecursos(recursos) |

- Coluna Model: classes e funções necessárias para produzir a resposta daquela tela; nomes = mensagens do diagrama de sequência.
- Para o relatório: o modelo tem **só três colunas** (a coluna "Caso de uso" não vai). O Controller fica "Controlador" em todas as linhas, como o enunciado manda.

### Passo 2 — Tabela 2 (Elementos da arquitetura em camadas): 7 telas, 7 módulos de lógica, 4 bancos
View → Apresentação; Controller e Model → Lógica de Negócios. Única novidade: Persistência (uma classe de dados por módulo de negócio). **Buraco aparece em dois casos de uso, mas vira um módulo só.**

| Origem | Apresentação | Lógica de Negócios | Persistência |
|---|---|---|---|
| Cadastrar cidadão | Tela de Cadastro do Cidadão; Tela de Confirmação do Cadastro | Controlador do Cadastro de Cidadão; Módulo Cidadão | DB Cidadão |
| Registrar buraco | Tela de Registro de Buraco; Tela de Confirmação do Registro | Controlador do Registro de Buraco; Módulo Buraco | DB Buraco |
| Preencher OS | Tela de OSs Pendentes; Tela de Preenchimento da OS; Tela de Confirmação da OS | Controlador da Ordem de Serviço; Módulo Ordem de Serviço; Módulo Recurso; (Módulo Buraco, já listado) | DB Ordem de Serviço; DB Recurso |

- **Um controlador ou três?** Na Tabela 1 mantém-se "Controlador". Na Tabela 2/figura o guia usou um por caso de uso (como slide 8, "Controlador do Módulo de Cadastro"). Um único Controlador também está de acordo com o enunciado, mas concentraria os três fluxos e mudaria sempre que qualquer um mudasse.
- **Controller × Model na mesma camada:** ambos na lógica de negócios, mas fazem coisas diferentes (item 4b). Controller: funções internas (receber a ação e decidir quem chamar). Model: funções que o usuário observa (buscar, verificar, armazenar). Isso é o que, na Figura 1, os separa entre cliente e servidor.

### Passo 3 — Figura 1 preenchida (modelo cliente-servidor em camadas)
Alocação segue o slide 8: telas na apresentação do cliente; controladores na lógica do cliente; módulos de negócio na lógica do servidor; bancos na persistência do servidor.

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | 7 telas: Cadastro do Cidadão, Confirmação do Cadastro, Registro de Buraco, Confirmação do Registro, OSs Pendentes, Preenchimento da OS, Confirmação da OS | (vazia no slide 8) |
| Lógica de Negócios | Controlador do Cadastro de Cidadão; Controlador do Registro de Buraco; Controlador da Ordem de Serviço | Módulo Cidadão; Módulo Buraco; Módulo Ordem de Serviço; Módulo Recurso |
| Persistência | (vazia no slide 8) | DB Cidadão; DB Buraco; DB Ordem de Serviço; DB Recurso |

Comunicação cliente ⇄ servidor. Totais: **7 + 3 no cliente; 4 + 4 no servidor.**
- Por caso de uso: Cadastrar cidadão = igual slide 8 (2 telas + controlador no cliente; Módulo Cidadão + DB Cidadão no servidor). Registrar buraco = 2 telas + controlador; Módulo Buraco + DB Buraco. Preencher OS = 3 telas + 1 controlador; no servidor 3 módulos (OS, Buraco, Recurso) e 3 DBs; Buraco e DB Buraco compartilhados com Registrar buraco.

**Treino "em que lugar da figura?" (gabarito)**
| Elemento | Resposta | Justificativa |
|---|---|---|
| Tela de Ordens de Serviço Pendentes | Apresentação · cliente | Coluna View → apresentação no cliente |
| Controlador do Registro de Buraco | Lógica · cliente | Controller → lógica; no slide 8 o controlador fica no cliente |
| Módulo Buraco (buscarBuraco(), criar()) | Lógica · servidor | Classe Model/módulo de negócio, como "Módulo ou Classe Cadastro Cidadão" |
| DB Recurso | Persistência · servidor | Persistência criada para o módulo Recurso (regra 4c) |
| Mensagem "cidadão já cadastrado" mostrada ao usuário | Apresentação · cliente | Resposta do sistema exibida numa tela (extensão 1) |
| verificarConsistência(dados) do cidadão | Lógica · servidor | Função do Model Cidadão, observável (usuário vê os erros) |
| Quem recebe o clique em "Enviar" e decide qual função do Model chamar | Lógica · cliente | É a definição de Controller |
| Tabelas com os dados gravados das OS | Persistência · servidor | DB Ordem de Serviço |
| verificarRecursos(recursos) | Lógica · servidor | Função da classe Recurso (passo 6 de Preencher OS) |
| Tela de Cadastro do Cidadão | Apresentação · cliente | Tela do slide 4 |

### Passo 4 — Figura 1 com tecnologias (sugestão do guia; não existe gabarito)
Consultar roadmap.sh (Frontend, Backend, Full Stack, PostgreSQL, API Design…). Contexto: cidadão usa app, buraco tem endereço e foto, prefeitura acessa pela web.

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | HTML5 + CSS3, React (web, prefeitura), React Native (app do cidadão) — as 7 telas | API REST + Zod (vazia no slide 8; se preencher: API REST/JSON via API Routes do Next.js; schemas Zod validam requisições e servem de contrato) |
| Lógica de Negócios | Next.js + TypeScript — os 3 controladores (rotas; chamam a API REST e atualizam a tela) | Node.js + Next.js + TypeScript — módulos Cidadão, Buraco, OS, Recurso com as funções da Tabela 1 |
| Persistência | localStorage (vazia no modelo; guarda só o token de sessão) | MongoDB (4 DBs como coleções; índice geoespacial **2dsphere** para "buraco já cadastrado" por proximidade) + Prisma (acesso ao banco) + Amazon S3 (fotos) |

Comunicação: **HTTPS · REST/JSON · autenticação por token (JWT)**.
Alternativas igualmente válidas: Apresentação — Vue, Angular, Flutter. Lógica no servidor — Express ou NestJS, Java + Spring Boot, Python + Django/FastAPI. Persistência — PostgreSQL + PostGIS ou MySQL (se preferir tabelas e chaves estrangeiras a documentos). **O que se avalia: cada tecnologia na camada em que faz sentido e implementando os módulos que estão ali** (ex.: não pôr banco de dados na apresentação).

### As 8 armadilhas do exercício (4 primeiras = Tabela 1; 4 últimas = Tabela 2 e figuras)
1. **Tela para passo interno** — "Sistema verifica se o buraco não está cadastrado" não tem ação do usuário → função do Model (buscarBuraco), não tela. Tela = ação do usuário + resposta do sistema.
2. **Tela com nome de função** — "Tela verificar consistência" descreve o que o sistema faz por dentro; o nome junta ação e resposta: Tela de Confirmação do Cadastro.
3. **Ator ou "Sistema" na coluna Model** — Funcionário de Manutenção é ator (domínio do View). "Sistema" não é classe. Model sai do domínio da direita: Cidadão, Buraco, OrdemServiço, Recurso.
4. **Inventar nome para o Controller** — na Tabela 1, manter "Controller"/"Controlador". Nomes por caso de uso só a partir da Tabela 2 (opcional, como slide 8).
5. **Esquecer a persistência de um módulo** — regra 4c: 4 módulos, 4 DBs. **DB Recurso é o mais esquecido** (nenhuma tela tem "recurso" no nome).
6. **Duplicar módulo por caso de uso** — Buraco aparece em Registrar buraco e Preencher OS, mas é um módulo só (e um DB só).
7. **Mesmo elemento em duas camadas** — restrição do padrão em camadas (P3·03): cada elemento alocado em uma única camada. Módulo Cidadão não pode estar também na persistência "porque acessa o BD"; quem fica lá é o DB Cidadão.
8. **Misturar módulo e tecnologia** — item 3 tem módulos (Tela de Registro de Buraco); item 4 tem tecnologias (React). Duas figuras com o mesmo esqueleto; o relatório pede as duas.

### Certo ou errado (11 afirmações — gabarito)
1. O passo 4 de Cadastrar cidadão ("sistema verifica se cidadão está cadastrado") gera uma tela. — **Errado**: não há ação do usuário; é processamento interno → buscarCidadão() do Model.
2. No diagrama de sequência, a área da esquerda (domínio do View) corresponde aos usuários externos, onde estão as telas. — **Certo** (item 2b, slide 5).
3. O enunciado pede um nome próprio para cada controlador na Tabela 1, como "CtrlCadastro". — **Errado** (item 2c: "Controller" ou "Controlador").
4. As classes Controller vão para a lógica de negócios, junto com as Model. — **Certo** (item 4b; setas do slide 6).
5. Para cada módulo de negócio, cria-se uma classe de persistência. — **Certo** (item 4c).
6. As classes Controller realizam funções observáveis externamente pelos usuários. — **Errado**: é o contrário; Controller faz funções internas, Model as observáveis (4b).
7. No exemplo do roteiro, o controlador fica no cliente e o módulo de negócio no servidor. — **Certo** (slide 8).
8. Uma tela pode estar associada a mais de uma classe do Model. — **Certo** (item 1a; Tela de Confirmação da OS usa Recurso e OrdemServiço).
9. A Figura 1 com tecnologias substitui a com módulos; basta entregar uma. — **Errado** (itens 3 e 4: mesmo esqueleto preenchido duas vezes).
10. O DB Cidadão pode ficar na camada de lógica, junto ao Módulo Cidadão, já que só ele o usa. — **Errado**: cada elemento em uma camada só; bancos formam a persistência.
11. Os diagramas de sequência dos três casos de uso são pré-requisito do exercício. — **Certo**: deles saem as colunas Controller e Model e, depois, as camadas.

### Perguntas abertas (com resposta)
1. **Quantas telas tem Preencher OS, e por quê?** Três — um par ação/resposta por tela: 1→2 (pede preenchimento / lista OSs pendentes); 3→4 (seleciona OS / mostra dados do buraco); 5→7 (preenche recursos / verifica, armazena, mostra a OS). O passo 6 sozinho é processamento interno, sem tela.
2. **Por que a Tela de Cadastro do Cidadão não tem classe na coluna Model?** A resposta dela não executa função de negócio: só apresenta o formulário (passo 2). As funções de Cidadão rodam depois do envio dos dados, e a resposta aparece na Tela de Confirmação do Cadastro. **Tela sem Model é normal; o que não pode é função do Model sem tela ou caso de uso que a justifique.**
3. **De onde vem o Módulo Recurso?** Do passo 6 de Preencher OS ("Sistema verifica se existem os recursos necessários"), via Model: a classe Recurso do diagrama parcial (OrdemServiço possui 0..4 Recursos) → coluna Model da Tabela 1 → módulo de negócio na Tabela 2 → pela regra 4c ganha o DB Recurso.
4. **Onde fica a regra "buraco já cadastrado conta como reclamação"?** No **Módulo Buraco, na lógica do servidor**: regra de negócio observável pelo cidadão (a mensagem muda), sobre dados de Buraco. O controlador só percebe que buscarBuraco encontrou algo e chama contabilizarReclamação(). Se ficasse no controlador do cliente, um segundo cliente (app e web) teria de repeti-la.
5. **E se os controladores ficarem no servidor?** Variação válida, mas diferente do roteiro: cliente fica só com as telas (cliente "magro"), servidor recebe controladores e módulos. Mesma visão lógica com outra alocação física (variações de implantação do P3·03). O slide 8 põe o controlador no cliente; se escolher o contrário, o grupo deve dizer por quê.

(nota) Referências do módulo: [1] Enunciado do Exercício 6 (10/11/2026, com modelo do relatório e Apêndice A); [2] Modelos Resultantes dos Exercícios Anteriores; [3] Procedimento do Exercício Arquitetura (aula 17, Prof. Jorge Risco); [4] P3·03; [5] roadmap.sh.

---

## Módulo P3·05 — Projeto da Interface Humano-Computador (16ª aula, 16/11/2026)

A interface é a parte do sistema que o usuário vê e toca — e, **segundo Yourdon, a que mais provoca reações emocionais** nele. Tópicos centrais: **usabilidade** e **balanceamento de tarefas**.

### Contexto: a IHC atravessa três atividades do processo
Processo: 1 Levantamento → 2 Análise (**definição inicial da IHC**) → 3 Projeto (**detalhamento da IHC**) → 4 Implementação (**implementação da IHC**) → 5 Testes → 6 Implantação. (Validação = avaliação com o usuário.)
- A IHC não nasce no projeto: tem definição inicial na análise, é detalhada no projeto e implementada na implementação.
- **No MVC é a View** (telas/display + captura das ações do usuário formam o componente de interface; o Controller sincroniza as ações na View com as funções do Model). **Nas camadas é a Presentation Layer** (camada de cima, acima de Business, Persistence e Database) — é ela que o projeto da IHC detalha.

### Modelos da análise que alimentam o projeto de interface (matriz P3·02)
| Modelo | Contribuição |
|---|---|
| Casos de uso | **Visão inicial da IHC**: quem usa o sistema e para quê; cada caso de uso é uma tarefa do usuário |
| Classes | **Classes de interface**: apontam a comunicação com sistemas externos |
| Interações (sequência) | **Base da IHC**: mensagens do ator para o sistema = dados de entrada; respostas = saídas |
| Estados | **Navegação de telas**: cada tela é um estado; as ações do usuário são os eventos |

### Tópico 1 — Usabilidade
**Definição:** requisito **não funcional** ligado à **facilidade de uso e de aprendizagem** do sistema. Os sistemas dependem muitas vezes da operação humana e o elemento humano responde por parte dos incidentes no uso — por isso precisa ser considerado no projeto. Considerada no projeto da IHC, melhora a utilização do sistema.
Cinco características:
1. **Facilidade de aprendizado** — aprende a usar depressa.
2. **Bom desempenho no uso** — quem já sabe usar trabalha com eficiência.
3. **Baixa taxa de erros** — poucos erros no uso.
4. **Satisfação do usuário** — usar é agradável.
5. **Retenção do aprendizado** — o aprendido não se perde com o tempo.
As características de usabilidade são incluídas na IHC por meio de **técnicas de projeto** (as regras e orientações).

### Tópico 2 — Balanceamento de tarefas
- **Tarefa:** conjunto de passos para atingir o objetivo do trabalho.
- **Balancear:** distribuir as tarefas entre o usuário e o sistema — um dos fatores importantes para a usabilidade.
- A automação de uma tarefa só é possível se for viável **explicitar o que o sistema deve fazer**.

**Princípios de balanceamento**
- Automatizar as ações que possam ser descritas para serem programadas.
- Atribuir ao homem as ações com **inferência** (dedução feita a partir das informações disponíveis).
- Automatizar para reduzir a **carga mental** do usuário.
- Automatizar ações de **segurança (em termos)**.
→ descritível → sistema · inferência → homem.

**Recomendações**
- Atribuir ao homem funções **impossíveis de especificar**.
- Manter **consistência** na divisão de tipos de tarefa entre homem e sistema.
- **Não considerar o homem como backup do sistema**: ele não consegue assumir a carga ("o humano não é o plano B").
- Considerar a **satisfação psicológica** do usuário.

### Desenvolvimento do componente IHC — duas trilhas em paralelo (slide IHC × Sistema)
| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| IHC | Análise / modelagem de usuário | Projeto de interface | Construção da interface | Validação da interface |
| Sistema | Análise de requisitos de software | Projeto de software | Implementação de software | Teste de software |

1. **Análise e modelagem** — dos usuários, das tarefas e do ambiente: identificar o sistema e seus usuários; eventos que iniciam cada tarefa, metas, procedimento e finalização (mesmo raciocínio de casos de uso).
2. **Projeto da interface** — revisão e detalhamento da interação; definição da navegação e das telas; técnicas de usabilidade e acessibilidade permeando todo o projeto.
3. **Construção da interface** — implementação e testes.
4. **Validação da interface** — avaliação com o usuário.

### Como obter uma boa IHC
- **Técnica — guias e regras:** seleção e aplicação de guias, regras, recomendações, orientações e técnicas.
- **Pessoas — equipe certa:** especialista em usabilidade, em design de IHC e especialista do domínio.
- **Usuário — experimentos:** experimentos e validação com usuários.

### As três regras para projeto da IHC (com desdobramentos)
**Regra 1 — O usuário deve manter o controle do sistema**
- 1a. Não forçar o usuário a ações desnecessárias ou não desejadas.
- 1b. Prever interação flexível, com alternativas de interação (ex.: menu e teclado).
- 1c. Prever mecanismo para adaptar a operação a usuários mais experientes.
- 1d. Permitir interromper uma sequência de ações sem perder o trabalho já realizado.
- 1e. Permitir desfazer qualquer ação quando for possível.
- 1f. Não apresentar informações da tecnologia de computação aos usuários da área de negócio.
- 1g. Projetar as interações para serem diretas sobre os objetos que aparecem na tela.

**Regra 2 — A memória do usuário não deve ser sobrecarregada**
- 2a. Reduzir a demanda da memória de curto prazo por meio de informação visual.
- 2b. Definir defaults significativos.
- 2c. Definir atalhos intuitivos.
- 2d. Basear o layout da tela na metáfora do mundo real (vocabulário do negócio).
- 2e. Apresentar as informações progressivamente, da visão macroscópica para a detalhada.

**Regra 3 — A interface deve ser consistente**
- 3a. Incluir indicadores que permitam reconhecer o contexto da tarefa (título da janela, ícone, cor etc.).
- 3b. Manter consistência em um conjunto de operações.
- 3c. Reavaliar a alteração de regras de interação que já se tornaram regras em sistemas anteriores.

(nota) A numeração a–g segue a ordem dos itens no guia, que a usa nas justificativas (ex.: "regra 1f", "2c").

### Seis orientações técnicas para projeto da IHC
1. **Similaridade conceitual** — a IHC reflete a realidade representada pelo sistema, do ponto de vista do usuário. Conceitos parecidos com os do mundo real facilitam o aprendizado; terminologia segue o vocabulário do usuário.
2. **Realimentação** — a comunicação com o sistema prevê realimentação planejada, em três níveis: **léxico** (termos), **sintático** (frase) e **semântico** (significado).
3. **Recuperação de erro** — do Estado Normal, um erro leva ao Estado de Erro; a recuperação traz de volta. Detalhes:
   - **Antes da codificação**, definir: os erros a detectar, as condições de erro recuperáveis e as não recuperáveis.
   - Sempre deve haver uma **saída clara** quando o erro ocorre.
   - Tentar **evitar** que o usuário cometa o erro, sempre que possível.
   - **Desfazer o erro sempre da mesma forma**, em todos os pontos em que ele ocorre.
4. **Exatidão = precisão + consistência** — precisa em relação aos conceitos; consistente nos dados: mesmos conceitos apresentados da mesma forma, operações semelhantes feitas de forma semelhante.
5. **Tempo de resposta** — resposta **longa** do sistema: dúvida entre falha e funcionamento, perda de concentração e do fluxo de raciocínio. Intervalos **muito curtos (< 0,5 s)** para o usuário responder: erros frequentes e falta de tempo para pensar.
6. **Atributos visuais** — cuidado com cores, fundos, formatos: fundo reverso, padrão de linhas, hachuras, textura, formas.

### Guia prático em nove itens ("para levar para a prova")
| # | Guia | Vem de (ligação feita pelo guia) |
|---|---|---|
| 1 | Diálogo simples e natural | similaridade conceitual |
| 2 | Usar a linguagem do usuário | similaridade conceitual · regra 1f |
| 3 | Minimizar a carga de memória | regra 2 |
| 4 | Ser consistente | regra 3 · exatidão |
| 5 | Fornecer realimentação ao usuário | realimentação |
| 6 | Apresentar saídas claras | recuperação de erro |
| 7 | Fornecer atalhos, quando necessário | regras 1c e 2c |
| 8 | Dar mensagens de erro claras | recuperação de erro |
| 9 | Evitar erros na operação | recuperação de erro |

### Treino: que regra a tela aplica/viola? (sistema de reservas — gabarito)
| Situação | Regra | Justificativa |
|---|---|---|
| Botão "Cancelar" sempre no mesmo canto e mesma cor em todas as telas | 3 Consistência | mesmas operações da mesma forma (3b) |
| Campo "data de entrada" já vem com a data de hoje | 2 Memória | default significativo (2b) |
| Fechar a reserva pela metade e retomar sem perder o digitado | 1 Controle | interromper sem perder trabalho (1d) |
| Tela mostra "Erro ORA-00942 na tabela RESERVA" ao atendente | 1 Controle (violação) | viola 1f |
| Lista mostra resumo das reservas do dia; detalhe ao clicar | 2 Memória | apresentação progressiva (2e) |
| Título da janela diz em que etapa da reserva o usuário está | 3 Consistência | indicador de contexto (3a) |
| Experientes usam atalhos de teclado em vez de menus | 1 Controle | interação flexível e adaptação a experientes (1b, 1c); atalhos também em 2c, mas aqui o ponto é a escolha do usuário |
| Mapa de quartos imita a planta do andar | 2 Memória | metáfora do mundo real (2d) |
| Mudar a data arrastando a reserva no calendário | 1 Controle | interação direta sobre objetos da tela (1g) |

### Treino: sistema ou usuário? (balanceamento — gabarito)
| Tarefa | Quem | Justificativa |
|---|---|---|
| Calcular valor total da estadia (diárias e despesas) | Automatizar | totalmente descritível; também reduz carga mental |
| Decidir desconto a cliente antigo que reclamou | Usuário | exige inferência |
| Bloquear conta após 5 senhas erradas | Automatizar | ação de segurança descritível ("em termos" — regra bem definida) |
| Avaliar, pelas fotos, se buraco oferece risco | Usuário | julgamento impossível de especificar |
| Verificar campos obrigatórios do cadastro | Automatizar | regra simples e explícita |
| Assumir manualmente emissão de todas as notas quando o sistema cair | Usuário — **pegadinha** | é o que a recomendação manda **não** planejar: homem não é backup do sistema |
| Lembrar ao atendente quais quartos estão em manutenção | Automatizar | reduzir carga mental |

### Quiz (revisão da aula)
1. **O que é importante para projetar a IHC?** Usabilidade e balanceamento de tarefas (definições acima).
2. **Atividades de desenvolvimento da IHC?** Análise/modelagem de usuário · projeto · construção · validação — em paralelo a análise de requisitos, projeto, implementação e teste do software. Validação = avaliação com o usuário.
3. **Como obter uma boa IHC?** Guias e técnicas · equipe adequada (usabilidade, design de IHC, domínio) · experimentos e validação com usuários.
4. **Três regras?** Controle com o usuário · memória não sobrecarregada · consistência.
5. **Por que não usar o homem como backup?** Ele não consegue assumir a carga: se o sistema falha e as tarefas automatizadas caem de uma vez sobre o usuário, ele não as executa no mesmo ritmo. O balanceamento deve ser pensado para a operação normal.
6. **Níveis de realimentação?** Léxico (termos), sintático (frase), semântico (significado).
7. **O que definir antes da codificação para recuperação de erros?** Erros detectados, condições recuperáveis e não recuperáveis. Além disso: saída clara, evitar o erro, desfazer sempre da mesma forma.
8. **Problemas de tempos de resposta?** Longo: dúvida (falha × funcionamento) e perda de concentração/fluxo de raciocínio. Curto (< 0,5 s para o usuário responder): erros frequentes e falta de tempo para pensar.

---

## Módulo P3·06 — Projeto de Dados (17ª aula, 22/11/2026)

Na análise, os dados apareceram como **atributos de classes** — sem dizer onde nem como seriam guardados. O projeto de dados **define os dados persistentes, a sua estrutura e a sua manipulação, implementados em bancos de dados.** Lema: objetos de entidade → banco de dados.

### Contexto
Processo: 1 Levantamento (definição inicial dos dados) → 2 Análise (definição inicial dos dados) → 3 Projeto (**projeto de dados**) → 4 Implementação → 5 Testes → 6 Implantação.
- **MVC:** os dados persistentes ficam no **Model** (classes de negócio e seus dados).
- **Camadas:** **Persistence Layer e Database Layer** — as duas de baixo (persistência = classes que acessam os dados; e a de banco de dados).

### Por que o BD não apareceu na análise
- **O BD é uma implementação dos dados definidos na fase de análise** — por isso não foi mencionado explicitamente na análise.
- O **local de armazenamento dos atributos** das classes também não foi explicitado na análise.
- Estrutura e manipulação do BD são definidas no **projeto** (análise diz o quê, projeto diz como).

### Persistência de objetos: transiente ou persistente?
Pergunta decisiva: quanto tempo o objeto precisa existir. Apoia-se na classificação de classes (P1·07): entidade, fronteira, controle.
- **Objetos transientes** — existem **somente durante uma sessão** de uso do sistema: **objetos de controle** e **objetos de fronteira**.
- **Objetos persistentes** — têm existência que **perdura ao longo das sessões** de uso: **objetos de entidade** → banco de dados.
- **Classe persistente** = classe cujos objetos sobrevivem entre sessões de uso (classes de entidade).
- Exemplo SGRB: Tela de Registro de Buraco e Controlador do Registro somem quando a sessão termina; o Buraco registrado precisa estar lá amanhã → persistente, vai para o DB Buraco.

### Objetivo do projeto de dados
Definir os dados persistentes, estruturá-los e definir a sua manipulação; dados persistentes implementados por BDs. Na matriz P3·02, alimentado pelos **casos de uso** (entender o uso de dados) e pelas **classes** (classes persistentes → dados do BD).

**Objetivos do projeto de banco de dados**
1. **Estrutura — armazenar e manipular:** definir estruturas para armazenamento e mecanismos para manipulação.
2. **Segurança — proteger os dados:** garantir a segurança em caso de falhas ou de tentativas de acesso não autorizado.
3. **Compartilhamento:** permitir o uso compartilhado dos dados.

### Linguagens de banco de dados
- **DDL — Linguagem de definição de dados:** descreve a **organização** dos dados (ex. do guia: CREATE TABLE Buraco (…)).
- **DML — Linguagem de manipulação de dados:** descreve as **operações** sobre os dados (ex.: SELECT · INSERT · UPDATE · DELETE).
- Os exemplos SQL são ilustração do guia; a aula define as duas sem citar comandos.

### Desenvolvimento do componente de dados — fases integradas às do sistema
| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Banco de dados | Análise / modelagem de dados | Projeto do BD | Implementação do BD | Teste de acesso a dados |
| Sistema | Análise de requisitos | Projeto | Implementação | Teste |

1. **Análise de requisitos:** identificar os dados necessários, as operações sobre eles, as **operações mais frequentes** etc. Modelar os dados a serem armazenados.
2. **Projeto:** transformar para o modelo de projeto: definir **estrutura e operações** do BD e **selecionar o tipo de banco** (relacional · NoSQL).
3. **Implementação:** converter o modelo em código para manipulação do BD.
4. **Testes:** testar o **acesso aos dados** e a **integração com o sistema**.

Tipos de BD (exemplos):
- **BD relacional:** representa os dados por meio de **tabelas**.
- **BD NoSQL (Not Only SQL):** apropriado para armazenamento de **documentos e imagens**.

(nota) O guia/aula não apresenta regras detalhadas de mapeamento classe→tabela (chaves, associações etc.) neste módulo; só "definir as tabelas e os campos do banco a partir das classes persistentes" como atividade de projeto do BD.

### Treino: esse objeto do SGRB vai para o banco? (gabarito)
| Objeto | Classificação | Justificativa |
|---|---|---|
| Buraco (registrado pelo cidadão) | Persistente | entidade; DB Buraco |
| Tela de Registro de Buraco | Transiente | fronteira |
| Controlador do Registro de Buraco | Transiente | controle; some com a sessão |
| Cidadão (cadastrado) | Persistente | entidade; DB Cidadão |
| Ordem de Serviço | Persistente | entidade; OS pendentes consultadas em outras sessões |
| Tela de Confirmação da OS | Transiente | fronteira |
| Recurso (equipamentos e material) | Persistente | entidade; DB Recurso |
| Interface com o Sistema de Alocação de Recursos (sistema externo) | Transiente | fronteira com sistema externo; os dados de veículos/equipes/equipamentos são mantidos pelo outro sistema |

### Treino: em que fase do componente de dados? (gabarito)
| Atividade | Fase |
|---|---|
| Descobrir que a consulta de buracos por região será a operação mais frequente | Análise/modelagem |
| Escolher BD relacional para dados cadastrais e NoSQL para fotos | Projeto do BD (seleção do tipo) |
| Escrever o código que grava uma nova OS no banco | Implementação |
| Verificar se o Módulo Buraco consegue ler e gravar no DB Buraco | Teste (acesso aos dados) |
| Modelar que dados de um cidadão precisam ser guardados | Análise/modelagem |
| Definir tabelas e campos do banco a partir das classes persistentes | Projeto do BD (estrutura) |
| Verificar se o caso de uso Preencher OS funciona com o banco real | Teste (integração com o sistema) |
| Definir as operações que o banco oferecerá a cada módulo de negócio | Projeto do BD (operações) |

### Quiz (revisão da aula)
1. **Atividades do projeto de dados?** Análise/modelagem · projeto do BD · implementação · teste de acesso — integradas às do sistema (detalhes acima).
2. **O que é classe persistente?** Classe cujos objetos sobrevivem entre sessões de uso — as classes de entidade. Controle e fronteira são transientes.
3. **Principal objetivo do projeto de dados?** Definir os dados persistentes, estruturá-los e definir a sua manipulação; implementados em BDs.
4. **Por que o BD não foi mencionado na análise?** Porque é implementação: implementa os dados definidos na análise; estrutura, manipulação e local de armazenamento dos atributos são decisões de projeto.
5. **Onde ficam os dados persistentes?** MVC: no Model. Camadas: camada de persistência e camada de banco de dados.
6. **Objetivos do projeto de BD?** Estrutura e manipulação · segurança (falhas e acesso não autorizado) · compartilhamento.
7. **DDL × DML?** Definição (organização dos dados) × manipulação (operações sobre os dados).

---

## Módulo P3·07 — Teste de Software (18ª aula, 23/11/2026; base Pressman; Maxim, 2020)

Testar é **executar o programa com a intenção de encontrar erros** — e **nenhum teste prova que eles não existem**. Níveis: unidade (a classe) · integração (componentes e casos de uso) · validação (expectativas do usuário) · sistema (falhas, segurança, carga).

### Fundamentos: testes não podem provar a ausência de defeitos
Por quê? Um teste só mostra o que acontece com as entradas tentadas; não tentar uma entrada não diz nada sobre ela — e testar todas é impossível. **O teste mostra a presença de erros, nunca a ausência.**

**Objetivos de testes**
- O processo de teste executa os programas com a intenção de encontrar um erro.
- Um **bom caso de teste** tem alta probabilidade de encontrar erros ainda não detectados.
- Logo, cada teste depende dos testes anteriores — o que justifica ter um **plano de testes**.
- **Teste bem-sucedido = teste que achou erro.**

**Quando finalizar os testes?** (perguntas abertas — a estratégia responde) Nunca? Quando acabam tempo e recurso? Como definir sistematicamente o que testar? Como confiar no teste se o código muda durante a correção? Como prever o fim dos testes?

### Processo de teste: Teste → Avaliação → Depuração (+ Avaliação da qualidade)
| Etapa | Entra | Sai / faz |
|---|---|---|
| **Teste** | software + plano e procedimento de testes | resultados; execução do software para detectar erros |
| **Avaliação** | resultados × resultados esperados | se batem: software testado; senão: **erros** (→ depuração) e **taxa de erros** (→ avaliação da qualidade) |
| **Depuração** | erros | encontra a causa e os remove; sai com **motivos de erro** (→ avaliação da qualidade). Não determinística |
| **Avaliação da qualidade** | taxa de erros, motivos de erro, parâmetros de qualidade | estima a qualidade e mantém o nível especificado inicialmente |

**Teste ≠ depuração:** teste = execução do software para **detectar** os erros; depuração **remove** os erros detectados (encontrar a causa e remover).

**Qualidade de software**
- Software com poucos erros nos testes — feitos com um bom plano — tende a ter melhor qualidade.
- Alterar o software durante teste e depuração pode introduzir novos erros.
- A qualidade pode ser estimada pela **taxa de erros detectados**. A avaliação da qualidade mantém o nível especificado inicialmente.

### Doze princípios de teste
1. Teste é um conjunto de atividades que garante o funcionamento do sistema conforme a especificação; pode ser **planejado com antecedência** e conduzido de forma **sistemática**.
2. Teste é a **execução** do software, avaliando os resultados em relação ao esperado.
3. **Revisões técnicas** (análise de documentos e códigos) podem eliminar erros **antes** do início do teste.
4. Todos os testes devem poder ser **rastreados para os requisitos do cliente**: os componentes testados fazem parte de funções ligadas a requisitos, e os defeitos mais graves são o não atendimento de requisitos.
5. É **impossível** realizar teste exaustivo.
6. Atividades antes do teste: **avaliação da testabilidade** (desde a análise); **planejamento** (inicia com o modelo de requisitos completo, termina com o modelo de projeto definido); **casos de teste** com entradas, saídas e procedimentos (completados com o projeto consolidado).
7. Os testes começam no escopo de **componentes** e progridem pela **integração** de conjuntos de componentes até o **sistema**.
8. A execução pode ser feita por desenvolvedores e/ou por um **grupo independente de teste** (sistemas de grande porte ou críticos — maior custo).
9. Teste e depuração são atividades diferentes.
10. A depuração consiste em **encontrar a causa** dos erros.
11. A depuração é **não determinística**.
12. O que ajuda: experiência dos profissionais; modelos bem feitos e revisados; códigos com qualidade e revisados. Modelos, documentos e códigos com qualidade facilitam a depuração.

### Teste exaustivo (Pressman; Maxim, 2020): 3.170 anos
Programa em C com **dois laços aninhados**, cada um executando **de 1 a 20 vezes**, e **quatro if-then-else** no laço interno → cerca de **10^14 caminhos** possíveis. Processador "mágico" que prepara, executa e avalia um caso em **1 ms**, 24 h/dia, 365 dias/ano → **3.170 anos**.
| Tempo por caso | Tempo total |
|---|---|
| 1 s | ~3.170.979 anos (10^14 s) (nota: cálculo do simulador) |
| 1 ms | ~3.170 anos (número do slide) |
| 1 µs | ~3 anos ("mesmo um milhão de testes por segundo leva ~3 anos — para um programa de poucas linhas") |
**Conclusão:** é inviável fazer teste exaustivo; programas reais têm muito mais caminhos — é preciso escolher o que testar, com plano e estratégia.

### Estratégia de teste = como o software vai ser testado
**Deve considerar:** planejamento de teste; projeto de casos de teste; execução de teste; registro e avaliação dos dados resultantes.
**Deve conter e ser:**
- Testes de **nível baixo** para verificar código e de **nível alto** para validar as funções em relação aos requisitos do cliente.
- Um **guia para os técnicos** e **pontos de controle para os gerentes**.
- **Flexível**, customizável para abordagens diferentes: OO, estruturado, web etc.

**A espiral (cada produto tem seu tipo de teste):** o desenvolvimento vai de fora para dentro (sistema → requisitos → projeto → código); o teste volta de dentro para fora (unidade → integração → validação → teste de sistema).
| Produto | Tipo de teste | O que testa |
|---|---|---|
| Código | Unidade | algoritmos e estrutura de dados; nível baixo, verifica o código; em OO a unidade é a classe |
| Projeto | Integração | interface entre unidades; usa diagramas de componentes e de sequência |
| Requisitos | Validação | requisitos de software; atende às expectativas do documento de requisitos? |
| Sistema | Teste de sistema | requisitos de sistema; software como parte de um sistema baseado em computador: recuperação de falhas, segurança, estresse, carga |

### Testes de software orientado a objetos
**Teste de unidade — a unidade é a classe**
- As operações são testadas **no contexto da classe**, e não como operações independentes.
- O **Diagrama de Transição de Estados (DTE)** da classe ajuda a analisar o seu funcionamento dinâmico. (modelo de apoio: DTE)

**Teste de integração — feito pelos casos de uso**
- O teste de um caso de uso avalia a integração das operações das classes acionadas **apenas por esse caso de uso** — portanto é preciso **testar todos os casos de uso**.
- Considera os resultados de projeto: **diagramas de componentes** e **diagramas de sequência** com classes e componentes. (modelos de apoio: componentes + sequência)

**Dois tipos de integração**
- **Por componentes (serviços da arquitetura):** testam-se os serviços oferecidos pelos componentes da arquitetura, **começando pelos mais simples**. Um componente testado passa a ser uma **caixa preta** que fornece os serviços especificados.
- **Por casos de uso (funcionalidades do sistema):** testam-se os casos de uso; **os casos de uso incluídos são testados primeiro**. Os **diagramas de sequência** fornecem a base. Por que incluídos primeiro? O caso de uso base os chama: se o incluído já foi testado, um erro no teste do base aponta para o próprio base.

### Outros tipos: validação, regressão e sistema (independem da tecnologia — OO, estruturado, web)
- **Validação — atendeu às expectativas?** Tem sucesso quando o software atende às expectativas do usuário, **registradas no documento de requisitos**. Casos de uso testados **simulando o uso do sistema nos processos de negócio**.
- **Regressão — a mudança quebrou algo?** **Reexecuta um subconjunto de testes já realizados após alterações**, para garantir que não houve efeitos colaterais. Na prática o subconjunto depende do **impacto da alteração**: identificar a parte afetada e testá-la. A rigor seria preciso refazer todos; a seleção é feita com base nos **documentos de projeto e de teste**; software bem estruturado → menos chance de resultados inesperados. **Ferramentas de automação** guardam entradas, saídas e procedimentos e avaliam resultados automaticamente.
- **Sistema — o sistema todo:** o software é só uma parte do sistema. O teste de sistema exercita, da forma mais completa possível, o **sistema baseado em computador** — muitas vezes com profissionais de outras áreas.

**Exemplos de testes de sistema**
1. **Recuperação de falhas:** forçar falhas de vários modos para verificar se detecção e recuperação funcionam (recuperação automática, reinicialização, recuperação de dados). Quando não dá para executar (ex.: mecanismo de acionamento de míssil), usar **análise de código e simulação**.
2. **Segurança de acesso:** verificar se os mecanismos de proteção contra acessos indevidos são eficientes (funcionários descontentes e hackers).
3. **Estresse:** executar com demanda **não típica** de recursos, **acima do projetado**: mais interrupções, mais entrada de dados, exceder memória, derrubar o SO, mais acesso a disco.
4. **Carga / desempenho:** uso de recursos — tempo de resposta, transações por minuto, uso do processador — **no sistema integrado**. Precisa de ferramenta que simule muitos usuários.

### Treino: que tipo de teste é esse? (SGRB — gabarito)
| Situação | Tipo | Justificativa |
|---|---|---|
| Testar operações da classe Buraco usando o DTE para cobrir todas as transições | Unidade | unidade é a classe; DTE apoia |
| Executar o caso de uso Preencher OS seguindo seu diagrama de sequência | Integração | por casos de uso; sequência é a base |
| Após corrigir o cálculo da prioridade, reexecutar os testes dos casos de uso que a usam | Regressão | subconjunto escolhido pelo impacto |
| Simular 5.000 cidadãos registrando buracos ao mesmo tempo após chuva forte | Sistema | carga/estresse, ferramenta que simula múltiplos usuários |
| Encarregado da prefeitura usa o sistema num dia de trabalho simulado para ver se atende ao pedido | Validação | expectativas do usuário, simulando processo de negócio |
| Testar os serviços do Módulo Recurso antes de integrá-lo ao Módulo OS | Integração | por componentes, mais simples primeiro; depois vira caixa preta |
| Desligar o servidor no meio de um registro para ver se os dados são recuperados | Sistema | recuperação de falhas |
| Tentar acessar a lista de OS sem estar autenticado | Sistema | segurança de acesso |
| Testar primeiro um caso de uso incluído e depois o base | Integração | por casos de uso, incluídos primeiro |
| Conferir, com o documento de requisitos, se cada função pedida pela prefeitura está presente | Validação | expectativas registradas no documento de requisitos |

### Treino: teste ou depuração? (gabarito)
| Atividade | Resposta | Justificativa |
|---|---|---|
| Rodar caso de teste com entrada "endereço vazio" e comparar com o esperado | Teste | executar e avaliar em relação ao esperado |
| Descobrir que o erro vinha de variável não inicializada no Módulo Buraco | Depuração | encontrar a causa |
| Corrigir a variável e recompilar | Depuração | remover o erro |
| Executar o plano de testes de integração de Registrar buraco | Teste | execução para detectar erros |
| Inserir mensagens de log para entender onde o cálculo diverge | Depuração | investigação da causa (não determinística) |
| Registrar que 3 de 40 casos de teste falharam | Teste | registro e avaliação dos resultados; taxa de erros alimenta a avaliação da qualidade |

### Quiz (revisão da aula)
1. **Objetivo principal de teste?** Executar o programa com a intenção de encontrar erros. Bom caso de teste = alta probabilidade de achar erros ainda não detectados. Testes não provam ausência de defeitos.
2. **Por que organizar os testes?** Cada teste depende dos anteriores e o teste exaustivo é impossível: é preciso escolher sistematicamente o que testar, rastrear até os requisitos e progredir de componentes até o sistema → plano e estratégia.
3. **É possível prever a duração dos testes?** Não com exatidão: a aula deixa em aberto ("quando finalizar?"); a correção altera o código e pode introduzir novos erros, e a depuração é não determinística. Planejamento e taxa de erros detectados ajudam a estimar, mas não garantem o fim.
4. **O que é estratégia de teste?** A definição de como o software vai ser testado: planejamento, projeto de casos de teste, execução e registro/avaliação; testes de nível baixo (código) e alto (requisitos); guia para técnicos e pontos de controle para gerentes; flexível (OO, estruturado, web).
5. **Unidade de teste em OO e modelo que ajuda?** A classe · Diagrama de Transição de Estados.
6. **Dois tipos de integração e sua base?** Por componentes (serviços dos componentes da arquitetura, dos mais simples; diagramas de componentes) · por casos de uso (incluídos primeiro; diagramas de sequência).
7. **Validação × regressão?** Validação: atende às expectativas registradas no documento de requisitos, simulando o uso nos processos de negócio. Regressão: reexecuta subconjunto de testes após alterações, escolhido pelo impacto da mudança.
8. **Estresse × carga?** Estresse: demandas não típicas, acima das projetadas. Carga: mede desempenho (tempo de resposta, transações/min, uso do processador) no sistema integrado. Ambos exigem ferramentas que simulem múltiplos usuários.

(nota) Referências do módulo: Melnikoff & Risco Becerra, 18ª aula (23/11/2026); Pressman; Maxim, 2020 (exemplo do teste exaustivo); módulos P2·01 (DTE), P1·10–11 (sequência), P3·03 (componentes).

---
# PARTE B — P1 (processos, requisitos, casos de uso, classes, SGRB)

## Módulo 01 · Modelos de Processos de Software (aula 03/08)

### As 6 atividades típicas de desenvolvimento
Ordem lógica (não necessariamente sequencial): **1 Levantamento de requisitos → 2 Análise de requisitos → 3 Projeto → 4 Implementação → 5 Testes → 6 Implantação**. Não são um framework específico; são o esqueleto comum de quase todo processo.

| Atividade | Objetivo | Produto / sub-atividades |
|---|---|---|
| 1 Levantamento | Identificar e definir os requisitos a partir das necessidades dos futuros usuários, diretos e indiretos (consultas a documentos e interessados). | Conjunto de requisitos e sua descrição; **Documento (ou Especificação) de Requisitos**. |
| 2 Análise | Verificar se os requisitos levantados são **consistentes e completos**. | Análise de domínio (dados e regras de negócio com especialistas); análise de aplicação (descrição do sistema através de modelos — aspectos lógicos, independentes de plataforma, linguagem ou BD). |
| 3 Projeto | Detalhar e definir os aspectos **dependentes da implementação**, incluindo restrições de tecnologia (linguagem, BD, interface, SO). | Projeto de arquitetura; projeto detalhado; projeto de interface do usuário; projeto de dados. |
| 4 Implementação | Converter os modelos de projeto em código executável. | Codificação; reuso de componentes; bibliotecas e frameworks. |
| 5 Testes | Verificar o sistema em relação aos requisitos (verificação) e validá-lo em relação à necessidade real (validação). | Plano de teste, roteiro, relatório. Tipos: unidade, integração, validação, regressão. |
| 6 Implantação | Empacotar, distribuir e instalar no ambiente real. | Sistema em operação; manuais, treinamento, migração de software e dados. |

### Processo de software
- **Definição:** organiza as atividades de desenvolvimento em uma **sequência adequada ao projeto** — não existe forma única "correta", existe a mais adequada a cada contexto.
- **Para que serve:** avaliar o andamento (acompanhar progresso) e **gerar o cronograma** do projeto.
- **Modelo de processo** = a forma como as atividades se organizam no tempo.

### Modelos convencionais (antes dos ágeis)
**Cascata (1970, o mais antigo)**
- Uma atividade só começa após o término da anterior; cada fase concluída antes da próxima.
- Pode-se voltar a atividades anteriores só em caso de necessidade.
- Interação com o cliente tipicamente **no início e no fim**.
- Crítica: assume que é possível definir **todos os requisitos no início** — nem sempre acontece e não é viável parar o projeto esperando informação. Na prática segue-se com os requisitos existentes e encaixam-se os faltantes depois; também não se implementa tudo para testar no fim (ciclo implementação/teste por parte). Quem "usa cascata" costuma adequá-lo.

**Iterativo e Incremental** (mais realista, nascido da experiência prática)
- **Iterativo:** sistema desenvolvido através de vários passos similares.
- **Incremental:** em cada passo o sistema é estendido com mais funcionalidades.
- Divide em **ciclos**; cada ciclo cobre um subconjunto de requisitos e repete as atividades típicas.
- **Vantagens:** incentiva a **participação do usuário** ao longo do projeto; melhor **gerenciamento de riscos** (risco = possibilidade de eventos que causem prejuízo: custo, cronograma, qualidade, satisfação do cliente).
- **Desvantagem:** **gestão mais difícil** (coordenar ciclos, decidir o que entra em cada iteração, coerência entre incrementos).

### Modelos ágeis — Manifesto Ágil
- Antes de 2001: insatisfação com modelos convencionais, vistos como rígidos e burocráticos.
- **Agosto/2001:** 17 especialistas lançam o Manifesto Ágil. Hoje a **Agile Alliance** (sem fins lucrativos) mantém os princípios.

**4 valores** (esquerda vale MAIS, mas a direita tem valor):
| Valor mais importante | Apesar de importante |
|---|---|
| Indivíduos e interação | Processos e ferramentas |
| Software em funcionamento | Documentação compreensível (abrangente) |
| Colaboração do cliente | Negociação de contrato |
| Resposta à mudança | Cumprimento de plano |

"…while there is value in the items on the right, we value the items on the left more."

### Os 12 princípios da Agile Alliance
1. Prioridade mais alta: **satisfazer o cliente** com entregas antecipadas e contínuas de software com valor.
2. **Aceitar mudanças** de requisitos mesmo em fases adiantadas — mudança é vantagem competitiva.
3. **Entregar frequentemente** software funcionando, de **semanas a dois meses**, preferência por intervalos menores.
4. Pessoas de negócio e desenvolvedores em **colaboração diária**.
5. **Indivíduos motivados**, com ambiente, suporte e confiança.
6. Conversa **face a face** é o método mais eficiente de troca de informação.
7. **Software em funcionamento é a principal medida de progresso.**
8. **Desenvolvimento sustentável** — ritmo constante indefinidamente (patrocinadores, devs, usuários).
9. Atenção contínua à **excelência técnica** e bom projeto melhora a agilidade.
10. **Simplicidade** — a arte de maximizar a quantidade de trabalho **não** feito.
11. Melhores arquiteturas, requisitos e projetos emergem de **equipes auto-organizadas**.
12. Em intervalos regulares a equipe **reflete** e ajusta seu comportamento.

### Armadilhas — mitos sobre ágil
- Mito 1: "não precisa gerar documentos" → falso; valoriza-se mais software funcionando que documentação exaustiva ≠ documentação zero.
- Mito 2: "não precisa definir requisitos" → falso; muda a forma como são levantados e revisados nos ciclos.
- Mito 3: "produzir rápido sem perder tempo com documentos" → velocidade não substitui excelência técnica (princípio 9).
- Simulador (nota do guia): na cascata, requisito novo no meio do caminho não tem como voltar sem reiniciar; no iterativo entra no próximo ciclo.

### Quiz M01
- **Principais atividades?** Levantamento, análise, projeto, implementação, testes, implantação.
- **O que são modelos de processo?** Formas de concatenar as atividades em sequência adequada ao projeto; permitem avaliar andamento e gerar cronograma.
- **Como organizar as atividades?** Cascata (fase termina antes da próxima) ou iterativo-incremental (ciclos, cada um entrega incremento), entre outras.
- **Mensagens dos ágeis?** Indivíduos e interação, software funcionando, colaboração com cliente, resposta à mudança — sem descartar o lado direito, apenas priorizando o esquerdo em conflito.

---

## Módulo 02 · Levantamento e Análise de Requisitos (aula 08/08)

### Vocabulário
- **Domínio:** área de conhecimento ou atividade específica, com conceitos e terminologia próprios (aviação comercial, financeira, instituição de ensino). Entendê-lo é pré-requisito para entender requisitos.
- **Especialista de domínio:** conhece profundamente o domínio, mas em geral **não** é especialista em desenvolvimento. Fonte do conhecimento de negócio, não da solução técnica.
- **Stakeholders:** **todas as pessoas afetadas** pelo sistema (passageiro, operador de metrô, gerente, diretor de operação). Nem todo stakeholder é usuário direto.
- **Analista:** realiza levantamento e análise; competência central **não é técnica**: saber conversar e extrair dados de especialistas e stakeholders.
- Pressman: "Sei que você acha que entendeu o que você pensa que eu disse, mas será que o que você ouviu foi o que eu quis dizer?" — especialista precisa explicar bem, analista ouvir bem; muitas falhas nascem aqui.

### Requisitos = características que definem um sistema — 3 categorias
| Tipo | Significado | Exemplos |
|---|---|---|
| **Funcionais (RF)** | **O que o sistema faz** — funções oferecidas aos usuários. | cadastrar, reservar, calcular, emitir |
| **Não funcionais (RNF)** | **Como o sistema precisa ser**. | desempenho, portabilidade, segurança, facilidade de uso (usabilidade), funcionar sem falhas (confiabilidade/tolerância a falhas), capacidade de ser alterado |
| **Restrições ao desenvolvimento** | Limites impostos **de fora** ao projeto; não descrevem comportamento, descrevem o "cerco". | custos e prazos, plataforma de execução, aspectos legais, regras de negócio |

**Classificador (10 enunciados do guia, Sistema de Hotel):**
| Enunciado | Tipo | Por quê |
|---|---|---|
| Permitir reservar quarto para período | RF | função oferecida |
| Consulta de disponibilidade < 2 s | RNF | desempenho de função existente |
| Em produção até 31/dez | Restrição | prazo |
| Emitir nota fiscal no checkout | RF | função em resposta a evento |
| Dados pessoais criptografados | RNF | segurança, atravessa várias funções |
| Seguir a LGPD | Restrição | aspecto legal |
| Rodar em Windows e Linux | RNF | portabilidade (se imposta por contrato/infra, vira restrição — depende de quem impôs) |
| Desenvolvido em Java por decisão da diretoria de TI | Restrição | plataforma imposta |
| Cancelar reserva registrada | RF | detalhamento de "Reservar quarto" |
| Recepcionista sem treinamento registra checkin em ≤ 3 min | RNF | facilidade de uso (mensurável, não é função nova) |

### Atividade 01 — Levantamento de requisitos
- **Objetivo principal:** **uniformizar a visão** dos usuários e da equipe técnica sobre o problema (não é só produzir lista). Equipe técnica e cliente definem juntos as necessidades.
- **Passos:** 1 entender o domínio → 2 identificar stakeholders → 3 identificar o problema → 4 estudo exploratório (necessidades dos stakeholders) → 5 **registrar consenso no documento de requisitos** (dá valor jurídico e prático; consenso cliente–fornecedor).
- **Técnicas** (combinadas, nenhuma basta sozinha):
  1. Leitura de obras de referência (vocabulário do domínio).
  2. Observação do ambiente do usuário (o que fazem ≠ o que dizem).
  3. Entrevista com usuários e especialistas — técnica central.
  4. Reuso de análises anteriores.
  5. Avaliação de sistemas existentes do mesmo domínio (concorrentes, legado).

### Documento de requisitos
- Dificuldade: ser entendido por **não técnicos** (cliente, aprova) e **técnicos** (equipe, constrói).
- **Conteúdo:** problema a ser resolvido · necessidades dos usuários · **escopo** · descrição dos requisitos no nível adequado de detalhe.
- **Escopo:** o que faz e o que **não** faz parte; qualquer alteração muda os recursos do projeto → descrito através dos **requisitos de negócio**.
- **Pontos relevantes:** conjunto **consistente e completo**; **ordenação por prioridade** (critérios explícitos); **identificação de requisitos voláteis**.
- **Exemplo Hotel — requisito de negócio → detalhados:** Cadastrar cliente → cadastrar/excluir/alterar/consultar cliente; Reservar quarto → reservar/cancelar/alterar/consultar reserva; Registrar checkin, Registrar despesa, Registrar checkout → registrar/cancelar/alterar/consultar; Imprimir nota fiscal → emitir/reimprimir/cancelar/consultar NF. Notas: o detalhado de mesmo nome é só uma operação do conjunto; quem cria registro tende a gerar cancelar/alterar/consultar; detalhamento não inventa função, explicita o implícito; checkout depende das despesas.

### Atividade 02 — Análise de requisitos
- Define **uma solução do problema sem se preocupar com a implementação** — não amarrar a solução a linguagem, SO, BD.
- Atividades: **estudo detalhado** (retomar e organizar os requisitos) e **construção de modelos**.

**Verificação × Validação** (cai em prova!)
| Verificação | Validação |
|---|---|
| Analisar se os **modelos** estão de acordo com os **requisitos levantados** | Assegurar que as **necessidades do cliente** estão sendo atendidas |
| "Estamos construindo o sistema **corretamente**?" | "Estamos construindo o sistema **certo**?" |

**Sub-atividades da análise**
- **Análise de domínio** (= análise de negócio): identificar e modelar objetos do mundo real e os processos e **regras de negócio**. Ex. instituição de ensino: aluno, professor, curso, disciplina, turma; regras: aprovação com nota ≥ 5 e frequência ≥ 70%; máx. alunos por turma depende da disciplina. Mundo real, independente de sistema.
- **Análise de aplicação:** parte de onde a de domínio parou; detalha objetos de domínio com foco no sistema e complementa com **objetos de computação** (ex.: telas e relatórios do Sistema Júpiter). Sistema específico, ainda sem tecnologia.

### Modelos
- **Modelo:** representação abstrata de um elemento, mostrando as características relevantes **sob um determinado foco** (maquete, aeromodelo, leiaute). Nenhum modelo representa tudo — intencional.
- **Para que modelar:** (1) comunicação entre envolvidos — ponto de referência comum; (2) gerenciamento de complexidade — vários modelos, cada um com uma finalidade; (3) previsão de comportamento — simulação; (4) redução de custos — corrigir no modelo é mais barato.
- Booch/UML: discutir o sistema inteiro antes do código. Modelagem OO com **UML**.

**Modelos básicos UML** (atividades e deployment vêm depois):
| Modelo | Descreve | Diagrama |
|---|---|---|
| Casos de Uso | funções do sistema a partir da necessidade dos usuários (visto de fora) | diagrama de casos de uso + descrições |
| Classes | estrutura (classes) | diagrama de classes |
| Interação | funcionamento via interação entre objetos | diagrama de sequência |
| Estados | comportamento ao longo do tempo | diagrama de transição de estados |

### Estudo de caso — Boia meteorológica
Boias coletam temperatura do ar, da água, velocidade do vento e localização; transmitem a navios; pedido de socorro quando náufrago aciona chave. **Funções:** coletar dados; enviar a cada **60 s**; enviar dados das últimas **24 h** quando solicitado; enviar pedido de socorro; ativar/desativar mensagem de socorro; acender/apagar luz vermelha. Definidas por engenheiros de sistema + meteorologistas + analistas.
- **CdU:** quais funções? Atores: **navio e náufrago**. Mais próximo do doc. de requisitos, mais fácil de validar com cliente.
- **Classes:** sensores (vento, temp. ar/água), chave de socorro, transmissor/receptor, luz vermelha, armazenamento do histórico.
- **Interação:** controlador pede dado ao sensor → leitura → armazena → aos 60 s monta e transmite (diagrama de sequência; cada função relevante gera o seu).
- **Estados:** coletando; transmitindo 60 s; atendendo pedido de 24 h; socorro com luz acesa. Eventos (fim de 60 s, chave acionada) provocam transições; é o modelo que mais revela requisitos esquecidos (eventos coincidentes).

### Quiz M02
- **Requisitos?** Características que definem um sistema (não só funcionalidades).
- **Tipos?** Funcionais, não funcionais, restrições.
- **Como identificar?** Levantamento com técnicas combinadas (as 5 acima).
- **Como representar?** Documento de requisitos (técnicos e não técnicos) e depois modelos UML.
- **O que são modelos?** Representações abstratas sob um foco.
- **Para que servem?** Comunicar, dominar complexidade, prever, baratear.

---

## Módulo 03 · Modelo de Casos de Uso (aula 12/08)

### Definição e finalidade
- **Modelo de Casos de Uso:** representação das **funções do sistema observáveis externamente** e dos **agentes externos** que interagem com ele. O interno fica de fora deliberadamente. É o primeiro modelo UML construído e o que o cliente lê/valida.
- **Funções:** o que o sistema faz do ponto de vista de quem usa — não algoritmo, não tela: função completa (fazer saque, reservar quarto).
- **Encadeamento:** CdU → Classes → Interação. Descrição dos CdU alimenta identificação de classes e relacionamentos. **Casos de uso mal descritos causam erro na identificação de classes** (aparece só no projeto/implementação).

### Duas partes — ambas obrigatórias
| Diagramas de casos de uso | Descrição detalhada |
|---|---|
| Atores, casos de uso e relacionamentos | Texto padronizado por caso de uso |
| Definem o **contexto** (atores) e descrevem a **funcionalidade** (CdU; funcionalidade = conjunto de funções) | Relaciona atores, lista passos, condições de início e término, inclusões e extensões |
| **Alto nível de abstração**, visão de conjunto | **Precisão**; padrão adotado uniformiza entendimento (analistas, projetistas, programadores, testadores) |

### Elementos da notação (7)
- **Ator:** agente externo que interage com o sistema — pessoa, outro sistema ou dispositivo. **Define o contorno**: ator está fora, CdU está dentro. Ex. caixa eletrônico: Cliente (humano) e Sistema do Banco (sistema).
- **Caso de uso:** "função do sistema relevante para um ator, descrita em linguagem natural. Descreve uma **sequência completa de interações** entre o sistema e um ou mais atores, para atender à necessidade do ator que acionou o sistema."
- **Sistema** (retângulo/fronteira) — **opcional** no diagrama.
- **Comunicação, Inclusão, Extensão, Generalização** (relacionamentos).

**Ator primário × secundário**
- **Primário:** **inicia** o caso de uso; é dele a necessidade atendida (Cliente em "fazer saque").
- **Secundário:** participa, mas é **acionado pelo** caso de uso, não o inicia (Sistema do Banco em "fazer saque"; SOAD no SVIE).

### Os 4 relacionamentos (entre ator–CdU, CdU–CdU ou ator–ator)
| Tipo | Definição | Regras-chave | Quando usar |
|---|---|---|---|
| **Comunicação** (linha simples) | Conexão ator ↔ CdU: o ator interage com esse CdU | Ator pode ter vários CdU; CdU pode ter vários atores; **único que atravessa a fronteira** | Agente externo aciona ou é acionado; o conjunto define o contexto |
| **Inclusão `<<include>>`** | Partes comuns a vários CdU viram CdU separado, **chamado** pelos demais — semelhante a **chamada de rotina** | Execução **obrigatória**; pode ser chamado por vários; descrição indica o passo. **Seta tracejada parte de quem inclui → incluído** | Mesmo trecho repete em vários CdU (ex.: saque, extrato, transferência consultam saldo; "buscar usuário") |
| **Extensão `<<extend>>`** | CdU que **pode ser inserido** no CdU considerado **em uma determinada condição** | Execução **condicional**; o estendido é completo sozinho; condição e ponto de inserção na descrição. **Seta parte do que estende → estendido** (sentido inverso da inclusão) | Comportamento excepcional/opcional/raro (ex.: msg de saldo insuficiente no saque; taxa extra em alta demanda) |
| **Generalização (CdU)** | Comportamento do CdU genérico reutilizado pelos herdeiros, que acrescentam o específico | Herdeiro = tudo do genérico + o próprio; **triângulo vazado aponta para o genérico**; não é chamada, é herança | Variações da mesma função: receber pagamento → em dinheiro / por cartão |
| **Generalização (atores)** | Ator herdeiro tem o comportamento do pai + o próprio | Triângulo aponta para o mais genérico; herdeiro nunca perde CdU do pai | Perfis que se contêm: usuário → professor (faz tudo + "solicitar compra") → coordenador |

**Armadilha clássica:** include = sempre executa / seta do base para o incluído; extend = só sob condição / seta do extensor para o base. Ator secundário ainda é **comunicação** (não extensão).

### Caixa eletrônico — do texto aos casos de uso
Texto: cliente insere cartão, sistema pede senha, valida, exibe opções; cliente opta por saque, informa valor, sistema fornece, cliente retira. → **Dois CdU**, não um:
- **Fazer saque** — evento iniciador: cliente seleciona a operação de saque. Passos: 1 Cliente seleciona saque; 2 Sistema requisita quantia; 3 Cliente fornece quantia; 4 Sistema consulta o Sistema do Banco; 5 Sistema fornece a quantia; 6 Cliente retira. Pós: quantia retirada.
- **Autenticar cliente** — evento: cliente insere cartão. Passos: insere cartão; sistema pede senha; cliente digita; sistema solicita validação ao Sistema do Banco; sistema exibe menu. Pós: cliente autenticado e operações disponíveis.
- **Teste prático:** se um trecho tem **começo, fim e valor próprio para o ator**, é CdU separado. Outros cenários (depósito, saldo, transferência) — cada um um CdU.

### Ficha exemplo (M03) — CdU 2.1 Cadastrar usuário (biblioteca)
- Identificação: CdU 2.1 · Descrição: inserção de novo usuário · Evento iniciador: solicitação de cadastro de usuário · Ator: Bibliotecário (primário) · Pré: ator autenticado como Bibliotecário.
- Sequência: 1 Bibliotecário solicita cadastro; 2 Sistema solicita dados; 3 Bibliotecário fornece; 4 Sistema verifica consistência; 5 Sistema insere e exibe resultado.
- Pós: novo usuário cadastrado. Extensões: usuário já existe (passo 4) → msg, vai p/ passo 2; dados com erros (passo 4) → msg, passo 2. Inclusão: Busca usuário (passo 4).
- Notas do guia: numeração amarra CdU ao requisito (rastreabilidade); se não consegue nomear o evento iniciador, provavelmente não é CdU; pré-condição revela dependência entre CdU; sequência = só caminho de sucesso; pós-condição = critério objetivo de "terminou".

### Treino de relacionamentos (8 situações)
Cliente aciona caixa p/ saque → Comunicação · saque/extrato/transferência sempre consultam saldo → Inclusão · sem saldo emite erro no saque → Extensão · pagamento dinheiro/cartão reaproveitam "receber pagamento" → Generalização · professor faz tudo do usuário + compra → Generalização (atores) · Sistema do Banco acionado para validar senha → Comunicação (ator secundário) · "buscar usuário" extraído → Inclusão · taxa extra em alta demanda em "reservar quarto" → Extensão.

### Quiz M03
- **Para que serve?** Representar funções observáveis externamente e agentes; acordar com o cliente; base dos modelos seguintes.
- **CdU? Ator?** Função relevante para um ator (sequência completa de interações) · agente externo que define o contorno.
- **Por que relacionar atores e CdU?** Mostrar quem interage com o quê e delimitar o sistema (um primário, secundários acionados).
- **Partes do modelo?** Diagramas + descrição detalhada.
- **Para que cada parte?** Diagrama dá contexto e funcionalidade em alto nível; descrição dá precisão, uniformiza e é fonte para identificar classes.

---

## Módulo 04 · Construção do Modelo de Casos de Uso (Melnikoff, 15/08/2025)

### Os 7 passos (memorizar a ordem)
1. **Compreender a descrição** do sistema (supõe-se a mais consistente possível; contradições se propagam).
2. **Identificar atores.**
3. **Identificar casos de uso** para cada ator.
4. **Rever atores e casos de uso** — *antes* do diagrama.
5. **Elaborar diagrama(s).**
6. **Elaborar descrição detalhada.**
7. **Rever o modelo.**
Duas revisões: passo 4 (antes de desenhar — mais barato) e passo 7 (modelo completo).

### Passo 2 — Identificar atores (perguntas ao enunciado)
1. Que órgãos, empresas ou pessoas (cargos) irão utilizar o sistema?
2. Que outros sistemas irão se comunicar com o sistema?
3. Quem/o que obtém informação do sistema?
4. Quem/o que fornece informação ao sistema?
5. Alguém deve ser informado de alguma ocorrência no sistema?
6. **Quem está interessado em algum requisito funcional, mesmo que não use diretamente o sistema?** (a mais esquecida)
7. Em que lugar da organização o sistema vai ser usado?
8. **Quem/o que fornece suporte e manutenção?**

Acabamentos: (01) **consistência** dos grupos → identificar atores; (02) **similaridade** — organizar por perfil (dois cargos com mesmo papel podem ser um ator); (03) **papel** — descrever resumidamente (reaproveitado no campo Atores).

### Passo 3 — Identificar casos de uso
**Rodada 1 — necessidade do ator:** por que/para que usar? necessidades e objetivos? que informações o sistema deve produzir? ação que ocorre regularmente no tempo? **para cada RF existe ≥1 CdU?** (rastreabilidade) ator precisa informar eventos externos/mudanças?
**Rodada 2 — contexto das operações:** a função deve ser **desfeita** (CdU oposto)? precisa de CdU que **preceda**? que **suceda**? função que o ator **não inicia** — como é iniciada? ator precisa ser informado de ocorrências internas? → revela os CdU que ninguém pediu, mas o sistema precisa.

Para cada CdU:
- **Evento iniciador:** o que dispara a interação (preenche o campo da ficha).
- **Nome:** **verbo + objeto** ("pagar compras") ou **substantivo de ação + objeto** ("pagamento das compras").
- **Classificação 1 — Primário × Secundário:**
  - **Primários:** representam os **objetivos dos atores no negócio**; benefício direto; razão de existir do sistema. Ex.: montar lista de compras.
  - **Secundários:** não trazem benefício direto ao ator em relação ao negócio, mas são **necessários ao funcionamento adequado** (cadastros, manutenção de dados). Ex.: cadastrar produto da loja.
- **Classificação 2 — Criticidade:** mais complexos, mais desconhecidos, mais importantes para o negócio. Impacta a **estratégia de detalhamento**: complexos primeiro evitam surpresas; importantes para o cliente primeiro melhoram o diálogo.
- **Descrição sucinta** (~3 linhas) → reaproveitada no campo Descrição.
- **Pacotes:** agrupar relacionados para não poluir. Ex.: pacote cadastrar produto = cadastrar, excluir, alterar, buscar produto.

### Passo 5 — Diagrama
- Atores na **periferia**, CdU no **centro** — sugestão, não regra.
- Pode-se representar o **pacote** no lugar dos CdU contidos.
- Pequeno/médio porte: **10 a 20 casos de uso**, cabe em **uma folha A4** / tela.
- Maior porte: **mais de um diagrama**, por grupos logicamente relacionados (afinidade lógica, não tamanho).
- Critério único: diagrama de **fácil entendimento**.

### Passo 6 — Descrição detalhada
Antes: **definir critérios de priorização** (pode usar a criticidade) → **priorizar** → **selecionar padrão** → então **descrever** na ordem e no padrão. Padrão uniformiza a descrição feita por uma equipe.

### O padrão de 10 campos
| # | Campo | O que é | Exemplo / dica |
|---|---|---|---|
| 1 | **Identificador** | Numérico, para referência | CdU 1; CdU 2.1 (constituinte do pacote 2) — numeração hierárquica permite pacotes |
| 2 | **Nome** | Atividade realizada; verbo + objeto ou substantivo de ação + objeto | "pagar compras"; **igual ao do diagrama** (divergência = erro de consistência) |
| 3 | **Descrição** | Define o **objetivo** do CdU | Reaproveitar a descrição sucinta |
| 4 | **Evento Iniciador** | Nome do evento que inicia a execução | "solicitação de pagamento da compra" |
| 5 | **Atores** | Agentes externos participantes, indicando **primário e secundário** | Cliente BXX (primário), SOAD (secundário); ator novo → incluir na lista e descrever |
| 6 | **Pré-condições** | Condições que permitem iniciar (estado inicial) | "Cliente autenticado no aplicativo" |
| 7 | **Sequência de Eventos** | Passos do **fluxo principal**, explicitando o que o sistema faz | Passos **numerados**; cada passo explicita o **sujeito (ator ou sistema)**; só caminho de sucesso |
| 8 | **Pós-condições** | Condições verdadeiras após a execução (estado final) | Critério de necessidade satisfeita |
| 9 | **Extensões** | Fluxos **alternativos** (não principais) | **Operação alternativa** (outro tipo de pagamento) e **exceção** (pagamento não autorizado); anotar **passo** e **condição** |
| 10 | **Inclusões** | CdU usados pelo corrente (com descrição sucinta se necessário) | Identificar passos comuns a outros CdU e transformá-los em CdU para inclusão |

**Pacote na descrição:** CdU composto (ex.: cadastrar cliente = cadastrar, alterar, remover, consultar) é descrito como pacote "Caso de uso n" com cada constituinte n.1, n.2, n.3… no mesmo padrão (Figura 1).

### Passos 4 e 7 — Revisão (checklist)
**Atores:** todos encontrados/todos os papéis modelados? **cada ator em ≥1 CdU?** há pessoas na organização para cada papel? atores com papéis semelhantes → unir e ajustar o CdU.
**Casos de uso:** conjunto de CdU de cada ator cumpre sua responsabilidade? descrição clara quanto à necessidade? visão completa (ação e reação) ao estímulo externo? mostra evento iniciador e papéis? identifica info que o ator precisa saber e que o sistema precisa possuir? descreve ações para o objetivo? identifica interações conforme responsabilidades? passos de acordo com o que o usuário deseja? **todos os passos fazem parte de um mesmo objetivo? (senão separar)** condições de falha e sucesso claras? pré e pós claras? no final os objetivos do ator são atingidos?

**Dois testes que reprovam na hora:** ator sem CdU (não é ator, ou falta CdU); passos com objetivos diferentes (separar).

### Exemplo completo — SVIE (Sistema de Venda de Ingressos para Espetáculos)
Enunciado: Banco BXX; serviço no aplicativo do banco; SVIE lista espetáculos em cartaz em teatros conveniados; cliente escolhe espetáculo, dia, horário, lugares; SVIE reserva temporariamente, calcula total e pede ao **SOAD** (Sistema On-line de Autorização de Débito) verificar saldo; SOAD verifica, atualiza saldo e responde; saldo suficiente → reserva e envia ingressos; insuficiente → avisa e libera lugares.

- **Atores:** **Cliente** (primário de vender ingresso); **SOAD** (secundário — acionado); **Administrador** (manutenção de espetáculos, sessões e teatros).
- **CdU (4):** vender ingresso (primário); cadastrar teatro, cadastrar espetáculo, cadastrar sessão (secundários, cada um é **pacote**: cadastrar/alterar/remover/consultar).
- **Diagrama:** Cliente — vender ingresso — SOAD; Administrador — 3 cadastros.

**Ficha CdU 1 — Vender ingresso**
- Descrição: processo de venda de ingressos para os espetáculos cadastrados. Evento: seleção da venda de ingresso no aplicativo do banco. Atores: Cliente BXX (primário), SOAD (secundário). Pré: cliente autenticado no aplicativo.
- Sequência: 1 Cliente aciona venda; 2 Sistema apresenta lista de espetáculos; 3 Cliente seleciona espetáculo; 4 Sistema exibe datas/sessões com lugares vagos; 5 Cliente seleciona sessão; 6 Sistema apresenta mapa com vagos em destaque; 7 Cliente informa lugares e finaliza; 8 Sistema exibe como reservados (temporariamente indisponíveis) e pede confirmação; 9 Cliente confirma; 10 Sistema envia solicitação ao SOAD (via *enviar dados de transação*); 11 Sistema recebe autorização do SOAD (via *receber dados de transação*); 12 Sistema efetiva, marca como vendidos; 13 Sistema envia ingressos e confirmação e encerra.
- Pós: lugares vendidos; ingressos e confirmação enviados.
- Extensões: cancela reserva (passo 9) → cancela e encerra; altera lugares (passo 9) → vai p/ passo 7; SOAD não autoriza (passo 11) → cancela reserva temporária, msg de erro, encerra; erro de temporização com SOAD (passo 11) → idem.
- Inclusões: Enviar dados de transação (passo 10); Receber dados de transação (passo 11) — porque podem ser usados por outros CdU.
- Nível de abstração: conhecer o processo e definir passos da interação, **sem** algoritmos nem estruturas de dados.

**Pacote 2 — Cadastrar espetáculo** (ator Administrador; pré: autenticado como Administrador):
- **2.1 Cadastrar:** solicita → sistema pede dados → fornece → verifica se já cadastrado → insere e exibe → finaliza. Ext: já existe (4) → passo 2; dados inconsistentes (4) → passo 2; cancela (3). Inc: Consultar espetáculo (4).
- **2.2 Remover:** solicita → pede identificação → fornece → verifica se tem sessões programadas → remove → finaliza. Ext: tem sessões (4) → passo 2; cancela (3). Inc: Consultar sessões do espetáculo (4).
- **2.3 Alterar:** solicita → pede id → fornece → apresenta dados → altera e finaliza → verifica consistência → altera e exibe → finaliza. Ext: inconsistentes (6) → passo 5; cancela (5). Inc: Consultar espetáculo (4).
- **2.4 Consultar:** solicita → pede id → fornece → apresenta dados. Ext: cancela (3). Inc: —.
(Cadastrar sessão e teatro: semelhantes.)

### Treino — Primário, Secundário ou Pacote?
Montar lista de compras → **Primário** · Cadastrar produto da loja → **Secundário** · Cadastrar cliente (cadastrar/alterar/remover/consultar) → **Pacote** · Vender ingresso (SVIE) → **Primário** · Cadastrar espetáculo (SVIE) → **Pacote** · Manter dados de teatros atualizados → **Secundário** · Pagar compras (e-commerce) → **Primário** · Cadastrar produto (cadastrar/excluir/alterar/buscar) → **Pacote**.

### Estrutura do Documento de Casos de Uso (7 seções + referências)
1. **Introdução** — objetivo do documento; referenciar e ser compatível com a Especificação de Requisitos.
2. **Descrição do Sistema** — descrição sucinta, compatível com o enunciado.
3. **Diagramas de Casos de Uso.**
4. **Descrição de Atores** — sucinta.
5. **Descrição Sucinta de Casos de Uso** — 2 ou 3 linhas cada; reaproveitável na detalhada.
6. **Descrição de Casos de Uso** — padrão de 10 campos.
7. **Relação entre funções do sistema e casos de uso** — funções da Especificação de Requisitos realizadas pelos CdU; finalidade: **rastreabilidade** dos CdU para as funções de software; pode ser tabela.
8. **Referências** — citar pelo menos o documento com a descrição do sistema.

### Quiz M04
- **7 passos?** Compreender descrição → atores → CdU → rever atores e CdU → diagramas → descrição detalhada → rever modelo.
- **Primário × secundário?** Primário = objetivo do ator no negócio; secundário = necessário ao funcionamento, sem benefício direto.
- **Para que criticidade?** Definir a estratégia de detalhamento.
- **Sequência × extensões?** Sequência: fluxo principal numerado com sujeito explícito. Extensões: alternativas e exceções, anotando passo e condição.
- **Quantos CdU (pequeno/médio)?** 10 a 20, uma A4; maior → vários diagramas por grupos lógicos; pacotes.
- **Seção de relação funções × CdU?** Rastreabilidade CdU → funções de software (prova que nada ficou de fora).

### Armadilhas gerais (P1a)
- Verificação (modelo × requisitos, "corretamente") ≠ Validação (necessidade do cliente, "sistema certo").
- RNF descreve qualidade de função existente; restrição vem de fora (prazo, custo, lei, plataforma imposta).
- Análise **não** amarra a tecnologia; Projeto sim.
- Ator primário **inicia**; secundário é **acionado** — e ainda se liga por comunicação.
- CdU primário/secundário (benefício ao negócio) ≠ ator primário/secundário (quem inicia).
- Revisão (passo 4) vem **antes** do diagrama (passo 5).
- Fronteira do sistema é opcional; "autenticar" pode ser CdU próprio (caixa eletrônico) ou pré-condição (SVIE: "cliente autenticado").
- Nome na ficha = nome no diagrama.

---
## Módulo 05 · Exercício SGRB — Modelo de Casos de Uso

Enunciado 18/08/2026 · comentários dos professores 24/08/2026 · 1 relatório por grupo ("Os relatórios serão avaliados"). Relatório = 3 tabelas + 1 diagrama + fichas.

### Enunciado do SGRB, lido parágrafo a parágrafo
Cada parágrafo traz: quem age (ator), o que o sistema faz (função) ou o que guarda (dado).
- **§1 Contexto:** Prefeitura informatiza a gerência de reparo de buracos (Depto. de Obras Públicas). Serviço antigo continua em paralelo → **restrição de implantação, não caso de uso**. SGRB é da Prefeitura, não do cidadão.
- **§2-3 Cidadão:** registra buracos por aplicativo; cadastro com nome, CPF, RG, endereço, celular → ator Cidadão; função cadastrar cidadão.
- **§4 Registro:** cidadão cadastrado precisa **se autenticar** e informar endereço do buraco, dimensão aproximada, localização na via (meio da via / meio-fio), nível de obstrução (alto/médio/baixo), foto opcional → registrar buraco; "autenticar" justifica inclusão de *autenticar cidadão*.
- **§5 Vistoria:** Setor de Vistoria filtra trotes; toda manhã pede lista de buracos da região **em itinerário**, percorre, confirma características e atribui **prioridade inicial** (alta/média/baixa); registra por equipamento móvel → duas funções (obter lista; registrar resultado). Itinerário = comportamento reaproveitado → candidato a **inclusão**.
- **§6 OS:** para cada buraco confirmado o sistema **gera OS vazia** (ação do sistema disparada pela confirmação → inclusão, sem ator). Setor de Manutenção preenche consultando recursos com o **Sistema de Alocação de Recursos** (ator externo). Prioridade "**pode** ser alterada" → caso clássico de **extensão**.
- **§7-8 Programação/execução:** sistema gera programação na **véspera**, por regiões, com itinerário; informa equipes e encarregados. Encarregado informa por equipamento móvel conclusão, data, duração, recursos usados; se impedido, registra motivos e a Manutenção altera a OS (novas condições e prioridade). Gatilhos de calendário → discussão do ator **Tempo**.
- **§9-10 Recursos/relatórios:** ao final do dia recursos dos reparos concluídos são liberados; relatórios para o **Chefe do Departamento**, conteúdo **a definir** → registrar como pendência, não inventar relatórios.
- **Cuidado:** nem todo substantivo vira caso de uso, nem toda pessoa vira ator. A **equipe de reparo não é ator** (não digita nada); quem interage é o **encarregado**. Ator = quem troca informação com o sistema.

### Roteiro de oito passos (ordem dos professores)
1. Análise da descrição (mapear o caminho do buraco: cadastro do cidadão → registro → validação da prioridade → preenchimento da OS → programação → reparo → relatórios).
2. Identificação dos atores.
3. Identificação das funções para atores (nível grosso).
4. Definição dos casos de uso para funções (uma função → vários CdU).
5. Associação de atores para CdU (um CdU pode ter vários atores).
6. Identificação dos dados relevantes.
7. Elaboração do diagrama de CdU ("só agora").
8. Descrição detalhada de cada CdU.
Passos 1-6 = tabelas/listas; 7-8 = relatório propriamente dito (avaliado). Pular do enunciado direto ao diagrama é o erro mais comum.

### Tabela 1 — Atores
| Id | Ator | Descrição |
|---|---|---|
| A01 | Cidadão | Usa o app para avisar de buracos; cadastra-se antes (nome, CPF, RG, endereço, celular). |
| A02 | Funcionário do Setor de Vistoria | Recebe lista diária da região, confere em campo, confirma características e atribui prioridade inicial. |
| A03 | Funcionário do Setor de Manutenção | Preenche OS de buraco confirmado (serviços, recursos, prioridade); trata reparos impedidos. |
| A04 | Encarregado da Equipe de Reparo | Recebe programação do dia; informa conclusão ou motivos do impedimento. |
| A05 | Chefe do Depto. de Obras Públicas | Solicita relatórios gerenciais. |
| A06 | Sistema de Alocação de Recursos | Sistema externo: veículos, equipes, equipamentos, material e disponibilidade. |
| A07 | Tempo | Ator temporal: programação na véspera e liberação de recursos no fim do dia. |

- **Equipe de reparo é ator?** Não — geraria ator sem nenhum CdU.
- **Tempo é ator?** Escolha. Alternativa: funções automáticas do sistema. **Professores listaram só 5 atores**: cidadão, vistoria, manutenção, responsável pelo reparo, chefe (sem Tempo e sem Sistema de Alocação). Se incluir, **justificar no relatório**.
- **Administrador** (acrescentado pelos professores): acessa **todos** os CdU; não está no enunciado e costuma ser esquecido. No diagrama, candidato natural a **generalização** com os demais atores.

### Funções (nove citadas em aula)
1 Cadastrar cidadão · 2 Registrar buraco · 3 Gerar itinerário para validar buracos · 4 Confirmar buraco · 5 Preencher OS · 6 Gerar itinerário para reparar buraco · 7 Registrar resultado do reparo · 8 Registrar reprogramação de reparo · 9 Gerar relatório. (Itinerário aparece duas vezes, finalidades diferentes.)

### Tabela 2 — Funções e casos de uso (16 CdU, versão do guia)
| Id | Função | Descrição | Casos de uso — atores |
|---|---|---|---|
| F1 | Cadastrar cidadão | Cadastrar usuário do app e controlar acesso | 1 Solicitar cadastro de cidadão — Cidadão; 2 Autenticar cidadão — Cidadão |
| F2 | Registrar buracos | Receber avisos dos cidadãos | 3 Registrar buraco — Cidadão |
| F3 | Vistoriar buracos | Conferir existência, filtrar trotes, prioridade inicial | 4 Obter lista de buracos para vistoria — Vistoria; 5 Registrar resultado da vistoria — Vistoria; 6 Gerar itinerário (incluído); 7 Gerar ordem de serviço (incluído) |
| F4 | Gerenciar ordens de serviço | Definir o que fazer e com que recursos; prioridade atualizada | 8 Preencher ordem de serviço — Manutenção + Sist. Alocação; 9 Alterar prioridade de reparo — Manutenção; 10 Atualizar OS de reparo impedido — Manutenção + Sist. Alocação; 11 Consultar recursos necessários — Sist. Alocação (incluído) |
| F5 | Programar reparos | Lista do dia seguinte, por região, em itinerário; avisar encarregados | 12 Gerar programação de reparos — Tempo + Encarregado; 6 Gerar itinerário (incluído) |
| F6 | Acompanhar os reparos | Registrar o que aconteceu em campo | 13 Registrar conclusão de reparo — Encarregado; 14 Registrar impedimento de reparo — Encarregado |
| F7 | Liberar recursos | Devolver recursos no fim do dia | 15 Liberar recursos alocados — Tempo + Sist. Alocação |
| F8 | Gerar relatórios | Relatórios gerenciais | 16 Gerar relatório gerencial — Chefe do Depto. |

**Erro que custa nota:** nomes da coluna C idênticos ao diagrama e às fichas ("Registrar buraco" ≠ "Cadastrar um buraco" ≠ "Registrar Buracos").

### Uma função vira vários CdU (ponto mais enfatizado em 24/08)
Função "registrar buraco" → **5 CdU**:
- Registrar buraco: Cidadão
- Alterar buraco: Cidadão, Vistoria, Manutenção, Responsável pelo reparo
- Consultar buraco: todos os atores
- Excluir buraco: **só Setor de Vistoria**
- Listar buracos: todos os atores

**Nomeação:** CdU = **verbo + objeto**. "Gerenciamento de OS", "Acompanhamento da execução" são nomes de função, não de CdU. Nome da ficha = nome do diagrama.

### Tabela 3 — Dados relevantes
(Não é modelo de classes ainda.) Em aula: cidadão, buraco, OS, itinerário para validação, itinerário para reparo (**dois itinerários = dois dados distintos**).
| Id | Dado | Conteúdo |
|---|---|---|
| 1 | Cidadão | nome, CPF, RG, endereço, celular, senha |
| 2 | Buraco | endereço, região, dimensão aprox., localização na via, nível de obstrução, foto (opc.), quem avisou, situação |
| 3 | Vistoria | data, quem vistoriou, confirmação, prioridade inicial |
| 4 | Ordem de serviço | buraco, serviços, recursos, prioridade, data prevista, situação |
| 5 | Recursos | veículos, equipes, encarregados, equipamentos, material, disponibilidade |
| 6 | Itinerário | região, ordem de visita, finalidade (validação ou reparo) |
| 7 | Programação | data da saída, região, itinerário, equipe e encarregado, ordens do dia |
| 8 | Execução | data, duração, recursos usados, motivo quando não sai |

### Diagrama de CdU (notação + figura `diagrama-casos-uso-sgrb.png`)
- **Comunicação:** linha simples ator–CdU, **sem seta**.
- **«include»:** seta tracejada do **base → incluído**; sempre executa. No SGRB: autenticar cidadão, gerar itinerário, gerar OS, consultar recursos.
- **«extend»:** seta tracejada da **extensão → base**; só sob condição. No SGRB: **alterar prioridade de reparo** (única extensão).
- Diagrama não deve trazer nada novo; se um CdU surge só nele, a Tabela 2 está incompleta.

**Descrição da figura (versão de referência):** caixa "Sistema de Gerência de Reparo de Buracos (SGRB)" com 16 elipses.
- À esquerda (atores bonecos): **Cidadão** → Solicitar cadastro de cidadão, Registrar buraco. **Funcionário do Setor de Vistoria** → Obter lista de buracos para vistoria, Registrar resultado da vistoria. **Funcionário do Setor de Manutenção** → Preencher ordem de serviço, Atualizar OS de reparo impedido e (linha longa) Alterar prioridade de reparo. **Encarregado da Equipe de Reparo** → Registrar impedimento de reparo, Registrar conclusão de reparo, Gerar programação de reparos. **«tempo» Tempo** (retângulo) → Gerar programação de reparos, Liberar recursos alocados. **Chefe do Depto. de Obras Públicas** → Gerar relatório gerencial.
- À direita (fora da caixa): **«sistema» Sistema de Alocação de Recursos** (retângulo) → Consultar recursos necessários, Liberar recursos alocados.
- Coluna direita interna (incluídos): Consultar recursos necessários, Gerar itinerário, Autenticar cidadão, Gerar ordem de serviço; no topo, Alterar prioridade de reparo.
- «include» (azul tracejado): Registrar buraco → Autenticar cidadão; Obter lista de buracos para vistoria → Gerar itinerário; Gerar programação de reparos → Gerar itinerário; Registrar resultado da vistoria → Gerar ordem de serviço; Preencher ordem de serviço → Consultar recursos necessários; Atualizar OS de reparo impedido → Consultar recursos necessários.
- «extend» (vermelho tracejado): Alterar prioridade de reparo → Preencher ordem de serviço.

**Checklist antes de entregar:** todo ator da Tab. 1 no diagrama? todo CdU da Tab. 2? nomes idênticos? toda inclusão das fichas desenhada?

### Descrição detalhada (padrão de 10 campos)
Passos **numerados** e com **sujeito explícito** (ator ou sistema): "Os dados são informados" ✗; "Cidadão informa os dados" ✓.

**CdU 3 · Registrar buraco** — Descrição: cidadão avisa pelo app que achou um buraco. Evento iniciador: cidadão pede para registrar. Ator: Cidadão. Pré: cidadão cadastrado e autenticado. Sequência: 1 Cidadão pede registro; 2 Sistema pede dados; 3 Cidadão informa endereço, dimensão, localização, obstrução e foto opcional; 4 Sistema confere dados; 5 Sistema salva como "aguardando vistoria" e mostra protocolo. Pós: buraco na lista da região aguardando vistoria. Extensões: dados faltando (p.4) → avisa e volta ao 2; buraco já registrado no endereço (p.4) → avisa e junta ao existente. Inclusão: Autenticar cidadão (p.1).

**CdU 8 · Preencher ordem de serviço** — Descrição: Manutenção define o que fazer e com quais recursos. Evento: funcionário pede lista de ordens em aberto. Atores: Funcionário de Manutenção; Sistema de Alocação de Recursos. Pré: OS em aberto criada após a vistoria. Sequência: 1 Funcionário pede lista; 2 Sistema mostra ordens por prioridade; 3 Funcionário escolhe; 4 Sistema mostra dados do buraco e da OS; 5 Sistema consulta recursos necessários; 6 Funcionário define serviços, recursos e data prevista; 7 Sistema confere dados e disponibilidade; 8 Sistema salva, reserva recursos, marca "pronta para programar". Pós: OS preenchida, recursos reservados. Extensões: Alterar prioridade de reparo (p.6); recurso ocupado (p.7) → volta ao 6. Inclusão: Consultar recursos necessários (p.5).

### Comentários dos professores (24/08) — checklist
1. Análise da descrição vem antes de tudo (desenho informal do fluxo do buraco, ator sob cada etapa).
2. Cinco atores (sem Tempo, sem Sist. de Alocação) — incluir exige justificativa.
3. Uma função gera um conjunto de CdU (registrar, alterar, consultar, excluir, listar). Uma função por CdU ⇒ passo 4 foi pulado.
4. Existe um Administrador (acessa todos os CdU).
5. Itinerário aparece duas vezes nos dados (validação e reparo).

### Armadilhas (8)
1. Nomes diferentes para o mesmo CdU. 2. Ator no diagrama que não está na tabela (ou ator sem nenhuma linha — todo ator precisa de ≥1 comunicação). 3. Inclusão declarada na ficha que não existe na Tab. 2/diagrama. 4. CdU com nome de função (não é verbo+objeto). 5. Ator errado no gatilho automático (programação na véspera atribuída ao encarregado inverte quem inicia). 6. Numeração com buracos (A01…A04, A06). 7. Seta na comunicação (só include/extend têm seta tracejada). 8. Passo sem sujeito ("É feita a validação").

### Quiz
- **Por que equipe não é ator e encarregado é?** Ator troca informação com o sistema; quem opera o equipamento móvel é o encarregado.
- **Gerar itinerário: include ou extend?** Inclusão — sempre executa e é comum a lista de vistoria e programação de reparos.
- **Única extensão?** Alterar prioridade de reparo — "pode" ser alterada no preenchimento da OS (reavaliação dos dados e existência de recursos).
- **Em quantos CdU "registrar buraco" se desdobra?** Cinco.
- **Por que OS vazia não tem ator?** É disparada pela confirmação do buraco; incluída por "registrar resultado da vistoria".

---

## Módulo 06 · Modelo de Classes

### Onde entra
Três visões UML: **casos de uso** (funções; diagrama de CdU), **estrutural** (estrutura; diagrama de classes), **dinâmico** (comportamento; diagramas de interação e de estados). Entrada: descrição dos CdU → leitura de **substantivos (classes) e verbos (operações)** → classes e relacionamentos. Funcionalidade OO = colaboração entre objetos por troca de mensagens ⇒ dependências entre classes; uma função raramente vive numa só classe.

### Classe
- **Definição:** descrição de um conjunto de objetos que compartilham mesmos atributos, operações, relacionamentos e semântica. Retângulo com compartimentos: **nome** (singular, centralizado), **atributos**, **operações**, **responsabilidade**. Ex.: ContaBancaria — numero, saldo, dataAbertura; criar(), bloquear(), desbloquear(), creditar(), debitar(); responsabilidade "Representar uma conta bancária de um cliente".
- **Evolução do detalhe:** início da análise = nome + responsabilidade; análise/projeto = atributos e operações principais (tipo/visibilidade podem faltar); após implementação = tudo.
- **Responsabilidade:** "para que existe esta classe?" — não é lista de operações nem resumo de atributos. Se não cabe em uma frase, talvez não deva existir ou seja duas.
- Conceitos iguais aos de POO; o foco aqui é a **notação**.

### Tipos de relacionamento
Relacionamento existe ⇔ troca de mensagens entre objetos.
| Tipo | Ideia | Notação |
|---|---|---|
| Associação | classes se conhecem e trocam mensagens | linha simples (Cliente tem ContaCorrente) |
| Classe associativa | informação pertence à ligação | classe ligada à linha por **tracejado** (Pessoa–Empresa → Trabalho) |
| Agregação | todo-parte, parte sobrevive | **losango vazio ◇** na ponta do todo |
| Composição | todo-parte, parte morre com o todo | **losango cheio ◆** na ponta do todo |
| Herança | é-um; parte comum na superclasse | **triângulo vazio △** apontando para o pai |
**Não confunda:** agregação afirma contenção; sem contenção, losango diz algo falso.

### Associação: anotações, multiplicidade, conectividade
Até 5 anotações: **nome**, **direção de leitura**, **papéis** (ex.: empregado/empregador), **multiplicidades** (uma em cada ponta). Leitura: Pessoa trabalha para * Empresas; Empresa emprega 1..* Pessoas. **A multiplicidade fica na ponta oposta** à classe que inicia a frase.

| Nome | Símbolo | Significado |
|---|---|---|
| Apenas um | 1..1 (ou 1) | exatamente um |
| Zero ou muitos | 0..* (ou *) | pode não haver; sem limite |
| Um ou muitos | 1..* | pelo menos um |
| Zero ou um | 0..1 | opcional, no máximo um |
| Intervalo | limi..lims | ex.: 2..4 |

**Conectividade** (consequência das duas multiplicidades): um-para-um (0..1/1 nos dois lados); um-para-muitos (0..1/1 de um lado e */1..*/0..* do outro); muitos-para-muitos (muitos nos dois).
Treino (gabarito): Cliente 1—* ContaCorrente = 1:N; Pessoa 1..*—* Empresa = N:N; Pessoa 0..1—1 CarteiraDeTrabalho = 1:1 (talvez uma classe só); Pedido 1—1..* ItemPedido = 1:N; Aluno *—* Disciplina = N:N (nota/frequência → associativa); Funcionario 1 supervisor—* supervisionado = 1:N (reflexiva); Voo 0..1—1 Piloto = 1:1; Equipe 0..*—1..* Jogador = N:N (por isso só agregação).

### Grau
- **Reflexiva** (1 classe, auto-associação): papéis obrigatórios (Funcionario 1 supervisor — * supervisionado).
- **Binária** (2): caso normal.
- **N-ária** (>2): losango central (Aviao, Tripulante, Piloto, Voo). **Decompor em binárias:** Avião 1—* Voo *—* Tripulante + Voo *—1 Piloto.

### Classe associativa
Classe ligada à **associação**, guarda informação das duas classes que não pertence a nenhuma isoladamente. Ex.: Pessoa (nome, telefone, endereco) 1..* — * Empresa (razao_social, endereco), associativa **Trabalho** (cargo, data_inicio, salario). Teste: pessoa em 2 empresas com 2 cargos/salários — onde ficam? No vínculo. **Alternativa:** promover a classe comum no meio: Pessoa 1 —tem— * Trabalho * —tem— 1 Empresa (N:N com dados vira dois 1:N; "o muitos migrou para o meio").

### Agregação × composição
Pergunta-chave: **destruir o todo destrói as partes?**
- **Agregação ◇:** destruição do todo não implica necessariamente destruir partes; parte pode existir sem todo; parte pode pertencer a vários todos. Ex.: AssociacaoEsportiva 1—* Equipe *—* Jogador (dois losangos vazios; jogador em várias equipes ⇒ agregação).
- **Composição ◆:** destruição do todo destrói as partes; parte sempre pertence a outro objeto, exatamente um dono. Ex.: Pedido (data, hora) 1 ◆—* ItemPedido (quantidade) *—1 Produto (nome, descricao, precoUnitario, desconto, quantidade) — Item→Produto é **associação simples** (apagar pedido não apaga produto).
- **Sinal prático:** se a multiplicidade do lado do todo permite mais de um (*), composição está descartada.

### Herança e polimorfismo
- Herança: compartilha a parte comum (superclasse) entre subclasses; relação **é-um**. Triângulo vazio para o pai; uma linha por subclasse ou linhas reunidas num triângulo (mesmo significado). Teste: "toda subclasse é uma superclasse" (Mensalista é um Funcionario ✓; Pedido é um Cliente ✗ → associação).
- Ex.: Funcionario (nome, CPF) ← Mensalista (salario), Autonomo (taxaHoraria), Estagiario (bolsa).
- **Polimorfismo:** função com comportamento diferente conforme o objeto; calcularSalario() mesma assinatura, código diferente em cada subclasse.
- Herança permite estender o modelo com nova subclasse; escolher a parte comum não é trivial — generalizar demais cedo custa tanto quanto de menos.

### Subsistemas (módulo 06)
Agrupamento lógico de classes e relacionamentos; visão abstrata; pode conter subsistemas. Notação: **pacote UML** (retângulo com aba). Relacionam-se por **dependência**: seta **tracejada do dependente para o dependido** (Venda de bilhete ⇢ Serviço de Crédito). A dependência **não é a soma das associações** entre classes — é afirmação de acoplamento de nível mais alto.

### Treino: identificar relacionamento (gabarito)
Cliente–histórico ContaCorrente (excluir cliente não apaga extrato) = associação; Pedido–ItemPedido (apaga itens) = composição; AssociacaoEsportiva–Equipe (equipes continuam) = agregação; Funcionario/Mensalista/Autonomo/Estagiario = herança; Pessoa–Empresa com cargo/salário por vínculo = classe associativa; Jogador em várias Equipes = agregação; ContaPoupanca/ContaCorrente de ContaBancaria = herança; ItemPedido→Produto = associação; Aluno–Disciplina com nota/frequência = classe associativa; Fatura–Lançamentos (cancelar elimina) = composição.

### Quiz
- **Modelo de classes?** Modelo estrutural: classes (atributos, operações, responsabilidade) + relacionamentos; construído a partir dos CdU; base para interação e estados.
- **Elementos do diagrama?** Classes e relacionamentos (associação, agregação/composição, generalização/especialização) + anotações (multiplicidade, conectividade, grau, nome, direção, papéis).
- **Subsistema?** Agrupamento lógico; dependência ≠ relacionamentos entre classes internas.
- **Agregação × composição?** Destruição do todo destrói partes? Parte com mais de um dono?
- **Quando classe associativa?** Informação do vínculo; teste da duplicação.

---

## Módulo 07 · Classificação de Classes (entidade / fronteira / controle)

### Objetivo
Complementa o modelo de classes (sem notação nova): explicitar o **papel** de cada classe; prepara o **modelo dinâmico** (mensagem entra pela fronteira, é orquestrada pelo controle e termina nas entidades). Estereótipos: «entity», «boundary», «control».

### As três categorias
- **Entidade «entidade»:** conceito do domínio do negócio; normalmente armazena informação **persistente**; objetos participam de **vários CdU**; **ciclo de vida longo**. Ex.: objeto pedido participa de "realizar pedido" e "atualizar estoque".
- **Fronteira «fronteira»:** comunicação do sistema com os **atores** (mundo exterior); traduz eventos dos atores em eventos do sistema; apresenta resultados ao ator. Com humanos: relatórios, páginas HTML, interfaces gráficas; com sistemas/dispositivos: objeto que implementa protocolos de comunicação.
- **Controle «controle»:** comunicação entre fronteira e entidade; traduz eventos de sistema em operações dos demais objetos; **coordena** ações; controla a lógica de execução de **um CdU** (tipicamente um controle ↔ um CdU). Ex.: objeto que controla a reserva de quarto.
- **Regra:** cada classe pertence a **apenas uma** categoria ⇒ mudanças localizadas, menos efeitos colaterais. Finalidades: entidade = elementos importantes; fronteira = interfaces; controle = coordenação para realização do CdU.

### Exemplo do hotel
Entidades: Quarto, Cliente, Reserva (vínculo cliente/quarto/período — "cara de classe associativa promovida"), Hospedagem (reserva é promessa, hospedagem é fato). Fronteiras: IUReserva, RelatorioOcupacao (apresenta, não calcula), GatewayCartao (protocolo com outro sistema). Controles: CtrlReserva, CtrlCheckIn. Pistas: entidade = nome que existiria sem o sistema; fronteira = nome de canal/formato; controle = nome de CdU, sem dado persistente.

**Sequência da reserva:** 1 Atendente solicita reserva (IUReserva) → 2 reservarQuarto(dados) para CtrlReserva → 3 verificarCadastro(cpf) em Cliente → 4 cliente cadastrado → 5 buscarDisponivel(tipo, periodo) em Quarto → 6 quarto 402 → 7 criar(cliente, quarto, periodo) em Reserva → 8 reserva confirmada → 9 exibir confirmação. Ator só fala com fronteira; fronteira só com controle; entidades não falam entre si nem com fronteira.

**Teste de impacto:** app mobile → só fronteira; exigir pré-pagamento → só controle; preferência de andar → entidade (atributo de Cliente) + fronteira (campo), não controle; trocar banco de dados → só entidades. Classificação ruim = mudanças pequenas acendendo tudo.

### Treino classificador (gabarito)
Entidade: Pedido, Disciplina, ContaCorrente (operações sobre o próprio dado não a tornam controle), ItemPedido (ser parte de composição é assunto de relacionamento). Fronteira: PaginaHTMLCatalogo, LeitoraCartaoMagnetico (dispositivo), RelatorioMensalVendas (apresenta), TelaConsultaSaldo. Controle: CtrlEfetuarSaque, CtrlEmitirBoletim, CtrlReservarQuarto, CtrlAtualizarEstoque.

### Quiz
Tipos de objetos: entidade, fronteira, controle. Entidade: conceito do domínio. Fronteira: comunicação com atores. Controle: comunicação fronteira↔entidade, coordena CdU. Ganho: mudanças localizadas (fronteira muda com tecnologia/canal; controle com fluxo do CdU; entidade com conceito do negócio).

---

## Módulo 08 · Construção do Modelo de Classes (exemplo SVIE)

### Visão geral
Modelo de Classes = **diagramas de classes** (classes + associação, agregação/composição, generalização/especialização; atributos/operações no diagrama são **opcionais**, mas então listados à parte) + **descrição das classes e relacionamentos** (responsabilidade, atributos, operações).

**Procedimento (4 passos):** 1 Rever os CdU; 2 Identificar as classes; 3 Construir o diagrama; 4 Rever o diagrama contra o modelo de CdU. Entrada: descrição detalhada dos CdU; saída: diagrama + descrição. Sequência **não rígida** (ordem pode mudar, passos simultâneos), mas a **necessidade de cada passo deve ser avaliada**. O conjunto de classes por CdU é usado no **Modelo de Interação**; modelos podem ser alterados depois (qualidade agora = menos retrabalho).

### Passo 1 · Rever os casos de uso
Modelo de CdU claro, consistente e completo; ambiguidades esclarecidas, inconsistências corrigidas, ator/CdU faltante incluído.
**SVIE (Sistema de Venda de Ingressos de Espetáculos):** achado 1 — CdU 3 "Cadastrar sessão" e 4 "Cadastrar teatro" sem descrição → analisar operações inserir/alterar/remover/consultar. Achado 2 — CdU 1 "Vender ingresso" e 2 "Cadastrar espetáculo" sem entradas/saídas → defini-las (atributos saem daí). CdU de cadastro nem sempre descritos, mas devem ser analisados: remover espetáculo exige que não haja lugar reservado/vendido em nenhuma sessão ⇒ envolve Teatro e Sessao.

### Passo 2 · Identificar as classes
**2a Candidatas:** substantivos da descrição detalhada (se a descrição for resumida, classes podem não estar lá); identificar classes de **interface e controle** se necessárias; **não se preocupar inicialmente** com generalização, agregação, composição.
**2b Filtros:** (1) eliminar redundantes; (2) identificar as relevantes para a linguagem dos especialistas (cobrança: clientes, fornecedores, cobranças, produtos; saúde: pacientes, fornecedores, serviços); (3) eliminar não relevantes (ex.: "sistema"); (4) entender as de finalidade vaga e manter só as relevantes; (5) eliminar as ligadas à **implementação** (estruturas de dados → fase de projeto). Depois: **unificar** versões da mesma classe em CdU diferentes e fazer adequações finais.
- **Classes de interface:** comunicação com outros sistemas, dispositivos, equipamentos. **Não** representar terminais e impressoras (meio dos atores). SVIE: InterfaceSOAD.
- **Classes de controle:** não armazenam dados, coordenam. A que coordena um CdU geralmente **não** é representada; a que **gera relatórios pode ser** (coleta dados de várias classes). SVIE: Ingresso (formata e gera PDF).
- Ponte: interface = fronteira/boundary do módulo 07.
**2c Conteúdo:** **responsabilidade** primeiro (para que existe; obrigação de oferecer comportamento; realizada por cooperação de operações; ex.: "Cliente do sistema de cobrança: representa o ator cliente"). **Atributos:** dos dados de entrada/saída dos CdU e variáveis das operações. **Operações:** da sequência de eventos — a rigor só saem na análise das interações (modelo dinâmico).

### Triagem SVIE — "Vender ingresso" (23 candidatas → 8)
Viram classe: **Ingresso** (controle, gera PDF), **Espetáculo**, **Cliente** (ator, mas é preciso guardar seus dados — ator ≠ classe), **SOAD → InterfaceSOAD**, **Sessão**, **Lugar → LugarSessao**, **Mapa → MapaTeatro**, **Teatro**.
Descartadas: Venda (é a operação/CdU), Aplicativo (o software todo), Banco (fora do sistema), Data (atributo de Sessao — decisão de modelagem), Senha (atributo do cliente no banco), Débito/valor (dados da operação no banco), Conta corrente (do SOAD), Mensagem ("ainda não" necessária), Solicitação, Autorização, Confirmação (tipos de mensagem), Transação (execução da venda), Reserva (valor do estado de LugarSessao), Temporização (contagem de tempo), Comunicação (materializada por InterfaceSOAD). (Nota da fonte: Data aparece na análise numerada mas não na Tabela 1; débito e valor analisados num item só.)

### Tabela casos de uso × classes (SVIE)
| CdU | Candidatas | Classes |
|---|---|---|
| 1 Vender ingresso | (23 acima) | Ingresso, Espetaculo, Cliente, InterfaceSOAD, Sessao, LugarSessao, Mapa, Teatro |
| 2 Cadastrar espetáculo — inserir | espetáculo, teatro | Espetaculo, Teatro |
| — alterar / consultar | espetáculo | Espetaculo |
| — remover | espetáculo, teatro, sessão | Espetaculo, Teatro, Sessao |
| 3 Cadastrar sessão — inserir | espetáculo, sessão | Espetaculo, Sessao |
| — alterar / consultar | sessão | Sessao |
| — remover | sessão, lugar | Sessao, LugarSessao |
| 4 Cadastrar teatro — inserir/alterar/consultar | teatro | Teatro |
| — remover | teatro, espetáculo | Teatro, Espetaculo |
Cada operação CRUD envolve classes diferentes (por isso linhas separadas). **Consolidado: 7 classes** — Espetaculo, Sessao, Teatro, MapaTeatro, LugarSessao, Ingresso, InterfaceSOAD (Cliente não entra no diagrama final; "uma solução possível").

### Descrição das classes do SVIE
| Classe | Responsabilidade | Atributos | Operações |
|---|---|---|---|
| Espetaculo | espetáculos cujos ingressos são vendidos | identificacao, titulo, diretor, ator, banda, dataInicial, dataFinal | Criar/Armazenar/Recuperar/Excluir; listar espetáculos com sessões com lugares disponíveis |
| Sessao | sessão específica (período em que ocorre) | data, diaSemana, horario, numeroVagas | CRUD; listar sessões com lugares disponíveis; buscar lugares disponíveis da sessão |
| Teatro | local onde o espetáculo é realizado | identificacao, nome, endereco | CRUD; listar teatros |
| MapaTeatro | imagem da área do teatro (palco + lugares) | dados da representação esquemática (não detalhados) | CRUD; apresentar representação esquemática; apresentar lugares disponíveis/reservados/vendidos da sessão |
| LugarSessao | lugar do mapa numa sessão e seu estado | identificacao, localizacaoMapa, tipoLugar, estado | Armazenar/Recuperar; marcar reservado/vendido/disponível |
| Ingresso (controle) | formata ingresso e gera PDF para o cliente | dados do espetáculo, da sessão, identificação do lugar | Emitir ingresso |
| InterfaceSOAD (interface) | interação com o SOAD (autorização de débito do banco, externo) | não identificados | Enviar/Receber mensagem SOAD |

### Passo 3 · Diagrama
3.1 esboço com classes e associações; 3.2 **nomear associações** (importante na fase de aprendizado); 3.3 multiplicidades; 3.4 herança se necessário (no SVIE, não); 3.5 agregação/composição se necessário.
**Diagrama SVIE:** Espetaculo *1..n* —"é alocado em"— *1* Teatro; Espetaculo *1* —"tem"— *1..n* Sessao; Teatro *1* —"tem"— *1* MapaTeatro; **LugarSessao = classe de associação** entre Sessao e MapaTeatro (multiplicidades não explicitadas). Ingresso e InterfaceSOAD **sem associação** (acionadas na modelagem dinâmica). Sem herança e sem agregação/composição.
- 1..n espetáculos por teatro: multiplicidade = quantos objetos o sistema **guarda**, não quantos acontecem ao mesmo tempo.
- LugarSessao associativa: mapa é fixo, ocupação varia por sessão.

### Passo 4 · Revisão
Classe bem definida (Booch): **abstração precisa** (vocabulário do domínio do negócio ou da solução); **uma responsabilidade** (se mais de uma, subdividir; responsabilidade ≠ lista de operações); **abstração ≠ implementação**; **simples e adaptável**.
**Três perguntas:** (1) classes adequadas para cada CdU — todos os objetos necessários identificados? (2) atributos permitem realizar todos os CdU? (3) operações permitem realizar todos os CdU?
**Rastreio "Vender ingresso"** (passos do ator não geram operação): p2 Espetaculo.listar com lugares disponíveis; p4 Sessao.listar sessões com lugares; p6 MapaTeatro.apresentar esquema + Sessao.buscar lugares disponíveis + MapaTeatro.apresentar lugares disponíveis (um passo, três operações); p8 LugarSessao.marcar reservado + MapaTeatro.apresentar reservados; p10 InterfaceSOAD.enviar; p11 InterfaceSOAD.receber; p12 LugarSessao.marcar vendido + MapaTeatro.apresentar vendidos; p13 Ingresso.emitir. Extensões: cancelar (p9), SOAD não autoriza (p11), erro de temporização (p11) → LugarSessao.marcar disponível; alterar lugares → volta ao p7. "Procedimento não utilizado na prática, mas recomendado no início dos estudos."
CdU de cadastro: 4 operações uniformes — **Criar** (cria objeto), **Armazenar** (recebe dados e armazena), **Recuperar** (recupera dados de um elemento), **Excluir**. A revisão completou o modelo (Tabela 3 preliminar → Tabela 4 final).

### Subsistemas (apostila)
Nível de abstração mais alto; subsistema contém subsistemas e classes. Dois caminhos: **de baixo para cima** (agrupar classes do diagrama por afinidade lógica) ou **de cima para baixo** (sistema de porte: definir subsistemas antes e modelar cada um — cuidado: uniformizar descrições de classes comuns a subsistemas).
**SVIE (ilustrativo):** Venda de Bilhete ⇢ Seleção de Poltronas, Cálculo de Preço, Serviço de Crédito (este apenas consultado). Venda de Bilhete depende dos três: **alterações neles impactam Venda de Bilhete; o inverso não**. Ler a seta ao contrário inverte a análise de risco.

### Treino "vira classe?" (gabarito)
Domínio: Empréstimo, Aluno, Apolice. Interface/controle: InterfaceBalanca, GeradorRelatorioMensal, CtrlEfetivarMatricula. Não é classe: Sistema, Confirmação, Impressora (meio dos atores), Cadastro (operação), ListaEncadeada (implementação → projeto), Prazo (atributo de Empréstimo).

### Documento de Modelo de Classes (índice)
1 Objetivo do documento; 2 Descrição do sistema; 3 Diagrama de classes; 4 Descrição dos elementos (classes: responsabilidades, atributos, métodos); 5 Referências. Para a aula prática: estudar a apostila e **rever a Descrição do Sistema**.

### Quiz (7)
1 Partes: diagramas + descrição. 2 Quatro passos (sequência flexível). 3 Candidatas = substantivos; frágil se descrição resumida. 4 Eliminar: redundantes, não relevantes, vagas (após análise), ligadas à implementação. 5 Responsabilidade = para que existe; ≠ lista de operações; >1 ⇒ subdividir. 6 Revisão: classes, atributos, operações suficientes? 7 Subsistema + dependência indica quem sofre impacto de quem.

---

## Módulo 09 · Exercício SGRB — Modelo de Classes (Projeto Parte 2)

Enunciado 31/08/2026 · solução divulgada 03/09/2026 · 1 relatório por grupo (3 tabelas + 1 diagrama). Mesmo procedimento do módulo 08. **Modelo parcial: só 4 dos 16 CdU.**

### O que se pede
1. Revisão do modelo de CdU (comparar a descrição do grupo com o Apêndice A) → seção 1. 2. Identificação de classes → Tabelas 1 e 2. 3. Diagrama (relacionamentos **com nome e multiplicidade** — exigência explícita; diagrama parcial e explicar por quê). 4. Revisão (qual classe executa cada passo) → Tabela 3 + diagrama revisto.
- Classe isolada pode existir (na apostila: InterfaceSOAD, Comprovante, Ingresso — fronteira/controle). Verificar se são necessárias aqui: **a solução concluiu que não**.
- Diagrama pode ser feito à mão se a imagem for nítida; pode ir em arquivo separado.
- Curiosidade: o Apêndice A contém a frase "…Modelo de Classes Parcial do Sistema Drogaria Online" — sobra de enunciado anterior.

### Apêndice A — os 4 CdU detalhados
**1 Cadastrar cidadão** — cadastra cidadão (se ainda não cadastrado). Evento: solicitação de cadastro. Ator: Cidadão. Pré: tela inicial com solicitação de cadastro. Seq: 1 Cidadão solicita; 2 Sistema solicita dados; 3 Cidadão fornece nome, CPF, RG, endereço, celular; 4 Sistema verifica se já cadastrado; 5 Sistema verifica consistência; 6 Sistema armazena e confirma. Pós: cidadão cadastrado. Ext: já cadastrado (p4) → mensagem e fim; erros no formulário (p5) → volta ao p3. Inc: Buscar cidadão (p4).
**2 Registrar buraco** — Ator: Cidadão. Pré: **cidadão autenticado**. Seq: 1 solicita; 2 Sistema solicita dados; 3 Cidadão fornece endereço, dimensão aproximada, localização na via (meio/meio-fio), nível de obstrução (alto/médio/baixo), foto opcional; 4 Sistema verifica se buraco não está cadastrado; 5 Sistema armazena e confirma. Ext: buraco já cadastrado (p4) → **contabiliza a reclamação**, mensagem, fim. Inc: Buscar buraco (p4).
**3 Preencher ordem de serviço** — atribui recursos à OS do buraco. Ator: **Funcionário de Manutenção** (sozinho). Pré: funcionário autenticado. Seq: 1 solicita; 2 Sistema apresenta OS a preencher; 3 Funcionário seleciona; 4 Sistema acessa dados do buraco; 5 Funcionário analisa e preenche com recursos (**material, equipamentos, equipe, veículo**); 6 Sistema verifica existência dos recursos; 7 Sistema armazena OS com recursos alocados e apresenta. Ext: não há OS a preencher (p2) → fim; faltam recursos (p6) → funcionário altera, volta ao p6. Inc: Listar OS sem preenchimento (p2); Buscar Buraco (p4).
**4 Registrar resultado do reparo** — armazena se foi concluído, material e equipamentos usados. Ator: Responsável pelo reparo (autenticado). Seq: 1 solicita; 2 Sistema apresenta buracos do seu itinerário; 3 seleciona; 4 Sistema solicita dados; 5 Responsável fornece material e equipamentos; 6 Sistema **marca buraco como reparado** e registra dados. Pós: buraco reparado. Ext: não há. Inc: Listar buracos do itinerário do reparo (p2).

**Diferenças típicas com o módulo 05:** pré-condição "autenticado" (Apêndice) vs. "cadastrado" (mais fraco); autenticar como pré-condição (Apêndice) vs. inclusão (mód. 05) — defensáveis, mas não as duas ao mesmo tempo; Preencher OS sem Sistema de Alocação como ator (consulta resolvida internamente); granularidade dos passos (mais detalhe não é melhor por si). Solução oficial para a seção 1: "depende dos casos de uso elaborados pelos grupos".

### Triagem (26 candidatas → 11 classes)
**Viram classe:** Cidadão (ator e classe), Buraco (central, em 3 dos 4 CdU), Ordem de serviço → OrdemServiço (nasce vazia, é preenchida, executada), Recurso, Material, Equipamento, Equipe (não era ator no mód. 05, mas é classe porque é alocada), Veículo, Resultado do reparo → ResultadoReparo/RegistroReparo, Itinerário → ItinerarioReparo, Responsável pelo reparo → ResponsavelReparo.
**Descartadas:** Funcionário de Manutenção (defensável incluir — ele se autentica; justificar), Sistema, Dados do cidadão, CPF, Nome/RG/endereço/celular (atributos), Tela inicial, Formulário, Mensagem, Confirmação (interface/comunicação), Dimensão, Localização na via, Nível de obstrução (valores enumerados), Foto (singular; viraria classe se várias com data/autor), Reclamação (contador em Buraco; classe defensável para saber quem/quando), Estado do buraco (atributo).
"Reparo" não vira classe sozinho: o que se guarda é o **registro** do reparo.

### Tabela 1 — Candidatas × finais (solução)
| CdU | Candidatas | Finais | Observações |
|---|---|---|---|
| Cadastrar cidadão | cidadão, cadastro, dados do cidadão, nome, CPF, RG, endereço, celular, sistema, tela inicial, formulário, mensagem | Cidadão | dados viram atributos; tela/mensagem são interface |
| Registrar buraco | buraco, cidadão, endereço, dimensão, localização, obstrução, foto, reclamação, registro, confirmação | Buraco, Cidadão | sistema associa Cidadão ao Buraco → associação "informado por" |
| Preencher OS | OS, buraco, recursos, material, equipamento, equipe, veículo, funcionário de manutenção, conjunto de ordens | OrdemServiço, Buraco, Recurso, Material, Equipamento, Equipe, Veículo | recurso = material, equipamento, equipe, veículo → multiplicidade 0..4 |
| Registrar resultado do reparo | resultado do reparo, dados do reparo, buraco, itinerário, responsável pelo reparo, material, equipamento, estado | ResultadoReparo, Buraco, ItinerarioReparo | "resultado" e "dados do reparo" = mesma coisa |
**Inconsistências da solução:** ResultadoReparo (Tab. 1) vs. **RegistroReparo** (Tab. 2 e diagrama) — escolher um nome (guia usa RegistroReparo); ResponsavelReparo ausente da Tab. 1 mas presente na Tab. 2 e no diagrama.

### Tabela 2 — As 11 classes do SGRB (domínio — reaparece na P3)
Responsabilidades = texto da solução; atributos **propostos pelo guia** (a solução deixou a coluna em branco).
| Classe | Responsabilidade | Atributos propostos |
|---|---|---|
| Cidadão | Representa os cidadãos. | nome, cpf, rg, endereco, celular |
| Buraco | Representa os buracos. | endereco, dimensaoAproximada, localizacaoNaVia, nivelObstrucao, foto, estado, qtdeReclamacoes |
| OrdemServiço | Representa as ordens de serviço para reparo de buracos. | numero, dataAbertura, prioridade, situacao |
| Recurso | Representa os recursos necessários para reparo do buraco. | identificacao, descricao, disponibilidade |
| Material | Representa os materiais (tipo de Recurso). | tipo, quantidade, unidade |
| Equipamento | Representa os equipamentos (tipo de Recurso). | tipo, patrimonio |
| Equipe | Representa as equipes (tipo de Recurso). | identificacao, qtdeMembros |
| Veículo | Representa os veículos (tipo de Recurso). | placa, tipo |
| RegistroReparo | Representa o resultado do reparo do buraco. | dataReparo, concluido, materialUtilizado, equipamentoUtilizado |
| ItinerarioReparo | Representa a sequência em que os buracos são reparados. | data, regiao, ordemDeVisita |
| ResponsavelReparo | Representa o funcionário que confirma o reparo realizado no buraco. | nome, matricula |
Origem: estado ← "marca o buraco como reparado"; qtdeReclamacoes ← "contabiliza a reclamação"; situacao ← "ordens que precisam ser preenchidas". Recurso é **generalização** dos 4 tipos ("tipo de Recurso"), mas a herança **não foi desenhada**. Padrão de responsabilidade: uma frase, "Representa …".

### Diagrama de classes do SGRB (solução: 7 caixas, 5 relacionamentos)
- **Buraco** *n* —"informado por"— *1..n* **Cidadão** (vários cidadãos reclamam o mesmo buraco).
- **Buraco** *1* —"possui"— *0..n* **RegistroReparo** (zero antes do reparo; >1 se não saiu na 1ª tentativa).
- **Buraco** *1* —"possui"— *0..1* **OrdemServiço** (OS só nasce após a vistoria).
- **OrdemServiço** *n* —"possui"— *0..4* **Recurso** (4 tipos; zero enquanto não preenchida; se puder 2 equipamentos, seria 0..n — defensável).
- **ItinerarioReparo** ◇— **Buraco** (**agregação**, itinerário é o todo; **sem multiplicidade na solução**; leitura razoável: itinerário agrega 1..n buracos, buraco em 0..n itinerários).
- **ResponsavelReparo** *1* —"responsável por"— *n* **ItinerarioReparo** (1 responsável por itinerário).
- Não desenhados: Material, Equipamento, Equipe, Veículo (generalização implícita de Recurso). Modelo parcial: 4 dos 16 CdU.

**Antes de copiar:** (1) herança não desenhada — desenhar é mais coerente com a Tab. 2; (2) agregação sem multiplicidade contraria o enunciado; (3) RegistroReparo liga a Buraco, não à OS (ligar à OS é defensável, mas o CdU 4 não menciona OS).

### Revisão (Tabelas 3 a 6) — operações por passo
- **Cadastrar cidadão:** p4 Cidadão.**buscar cidadão (CPF)**; p6 Cidadão.**armazenar cidadão (dados do cidadão)**. p2/p5 sem operação na solução (alternativa: validar dados() em Cidadão).
- **Registrar buraco:** p4 Buraco.**buscar buraco (parâmetros adequados)**; p5 Buraco.**armazenar buraco (dados do buraco)** (solução diz "passo 6" — erro de numeração). Extensão: contabilizar reclamação() — **não listada na solução**.
- **Preencher OS:** p2 OrdemServiço.**listar ordem de serviço (região)**; p4 Buraco.buscar buraco; p5 e p6 buscar/alterar material(), equipamento(), equipe(), veículo() (Tab. 5 tem typo "alterar equipe veículo ()"); p7 OrdemServiço.**armazenar ordem de serviço**.
- **Registrar resultado do reparo:** p2 Buraco.**listar buracos do itinerário (itinerário)** (ItinerarioReparo também defensável); p5 buscar/alterar material e equipamento; p6 Buraco.**atualizar estado do buraco ()** + material/equipamento. **Falta** armazenar registro de reparo() em RegistroReparo (lacuna mais evidente).
- **Conclusão da solução:** conjunto de classes **não alterado**, diagrama **não alterado** ⇒ Tabela 3 vazia — legítima só **depois** da verificação. As 4 subclasses têm operações nas Tab. 5/6 mas seguem fora do diagrama ⇒ evidência de que a generalização deveria estar desenhada.

### Por que o diagrama é parcial (resposta esperada)
"O diagrama é parcial porque foi construído a partir de quatro dos dezesseis casos de uso do SGRB, e o Modelo de Classes deriva da descrição detalhada dos casos de uso. O diagrama completo seria obtido aplicando o mesmo procedimento aos demais casos de uso e consolidando as classes resultantes — eliminando repetições e unificando as versões de uma mesma classe — antes de redesenhar o diagrama."
Ficam de fora: vistoria, prioridade, itinerário de validação, programação, liberação de recursos, relatórios; atributos/operações podem estar incompletos. Classes prováveis no completo: **Vistoria, ItinerarioVistoria, ProgramacaoReparo, Relatorio, FuncionarioVistoria**. Só então discutir subsistemas.

### Armadilhas (8)
1. Todo substantivo vira classe (26 → 11; teste: o sistema precisa distinguir dois objetos? senão é atributo). 2. Descartar o ator por ser ator (Cidadão, ResponsavelReparo). 3. Dois nomes para a mesma classe. 4. Classe com nome de operação ("Cadastro", "Registro"); nome no singular (Buraco, não Buracos). 5. Relacionamento sem nome ou multiplicidade. 6. Esquecer o zero (Buraco 0..1 OS, 0..n registros; "existe um instante em que esse lado é zero?"). 7. Classe na tabela fora do diagrama (desenhar ou explicar). 8. Pular o passo 4 e entregar Tabela 3 vazia sem as tabelas de operações.

### Certo ou errado (gabarito)
Cidadão ator ⇒ não pode ser classe: **E**. Tab. 2 com 11 classes, diagrama com 7: **C**. Buraco–OS 1:1: **E** (1 : 0..1). RegistroReparo associado a Buraco: **C**. ItinerarioReparo–Buraco é agregação: **C** (buraco sobrevive ao itinerário). Tabela 3 vazia ⇒ podia pular passo 4: **E**. "Sistema verifica cidadão" sem classe responsável: **E** (Cidadão.buscar cidadão(CPF)). Parcial por só 4 CdU: **C**. Material etc. são tipos de Recurso: **C**. Foto deve ser classe: **E**. Dois nomes ResultadoReparo/RegistroReparo: **C**. Diagrama obrigatório em ferramenta digital: **E**.

### Perguntas abertas
- **Cidadão ator vira classe?** Ator = quem troca informação de fora; classe = conceito cujos dados o sistema guarda.
- **De onde vem 0..4?** Dos 4 tipos do passo 5; zero = OS não preenchida; se 2 equipamentos, seria n.
- **Tabela × diagrama?** 11 × 7; o que não está no diagrama não existe para o Modelo de Interação.
- **O que a revisão verifica?** Se cada passo do sistema tem classe responsável; passo de ator não gera operação; neste exercício nada mudou.
- **Por que buscar cidadão(CPF) é de Cidadão?** A responsabilidade segue o dado; "Sistema" não é classe.
- **Por que não EstadoBuraco?** Estado é valor (registrado, confirmado, reparado); classe só se tivesse dados próprios (data, quem, motivo) — aí seria um histórico.

---
# PARTE C — P1 (diagrama de sequência + provas resolvidas)
## Módulo 10 · Modelo de Interação · Diagrama de Sequência (9ª aula, 02/09/2026)

### Visão geral: os três modelos
- **Modelo de Casos de Uso** (funções) → Diagrama de Casos de Uso.
- **Modelo Estrutural** (estrutura) → Diagrama de Classes.
- **Modelo Dinâmico** (comportamento) → **Diagrama de Interação** + **Diagrama de Estados**. Descreve o comportamento do sistema **através da interação dos objetos**. É o primeiro modelo em que o **tempo** aparece.

### Entradas do Modelo de Interação
- **Descrição dos casos de uso** (módulo 04): fornece a lógica (sequência de passos, quem faz o quê, alternativas).
- **Classes e relacionamentos** (módulos 06–08): fornecem os objetos participantes e o que cada um sabe fazer. Sem classe, não há receptor legítimo da mensagem.
- **Dupla mão**: o diagrama devolve correções aos dois artefatos (operação faltando, atributo faltando, passo vago). É "o teste de integração do papel".

### Realização de caso de uso
- **Um caso de uso é executado (realizado) através da troca de mensagens entre os objetos participantes.** caso de uso → objetos participantes → troca de mensagens → caso de uso realizado.
- **Finalidade 1 – visão detalhada da execução**: objetos e mensagens necessárias para executar um caso de uso **ou parte dele** (não precisa ser o caso de uso inteiro num diagrama).
- **Finalidade 2 – revisão das classes participantes**: definir/completar **atributos e operações** e definir/completar a **assinatura das operações**. Saída: modelo de classes mais completo.
- Por que a assinatura só fecha aqui: no módulo 08 as operações saíram dos passos com pouca info de parâmetros. **"Uma mensagem deve conter informação suficiente para que a operação possa ser executada pelo objeto receptor."** Ex.: escrever `buscarDisponivel(tipo, periodo)` em vez de `buscar()` = decidir a assinatura. Os modelos anteriores **podem ser alterados**.

### Sequência × Comunicação
- Os dois tipos de Diagrama de Interação **mostram o mesmo conteúdo em formatos diferentes** e são **conversíveis** um no outro.
- **Sequência**: mensagens **ao longo do tempo**; eixo vertical = tempo; cada objeto tem linha de vida. Ênfase na ordem; fácil ver início/fim, aninhamento e bloqueio; fica largo com muitos objetos. **Mais usado na prática — é o estudado na disciplina (e na prova).**
- **Comunicação**: mensagens **através dos relacionamentos** entre objetos; sem eixo de tempo, ordem pela **numeração**. Ênfase em quem se liga a quem (topologia); compacto.
- Escolha: "em que ordem acontece?" → sequência; "esse objeto precisa conhecer aquele?" → comunicação.

### Elementos principais: mensagens, atores, objetos e classes
1. **Mensagem**: requisição de um objeto **remetente** a um objeto **receptor**; o receptor executa a operação solicitada (≈ chamada de rotina). Ex.: `operacao(dados)`.
2. **Ator**: elemento externo, mesmo significado e notação do modelo de casos de uso. **Representação não obrigatória.**
3. **Objetos e classes** — notação (o que decide questão: **objeto tem dois pontos, classe não**):

| Notação | Significado |
|---|---|
| `umaDisciplina: Disciplina` | objeto **nomeado** (distinguir dois objetos da mesma classe) |
| `: Disciplina` | objeto **anônimo** (forma mais comum) |
| `preRequisitos [i]: Disciplina` | objeto de índice i em uma **coleção** |
| `Disciplina` | a **classe** (sem dois pontos, sem sublinhado) |

### Mensagem enviada para a classe
Quando o objeto ainda **não existe** ou **não se sabe qual é** (buscar, criar, excluir), a mensagem vai para a **classe que contém os objetos**. Mensagens típicas para classe:
1. **Encontrar** objeto com identificador único (se já o tivesse, não precisaria procurar).
2. **Adicionar** objeto na coleção (quem mantém a coleção é a classe).
3. **Remover** objeto da coleção.
4. **Contar** – obter a quantidade de objetos da coleção.
5. **Verificar** se a coleção está vazia.
6. **Criar** objeto novo / **excluir** objeto específico.

**Exemplo do pedido**: Pedido (data, hora; `adicionarItem(item)`, `buscarItem(item)`) ◆ composição 1 → 1..* ItemPedido (quantidade; `adicionar(item)`, `buscar(item)`) — associação com Produto (nome, descrição, preço unitário, quantidade). O objeto `p: Pedido` envia `adicionar(item)` e `buscar(item)` para a **classe** `ItemPedido`; o retorno já é um objeto `i: ItemPedido` e, daí em diante, as mensagens vão para ele.

### Anatomia do Diagrama de Sequência
- **Linha de vida**: representa um objeto instanciado = **cabeça** (caixa com o nome) + **cauda** (linha tracejada que desce).
- **Ocorrência de execução** ("atenção para essa construção"): retângulo estreito sobre a cauda = tempo em que o objeto está **ativo** (realizando operação). Três marcos: **recebimento da mensagem** (topo), **execução da operação** (retângulo), **término da execução** (base).
- **Ator e mensagens**: significados já conhecidos; ator opcional. O tempo cresce de cima para baixo.
- Exemplo do slide: `C: Cliente` → `«create» create()` cria `: Transacao` (cabeça mais abaixo); `setAcoes(a, d, o)`, `setValores(d, 3.4)`, `setValores(a, b)` para `p: Pedido` (ativo duas vezes, ocioso entre elas); `«destroy» destroy()` → linha termina em **X**.
- **Erro comum**: linha de vida contínua ≠ objeto ativo. Só está ativo onde há retângulo. Confundir sugere paralelismo inexistente e esconde onde o remetente está bloqueado.

### Tipos de mensagem
| Tipo | Notação | Significado |
|---|---|---|
| **Síncrona** | seta de ponta **cheia** | remetente fica **bloqueado** esperando o receptor terminar. Esmagadora maioria no modelo de análise. |
| **Assíncrona** | ponta **aberta** | remetente **não espera** a resposta; dispara e segue (quando o resultado não é necessário para o próximo passo). |
| **Retorno** | **tracejada**, ponta aberta | receptor informa o término do atendimento. **Não obrigatória**; desenhe quando o valor devolvido importa. |
| **Criação** | estereótipo `«create»` | cria o objeto; seta aponta para a **cabeça** da nova linha de vida (que aparece mais abaixo). Receptor típico: a classe. |
| **Destruição** | `«destroy»` + **X** | destrói o objeto; X = fim da linha de vida. **Mensagem depois do X = diagrama errado.** |
| **Reflexiva** | volta para si | execução de operação na classe do próprio remetente; ocorrência de execução sobreposta. Só usar se relevante. |

- Ator e retorno são opcionais → diagramas visualmente diferentes podem descrever a mesma interação. Pergunta certa: "a lógica está completa sem ele?".

### Exemplo: "Vender ingresso" (SVIE), mensagem por mensagem
Participantes: Cliente (ator) · `: IUVenda` «fronteira» · `: CtrlVenda` «controle» · `Sessao` (classe) · `: Lugar` «entidade» · `: Ingresso` «entidade» (criado no meio).
1. Cliente escolhe sessão e lugares (ator toca só a fronteira).
2. `: IUVenda` → `: CtrlVenda`: `venderIngresso(sessao, lugares)` — síncrona; a execução do controle abre aqui e só fecha no passo 8; fronteira bloqueada.
3. `: CtrlVenda` → classe `Sessao`: `buscar(idSessao)` (mensagem **para a classe**, cabeça sem dois pontos).
4. Retorno `s: Sessao` (tracejada).
5. Quadro `loop [para cada lugar escolhido]`: `reservar(cliente)` para `: Lugar`.
6. Retorno "lugar reservado" (uma vez por lugar). Nenhuma entidade fala com outra: quem coordena é o controle.
7. `«create» create(s, lugares)` → `: Ingresso` (cabeça aparece nesse ponto).
8. Controle devolve "venda confirmada" à fronteira; fecha a execução do controle.
9. `: IUVenda` apresenta o ingresso ao ator.
- **Devolveu ao modelo de classes** (finalidade 2): `Sessao` precisa da operação de classe `buscar(idSessao)`; `Lugar` precisa de `reservar(cliente)` (com parâmetro: a reserva tem dono); `Ingresso` precisa de construtor que receba sessão e lugares.

### Modularização de interações
Inserir construções que complementem o entendimento da lógica. Dois recursos: **referência a diagramas** e **fluxo de controle** (opção, alternativas, iteração).
- **Quadro de interação**: trecho de diagrama de sequência que pode ser **referenciado por outro diagrama através de um nome**; papel semelhante à **função** em programação. Notação: retângulo com **aba no canto superior esquerdo** com tipo e nome.
- **Diagrama nomeado** (`sd nomeDoDiagrama`) = definição; quadro **`ref`** = chamada. Ex.: `sd validarCliente` (`: CtrlVenda` → `: Cliente`: `verificarCadastro(cpf)`, retorno "cadastro ok") referenciado dentro de `sd venderIngresso` (`: IUVenda` → `: CtrlVenda`: `vender(dados)`; `ref validarCliente`). Se três casos de uso validam o cliente igual, vira diagrama nomeado referenciado pelos três.
- **Fluxos de controle** (operador na aba):
  - **`opt` – Opção**: trecho que pode ou não acontecer ("if sem else"). Executado quando a condição for **verdadeira**; se falsa, nada dentro acontece e a interação segue. Ex.: `opt [cliente é assinante]` → `aplicar(valor)` para `: Desconto`.
  - **`alt` – Alternativa**: dois ou mais caminhos mutuamente exclusivos, separados por **separador tracejado**, cada região com condição de guarda; **apenas uma** é executada; `[else]` na última cobre o caso restante. Ex.: `alt [cartão autorizado] confirmar(valor) / [else] cancelar(motivo)` para `: Pagamento`.
  - **`loop` – Iteração**: o conteúdo é **repetido** enquanto a condição valer; a guarda diz sobre o que itera ou até quando. Ex.: `loop [para cada lugar] reservar(cliente)` → "reservado".

### Modelos dinâmicos no desenvolvimento iterativo
- O modelo de interação é feito **por caso de uso (ou parte)** e acompanha as iterações: iteração n recebe um subconjunto de casos de uso (descrição revisada + classes) → um diagrama de sequência por caso de uso relevante → modelo de classes atualizado (atributos, operações, assinaturas; eventualmente o caso de uso é corrigido) → iteração n+1 com modelo mais maduro.
- **Não** desenhe DS para todos os casos de uso: só para os **relevantes ou arriscados** (lógica que não se defende só com texto).

### Treino: que mensagem é essa? (10 situações, com gabarito)
1. `: CtrlVenda` pede a `: Lugar` que reserve e não pode prosseguir sem saber o resultado → **Síncrona**.
2. `: CtrlPedido` avisa `: Auditoria` que a venda ocorreu e "continua o processamento imediatamente" → **Assíncrona**.
3. Classe `Sessao` devolve `s: Sessao` ao controle → **Retorno**.
4. Controle precisa localizar o cliente pelo CPF, sem objeto em mãos → **Para a classe** (encontrar por identificador).
5. `p: Pedido` pede que novo item seja acrescentado à coleção de ItemPedido → **Para a classe** (adicionar na coleção).
6. `: IUReserva` envia `reservarQuarto(dados)` e fica bloqueada até a resposta → **Síncrona**.
7. Objeto informa a quem pediu que terminou de calcular o total; seta poderia ser omitida → **Retorno**.
8. Controle quer saber quantos ingressos foram vendidos para a sessão → **Para a classe** (contar).
9. Sistema dispara envio do e-mail de confirmação e vai direto para a próxima tela → **Assíncrona**.
10. Controle solicita que um novo Ingresso passe a existir → **Para a classe** (`«create»`).

### Quiz de fechamento (Módulo 10)
1. **Significado da parte dinâmica?** Descreve o comportamento do sistema através da interação dos objetos (Diagrama de Interação + Diagrama de Estados).
2. **O que é o Diagrama de Interação?** Mostra os objetos e as mensagens que realizam um caso de uso (ou parte); descreve a lógica com mais detalhe que o texto.
3. **Tipos?** Sequência e Comunicação — mesmo conteúdo, formatos diferentes, conversíveis; estuda-se o de Sequência.
4. **Elementos do DS?** Ator (opcional), mensagens, linha de vida (cabeça + cauda), ocorrência de execução; mais a notação de objetos/classes nas cabeças.
5. **Papel do Modelo de Interação?** Detalhar a lógica dos casos de uso e revisar/completar o Modelo de Classes (atributos, operações, assinaturas).
6. **Linha de vida × ocorrência de execução?** Linha de vida = objeto existe; ocorrência = objeto ativo (recebimento → execução → término). Pode haver várias ocorrências por linha de vida.
7. **Quando a mensagem vai para a classe?** Quando não existe objeto ou não se sabe qual (buscar, criar, excluir; encontrar, adicionar, remover, contar, verificar vazio). Cabeça sem dois pontos: `ItemPedido`, não `: ItemPedido`.
8. **Modularização; opt × alt × loop?** Quadro de interação referenciável por nome (≈ função); opt = executa se condição verdadeira; alt = só uma das opções (separador tracejado); loop = repete.

---

## Módulo 11 · Construção do Diagrama de Sequência (apostila 21/09/2026 + 10ª aula 23/09/2026)

### Visão geral: o que o Modelo de Interação entrega
- **Pressuposto**: Modelo de Casos de Uso já revisto (módulo 04) e Diagrama de Classes revisto (módulo 08).
- **Parte 1 – Diagramas de Interação** (Sequência ou Comunicação): troca de mensagens entre objetos e classes que realizam os casos de uso; **as mensagens devem ter assinatura (nome e parâmetros)**; em geral um diagrama detalha um caso de uso ou parte dele; caso de uso complexo → mais de um diagrama.
- **Parte 2 – Descrição das operações das classes**: lógica descrita **fora do diagrama**, de forma **textual e sucinta**; quando necessário, pseudocódigo, fluxograma, Diagrama de Estados ou Diagrama de Atividade.
- Resumo do procedimento: 1 definir escopo → 2 identificar objetos e classes → 3 construir → 4 rever contra o caso de uso. **Convenção da disciplina: o diagrama começa quando o objeto de Controle recebe a solicitação do caso de uso.**

### Quais casos de uso ganham diagrama
Nem todos são detalhados; antes de desenhar, **definir quais serão detalhados**.
- **Critério 1 – Casos de uso de negócio relevantes**: devem ser detalhados ("em geral, detalham-se os mais relevantes para o negócio"). Ex.: Reservar quarto, Vender ingresso.
- **Critério 2 – Casos de uso semelhantes**: detalha-se um; os demais **referenciam** o detalhado e comentam as diferenças (padronização). "Um CRUD detalhado vale por todos."
- **Critério 3 (aula) – Lógica não complexa**: pode ser descrita em texto, pseudocódigo ou diagrama de estados.
- **Exemplo CRUD**: cadastrar cliente × produto têm os mesmos 4 passos: (i) **receber os dados**; (ii) **verificar a consistência** (critérios próprios de cada item — devem ser explicitados); (iii) **verificar a existência** no cadastro; (iv) **armazenar o item**. Desenha-se "Cadastrar cliente"; para "Cadastrar produto" basta referenciar e escrever os critérios de consistência do produto.

### Procedimento em quatro passos (apostila seções 3–6)
1. **Definir o escopo**: escolher um caso de uso dentre os que serão detalhados; analisar o porte para estimar nº de diagramas; se necessário, dividir para cada parte caber em **uma folha A4**, usando **diagrama nomeado** para sintetizar a lógica e descrevendo as partes separadamente. Saída: caso de uso + nº de diagramas.
2. **Identificar objetos e classes**: (1) recuperar as classes identificadas na descrição desse caso de uso no Modelo de Classes (se a revisão não foi feita, fazê-la agora); (2) identificar **classes de software** que ajudam a executar o caso de uso: **fronteira, controle, acesso a dados** etc.; (3) identificar os **objetos que criam e destroem** outros objetos.
3. **Construir o diagrama**: linhas de vida para objetos e classes, ocorrências de execução para operações acionadas, mensagens **com assinatura** para acionar, criar e destruir. Pode haver mais de um diagrama por caso de uso.
4. **Rever o diagrama** em relação à descrição detalhada do caso de uso e completar o modelo de classes (classes, operações, atributos novos).
- Ressalva: a ordem pode ser alterada e passos podem ser simultâneos, **mas todos devem ser realizados**.

### Passo 3 por dentro: oito movimentos (transcrever a lógica da descrição para o diagrama)
1. Posicionar objetos e classes na **linha horizontal superior** (exceto objetos criados durante a interação).
2. A sequência completa começa no **canto superior esquerdo**: **ator → objeto de Interface do Usuário → objeto de Controle** (ator e Interface opcionais pela convenção).
3. Adicionar outros objetos na mesma linha à medida que forem necessários (esquerda→direita na ordem em que aparecem).
4. Definir as mensagens entre o Controle e os demais objetos, e entre os outros objetos (o Controle comanda; as entidades respondem).
5. Usar modularização quando necessário: diagrama nomeado, opção, alternativas, repetição (ref, opt, alt, loop).
6. Lembrar: **enviar uma mensagem é acionar uma operação do objeto que a recebe**.
7. Incluir atributos e mensagens identificados nos conjuntos de atributos e operações das classes.
8. Com o diagrama pronto, **descrever as operações e definir as assinaturas** (parte 2 do modelo).

### Tipos de classe (retomada do módulo 07)
- **Entidade (entity)**: conceitos do domínio; normalmente informação persistente; participam de vários casos de uso; ciclo de vida longo. Ex.: Pedido (criado na solicitação de compra, existe até a confirmação da entrega; participa de Registrar Pedido e Atualizar Estoque).
- **Fronteira (boundary)**: comunicação com atores; traduzem eventos dos atores em eventos do sistema e apresentam resultados. Humanos: relatórios, páginas HTML, GUIs; sistemas/dispositivos: objeto que implementa o protocolo.
- **Controle (control)**: entre fronteira e entidade; traduzem eventos de sistema em operações dos demais objetos, coordenam ações e controlam a lógica do caso de uso. Ex. reserva de quarto: recebe a solicitação da IU → pede a Cliente a verificação do cadastro → pede um quarto a Quarto → pede a criação do novo objeto de reserva.
- Cada objeto pertence a **uma única** categoria → mudanças mais localizadas, menos efeitos colaterais.

### Arquitetura em três camadas
- Classes de uma camada solicitam serviços **só à camada subsequente**: **Interface → Negócio → Acesso a Dados**. A Interface **NÃO** pula o Negócio para chegar aos dados.
- **Parte estática**: Interface = classes da interface com elementos externos; Negócio = classes do Diagrama de Classes; Acesso a Dados = classes que acessam dados persistentes.
- **Parte dinâmica**: 1) Interface recebe a solicitação, interage com o usuário para obter dados e passa ao Negócio; 2) Negócio processa e requisita dados ao Acesso a Dados; 3) dados voltam ao Negócio e depois à Interface; 4) Interface apresenta os resultados.
- Elo com o DS: aparecem dois objetos além dos do Diagrama de Classes — o objeto de **Interface do Usuário** (camada de interface) e o objeto de **Controle** do caso de uso (aciona os objetos e classes participantes). Por isso o passo 2 manda buscar fronteira/controle/acesso a dados.

### Onde o diagrama começa (convenção da disciplina)
- A execução começa quando o ator aciona o sistema; a Interface identifica o tipo de solicitação, interage com o ator para obter os dados (e eliminar inconsistências) e envia a mensagem ao Controle, que coordena os objetos e classes.
- **Convenção**: o DS é representado **a partir do instante em que o objeto de Controle recebe a mensagem de solicitação da execução do caso de uso**, enviada pela Interface com os dados necessários (= **parâmetros de entrada da operação**). Ex.: `reservar quarto(CPF, tipoQuarto, periodoReserva)`. **Não é regra rígida — é recomendação.**
- Figura 4 (fora do diagrama): Recepcionista → Interface: "reservar quarto"; Interface → ator: "solicitar dados reserva"; ator → Interface: "dados reserva"; Interface faz a consistência inicial; **o DS começa em** `reservar quarto(dados reserva)` para o Controle.
- **Por quê**: o diálogo ator↔Interface depende do projeto da interface, ainda não feito; telas e navegação são projetadas separadamente, mais adiante, com técnicas próprias; evita antecipar o projeto da Interface; o importante é a troca de mensagens entre objetos e classes. → **Ator e Interface ficam opcionais.**
- Controle precisa falar com o ator no meio: a mensagem vai para a Interface (que apresenta/recebe respostas); o diálogo Interface↔ator também não aparece. Na prática, as setas saem do Controle para a **borda esquerda** do diagrama (ex.: apresentar quartos, número quarto, apresentar mensagem).

### Exemplo: Sistema de Gerência de Hotel
Funções: 1 Reservar quarto · 2 Cadastrar cliente · 3 Registrar chegada do cliente · 4 Registrar despesa · 5 Registrar diária · 6 Registrar saída do cliente · 7 Emitir nota fiscal. (O SVIE foi trocado por ser mais complexo do que o necessário.)
- **Escopo (passo 1)**: "Reservar quarto" ganha DS (Figuras 5 e 6). Simplificações: (1) cliente reserva **apenas um quarto**; (2) sem quarto disponível, o sistema **encerra** o caso de uso.
- "Registrar despesa" é analisado **só para as classes** (Conta, Despesa); não ganha DS.

**Figura 1 – Reservar quarto**
- Descrição: reserva de um quarto para um cliente; sem quarto disponível, encerra. Evento iniciador: solicitação da reserva do quarto. Atores: Recepcionista (faz a reserva), Cliente (recebe o boleto). Pré-condição: Recepcionista autenticado.
- Sequência: 1 Recepcionista solicita reserva; 2 Sistema apresenta formulário (CPF do solicitante, tipo de quarto, período de estadia); 3 Recepcionista preenche; 4 Sistema verifica consistência; 5 Sistema procura cliente com CPF dado; 6 Sistema procura quartos disponíveis (tipo e período) e apresenta; 7 Recepcionista seleciona uma opção; 8 Sistema marca o quarto com reserva preliminar, monta o boleto da taxa de reserva e envia ao cliente.
- Pós-condições: quarto com reserva preliminar e boleto enviado ao cliente.
- Extensões: (passo 4) dados com erros → mensagens de erro, desvia para 3; (passo 5) cliente não cadastrado → desvia para "Cadastrar cliente", depois para 6; (passo 6) não existem quartos → mensagem de erro, encerra.
- Inclusões: Buscar cliente (5) · Procurar quartos disponíveis (6) · Cadastrar cliente (passo a da extensão 2).

**Figura 2 – Registrar despesa**
- Descrição: registro de uma despesa na conta da estadia do cliente. Evento: solicitação do registro de despesa. Ator: Funcionário. Pré: Funcionário autenticado.
- Sequência: 1 Funcionário solicita; 2 Sistema solicita o quarto e os dados da despesa; 3 Funcionário fornece (identificação do quarto, tipo da despesa, dados adicionais); 4 Sistema verifica consistência; 5 Sistema registra a despesa na conta da estadia.
- Pós: despesa registrada na conta de estadia. Extensões (passo 4): quarto não encontrado → erro, desvia p/ 3; dados com erros → erro, desvia p/ 3. Inclusões: Buscar quarto (4) · Buscar conta (5).
- **Decisão 1**: ator "Funcionário" sem especializar — todos os tipos apenas registram despesa; cada um só registra as de sua responsabilidade (mapeamento feito em geral na Interface).
- **Decisão 2**: a despesa fica na **Ocupação**, não em Cliente nem Quarto — relaciona-se ao período em que um cliente esteve num quarto específico.

### Passo 2: as sete classes (com momento de criação → vira «create»)
| Classe | Responsabilidade | Criação | Atributos |
|---|---|---|---|
| Cliente | clientes do hotel | quando o cliente é cadastrado | identificação, nome, CPF, RG, endereço, telefone, email |
| Quarto | quartos do hotel | quando os quartos são configurados | identificação, localização, tipoQuarto, diária, estado |
| Ocupação | ocupação do quarto por um cliente, da reserva até a saída; dá acesso às despesas | quando o quarto é reservado para o cliente | período, estado (reservado na reserva, ocupado na chegada) |
| Boleto | gerador de boleto: recebe dados, gera boleto formatado e envia | — | — |
| Conta | a partir dela as despesas são registradas; conta de uma ocupação | quando a ocupação é criada | identificação, valorTotal |
| Despesa | cada despesa do cliente; compõem Conta | — | identificação, tipoDespesa, valor |
| TipoDespesa | tipos de despesa do hotel | quando o sistema é configurado | identificação, descrição, valor |

Origem: Cliente, Quarto, Ocupação, Boleto ← Reservar quarto; Conta, Despesa, TipoDespesa ← Registrar despesa. A coluna de operações (Tabela 1 da apostila) fica **vazia** até o diagrama.

**Figura 3 – Diagrama de Classes parcial** (só os 2 casos de uso analisados):
- Quarto 1 — n Ocupação ("tem"): quarto tem 0 ou várias ocupações; ocupação é de um quarto.
- Cliente 1 — n Ocupação ("tem"): cliente tem 0 ou várias; ocupação é de um cliente.
- Ocupação 1 — 1 Conta ("tem"): ligar Conta a Ocupação (e não a Cliente) permite identificar a conta nos períodos de hospedagem.
- Conta ◆ (composição) Despesa (várias).
- Despesa n — 1 TipoDespesa ("é de um").
- Boleto: **sem associação**.

### Entendimento das extensões (três destinos)
- **Ext. 1 (passo 4) – dados com erros**: consistência inicial da Interface → **não representada** (dados chegam consistentes ao Controle).
- **Ext. 2 (passo 5) – cliente não cadastrado**: desvia para Cadastrar cliente e continua. Ao desenhar, decidiu-se considerar **falha no cadastro** (sem falha continua; com falha, mensagem e encerra) — a descrição não tinha essa verificação e **deve ser corrigida**. → quadro **opt + alt** (cadastrou/não cadastrou).
- **Ext. 3 (passo 6) – sem quartos**: mensagem e encerra → parte "lista vazia" de um **alt**. Alternativa da aula: permitir que o ator mude os dados em vez de encerrar → **loop**.
- Mais tentativas de cadastro → incluir **loop**, que pode contabilizar o nº de tentativas. O diagrama não é só tradução: revela situações que o texto não previa.

### Passo 3 – Figura 5: "Reservar quarto" (visão geral)
Dois diagramas: visão geral (Fig. 5) + detalhe (Fig. 6) referenciado por quadro. Borda esquerda = Interface do Usuário (não desenhada). Linhas de vida: Controle «controle», **Cliente (classe)**, **Quarto (classe)**, **Boleto (classe)**.
1. Interface → Controle: `reservar quarto(dados reserva)` = `reservar quarto (CPF, tipoQuarto, periodoReserva)`; abre a execução do Controle (fecha no fim).
2. Controle → classe Cliente: `procurar CPF` (= operação `procurar cliente (CPF)`); para a classe porque o objeto não é conhecido.
3. Retorno `achou / nãoachou` (tracejado).
4. `opt [nãoachou]`: `ref Cadastrar cliente` (não detalhado aqui).
5. `alt [cadastrou]`: Controle → classe Quarto: `procurar quarto(tipoQuarto, periodoReserva)`.
6. Retorno `lista quartos`.
7. `alt` interno `[lista não vazia]`: Controle → Interface: `apresentar quartos` (seta sai para a borda).
8. Interface → Controle: `número quarto` (= operação `confirmar quarto (idQuarto)` do Controle).
9. `ref Prosseguir reserva` (passo 8 da descrição, Fig. 6).
10. `[lista vazia]` (ext. 3): `apresentar mensagem(m1)` e termina.
11. `[não cadastrou]` (alt externo): `apresentar mensagem(m2)` e fim — caminho que não existe na descrição.
- **m1**: "não há vagas para o tipo do quarto no período solicitado"; **m2**: "ocorreu erro no cadastro do cliente". Mensagens ao ator vão para a Interface.
- Por que `ref`: "Prosseguir reserva" poderia estar embutido, mas separar dá visão geral num diagrama e detalhe no outro (o que o passo 1 sugere quando não cabe em uma folha).

### Passo 3 – Figura 6: `sd Prosseguir reserva`
Linhas de vida: Controle, Cliente (classe), **`:Quarto` (objeto)**, Boleto (classe); Ocupação e Conta **criadas aqui**.
1. Controle → `:Quarto`: `confirmar quarto(idCliente, periodoReserva)` (o quarto precisa saber de quem e para quando).
2. `:Quarto` → `«create»` Ocupação (cabeça nessa altura; criada "quando o quarto é reservado para o cliente").
3. `armazenar` na Ocupação (= `criar ocupação (dados da ocupação)`).
4. Ocupação → `«create»` Conta ("criada quando a ocupação é criada"; 1–1).
5. `armazenar` na Conta (= `criar conta (dados da conta)`).
6. Controle → classe Boleto: `gerar boleto(dados do boleto)` — boleto da taxa enviado ao cliente (pós-condição). Cliente está no diagrama mas não recebe mensagem aqui.
- **Classe na Fig. 5, objeto na Fig. 6**: procurar CPF/procurar quarto vão para `Cliente`/`Quarto` (sem dois pontos) — procurar pelo identificador é mensagem típica para classe. Depois da escolha (número quarto) existe objeto específico → `:Quarto`. Ocupação e Conta não ficam no topo: cabeça na altura do «create».

### Identificação das operações: "toda seta que chega é uma operação de quem recebe"
Método mecânico: para cada objeto/classe, anotar as mensagens recebidas. Lógica deduzida da descrição e dos diagramas.
- **Da Figura 5**: Objeto Controle: `reservar quarto (CPF, tipoQuarto, periodoReserva)` · `confirmar quarto (idQuarto)`; Classe Cliente: `procurar cliente (CPF)`; Classe Quarto: `procurar quarto (tipoQuarto, periodoReserva, listaQuartosDisponiveis)`; Objeto InterfaceUsuario: `apresentar quartos disponíveis (listaQuartosDisponiveis)` · `apresentar mensagem ("Não existem quartos disponíveis")` · `apresentar mensagem ("Erro no cadastro de cliente")`.
- **Da Figura 6**: InterfaceUsuario e Controle — já identificadas; Objeto Quarto: `confirmar quarto (idCliente, periodoReserva)`; Ocupação: `criar ocupacao`; Conta: `criar conta`; Boleto: `gerarBoleto (dados do boleto)`.
- **Rótulo × operação**: rótulos do desenho são abreviados; a lista traz a assinatura. "confirmar quarto" nomeia **duas operações diferentes** (Controle com idQuarto; Quarto com idCliente, periodoReserva). **Na prova, escreva sempre a assinatura completa.**

**Tabela 2 – Descrição das classes (operações completadas)** — entraram **Controle** e **InterfaceUsuario**, não identificadas na análise de casos de uso:

| Classe | Responsabilidade | Atributos | Operações |
|---|---|---|---|
| Cliente | dados do Cliente | identificação, nome, CPF, RG, endereço, telefone, email | procurar cliente (CPF) |
| Quarto | quartos do hotel | identificação, localização, tipoQuarto, diária, estado | procurar quarto (tipoQuarto, periodoReserva, listaQuartosDisponiveis); confirmar quarto (idCliente, periodoReserva) |
| Ocupação | ocupação do quarto pela reserva ou estadia | período, estado | criar ocupação (dados da ocupação) |
| Boleto | gerador de boleto | — | gerar boleto (dados do boleto) |
| Conta | conta de uma ocupação | identificacao, valorTotal | criar conta (dados da conta) |
| Despesa | despesa do cliente | identificação, tipoDespesa, valor | — (sai dos casos de uso de despesas) |
| TipoDespesa | tipos de despesa | identificação, descrição, valor | — (idem) |
| Controle de Reservar quarto | controla os demais objetos | — | reservar quarto (CPF, tipoQuarto, periodoReserva) |
| InterfaceUsuario | interfaceamento com o usuário | — | apresentar quartos disponíveis (listaQuartosDisponiveis); apresentar mensagem (mensagem) |

- Para todas as operações é preciso analisar **todos** os casos de uso, mesmo os sem DS (rastreamento passo → operação do módulo 08).

### Passo 4: rever o diagrama contra o caso de uso (quatro verificações)
1. **O diagrama representa o caso de uso?** Se divergirem, ajustar um ou outro: a) diagrama deu solução melhor → alterar a descrição; b) caso de uso não foi consultado → analisar os dois e adequá-los; c) lógica do diagrama errada → corrigir o diagrama (lista não exaustiva).
2. **Surgiram classes novas de negócio?** Incluir no Modelo de Classes.
3. **Os objetos têm as operações?** Cada mensagem recebida precisa de operação; incluir as novas.
4. **As classes têm os atributos?** Os importantes para executar as operações (**contadores não precisam**).
- **Resultado no exemplo (7.4)**: coerentes, exceto o teste de falha no cadastro (alt cadastrou/não cadastrou), que existe só no DS → alterar a descrição de "Reservar quarto" (caso a).
- **Utilidade**: (1) detalha a lógica em objetos e mensagens; (2) revisa classes (atributos, operações, assinaturas); (3) expõe lacunas na descrição do caso de uso. Quanto melhor cada modelo, menos alterações depois.

### Treino: como isso entra no diagrama? (gabarito)
1. Interface aponta campos com erro antes de enviar → **fora do diagrama** (ext. 1, consistência inicial).
2. Cliente não encontrado: executar "Cadastrar cliente" e seguir → **opt** `[nãoachou]` + ref.
3. Após tentativa de cadastro: deu certo segue, falhou apresenta m2 e encerra → **alt** `[cadastrou]/[não cadastrou]`.
4. Há quartos: apresenta e prossegue; não há: m1 e encerra → **alt** `[lista não vazia]/[lista vazia]`.
5. Permitir até três tentativas de cadastro, contando → **loop**.
6. Deixar o recepcionista alterar os dados e procurar de novo → **loop**.
7. Recepcionista escolhe o comando no menu → **fora do diagrama** (diálogo ator↔Interface).
8. Ao fechar a conta, somar cada despesa → **loop** `[para cada despesa]`.
9. E-mail de boas-vindas só se acabou de ser cadastrado, senão nada → **opt** (com "senão faça outra coisa" seria alt).
10. SOAD autoriza → venda efetivada; não autoriza → reserva cancelada → **alt** `[autorizado]/[não autorizado]`.

### Quiz (Módulo 11)
1. **Duas partes do Modelo de Interação?** Diagramas de Interação (com assinaturas) + descrição das operações (textual sucinta, fora do diagrama; pseudocódigo/fluxograma/DE/DA se preciso).
2. **Todos os casos de uso precisam de DS?** Não: relevantes ao negócio; semelhantes (CRUD) → detalha um e referencia; lógica simples → texto/pseudocódigo/DE.
3. **Quatro passos?** Escopo · objetos e classes · construção · revisão (ordem pode variar; todos devem ser feitos).
4. **Caso de uso grande demais?** Dividir para cada parte caber numa A4 e usar diagrama nomeado (Reservar quarto + Prosseguir reserva).
5. **Que classes o passo 2 manda procurar além das do modelo?** Fronteira, controle, acesso a dados etc. + objetos que criam/destroem outros (entraram InterfaceUsuario e Controle).
6. **Três camadas?** Estática e dinâmica como acima; Interface não acessa dados diretamente.
7. **Onde começa o DS?** Quando o Controle recebe a solicitação com os dados (parâmetros de entrada); o diálogo ator↔Interface depende do projeto da interface. Não é regra rígida.
8. **Extensões no DS?** 1: não aparece · 2: opt [nãoachou] + ref Cadastrar cliente + alt cadastrou/não cadastrou · 3: parte [lista vazia] do alt interno (m1, encerra).
9. **Por que procurar quarto vai para `Quarto` e confirmar para `:Quarto`?** Procurar = objeto desconhecido → classe; confirmar = objeto já escolhido.
10. **Como se identificam operações?** Anotando, para cada objeto/classe, as mensagens recebidas (lista acima).
11. **Verificações da revisão?** Coerência com o caso de uso · classes novas · operações · atributos (sem contadores).
12. **O que a revisão encontrou?** O teste de falha no cadastro existe só no DS → alterar a descrição.

### Armadilhas (Módulos 10–11)
- Objeto tem **dois pontos** (`: Quarto`); classe **não** (`Quarto`). Busca/criação → classe.
- Linha de vida ≠ ocorrência de execução (existir ≠ estar ativo).
- Nada depois do **X** de destruição.
- Objeto criado durante a interação: cabeça **na altura do «create»**, não no topo.
- opt = só um trecho condicional; alt = caminhos exclusivos (só um executa); loop = repetição.
- Não desenhar o diálogo ator↔Interface nem a consistência inicial (convenção).
- Mensagens com **assinatura completa** (nome + parâmetros); o mesmo rótulo pode ser operações distintas em classes distintas.
- Entidades não conversam entre si para coordenar: quem coordena é o Controle.
- Se o DS acrescentar lógica (ex.: falha no cadastro), **corrigir a descrição do caso de uso**.

---

## Módulo 12 · 1ª Prova de 2019: Sistema de Gerência de Hotel (Hotel ABC)

### Dados da prova
- 28/03/2019, Profa. Selma Melnikoff; comentários oficiais de 10/04/2019. Duração **1h40**; consulta individual a material próprio, sem troca de mensagens; **total 11 pontos** (folga de 1 ponto).
- Questões: Q1 atores e responsabilidades (1 pt) · Q2 Tabela 1 funções→casos de uso→atores (3 pt) · Q3 diagrama de casos de uso (2 pt) · Q4 ficha detalhada de Reservar quarto (3 pt) · Q5 classes candidatas e finais (2 pt).
- Capa: **clareza e organização contam nota**; toda consideração sobre o enunciado e **toda hipótese assumida devem ser anotadas na prova**.
- A professora: a solução é **"uma alternativa possível"**, propositalmente mais completa que o esperado. Divergência justificada não é erro; sem justificativa, é.

### Enunciado (parágrafo por parágrafo, com o que entrega)
- **§1 Reserva**: para se hospedar no hotel ABC, o cliente solicita uma reserva, fornecendo tipo de quarto (simples, duplo, especial etc.) e período. O recepcionista faz a **reserva preliminar** quando há quarto disponível e dispara a cobrança da **taxa de reserva** em boleto (simplificação). → ator Recepcionista (o cliente pede a ele, fora do sistema); função Reservar quarto; dados Reserva, Quarto, TipoQuarto, Boleto; estado da reserva é atributo.
- **§2 Confirmação**: ao receber a confirmação do pagamento da taxa (por **e-mail ou fax**), o recepcionista confirma a reserva. Sem quarto disponível, o recepcionista avisa o cliente (simplificação). → Confirmar reserva é caso de uso separado (e-mail/fax não acionam o sistema); "avisar que não é possível" = extensão de Reservar quarto.
- **§3 Cadastro**: o cliente deve ter cadastro; pode fazê-lo **a qualquer hora, independentemente da reserva, no site do hotel**; pode alterar ou consultar o cadastro. → Cliente é ator (pelo site); Cadastrar cliente é independente; alterar/consultar são relacionados.
- **§4 Diária**: cobrada por 24 h a partir das 12h; pode ocupar a partir das 12h do dia da reserva e sair até 12h do último dia; atualização da despesa com diárias após cada 24 h. → regra de negócio; valor da diária em TipoQuarto.
- **§5 Chegada e cartão**: na chegada o recepcionista registra e entrega o **cartão de identificação** (chave do quarto), que deve ser apresentado para os funcionários registrarem despesas; devolvido na saída. → **cartão não é ator** (alternativa ao teclado para identificar o cliente); devolver o cartão é procedimento do hotel.
- **§6 Despesas**: registradas na conta do quarto por funcionários dos setores (restaurante, lavanderia, academia, frigobar etc.); frigobar lançado pela **camareira**; **total de diárias atualizado automaticamente pelo sistema diariamente às 12h**. → atores Funcionário (tipos) e **Relógio**; Despesa, ItemDespesa, TipoDespesa.
- **§7 Saída**: o recepcionista consulta as despesas pelo cartão e apresenta; pagas, registra o pagamento e emite a nota fiscal. → Registrar saída e Registrar pagamento (dois casos de uso); NotaFiscal = classe de controle.
- **§8 Gerência**: o gerente avalia o negócio por relatórios de ocupação, cancelamento de reservas e pagamentos. → ator Gerente; gerar relatório é caso de uso (solicitar é ação do ator).
- **Leitura que derruba**: "atualizado automaticamente às 12h" → ator Relógio; "cartão deve ser apresentado para que os funcionários registrem" → cartão não é ator.

### Q1 (1 pt) – Atores e responsabilidades
Enunciado: "Identificar os atores, discriminando os tipos de funcionário, e descrever a sua responsabilidade. Não descrever a responsabilidade dos atores através dos seus casos de uso."

| Ator | Responsabilidade em relação ao sistema |
|---|---|
| Cliente | Realiza seu cadastro no sistema. |
| Recepcionista | Tipo de funcionário que atende o cliente na reserva do quarto, na chegada e na saída do hotel. |
| Funcionário | Tipo de funcionário que lança as despesas do quarto (restaurante, lavanderia, academia, camareira). |
| Gerente | Tipo de funcionário que analisa os relatórios do movimento do hotel para avaliar o desempenho do negócio. |
| Relógio | Dispositivo externo que informa o instante para a cobrança da diária do quarto. |
| Administrador de sistema (opcional) | Cadastra os funcionários, gerencia o sistema; acesso a todos os comandos (anotar hipótese). |

- Mínimo: Cliente, Recepcionista, Funcionário, Gerente, Relógio. Discriminar tipos de funcionário importa: cada tipo registra um tipo de despesa (permissões/casos de uso diferentes).
- **Não são atores**: Cartão de identificação, o próprio Sistema, Boleto (saída; classe de controle), Quarto (classe), Nota fiscal (classe de controle). Camareira e funcionário do restaurante **são** (tipos de Funcionário).
- Erros: descrever o ator pela lista de casos de uso ("faz reserva, confirma…"); descrever responsabilidade no hotel ("camareira limpa quartos") em vez de no sistema ("lança despesa do frigobar").

### Q2 (3 pt) – Tabela 1: funções → casos de uso → atores
Oito funções dadas: cadastrar cliente, reservar quarto, confirmar reserva, registrar chegada, registrar despesa, atualizar despesas de diária, registrar saída, registrar pagamento. Exemplo dado na prova: reservar quarto (principal); relacionados: cancelar, alterar, consultar reserva.

| Função | Casos de uso (P = principal) | Atores |
|---|---|---|
| Cadastrar cliente | Cadastrar cliente (P); Alterar cliente; Buscar cliente; Listar cliente; Excluir cliente | Cliente; Cliente; Cliente, Recepcionista; Recepcionista; Administrador |
| Reservar quarto | Reservar quarto (P); Alterar reserva; Cancelar reserva; Buscar reserva | Recepcionista |
| Confirmar reserva | Confirmar reserva (P); Cancelar confirmação da reserva | Recepcionista |
| Registrar chegada do cliente | Registrar chegada (P); Cancelar chegada | Recepcionista |
| Registrar despesa | Registrar despesa (P); Alterar despesa; Excluir despesa; Listar despesas | Funcionário |
| Atualizar despesas de diária | Atualizar despesas de diária (P) | **Relógio** |
| Registrar saída do cliente | Registrar saída (P); Cancelar saída | Recepcionista |
| Registrar pagamento | Registrar pagamento (P); Alterar; Cancelar; Buscar; Listar pagamento | Recepcionista |

Comentários: relacionados manipulam o **mesmo objeto**; ação de ator não é caso de uso (gerar relatório sim, solicitar relatório não); nome começa com verbo ou substantivo de ação — **uniforme** na tabela toda; gerenciar/manipular é atalho (≥ cadastrar, alterar, excluir, buscar) e, se usado, os casos de uso devem estar explicitados (tabela); cadastrar/alterar/buscar/excluir/listar dispensam descrição resumida; Atualizar despesas de diária tem ator Relógio (único automático). Excluir cliente → Administrador (não é operação de balcão). Cancelar chegada cobre engano de registro.

### Q3 (2 pt) – Diagrama de casos de uso (só os principais)
- Retângulo "Sistema de Gerência de Hotel" (opcional). Atores: **Cliente** e **Recepcionista** à esquerda; **Funcionário, Relógio, Gerente** à direita.
- Ligações: Cliente — Cadastrar cliente; Recepcionista — Reservar quarto, Confirmar reserva, Registrar chegada, Registrar saída, Registrar pagamento; Funcionário — Registrar despesa; Relógio — Atualizar despesas de diária; Gerente — Gerar relatórios (não estava entre as 8 funções; se incluir, anotar hipótese).
- Convenções: boneco (ator), elipse (caso de uso), linha simples (comunicação), retângulo opcional. **Inclusões e extensões não entram** (ficam na descrição). Não pôr todos os casos de uso: nome do mais relevante do pacote ou manter/gerenciar, com o pacote explicitado em tabela. Nomes iguais aos da Tabela 1.

### Q4 (3 pt) – Ficha de Reservar quarto (padrão dos exemplos dados: Cadastrar cliente e Registrar saída)
- **Nome**: Reservar quarto. **Descrição**: descreve a reserva de um quarto. **Evento iniciador**: solicitação da reserva do quarto. **Ator**: Recepcionista (faz a reserva), Cliente (recebe o boleto). **Pré-condição**: Recepcionista autenticado no sistema.
- **Sequência**: 1 Recepcionista solicita reserva de quarto. 2 Sistema apresenta o formulário (CPF do solicitante, tipo de quarto, período de estadia). 3 Recepcionista preenche. 4 Sistema verifica consistência. 5 Sistema procura cliente com o CPF dado. 6 Sistema procura quartos disponíveis com tipo e período e apresenta na tela. 7 Recepcionista seleciona uma das opções. 8 Sistema marca o quarto com reserva preliminar, monta o boleto e envia ao cliente.
- **Pós-condição**: quarto com reserva preliminar e boleto enviado ao cliente.
- **Extensões**: (passo 4) dados com erros → mensagens de erro, desvia para 3; (passo 5) cliente não cadastrado → desvia para Cadastrar cliente e depois para 6; (passo 6) sem quartos → mensagem de erro, encerra.
- **Inclusões**: Buscar cliente (5); Procurar quartos disponíveis (6); Cadastrar cliente (extensão 2a).
- Termina no **envio do boleto**: pagamento chega por e-mail/fax, fora do sistema → **Confirmar reserva** (erro mais comum: emendar os dois).
- **Campo a campo**: Nome — verbo + substantivo, curto, igual no diagrama e na ficha, uniforme. Descrição — uma frase, não repete a sequência. Evento iniciador — o que aciona o sistema (sem acionamento, repouso); pedido do cliente à recepcionista e e-mail/fax não acionam; coerente com pré-condição e passo 1. Ator — externo que interage; pode haver mais de um (quem aciona e quem recebe). Pré-condição — estado verdadeiro/falso, não frase; **não pôr o que o caso de uso verifica** ("cliente cadastrado" não é pré de Reservar quarto; "cliente não cadastrado" não é pré de Cadastrar cliente). Sequência — caminho que dá certo, ação do ator + resposta do sistema, numerada, solicitação do ator no passo 1. Pós-condição — estado depois. Extensões — referenciam o passo e dizem para onde desviam. Inclusões — casos de uso chamados em passos (sempre executam), referenciando o passo; podem surgir com o amadurecimento.

### Q5 (2 pt) – Classes candidatas e finais
A partir de Reservar quarto (Q4), Registrar saída do cliente e Cadastrar cliente; o enunciado dá o formato do relatório de despesas e avisa: dados do cliente vêm de Cliente, total de Despesa, descrição do item de TipoDespesa.

**Tabela 2 – candidatas**: Reservar quarto → Reserva, Quarto, Cliente, Boleto; Registrar saída → Cliente, Despesa, Nota Fiscal; Cadastrar cliente → Cliente.

**Tabela 3 – finais** (essenciais em negrito na solução):

| Classe | Responsabilidade | Atributos |
|---|---|---|
| Reserva | conjunto de dados da ocupação do quarto | idReserva, (idQuarto), (idCliente), períodoReserva, estado (preliminar, definitiva) |
| Quarto | quartos do hotel | idQuarto, idTipoQuarto, estado (livre, não livre) |
| Cliente | clientes do hotel | idCliente, CPF, RG, telefone, endereço, dataNascimento |
| Boleto | **classe de controle** — gera boleto | — |
| Despesa | despesas totais de quartos | idDespesa, dataInicio, dataFim, valorTotal |
| NotaFiscal | **classe de controle** — gera nota fiscal | — |
| ItemDespesa | cada item da despesa | (idDespesa), data, hora, idTipoDespesa, valorDespesa |
| TipoDespesa | tipos de despesa do hotel | idTipoDespesa, descrição, valor |
| TipoQuarto | tipos do quarto | idTipoQuarto, descrição, valorDiaria |

- ItemDespesa vem do relatório (uma linha por consumo); Despesa guarda o total. TipoDespesa/TipoQuarto concentram descrição e valor (simplificação).
- **Não viram classe**: Sistema, Formulário (interface), CPF (atributo de Cliente), Período de estadia (atributo de Reserva).
- **Cliente ator × Cliente classe**: externo que aciona o sistema (diagrama de casos de uso) × interno que armazena dados (diagrama de classes). Elementos distintos com o mesmo nome; usar um para justificar o outro é erro conceitual.

### Rubrica de autocorreção (22 critérios, 11 pt)
- **Q1 (1)**: listou ≥ Cliente, Recepcionista, Funcionário, Gerente, Relógio (0,4); discriminou tipos de funcionário (0,3); responsabilidade em relação ao sistema, sem listar casos de uso (0,3).
- **Q2 (3)**: cobriu as 8 funções (0,8); principal definido e marcado (0,7); relacionados sobre o mesmo objeto (0,6); atores coerentes (0,5); Relógio em Atualizar despesas de diária (0,4).
- **Q3 (2)**: só principais, nomes iguais à Tabela 1 (0,6); convenções (0,6); sem inclusões/extensões (0,4); todos os atores ligados, inclusive Relógio (0,4).
- **Q4 (3)**: todos os campos (0,6); evento iniciador coerente com passo 1 (0,5); pré-condição é estado, não o que o caso verifica (0,5); sequência alternada, numerada, termina no boleto (0,6); extensões com passo e desvio (0,4); inclusões com passo (0,4).
- **Q5 (2)**: candidatas por caso de uso a partir de substantivos (0,6); eliminou repetidas, Sistema, atributos, verbos (0,6); responsabilidade de cada classe (0,5); atributos principais com identificadores (0,3).

### Armadilhas (comentários oficiais de 10/04/2019)
- **Ator**: elemento externo que interage; sistema não é ator; quem não interage não é ator (cliente que pede a reserva pela recepcionista não é ator de Reservar quarto); cartão não é ator; responsabilidade em relação ao sistema, não por lista de casos de uso.
- **Caso de uso**: função do ponto de vista de um ator; atinge objetivo, tem início, meio e fim; faz o que o nome promete (reservar quarto não cadastra cliente → inclusão); verbo + substantivo, curto, padronizado, mesmo nome no diagrama e na ficha; função do sistema, não ação do usuário.
- **Evento iniciador**: o que aciona o sistema; fax/e-mail não acionam; pedido do cliente à recepcionista não aciona; coerente com pré-condição e passo 1.
- **Pré/pós-condição**: estados, não frases; não é pré o que o caso verifica; pós = reserva preliminar efetuada e boleto emitido.
- **Sequência**: solicitação do ator no passo 1; caminho que dá certo (resto em extensões); dizer o que o sistema faz; numerar; evento sem previsão de ocorrer no meio → separar em outro caso de uso.
- **Classes**: substantivos dos casos de uso; fora repetidos e Sistema; atributo não é classe; verbos não são classes; descrever responsabilidade é o que mais vale.

### Certo ou errado (12) e perguntas abertas
- Cartão é ator → **E**. "Cliente cadastrado" é pré de Reservar quarto → **E**. Relógio é ator de Atualizar despesas de diária → **C**. Solicitar relatório é caso de uso do Gerente → **E**. Inclusões/extensões no diagrama da Q3 → **E**. Reservar quarto pode terminar com registro do pagamento → **E**. Cliente pode ser ator e classe, elementos distintos → **C**. Nome no diagrama pode diferir da ficha → **E**. Boleto e NotaFiscal = classes de controle sem atributos → **C**. Substantivo que pode ser atributo pode ser classe → **E**. Relacionados manipulam o mesmo objeto → **C**. É obrigatório usar gerenciar/manipular → **E** (opcional; se usado, explicitar os casos de uso).
- **Por que Relógio?** Função que ninguém pede (12h diárias); sem ator temporal, Atualizar despesas de diária fica órfã.
- **Por que Reservar quarto termina no boleto?** Pagamento sem previsão de ocorrer na sequência (e-mail/fax) → separar em Confirmar reserva.
- **"Cliente não cadastrado": extensão ou inclusão?** Extensão (condicional, passo 5) que chama a inclusão Cadastrar cliente (passo a da ext. 2).
- **Por que ItemDespesa?** Veio da análise do relatório de despesas (linha por consumo); a Tabela 3 não é cópia da Tabela 2.
- **Boleto/NotaFiscal sem atributos?** Classes de controle: geram boleto/nota; dados vêm de Cliente, Reserva e Despesa.
- **11 pontos?** Dá para perder 1 e tirar 10; Q2 e Q4 somam 6 pt — garantir antes de caprichar no diagrama; tabela legível > lista exaustiva ilegível.

---

## Módulo 13 · 1ª Prova de 2025: Sistema City Tour (SCT)

### Dados da prova
- 09/09/2025; agência de turismo; **total 10 pontos**; sistemas externos **IARoteiro** e **Banco**. A capa não trazia duração (o guia usa 1h40 como referência).
- Questões: Q1 Tabela 1 funções→casos de uso (1 pt) · Q2 Tabela 2 atores dos casos principais (1 pt) · Q3 ficha de Reservar vagas no passeio (**4 pt**) · Q4 Tabela 3 classes por caso de uso (2 pt) · Q5 Tabela 4 classes e responsabilidades (2 pt).
- Capa: ler atentamente; respostas claras, organizadas, sem ambiguidades; **anotar considerações e hipóteses**. Entender o contexto (processos de negócio da agência) sustenta as cinco questões.
- Documentos oficiais: "Uma Possível Solução" + "Comentários da correção" (erros reais da turma — o mais valioso).

### Enunciado (parágrafo por parágrafo)
- **§1 Contexto**: a agência quer o SCT para gerenciar passeios turísticos na cidade. Roteiros de diversos tipos (tema, duração, pontos visitados). Cada roteiro tem pontos turísticos e **pontos de encontro** (onde participantes iniciam/terminam em horários pré-estabelecidos). → Roteiro, PontoTuristico, PontoEncontro; **roteiro ≠ passeio** (roteiro = itinerário; passeio = realização em data/horário).
- **§2 Pontos**: pontos turísticos cadastrados com identificação, localização, fotos, descrição sucinta, duração da visita; pontos de encontro em locais pré-estabelecidos (hotéis, endereços de fácil acesso); pontos **podem fazer parte de diversos roteiros** → classes próprias.
- **§3 Especialistas**: especialistas em turismo analisam o mercado e identificam necessidade de novos roteiros/desativação dos de baixo interesse; **manutenção dos roteiros (cadastro, alteração, exclusão)** é feita por eles. → ator Especialista em turismo; analisar mercado é fora do sistema.
- **§4 Passeios e recursos**: gerentes de passeios mantêm passeios previstos/em andamento e resolvem problemas; passeio criado pelo gerente **a partir de um roteiro**, com data e horário, alocando **um veículo, um motorista e um guia**; nº máximo de participantes **depende do tipo de veículo**; após alocação, passeio liberado para reservas. → Gerente de passeios; Passeio, Veiculo, Motorista, Guia, TipoVeiculo.
- **§5 Reserva**: feita pelo cliente **pelo site** da agência; cliente deve estar cadastrado (CPF, RG, nome, telefone, email); escolhe um roteiro da lista e o passeio pela data/horário; SCT apresenta valor por pessoa, pede nome e CPF dos participantes, apresenta valor total; após confirmação, pede dados do cartão e contata a instituição financeira para autorizar a venda. → atores Cliente, Banco; **site não é ator**; Cliente ≠ Participante.
- **§6 Confirmação**: ao receber a autorização, o SCT confirma a reserva e **envia o comprovante** ao cliente → pós-condição em duas partes.
- **§7 Desistência e cancelamento**: desistência aceita até 48 h antes (agência devolve o valor); passeio pode ser cancelado se, 48 h antes, não tiver mínimo de reservas confirmadas. → regras de outros casos de uso (excluir vagas, cancelar passeio); pôr como extensão da reserva é erro de escopo.
- **§8 Execução**: o veículo passa nos pontos de encontro; em cada um, o **guia confirma a chegada** dos participantes no SCT pelo **equipamento móvel**; passeio pelos pontos turísticos; no fim, deixa participantes e registra quem fica; acontecimentos fora do previsto registrados pelo guia (incidentes, atrasos, acidentes, chegada/saída fora dos pontos). → ator Guia; equipamento móvel é meio de acesso, não ator (como o cartão de 2019).
- **§9 Gerência**: o gerente da agência acessa andamento e estatísticas a qualquer momento → ator, mas nenhuma das seis funções é dele (não entra na Tabela 2); não confundir com gerente de passeios.

### As seis funções dadas
1. **Cadastrar roteiro** (Especialista em turismo, IARoteiro): ET seleciona pontos turísticos; o sistema pede a montagem ao **IARoteiro** (IA), que analisa a coerência, define pontos de encontro, gera itinerário otimizado (distância) e devolve. *Ficha fornecida.*
2. **Criar passeio** (Gerente de passeios): a partir de um roteiro, define data/horário de início e aloca recursos (veículo, motorista, guia). *Ficha fornecida.*
3. **Reservar vagas no passeio** (Cliente, Banco): cliente reserva vagas em passeio selecionado. *Ficha a escrever (4 pt).*
4. **Registrar chegada no passeio** (Guia): registra o cliente que se junta ao passeio no ponto de encontro.
5. **Registrar saída do passeio** (Guia): registra o cliente que deixa o passeio no ponto de encontro.
6. **Finalizar passeio** (Guia): informa horário de término e clientes que chegaram ao ponto final.

### Q1 (1 pt) – Tabela 1: casos de uso de Cadastrar roteiro, Criar passeio, Reservar vagas
Regra: um **elemento** é manipulado por uma **função**; para manipulá-lo são necessários cadastrar, alterar, excluir e buscar (a solução acrescenta **listar**, sem filtros).

| Nº | Função | Casos de uso (1º = principal) |
|---|---|---|
| 1 | Cadastrar roteiro | Cadastrar roteiro · Alterar roteiro · Excluir roteiro · Consultar roteiro · Listar roteiros |
| 2 | Criar passeio | Criar passeio · Alterar passeio · Excluir passeio · Consultar passeio · Listar passeios |
| 3 | Reservar vagas no passeio | Reservar vagas · Alterar vagas reservadas · Excluir vagas reservadas · Consultar vagas reservadas · Listar vagas reservadas |

- Nomes dos relacionados não precisam ser padronizados, mas devem deixar claro o significado. Principal de passeio é **criar** (verbo do enunciado). Desistência entra por "excluir vagas reservadas".
- **Distratores (não são casos de uso do pacote)**: analisar mercado (fora do sistema); "selecionar pontos e pedir ao IARoteiro" (descrição da função); cadastrar ponto turístico / tipo de veículo (outro elemento); desativar roteiro (coberto por alterar/excluir); alocar recursos (passo da sequência); resolver problemas no passeio (não está entre as funções); finalizar passeio / registrar chegada (outros pacotes); autorizar venda no cartão (passo; quem autoriza é o Banco); cadastrar cliente (outro elemento); devolver valor (procedimento da agência).
- Comentário: **não confundir caso de uso com a descrição da função**.

### Q2 (1 pt) – Tabela 2: atores dos casos de uso principais ("aquele que cria o elemento da função")
| Nº | Caso de uso | Atores |
|---|---|---|
| 1 | Cadastrar roteiro | Especialista em turismo, **IARoteiro** |
| 2 | Criar passeio | Gerente de passeios |
| 4 | Reservar vagas no passeio | Cliente, **Banco** |
| 5 | Registrar chegada no passeio | Guia |
| 6 | Registrar saída do passeio | Guia |
| 7 | Finalizar passeio | Guia |

- Numeração com buracos é a da prova. Nos casos 5, 6, 7 **apenas o guia** usa o sistema.
- **Não são atores**: site (é o próprio sistema), participante (quem registra é o guia), motorista e veículo (recursos → classes), gerente da agência (não participa destes casos de uso). Comentário oficial: **"os elementos externos que não usam o sistema não são atores"**; "vários não consideraram o ator IARoteiro"; "vários se esqueceram de considerar o Banco".

### Q3 (4 pt) – Ficha de Reservar vagas no passeio
**Padrão dado na prova**: Nome (verbo/substantivo de ação + objeto; ex. "pagar conta" ou "pagamento da conta") · Descrição (objetivo) · Evento iniciador (nome do evento) · Atores (agentes externos) · Pré-condições (permitem iniciar) · Sequência de eventos (fluxo principal, numerado, com sujeito explícito: ator ou sistema) · Pós-condições · Extensões (fluxos alternativos e exceções, com nº do passo) · Inclusões (casos de uso usados; ex. do enunciado: busca de cliente nas operações de busca, alteração e remoção).

**Modelo 1 (fornecido) – Cadastrar roteiro**: Descrição: realiza o cadastro de roteiro. Evento: solicitação de cadastro de roteiro. Ator: Especialista em turismo (ET), IARoteiro. Pré: ET autenticado. Sequência: 1 ET solicita cadastro; 2 Sistema solicita os pontos turísticos; 3 ET seleciona; 4 Sistema fornece os pontos e solicita a geração de um roteiro ao IARoteiro; 5 IARoteiro seleciona os pontos de encontro, gera o roteiro e devolve; 6 Sistema apresenta o resultado e solicita confirmação; 7 ET confirma; 8 Sistema armazena e apresenta mensagem de cadastro realizado. Pós: roteiro cadastrado e mensagem apresentada. Extensões: (5) dados não configuram roteiro → mensagem de roteiro não gerado com motivos, desvia para 2; (7) ET não confirma → desvia para 2. Inclusões: não necessárias por enquanto.

**Modelo 2 (fornecido) – Criar passeio**: Descrição: definir o horário inicial e alocar recursos. Evento: solicitação da criação do passeio. Ator: Gerente de passeios (GP). Pré: GP autenticado. Sequência: 1 GP solicita criação; 2 Sistema solicita tipos de veículo, motorista e guia; 3 GP fornece; 4 Sistema busca recursos do tipo, seleciona, reserva temporariamente e apresenta; 5 Sistema pede confirmação; 6 GP confirma; 7 Sistema cria o passeio, define horário de início e aloca recursos; 8 Sistema apresenta o passeio criado. Pós: passeio criado e recursos atualizados. Extensões: (4) recursos indisponíveis → apresenta, desvia para 2; (6) GP não confirma algum recurso → seleciona, reserva temporariamente, apresenta e desvia para 5; (6) GP cancela → encerra. Inclusões: não necessárias.

**Gabarito – Reservar vagas no passeio**
- **Descrição**: Cliente reserva vagas em um passeio. **Evento iniciador**: solicitação de reserva de vagas no passeio. **Ator**: Cliente, Banco. **Pré-condição**: **Cliente autenticado** no sistema.
- **Sequência (16 passos)**:
  1. Cliente solicita reserva de vagas em um passeio.
  2. Sistema apresenta os roteiros com valor por pessoa.
  3. Cliente seleciona um roteiro.
  4. Sistema apresenta os passeios com vagas.
  5. Cliente seleciona um passeio.
  6. Sistema solicita nome e CPF dos participantes.
  7. Cliente fornece os dados solicitados.
  8. Sistema verifica as vagas disponíveis do passeio.
  9. Sistema verifica a consistência dos dados dos participantes.
  10. Sistema reserva as vagas temporariamente, apresenta o valor total e pede confirmação.
  11. Cliente confirma a reserva.
  12. Sistema solicita os dados do cartão.
  13. Cliente fornece os dados do cartão.
  14. Sistema envia os dados da reserva ao banco.
  15. Banco confirma a transação.
  16. Sistema efetiva as reservas e envia a confirmação ao cliente.
- **Pós-condição**: reservas efetuadas **e** confirmação enviada ao cliente.
- **Extensões**: (8) vagas insuficientes → informa, desvia para 4 (outro passeio); (9) erro em nomes/CPF → informa, desvia para 6; (11) cliente cancela → informa cancelamento, encerra; (15) Banco não confirma (erro no cartão ou falta de saldo) → informa, encerra.
- **Inclusões**: não necessárias por enquanto.
- **Quatro armadilhas**: 1) site não é ator (é o sistema); 2) evento iniciador = "solicitação da reserva de vagas no passeio", não "cliente solicitou reserva"; 3) pré-condição = autenticado, não cadastrado (cadastro sozinho não dá acesso); 4) **não existe extensão "cliente sem cadastro"** (quem dialoga está autenticado).
- Pós-condição em **duas partes** (metade da turma esqueceu a segunda). Consulta ao Banco **não interrompe** o caso de uso (resposta volta em seguida); cartão **e** saldo verificados; os dois motivos de recusa têm tratamentos diferentes.
- Diálogo **sistemático**: ator só responde depois de o sistema pedir; roteiros primeiro, depois passeios **daquele roteiro** (não tudo de uma vez); 1º passo coerente com a pré-condição.

### Q4 (2 pt) – Tabela 3: classes de cada caso de uso (com justificativa)
"Classe é qualquer coisa que pode ser representada por um substantivo, no singular."

| Nº | Caso de uso | Classes |
|---|---|---|
| 1 | Cadastrar roteiro | Roteiro, PontoTurístico, PontoEncontro, InterfIARoteiro |
| 2 | Criar passeio | Roteiro, Passeio, TipoVeículo, TipoMotorista, TipoGuia, Veículo, Motorista, Guia |
| 3 | Reservar vagas no passeio | Cliente, Passeio, Roteiro, Participante, Reserva, InterfBanco |

- Justificativas: (1) Roteiro representa o itinerário; formado por PontoTurístico e PontoEncontro — **agregação**. (2) Passeio gerado a partir de Roteiro; fica disponível quando os recursos (Motorista, Guia, Veículo) são alocados conforme os tipos definidos pelo gerente. (3) Para o Cliente reservar vagas em um Passeio de um Roteiro, precisa de uma Reserva associada ao passeio, que recupera as identificações dos Participantes sob responsabilidade do cliente.
- **Não é classe**: Sistema (contém todas); Ator (a representação dele no sistema é que é classe); Função e caso de uso (realizados pelas classes); Sistema externo (a interface com ele é **classe de fronteira**); site; "Roteiros" (plural); IARoteiro.
- **Não entra nesta fase**: classes de controle de casos de uso (ex.: ControleReserva); classes que representam atores para autenticação (ex.: Especialista em turismo).
- **Com ressalva**: Recurso — só com as especializações Motorista, Guia, Veículo; Itinerário — sinônimo de Roteiro (uniformizar).
- Ator Guia (usa o sistema) ≠ classe Guia (armazena dados dos guias). Existem TipoMotorista, TipoVeículo, TipoGuia (exemplos no enunciado). Vários esqueceram as classes de interface com sistemas externos.

### Q5 (2 pt) – Tabela 4: classes uniformizadas e responsabilidades
Responsabilidade = **para que a classe serve no sistema; por que ela existe**.

| Nº | Classe | Responsabilidade | Casos de uso |
|---|---|---|---|
| 1 | Roteiro | itinerário de um roteiro | 1, 2, 3 |
| 2 | PontoTuristico | pontos turísticos visitados pelo passeio | 1 |
| 3 | PontoEncontro | pontos de encontro do passeio | 1 |
| 4 | Passeio | passeios que podem ser realizados com base em um roteiro | 2, 3 |
| 5 | TipoVeiculo | tipos de veículo usados nos passeios | 2 |
| 6 | TipoMotorista | tipos de motoristas | 2 |
| 7 | TipoGuia | tipos de guias | 2 |
| 8 | Veiculo | veículos usados nos passeios | 2 |
| 9 | Motorista | motoristas que podem realizar os passeios | 2 |
| 10 | Guia | guias que podem participar dos passeios | 2 |
| 11 | Cliente | clientes que participam dos passeios | 3 |
| 12 | Participante | participantes do passeio, sob responsabilidade do cliente contratante | 3 |
| 13 | Reserva | reserva realizada pelo cliente em um passeio | 3 |
| 14 | InterfIARoteiro | comunicação do sistema com o IARoteiro | 1 |
| 15 | InterfBanco | comunicação do sistema com o sistema do Banco | 3 |

- Roteiro dos casos 1, 2, 3 é a mesma classe; Passeio dos casos 2 e 3 também. (Nota do guia: na tabela original, PontoTurístico e PontoEncontro aparecem com "2"; pelas fichas vêm do caso 1.)
- **Sinônimos**: equipes batizam o mesmo conceito de formas distintas → analisar; **Roteiro e Itinerário = classe única**.
- Exemplos de tipos: TipoVeículo — veículo de passeio, van, ônibus (define máximo de participantes); TipoMotorista — de veículo de passeio, de van, de ônibus; TipoGuia — bilíngue, trilíngue, para 3ª idade.
- Mapa (bônus, não pedido): Roteiro agrega PontoTuristico e PontoEncontro; Passeio gerado de Roteiro e aloca Veiculo, Motorista, Guia (com seus tipos); Reserva feita por Cliente, identifica Participante, tem vagas reservadas em Passeio; InterfIARoteiro e InterfBanco na fronteira.

### Armadilhas por questão (comentários da correção)
- **Q1**: elemento manipulado por função; cadastrar/alterar/excluir/buscar; não confundir com descrição da função.
- **Q2**: compreender a descrição resumida; IARoteiro esquecido; Banco esquecido; externos que não usam o sistema não são atores (5, 6, 7 só Guia).
- **Q3**: site não é ator; evento iniciador como evento; pré = autenticado; diálogo sistemático; 1º passo coerente com pré; roteiro → passeios daquele roteiro; Banco verifica cartão e saldo; consulta a externo não interrompe; pós em duas partes; extensão com nº do passo; sem extensão de cliente sem cadastro; recusas com tratamentos diferentes.
- **Q4**: classe = substantivo, não função; Sistema, ator, função/caso de uso, sistema externo não são classes; sem controle/autenticação nesta fase; singular; ator Guia ≠ classe Guia; agregação Roteiro; Recurso só com especializações; tipos existem; classes de interface esquecidas.
- **Q5**: responsabilidade = por que existe; sinônimos (Roteiro/Itinerário).
- Padrão 2019→2025: quase nenhum desconto vem de "não saber a matéria" — vem de ator esquecido, pré-condição errada, pós-condição incompleta e extensão sem número de passo.

### Rubrica de autocorreção (21 critérios, 10 pt)
- **Q1 (1)**: identificou o elemento de cada função (0,3); criar/alterar/excluir/consultar (0,4); não confundiu com descrição (0,3).
- **Q2 (1)**: IARoteiro (0,4); Banco (0,3); 5–7 só Guia (0,3).
- **Q3 (4)**: evento como evento (0,5); pré autenticado + passo 1 coerente (0,6); diálogo sistemático (0,6); roteiro antes dos passeios (0,6); Banco com cartão e saldo sem interromper (0,5); pós em duas partes (0,6); extensões com nº, sem "cliente sem cadastro" (0,6).
- **Q4 (2)**: classes dos três casos (0,5); interfaces com externos (0,5); sem Sistema/site/atores/funções (0,5); justificativa (0,5).
- **Q5 (2)**: uniformizou repetidas (0,6); resolveu sinônimos (0,4); responsabilidade de cada uma (0,6); singular + tipos (0,4).

### 2019 × 2025
- 2019: 5 questões, 11 pt, com diagrama de casos de uso e atributos; peso em casos de uso (3) e ficha (3) — mais amplo, menos profundo.
- 2025: 5 questões, 10 pt, sem diagrama e sem atributos; 4 pt numa ficha e dois sistemas externos como atores — mais profundo na descrição detalhada. Tempo apertado → investir na ficha.

### Certo ou errado (12) e perguntas abertas
- Site é ator → **E**. IARoteiro é ator de Cadastrar roteiro → **C**. Pré = "cliente cadastrado" → **E**. Existe extensão de cliente sem cadastro → **E**. Após escolher roteiro, apresentar só os passeios dele → **C**. Pós = só "vagas reservadas" → **E**. Basta verificar saldo → **E**. Resposta do Banco volta em seguida, não interromper → **C**. Sistema externo é classe → **E**. Ator Guia e classe Guia são o mesmo → **E**. Roteiro como agregação de PontoTuristico e PontoEncontro → **C**. Roteiro e Itinerário são classes distintas → **E**.
- **IARoteiro ator, não classe?** Sistema externo que troca informação com o SCT; dentro do sistema existe InterfIARoteiro (idem Banco/InterfBanco).
- **Cadastrado × autenticado?** Cadastro não dá acesso; autenticação dá (comandos na tela → permite o passo 1); daí não haver extensão de cliente sem cadastro.
- **Por que não apresentar todos os roteiros e passeios?** Diálogo sistemático (pergunta, resposta, pergunta); também foi cobrado o erro espelhado (ator respondendo sem o sistema pedir).
- **Por que TipoVeículo/TipoMotorista/TipoGuia?** O gerente aloca por tipo (ficha de Criar passeio); máximo de participantes depende do tipo de veículo.
- **Roteiro é agregação?** Composto por PontoTurístico e PontoEncontro, cada um classe própria; pontos participam de vários roteiros (partes existem independentemente do todo).
- **Distribuir 1h40?** Q3 primeiro e com folga (4 pt; 16 passos, 4 extensões, 9 campos); Q1+Q2 ~15 min; Q4 e Q5 se alimentam da Q3.

---
# PARTE D — P2 (estados, atividades, processo de negócio)

---

## P2·01 — Modelo de Estados (11ª aula, 30/09/2026 · Selma Melnikoff / Jorge Risco Becerra)

Ideia: o Diagrama de Sequência mostra a conversa entre vários objetos em um caso de uso; o **Diagrama de Transição de Estados (DTE)** fixa **um objeto** e mostra seu **ciclo de vida inteiro** — por quais situações passa, qual evento o leva de uma a outra e sob que condição.

### Conceito de estado
- **Estado = "a maneira como um objeto se apresenta".** Um objeto do mundo real está em estados particulares em cada momento e passa de um para outro quando algo acontece.
- **Jarra:** `vazia` —(evento: encher de água)→ `cheia`. A **transição** não é estado, é a passagem entre dois.
- **Estado de objeto de software:** definido pelos **valores dos seus atributos** (não por observação física). Ex.: livro com `reservado = true`; conta com `saldo < 0`.
- **Definição formal (notação):** estado = situação em que um objeto **satisfaz uma condição, realiza uma atividade ou espera um evento**.

### Exemplo: portão da garagem
- Texto em linguagem natural termina em "etc." → sintoma de que a linguagem natural não fecha o ciclo.
- **6 estados:** Fechado · Aberto · Fechando · Abrindo · Parado no fechamento · Parado na abertura. **2 eventos:** Clique no controle · Fim do curso. (Proporção típica: poucos eventos, muitos estados.)
- Frase grifada: **"O efeito do evento do acionamento do controle depende do estado anterior do portão."** Comportamento = matriz estado × evento.

| Estado atual | Clique no controle | Fim do curso |
|---|---|---|
| Fechado (inicial) | → Abrindo | — |
| Abrindo | → Parado na abertura | → Aberto |
| Parado na abertura | → Fechando | — |
| Aberto | → Fechando | — |
| Fechando | → Parado no fechamento | → Fechado |
| Parado no fechamento | → Abrindo | — |

- "Parado na abertura" ≠ "parado no fechamento" porque guardam o sentido anterior do movimento → dois estados.
- **Par (estado, evento) sem transição definida → evento é descartado** (ex.: fim do curso com portão parado; não é bug). Uso prático: em revisão de requisitos, o DTE torna visíveis combinações que ninguém especificou.

### Exemplo: objeto Ocupação (Sistema de Gerência de Hotel)
1. Cliente pede reserva → sistema **cria** objeto Ocupação e busca quarto livre.
2. Existe quarto → estado **reserva provisória**; ação: gerar cobrança da taxa de reserva.
3. Não existe → estado **reserva pendente** (aguarda liberação de quarto).
4. Cliente paga taxa (banco informa) → estado **quarto reservado**.
- Ramificação: recepcionista informa saída de cliente → sistema procura Ocupação em reserva pendente; se encontrar, vai para reserva provisória + cobrança; se não, quarto é liberado. **A liberação de um quarto é um evento que muda o estado de outro objeto.**
- A própria aula admite: **"A descrição não é completa."**

### Ciclo de vida
- **Ciclo de vida** = estados + transições possíveis entre eles. Construir DTE = para cada estado, responder: quais os próximos estados possíveis e qual evento causa cada transição.
- Fórmula: **estado atual + evento recebido + condição satisfeita → próximo estado**.
- Por que não texto: linguagem natural é ambígua, incompleta, não permite testar cobertura. DTE é baseado nos conceitos de **máquina de estados finitos propostos por Harel** (Statecharts).

### Modelo de Estados × DTE (distinção "vale ponto")
- **DTE**: descreve o ciclo de vida de **um objeto (uma classe)** com mais precisão que texto — todos os estados, transições, eventos e condições.
- **Modelo de Estados**: constituído pelos **DTEs do conjunto de classes** do sistema, componente ou subsistema. Parte do Modelo Dinâmico que trata do comportamento interno dos objetos.
- **Regra:** DTE **não** é construído para todas as classes — só as com **estados relevantes** (ciclo de vida longo, regras que mudam conforme a fase: Ocupação, Pedido, Conta, Empréstimo, Chamado).
- Três modelos: funções → Modelo de Casos de Uso (Diag. CdU); estrutura → Modelo de Classes (Diag. Classes); comportamento → **Modelo Dinâmico** (Diag. de Interação + DTE).
- Diag. Interação: vários objetos, um caso de uso, eixo do tempo. DTE: um objeto, todos os casos de uso que o tocam, sem eixo — tempo implícito nas setas.

### Elementos/notação do DTE
Rótulo de transição: **`evento (lista-parâmetros) [guarda] / ação`** — partes independentes, qualquer uma pode faltar (em geral o evento está presente). Sem guarda: sempre dispara quando o evento ocorre; sem ação: só muda o estado.
1. **Estado** — retângulo arredondado (definição acima).
2. **Estado inicial e final** — inicial: estado do objeto quando **criado**; **só um por DTE**. Final: fim do ciclo de vida; **opcional**, pode haver **mais de um**.
3. **Transição** — relacionamento entre dois estados: objeto em um estado vai para outro quando um evento ocorre, com certas condições satisfeitas, realizando certas ações.
4. **Ponto de junção** — próximo estado não é único (função de condições); também permite que 2+ transições **compartilhem uma trajetória**.
5. **Evento** — ocorrência que dispara a transição (4 tipos).
6. **Condição de guarda** — expressão lógica entre colchetes que autoriza (ou não) o disparo.
7. **Ações e atividades** — o que o objeto faz na transição e dentro do estado.
\+ **Estados aninhados** — estado contendo outros, para simplificar.
- Atividades dentro da caixa do estado: `entry / n := n+1`, `do / imprimir()` (exit análogo — (nota): exit não aparece explicitamente no texto da fonte).

### DTE completo: ContaBancaria (Bezerra, 3ª ed.)
- Criação: `abrir(dep)` → **saldo positivo**.
- Em saldo positivo: `depositar(q) / saldo := saldo + q` (auto-transição).
- `sacar(q)` → ponto de junção: `[q <= saldo] / saldo := saldo − q` (permanece saldo positivo); `[q > saldo] / saldo := saldo − q` → **saldo negativo**.
- Em saldo negativo: `depositar(q) [q < dívida]` (permanece); `depositar(q) [q >= dívida]` → saldo positivo.
- `encerrar [saldo = 0]` → estado final.
- 2 estados, 1 ponto de junção, 1 estado final. O evento `sacar(q)` é um só — quem decide o destino é a guarda; sem ela o diagrama é ambíguo.

### Quatro tipos de evento
Ex. mínimo: Fatura em `enviada para cliente` —(ocorrência de pagamento)→ `paga`.
| Tipo | Definição | Exemplo |
|---|---|---|
| **Chamada** | objeto recebe mensagem de outro; **solicitante espera** a execução | `sacar(quantia)` |
| **Sinal** | tipo especial de chamada; **solicitante continua** processando após enviar, não espera | `notificarAuditoria()` |
| **Temporal** | `after` + intervalo, ou `when` + expressão lógica sobre **tempo** | `after (30 segundos)`, `when (data = 13/07/2027)`, `when (horário = 00:00h)` |
| **Mudança** | `when` + expressão lógica sobre **atributo**; dispara quando o atributo satisfaz | `when (saldo > 0)` |
- **Armadilha:** `after` é sempre relativo à **entrada no estado atual** (after(30 s) = 30 s após o objeto ter entrado no estado atual).
- `when` serve a temporal e mudança: o que diferencia é **sobre o que a expressão fala** (relógio/calendário vs atributo).
- **Guarda não é evento:** `when (saldo > 0)` (parênteses) **dispara sozinho** quando o atributo muda; `[saldo > 0]` (colchetes) **só autoriza**, precisa de um evento simultâneo.

### Condição de guarda
- Expressão lógica que condiciona o disparo. Transição dispara **se e somente se** o evento ocorre **e** a guarda é verdadeira.
- Com guarda (`sacar(q) [q <= saldo]`): evento + guarda V → dispara; evento + guarda F → nada acontece; permite duas transições com o mesmo evento saindo do mesmo estado → torna o DTE determinístico.
- Sem guarda: sempre dispara; duas transições iguais sem guarda do mesmo estado = **diagrama ambíguo**; válida quando destino é único.

### Ação × atividade (cai muito)
- **Ação**: realizada ao transitar; expressão em termos de **atributos, operações e associações da classe, ou parâmetros do evento**; executada **sse a transição for disparada**; **atômica** (não pode ser interrompida). Notação: após a barra na seta: `/ saldo := saldo − q`.
- **Atividade**: executada enquanto o objeto está **em um estado** (sequência de ações e atividades); **pode ser interrompida** — ex.: estado "impressão de relatório" interrompido por evento mais prioritário. Notação: dentro da caixa (`entry / ...`, `do / imprimir()`).
- Teste: "pode ser abortado no meio?" Não → ação (seta). Sim → atividade (caixa). Atribuir valor = ação; imprimir relatório de 400 pág. = atividade.
- (Treino) `entry / n := n + 1` dentro da caixa é **ação de entrada** — atômica, não atividade.

### Ponto de junção
- Uso 1 · **divergência**: um evento, vários destinos; guardas nos ramos devem ser **mutuamente exclusivas** e de preferência **exaustivas**. Evento e ação comum ficam **antes** da junção; só guardas depois (evita repetir rótulo). Ex.: `sacar(q)` → `[q <= saldo]` ou `[q > saldo]`.
- Uso 2 · **convergência**: várias transições para o mesmo lugar compartilham trajetória (dez setas chegam na junção, uma sai) — reduz cruzamento sem mudar semântica.

### Estados aninhados (estado composto)
- Estado que contém outros = **estado composto**; recurso para facilitar entendimento. **Os estados dentro de um estado composto herdam qualquer transição do estado composto.**
- **Despertador** (enunciado literal): armado toca 10 s, desliga o alarme e acerta-se para tocar daqui a 5 min; repete 3 vezes no total e após a 3ª volta para desarmado. Se alguém desarmar, fica desarmado.
  - Estados: Desarmado · Esperando · Tocando alarme (os dois últimos dentro de **armado**).
  - Eventos: Armar alarme · Desarmar · Chegada do horário · Fim de 10 s · Tocou 3 vezes ("dois temporais, dois de chamada, um de mudança").
  - DTE: `desarmado` —`Armar alarme(horario) / horarioDef := horario, n := 0`→ borda de **armado** → inicial interno → `esperando` (`entry / n := n + 1`) —`when (horarioDef = agora())`→ `tocando alarme` (`entry / tocarAlarme(10)`) —`/ horarioDef := horarioDef + 5 min`→ `esperando`. Da borda de armado: `when (n > 3)` → desarmado; `Desarmar alarme` → desarmado.
  - Leitura: Armar alarme chega na borda e aciona o **estado inicial do composto** (leva a esperando). Desarmar vale de esperando (acordou antes) e de tocando (não quer ouvir mais) = herança.
  - Contador: n começa em 0 na ação de entrada; incrementa no `entry` de esperando (uma vez por ciclo, ao entrar). Por isso guarda/saída é `when (n > 3)` e não `n = 3`: na 4ª entrada em esperando já tocou 3 vezes.

### Papel no desenvolvimento
- Entradas: **modelo de classes** (classes candidatas com ciclo de vida longo) e **modelo de interação** (cada **mensagem recebida** = candidata a evento).
- Construção: DTE por classe relevante; guarda e junção onde destino não é único; aninhamento quando crescer.
- Retorno: expõe **atributos de controle que faltavam** (n do despertador, horarioDefinido), operações sem receptor e combinações estado×evento não especificadas.
- Saída: vira código (atributo de estado + switch, ou padrão State) e plano de teste: **cada transição = caso de teste; cada par (estado, evento) sem transição = teste negativo**.
- Custo: barato (só classes relevantes); único modelo que pergunta "e se este evento chegar agora?" para todas as situações.

### Treino (classificar elemento) — gabarito
- `reserva provisória`, `parado na abertura`, `pendente` → **Estado**.
- `when (saldo > 0)` → Evento (mudança); `after (30 segundos)` → Evento (temporal); `when (data = 13/07/2027)` → Evento temporal; "recepcionista informa saída do cliente" → Evento de chamada.
- `[quantia > saldo]`, `[saldo = 0]` (seta ao final da conta; evento é `encerrar`) → **Guarda**.
- `/ horarioDefinido := horario, n := 0` → Ação; impressão de relatório interrompível → Atividade; `entry / n := n + 1` → Ação de entrada.

### Quiz de fechamento (respostas)
1. **O que o Modelo de Estados representa?** O ciclo de vida dos objetos das classes com estados relevantes; conjunto de DTEs de um escopo (componente/subsistema/sistema). Olha para dentro de um objeto (Interação olha a conversa entre vários).
2. **Principais elementos do DTE?** Estado, transição, evento, condição de guarda, ações, atividades, pontos de junção e estados aninhados (+ pseudo-estados inicial — um só — e final — opcional, vários). Rótulo `evento (lista-parâmetros) [guarda] / ação`.
3. **Como identificar?** Estados a partir dos valores de atributos; eventos a partir das mensagens recebidas (modelo de interação) + temporais e de mudança. Depois, para cada estado, próximos estados e evento causador.
4. **Como construir?** Escolher classes com estados relevantes; listar estados; para cada estado, próximos estados e eventos; guardas onde depende de condição; ponto de junção quando próximo estado não é único ou trajetória compartilhada; aninhados quando difícil de ler.
5. **Para que serve?** Descrever comportamento do objeto com precisão (linguagem natural termina em "etc."); completa modelos anteriores (atributos de controle, combinações não tratadas); vira código e plano de teste.
6. **Ação × atividade?** Ação atômica, pertence à transição, executada sse disparada; atividade interrompível, pertence ao estado (impressão de relatório).
7. **Tipos de evento?** Chamada, sinal, temporal, mudança (ver tabela).
8. **Ponto de junção / guarda obrigatória?** Junção representa próximo estado não único (e trajetória compartilhada). Guarda obrigatória sempre que houver escolha: mesmo evento saindo do mesmo estado exige guardas mutuamente exclusivas, senão ambíguo.
9. **"Herdam" transições?** Transição na borda do composto vale para todos os estados internos (Desarmar alarme vale em esperando e tocando). Entrada pela borda aciona o inicial interno. Substitui N setas por uma.

Refs: Bezerra 3ª ed. (ContaBancaria, junção, despertador); Harel, Statecharts.

---

## P2·02 — Modelo de Atividades (12ª aula, 06/10/2026)

### Duas utilizações
- **Descrição de software**: parte do já modelado (casos de uso → classes → interação) e acrescenta o **detalhamento de uma operação** de uma classe. Ex.: operação de **inscrição de aluno em disciplinas** (Sistema de Controle Acadêmico, tipo Júpiter). Olha para dentro do software.
  - Complementa os modelos dinâmicos; descreve as atividades de uma operação; **extensão de fluxograma** que representa também **ações paralelas e sua sincronização**.
- **Descrição de processo de negócio**: como uma organização funciona; base para a descrição de casos de uso do sistema. Ex.: **utilização do seguro de automóvel** (segurado, seguradora, oficina). Com ou sem software.
  - **Processo de negócio: sequência de ações e atividades visando um objetivo de negócio.** Representa participantes e os passos realizados por eles.
- "Notaram a diferença dos exemplos?" — inscrição é lógica de operação de software; seguro envolve pessoas/organizações e nem menciona sistema.

### Ação × atividade
- **Ação = execução atômica**: não pode ser interrompida por um evento. Ações básicas: **Call** (chama operação de um objeto), **Return** (retorna valor a quem chamou), **Send** (envia sinal), **Create** (cria objeto), **Destroy** (destrói objeto).
- **Atividade = execução não atômica**: pode ser interrompida; pode ser formada por atividades e ações. Ex.: gerar relatório; procurar cliente pelo CPF; procurar lugar vago na sessão de teatro; montar mensagem para sistema externo.
- Mesma distinção do DTE. Ações = ações elementares do Diag. de Sequência; atividades = tarefas compostas.

### Elementos ("lembra um DTE? um fluxograma?" — as duas coisas)
Do fluxograma: caixas encadeadas, losangos. Do DTE: estado, transição, guarda, inicial/final, ramificação e união. **Próprios do DA: barras de concorrência, fluxo de objeto, raias.**
- **Estado**: inicial ou final; **estado de ação** (não pode ser decomposto — folha); **estado de atividade** (pode ser decomposto e representado por outros diagramas de atividades).
- **Transição**: ocorre **quando a ação/atividade do estado se completa** — não precisa de evento explícito como no DTE; pode ter guardas.
- **Condição**: caminhos alternativos por expressão booleana (`[tem vagas]`, `[x > 0]`).
- **Ponto de ramificação** (visto no DTE): **uma única transição de entrada e várias de saída**, cada uma com guarda; quando o fluxo chega, **uma e somente uma** das guardas deve ser verdadeira; pode haver `[else]`.
- **Ponto de união** (visto no DTE): reúne diversas transições que, direta ou indiretamente, têm um ponto de ramificação em comum.
- **Barra de bifurcação (fork)**: dispara ações/atividades **concorrentes** (uma entrada, todas as saídas ativas).
- **Barra de junção (join)**: **sincroniza** duas ou mais execuções concorrentes (espera todas as entradas).
- **Fluxo de objeto**: representa os **estados dos objetos** gerados ao longo da execução — retângulo de canto vivo com estado entre colchetes: `p: Pedido [em andamento]`.
- **Raias (swimlanes)**: modelar interação entre elementos; cada participante ganha uma faixa (cliente | loja | depósito).
- **Armadilha:** losangos (ramificação/união) = caminhos **alternativos** (só um percorrido) → união **não espera**. Barras (bifurcação/junção) = caminhos **concorrentes** (todos percorridos) → junção **espera todos**.

### Exemplo genérico (Bezerra 2ª ed.)
EstadoAção1 → EstadoAção2 → ponto de ramificação `[x > 0]` / `[x = 0]` / `[x < 0]`; um ramo vai a bifurcação → EstadoAção6 ∥ EstadoAção7 → "União" (na verdade **barra de junção**); outros ramos EstadoAção3 / EstadoAção4 → "Ponto de transição (união)"; → EstadoAção5 → losango de união → estado final. (O livro chama de "União" a barra que sincroniza 6 e 7 — pelo papel é junção; os losangos que reúnem ramos da mesma ramificação são pontos de união.)
- Simulador (JS): **x > 0** → bifurcação: EstadoAção6 ∥ EstadoAção7, a barra "União" espera as duas (junção) → último losango → final. **x = 0** → só EstadoAção3 → "ponto de transição" (união, deixa passar o único caminho, sem esperar) → EstadoAção5 → último losango → final. **x < 0** → análogo por EstadoAção4. EstadoAção3 e 4 nunca executam juntos (ramificação escolhe um caminho).

### Operação "Realizar inscrição" (Bezerra 2ª ed.)
- Verificar vagas na disciplina → losango "Tem vagas?": `[não]` → Adicionar aluno em lista de espera; (else/sim) → Alocar aluno à turma de disciplina → ambos chegam a losango de união: `[mais disciplinas a analisar]` volta a "Verificar vagas"; saída sem rótulo → final.
- **Não há quadro loop** como no DS: repetição feita por ponto de união com guarda que volta ao início. No original só aparecem `[não]` e `[mais disciplinas a analisar]`; saídas sem rótulo = `[else]`.
- Simulação: PCS3213 (vaga) aloca; PCS3216 (sem vaga) lista de espera; MAP3121 (vaga) aloca → 2 alocações + 1 lista de espera.

### Uso no desenvolvimento — modelagem de operação
- Dois usos: (1) **modelar operações** — detalhamento da computação da operação; (2) **modelar processos de negócio (workflow)** — participação de pessoas ou setores.
- Sistema bem decomposto em objetos → **maioria das operações é simples** → dispensa DA; usar **pseudocódigo**.
- Operações **complexas** ganham DA, que **detalha o foco de controle (ocorrência de execução) de um Diagrama de Sequência**.
- Ex. completo: `reservarSessoes` da classe Inscricao (ver P2·03).

### Modelagem de processo de negócio
- Representações informais (sequência de passos):
  - **Reparo de buracos (SGRB)**, Depto. de Obras Públicas: Registrar buraco → Validar prioridade → Preencher OS → Programar reparo → Reparar buraco.
  - **Floricultura virtual**: Registrar pedido → Embalar produtos → Empacotar produtos → Entregar pedido → Registrar entrega.
- DA mostra detalhes do processo pela interação entre participantes. Recursos adicionais: **swimlanes** (delimitar ações de cada participante) e **fluxo de objetos** (detalhar responsabilidades sobre objetos comuns aos participantes) — quem faz · com que objeto · em que estado.
- Exemplos: (a) seguradora (balões: "Documentação?", "Franquia?", "Se não pagar?") — P2·03 Ex. 2; (b) compra em loja. **O detalhe depende do escopo a representar.**

### Exemplo: Compra em uma loja (raias cliente | loja | depósito)
Enunciado: cliente solicita compra; loja processa pedido e solicita entrega ao depósito; pedido é fechado após entrega dos produtos **e** pagamento → "esse 'e' é uma barra de junção".
Fluxo: Requisitar produto (cliente) → Processar pedido (loja) → `p: Pedido [em andamento]` (raia do depósito) → Separar mercadoria → Entregar mercadoria → **bifurcação** → ramo cliente: `p: Pedido [completado]`, Receber mercadoria; ramo loja: Cobrar cliente → `b: Boleto [não pago]` (raia do cliente) → Pagar → `b: Boleto [pago]` → **junção** → Fechar pedido (loja) → final.
- Simulador (JS): cliente na raia mais à esquerda (quem dispara); `b: Boleto [não pago]` e `[pago]` = dois símbolos do mesmo objeto em estados diferentes.
- Fluxo de objetos conversa com o Modelo de Estados: estados nos símbolos = estados do ciclo de vida (apareceriam no DTE de Pedido/Boleto). Objeto fica na raia de quem responde por ele no momento.

### Treino (qual elemento?) — gabarito
- "Se houver estoque separar, senão encomendar" → ramificação. "Separado e encomendado se reencontram antes da nota" → união. "Envia e-mail e, ao mesmo tempo, gera boleto" → bifurcação. "Pedido fechado só após mercadoria recebida e boleto pago" → junção. "Boleto aparece como pago" → fluxo de objeto. "Quem avalia danos é a oficina" → raia. "Exatamente uma de [x>0],[x=0],[x<0]" → ramificação. "Só continua quando todas as paralelas terminarem" → junção. "Pedido chega ao depósito em andamento" → fluxo de objeto. "Reúne lista de espera e alocar" → união.

### Quiz (respostas)
1. Dois usos: modelar operações (detalhamento da computação; extensão de fluxograma com paralelismo) e processos de negócio/workflow (participação de pessoas/setores).
2. Ação atômica (call, return, send, create, destroy); atividade não atômica, formada por atividades e ações.
3. Estado de ação não se decompõe; estado de atividade pode ser decomposto em outros DAs.
4. Transição ocorre quando a ação/atividade se completa (sem evento externo); pode ter guardas.
5. Ramificação: 1 entrada, várias saídas com guarda, exatamente uma V, pode ter [else] (vale p/ DTE e DA).
6. União junta alternativas (não espera); junção sincroniza concorrentes (espera todas).
7. Fluxo de objeto: estados dos objetos gerados (b: Boleto [não pago]→[pago]) e responsabilidades; raias: delimitam ações de cada participante.
8. Nem toda operação precisa de DA — só complexas; simples → pseudocódigo. DA detalha foco de controle do DS.
9. "Realizar inscrição" repete com losango `[mais disciplinas a analisar]` voltando ao início (sem quadro loop).
10. "Fechar pedido" após junção porque exige mercadoria recebida **e** boleto pago.

---

## P2·03 — Construção do Modelo de Atividade (doc. Selma Melnikoff, emissão 13/10/2026)

DTE fixou um objeto; DA pega **uma lógica** (operação de classe ou processo de negócio) e mostra o fluxo do começo ao fim, com desvios, concorrência e espera. O documento trata do **procedimento** ("em que ordem decidir o que desenhar"), não do significado dos símbolos. É o 3º integrante da modelagem dinâmica e o **único que também serve para falar do negócio, antes de existir software**.

### Duas finalidades, duas bases
| | 1 · Detalhar operações das classes | 2 · Descrever processos de negócio |
|---|---|---|
| Objeto | uma operação de uma classe | um processo com vários participantes |
| Base | **modelos de casos de uso, classes e interação** | **documentos de descrição do negócio** |
| Notação típica | interação com outras classes = **envio/recepção de sinais**; concorrência = bifurcação/junção | **uma raia por participante** |
| Obs. | já existe software modelado | pode anteceder o software; expõe problemas do processo atual |

### Três passos da elaboração
1. **Definir o que vai ser detalhado** (operação ou processo) → escopo.
2. **Construir o diagrama**.
3. **Verificar a aderência** à descrição da operação ou do processo → diagrama revisto.
- Ressalva: os passos **nem sempre seguem rigorosamente a sequência**; ordem pode mudar e alguns podem ser **simultâneos** — mas é importante que **todos sejam realizados**. Pular a revisão = diagrama bonito que não descreve a operação.

### Passo 1 · Escopo (essencialmente uma recusa)
- **Operação de classe:** selecionar as operações **cuja descrição não fica muito clara quando feita por texto ou pseudocódigo** — em geral lógica **complexa** ou que envolve **concorrência**. Se o texto resolve, diagrama é redundante.
- **Processo de negócio:** selecionar os processos **mais relevantes para o objetivo do negócio** — critério é **relevância, não complexidade**.
- Assimetria: trocar os critérios gera os dois erros clássicos — diagramar operações triviais e deixar de diagramar o processo central.

### Notação (vocabulário gráfico)
- Estado inicial: um por diagrama. Estado final: **pode haver vários**.
- Atividade/ação: um passo; verbo no infinitivo ou 3ª pessoa.
- Transição: passagem **automática** ao terminar a atividade anterior.
- Decisão (losango): uma entrada, várias saídas, cada uma com condição; **guardas entre colchetes, mutuamente exclusivas**.
- Barra de bifurcação: dispara 2+ atividades concorrentes. Barra de junção: **só prossegue quando todos os fluxos de entrada chegarem**.
- **Recepção de sinal**: polígono com **recorte para dentro** — fluxo espera algo externo. **Envio de sinal**: **ponta para fora** — fluxo manda algo e segue.
- **Objeto**: retângulo de **canto vivo** (não arredondado) com `[estado]`.
- **Raia**: uma faixa por participante; atividade na raia de quem a executa.

### Passo 2a · Diagrama de operação (4 movimentos)
1. **Representar as atividades** a partir do estado inicial, de acordo com os dados dos modelos anteriores (casos de uso, classes, interação).
2. **Interações com objetos de outras classes** → **envio e recepção de sinais ou mensagens** (polígono recortado).
3. **Atividades concorrentes** disparadas por **barras de bifurcação** (1 entrada, n saídas).
4. **Sincronização** pela **barra de junção** (n entradas, 1 saída).
- Ponto que passa batido: a junção sincroniza **qualquer** conjunto de fluxos — inclusive fluxo interno com **sinal externo** (em reservarSessoes, a operação para na junção esperando a resposta). Sem junção o diagrama não diz "espere".

### Passo 2b · Diagrama de processo (4 movimentos)
1. **Identificar os participantes** (pessoas, setores, empresas, sistemas) — ex.: segurado, seguradora, oficina.
2. **Quem dispara o processo vai na raia mais à esquerda**; estado inicial na faixa dele (ex.: segurado).
3. **Demais raias entram à direita à medida que as atividades deles forem sendo definidas** (ordem sai do fluxo, não do organograma).
4. Ações, atividades e transições nas respectivas raias.
- Se a ordem gerar emaranhado de setas, estava errada: raias existem para **reduzir cruzamentos**, não refletir hierarquia.

### Passo 3 · Revisão
- DA deve ser revisto **em relação à descrição das operações das classes ou dos processos de negócio** — aderência à fonte, não elegância.
- Operação: linha a linha contra a descrição numerada; item sobrando na descrição = falta atividade; atividade sobrando = descrição incompleta ou lógica inventada.
- Processo: **aderência primeiro, crítica depois** — descrever ≠ corrigir.

### Exemplo 1 · Sistema de Gerência de Evento em Informática — `Inscricao.reservarSessoes`
Contexto: evento = reunião técnica com várias sessões (abertura, minicursos, palestras, trabalhos, sessões paralelas); participante solicita inscrição antes do início. Função: receber solicitação, reservar participação nas sessões e emitir boleto.
Descrição textual (insumo do passo 1 e gabarito do passo 3):
1. Recebe a lista de sessões técnicas desejadas.
2. Analisa os conflitos de seus horários.
3. Reserva as vagas, calcula o valor da inscrição e pede confirmação do usuário.
4. Se confirmar, gera boleto; se cancelar, libera as sessões reservadas.
(A espera por resposta externa no item 3 justifica o diagrama.)

Diagrama (Fig. 1, adaptado de Bezerra 2015): inicial → recepção de sinal **solicitação** → Analisa consistência → `[não consistente]` Emite mensagem → final; `[consistente]` → Reserva sessões → Calcula valor total → Solicita confirmação (envio) → **barra de junção** com recepção de sinal **resposta** → decisão: `[cancelamento]` Libera sessões → final; `[confirmação]` Gera boleto → objeto **Inscricao [com reservas]** → final.
- **Início é uma espera**: só inicia quando chega a solicitação (estado inicial ≠ disparo imediato).
- **Decisão com condição composta**: prossegue se sem conflitos de horário **e** há vagas; senão mensagem de dados inconsistentes e finaliza.
- **Junção = ponto de espera** (lado direito): sincroniza fluxo interno com evento externo; conteúdo da resposta decide o caminho.
- Confirmação: gera boleto, envia ao participante, altera estado de Inscricao (canto vivo) e encerra.
- **Três estados finais** (inconsistência, liberação, boleto) — normal; inicial é único.

### Exemplo 2 · Uso de seguro de automóvel (processo de negócio)
Raias: **Segurado | Seguradora | Oficina**. Inicial na raia do segurado (quem dispara).
Fluxo: Aciona seguro (segurado) → Recolhe automóvel → Entrega para oficina (seguradora) → Avalia danos (oficina) → decisão: `[perda total]` Avisa perda total (oficina) → Deposita valor segurado (seguradora) → fim; `[sem perda total]` → **bifurcação**: Conserta automóvel (oficina, espera liberação) ∥ Cobra franquia (seguradora) → Paga franquia (segurado) → **junção** → fim. (Três raias, uma decisão, um par bifurcação/junção.)
**Problemas que o diagrama revela:**
1. **Não verifica a situação do segurado** (seguro contratado, pagamento em dia) — falta decisão no início.
2. **Na perda total a franquia não é cobrada** — franquia sempre é cobrada; deveria cobrar e esperar pagamento antes de depositar.
3. **Não considera o não pagamento** da franquia — fluxo ficaria preso na junção.
- Conclusão: DA pode ter **maior ou menor detalhe conforme o escopo** e **mostra os problemas do processo de negócio**; automatizar com esses buracos = três problemas de gestão viram três defeitos de software.

### Checklist de construção/revisão
- Um único estado inicial? Todo caminho chega a um final? Saídas de decisão com guardas entre colchetes e mutuamente exclusivas? Toda bifurcação tem junção (ou razão explícita)? Interação com outra classe como sinal (não atividade solta)? (Processo) atividade na raia de quem executa? Quem dispara na raia mais à esquerda? Cada item da descrição tem correspondente?

### Armadilhas
- Diagramar operação trivial. Confundir decisão (escolhe um) com bifurcação (dispara todos). Esquecer a junção (não diz que espera). Usar atividade para representar objeto (objeto = canto vivo + [estado]). Inverter recorte do sinal (dentro = recebe; ponta fora = envia). Forçar único final. **Misturar processo atual com desejado** (a mais cara).

### Decidindo rápido
- "Uma coisa ou outra" → decisão (perda total?, consistente?). "As duas ao mesmo tempo" → bifurcação (consertar e cobrar franquia). "Só continua quando tudo terminar" → junção (conserto pronto e franquia paga). "Espera alguém de fora" → recepção de sinal, normalmente chegando em junção (resposta). "Objeto fica em outro estado" → símbolo de objeto (Inscricao [com reservas]). "Quem faz é outro" → outra raia.

### Quiz (respostas)
1. Construído para detalhar operações (base: modelos de casos de uso, classes, interação) ou descrever processos (base: documentos de descrição do negócio).
2. Passos: definir escopo · construir · verificar aderência (ordem flexível, todos obrigatórios).
3. Operações: as cuja descrição não fica clara em texto/pseudocódigo (lógica complexa/concorrência).
4. Processos: os mais relevantes para o objetivo do negócio — critério diferente (relevância).
5. Interações com outras classes: envio e recepção de sinais ou mensagens.
6. Bifurcação dispara concorrência; junção sincroniza (espera todas).
7. Ordem das raias: quem dispara à esquerda; demais à direita conforme aparecem.
8. Junção após "Solicita confirmação": esperar resposta do participante.
9. Inscricao [com reservas] tem canto vivo porque é objeto (efeito no estado), não atividade — ponte com o Modelo de Estados.
10. Mais de um final não é erro — reservarSessoes tem três.
11. Problemas do seguro: não verifica situação; não cobra franquia na perda total; não trata não pagamento.
12. Revisão contra a descrição da operação ou do processo.

Ref.: Bezerra, 3ª ed., Campus, 2015 (Figs. 1 e 2).

---

## P2·04 — Processo de Negócio e os modelos do sistema (Comentários de 19/10/2026)

Exemplo: processo **Vender produto** da **Floricultura Digital (Sistema FlorDigi)**, enunciado da 1ª prova de 2026.

### Conceitos
- **Processo de negócio** = sequência de atividades que a organização realiza para atingir um objetivo (vender e entregar um produto). O sistema informatiza **parte** do processo. Descrever o processo **define com mais precisão o ambiente em que o sistema será utilizado**.
- Estrutura do documento: (1) descrição do ambiente (texto); (2) representação simplificada (Fig. 1, 5 atividades); (3) atores do futuro sistema (Tabela 1, 10 casos de uso); (4) esboço do DA com raias (Fig. 2, versão 1).
- **Observação central:** em um processo de negócio **podem existir participantes além dos atores do sistema**. **Quantos participantes viram atores depende do nível de automação** do processo; quem não usa o sistema continua participando, mas não aparece no diagrama de casos de uso.

### Descrição do ambiente (FlorDigi)
- Floricultura em São Paulo quer agilizar vendas; vende flores naturais, plantas em vaso, presentes. Comprador escolhe por características: **ocasião** (aniversário, Dia das Mães, Namorados), **presentes/composições** (bombons, bebidas, enfeites, brinquedos), **tipo de flor** (rosa, lírio, orquídea, flores do campo), **cestas temáticas** (café da manhã, chá da tarde), **cor**, **faixa de preço**.
- Caminho do pedido:
  - **Comprador**: registra pedido pelo site (destinatário, data de entrega, produtos); paga pix/débito/crédito; entrega em SP no mesmo dia, dia seguinte ou data pedida.
  - **Sistema**: pedidos pagos em um período agrupados por data e região e encaminhados ao Setor de Embalagem.
  - **Setor de Embalagem**: separa material, monta e embala.
  - **Setor de Empacotamento**: acomoda em pacotes para transporte, prepara documentação; pacotes separados por região e guardados em **depósitos aclimatados**.
  - **Setor de Transporte**: no momento oportuno pede ao sistema um itinerário (período, região); funcionário recebe itinerário e pedidos, carrega veículo e segue.
  - **Entregador**: ao entregar cada pacote, registra no sistema a finalização.

### Representação simplificada (Fig. 1)
1 Registrar pedido → 2 Embalar produtos do pedido → 3 Empacotar produtos do pedido → 4 Entregar pedido → 5 Marcar pedido como entregue.

### Tabela 1 — casos de uso principais e atores (de "Uma Possível Solução do Modelo de Casos de Uso", Prova 1/2026; definidos a partir da descrição do ambiente; coluna "Atividade" é leitura do guia)
| Nº | Caso de uso | Ator | Atividade |
|---|---|---|---|
| 1 | Cadastrar comprador | Comprador | 1 |
| 2 | Cadastrar agenda do comprador | Comprador | 1 |
| 3 | Registrar um pedido | Comprador | 1 |
| 4 | Consultar especificação do produto | Setor de Embalagem | 2 |
| 5 | Marcar pedido como embalado | Setor de Embalagem | 2 |
| 6 | Consultar especificação de empacotamento | Setor de Empacotamento | 3 |
| 7 | Marcar produto como empacotado | Setor de Empacotamento | 3 |
| 8 | Gerar itinerário de entrega | Setor de Transporte | 4 |
| 9 | Marcar pedido em entrega | Setor de Transporte | 4 |
| 10 | Marcar pedido como entregue | Encarregado de Entrega | 5 |

### Participantes × atores
- **Participantes do processo:** Comprador, Setor de Embalagem, Setor de Empacotamento, Setor de Transporte, **Destinatário**.
- **Atores do FlorDigi:** Comprador, Setor de Embalagem, Setor de Empacotamento, Setor de Transporte, **Encarregado de Entrega**.
- **Destinatário** = só participante (recebe o pedido, não opera o sistema).
- **Encarregado de Entrega** = papel mais específico: no processo a entrega é do Setor de Transporte, mas quem marca como entregue no sistema é o funcionário que entrega → **o ator é o papel de quem interage com o sistema, não o setor**.
- Três descrições com detalhe crescente: texto → Fig. 1 → **diagrama de atividade** (interação entre participantes em raias).

### Fig. 2 — esboço do DA (versão 1; definitivo em "diagrama atividade floricultura v1.pdf")
Raias: Comprador | Setor de Embalagem | Setor de Empacotamento | **Armazém** (depósitos aclimatados — raia a mais que a lista de participantes) | Setor de Transporte | Destinatário.
Fluxo: Registrar pedido (Comprador, raia da esquerda) → Embalar produto → Empacotar produto → Armazenar pedido (Armazém) → **barra de junção** com **evento de tempo "chegada da hora"** (ampulheta, = "momento oportuno") → Gerar itinerário (Transporte) → Liberar pedidos (Armazém; nome pouco legível) → Carregar veículo → losango de intercalação (início do laço) → Ir ao local → Entregar pedido → Receber pedido (Destinatário) → decisão `[último?]`: `[não]` volta a "Ir ao local"; `[sim]` fim. Destinatário também tem um fim na própria raia.
- **Diagrama do processo ≠ diagrama do sistema**: atividades das raias são do negócio ("embalar produto" é trabalho manual). O sistema aparece onde um participante o usa (registrar pedido, gerar itinerário, marcar entregue) — aí entram os casos de uso. **Quanto maior a automação, mais atividades têm caso de uso por trás.**

### Treino — gabarito
- Participante/ator: Comprador = os dois; Destinatário = só participante; Setor de Embalagem = os dois; **Encarregado de Entrega = só ator**; Setor de Transporte = os dois; **Armazém = só participante** (raia no esboço, nenhum caso de uso); Setor de Empacotamento = os dois.
- Caso de uso → atividade: Gerar itinerário → 4; Cadastrar agenda → 1; Marcar embalado → 2; Consultar esp. empacotamento → 3; Marcar entregue → 5; Registrar pedido → 1; Consultar esp. produto → 2; Marcar em entrega → 4.

### Quiz (respostas)
1. Descrever processo antes de modelar: definir com precisão o ambiente de uso; daí saem atores e casos de uso.
2. Nem todo participante é ator — depende da automação; ex.: Destinatário.
3. Três formas: texto, representação simplificada, diagrama de atividade.
4. Cinco atividades: registrar · embalar · empacotar · entregar · marcar como entregue.
5. Ator de "Marcar pedido como entregue" é o Encarregado de Entrega porque é quem usa o sistema naquele momento.
6. Barra que junta "Armazenar pedido" e "chegada da hora" = **junção**: as duas condições precisam ocorrer (evento de tempo).
7. Casos de uso da Tabela 1 vieram da descrição do ambiente (enunciado).


---

# PARTE E — Complementos dos PDFs originais (o que falta, difere ou está impreciso no GUIA-PROVA.md)

> Só conteúdo dos PDFs. Trechos entre aspas ou em bloco de citação são a redação do PDF (texto extraído com pdftotext; erros de digitação do original foram mantidos). "Guia:" indica onde e como o GUIA-PROVA.md difere.

---

## 3 construção do modelo de interação 21-09-2025 (apostila, Selma Melnikoff, emissão 21-09-2026)

### Seção 5 — Construção do Diagrama de Sequência (TEXTO INTEGRAL, referência citada na P3 2025)

> **5. Construção do Diagrama de Sequência**
>
> Para a construção do Diagrama de Sequência, deve-se estudar inicialmente o material da aula de Modelo de Interação [1], ou a parte correspondente, por exemplo, do livro da referência [3].
>
> Em seguida, transcrever a lógica da descrição detalhada do caso de uso selecionado, executando os passos seguintes:
> 1. Posicionar os objetos e as classes na linha horizontal superior do diagrama.
> 2. A sequência completa de objetos se inicia com ator, objeto de Interface do Usuário e o objeto de Controle do caso de uso, a partir do canto superior esquerdo do diagrama.
> 3. Adicionar outros objetos na mesma linha dos objetos mencionados anteriormente, à medida que a sua participação for necessária;
> 4. Definir as mensagens necessárias entre o objeto de Controle e os demais objetos, e entre outros objetos.
> 5. Utilizar os recursos de modularização quando for necessário (diagrama nomeado, opção, alternativas, repetição).
> 6. Lembrar que o envio de uma mensagem é o acionamento da operação de um objeto que recebe a mensagem.
> 7. Os atributos e as mensagens identificados devem ser incluídos, respectivamente, no conjunto de atributos e de operações das classes.
> 8. Após a construção do diagrama de sequência, descrever as operações e definir as respectivas assinaturas.
>
> No entanto, a representação do ator e do objeto de Interface do Usuário no Diagrama de Sequência é opcional. No exemplo da seção 7, optou-se por não representar esses objetos, pois a troca de mensagens entre o ator e a Interface de Usuário implica em detalhar o projeto dessa interface, o que será feito mais adiante, com técnicas adequadas. No modelo de interações, o importante é definir a troca de mensagens entre os objetos e as classes participantes do caso de uso e não detalhar a Interface do Usuário.
>
> Dessa forma, convencionou-se, na disciplina, que o Diagrama de Sequência se inicia a partir do objeto de Controle, que recebe a solicitação do ator, através da Interface de Usuário, juntamente com os dados necessários para a execução do caso de uso. Para maiores detalhes, ver a apresentação (pptx) da aula de Construção do Diagrama de Sequência. O funcionamento do caso de uso é descrito através das seguintes trocas de mensagens:
> 1. O ator aciona a Interface de Usuário e é iniciado o diálogo entre esses dois elementos para que o sistema obtenha os dados necessários para executar o caso de uso. Quando os dados necessários forem obtidos, a Interface de Usuário envia, para o objeto de Controle, a mensagem de solicitação da execução do caso de uso, juntamente com esses dados
> 2. O Diagrama de Sequência se inicia com a mensagem de solicitação da execução do caso de uso chegando ao objeto de Controle, enviado pela Interface de Usuário.
> 3. O objeto de Controle comanda a execução do caso de uso, através do envio das mensagens para os objetos e as classes participantes do caso de uso, recebe e processa as respectivas respostas, até atingir o objetivo do caso de uso.
> 4. Durante a execução, o objeto de Controle precisa interagir com o ator. Nesse caso, a mensagem para o ator é enviada para a Interface de Usuário, que apresenta os dados para o ator e, eventualmente, recebe as suas respostas. O diálogo entre a Interface do Usuário e o ator também não é apresentado no diagrama.

Diferenças em relação ao guia (Módulo 11, "Passo 3 por dentro: oito movimentos"):
- Passo 1 do guia acrescenta "(exceto objetos criados durante a interação)" — **não está no passo 1 da apostila** (vem do exemplo da Fig. 6, onde Ocupação e Conta aparecem na altura do «create»).
- Passo 3 do guia acrescenta "(esquerda→direita na ordem em que aparecem)"; a apostila diz só "na mesma linha ... à medida que a sua participação for necessária".
- Passo 4 do guia acrescenta "(o Controle comanda; as entidades respondem)"; a apostila diz "entre o objeto de Controle e os demais objetos, **e entre outros objetos**" (ou seja, objetos não-Controle também podem trocar mensagens entre si — ex.: :Quarto cria Ocupação na Fig. 6).
- Passo 5: a apostila nomeia os recursos em português — **diagrama nomeado, opção, alternativas, repetição**; os nomes de quadro ref/opt/alt/loop são do guia (na Fig. 5 aparecem escritos "OPT", "ALT"; na 7.3 a apostila fala em "quadro OPT", "quadro ALT", "quadro LOOP" e "quadro de referência").
- Os 4 itens finais ("O funcionamento do caso de uso é descrito através das seguintes trocas de mensagens") estão no guia só parafraseados e espalhados; acima está a redação exata. Ponto que vale cobrar: **o diálogo Interface ↔ ator não é apresentado no diagrama nem no início nem no meio da execução**.

### Seção 2 — Visão geral (redação exata dos trechos-chave)
> "O Modelo de Interação é constituído por: 1. Diagramas de Interação (Diagramas de Sequência ou de Comunicação) 2. Descrição das operações das classes."
> "Os Diagramas de Interação fornecem a representação gráfica da troca de mensagens entre objetos e classes que participam da realização dos casos de uso."
> "As mensagens do diagrama de interação devem ter sua assinatura. A descrição da lógica das operações deve ser feita fora do diagrama, de uma forma textual sucinta. Quando necessário, essa descrição deve ser complementada com pseudocódigos, fluxogramas, Diagramas de Estado ou Diagramas de Atividade."
> "Em geral, um Diagrama de Interação detalha o funcionamento de um caso de uso ou parte dele. Quando um caso de uso for considerado complexo, recomenda-se o uso de mais de um diagrama para seu detalhamento."

Quais casos de uso detalhar (lista numerada exata da apostila — o guia tem um "Critério 3 (aula) – lógica não complexa" que **não está na apostila**):
> 1. Os casos de uso de negócio relevantes devem ser detalhados;
> 2. Quando existirem casos de uso semelhantes, pode-se detalhar um deles e, para os demais, referenciar o caso de uso detalhado e comentar as diferenças que podem existir em relação ao caso de uso referenciado.
> 3. Com isso, os casos de uso semelhantes podem ter o seu detalhamento padronizado, melhorando o entendimento do sistema.
> 4. Um exemplo é o conjunto de casos de uso para manipulação de um item (CRUD - create, read, update, delete). a. Cadastrar um cliente é diferente de cadastrar um produto, mas nos dois casos ocorrem os seguintes passos: i. Receber os dados do item a ser cadastrado (cliente ou produto); ii. Verificar a consistência dos dados recebidos; iii. Verificar e existência do item no cadastro; iv. Armazenar o item no sistema. b. A análise de consistência dos dados é diferente para cada item e os critérios devem ser explicitados para cada item.
>
> "Desta forma, é necessário inicialmente definir os casos de uso que serão detalhados através de Diagramas de Interação."
> "Esse documento descreve a construção do Modelo de Interação, utilizando o Diagrama de Sequência, por ser mais utilizado na prática. O processo de construção desse modelo com o uso de Diagrama de Comunicação tem a mesma filosofia, porém com elementos específicos desse diagrama."

Os 4 passos (redação exata):
> 1. Definir o escopo do Diagrama de Sequência;
> 2. Identificar os objetos e as classes que participam do escopo definido;
> 3. Construir o Diagrama de Sequência, utilizando os seguintes elementos: a. Linha de vida para objetos e classes que participam do caso de uso; b. Ocorrência de execução para representar a execução das operações acionadas; c. Mensagens (com sua assinatura) para acionar os objetos e as classes, criar e destruir objetos; d. Pode-se ter mais de um diagrama de sequência para um caso de uso, dependendo da sua complexidade.
> 4. Rever os Diagramas de Sequência em relação à respectiva descrição do caso de uso.
>
> "Note-se que os passos do procedimento nem sempre seguem rigorosamente a sequência proposta. A ordem pode ser alterada ou alguns passos podem ser realizados simultaneamente. No entanto, é importante que todos os passos sejam realizados."

### Seção 3 — Definição do Escopo (texto integral)
> "Escolhe-se um caso de uso, dentre o conjunto de casos de uso definidos para serem detalhados. Deve-se analisar o porte desse caso de uso para estimar o número de diagramas de sequência do caso de uso.
> Se for necessário, divide-se o diagrama para que cada parte caiba numa folha A4. Pode-se usar o recurso de diagrama nomeado para sintetizar a lógica e descrever os diagramas parciais separadamente."

### Seção 4 — Identificação dos Objetos e das Classes (texto integral)
> 1. Recuperar as classes identificadas na descrição do caso de uso em questão, para a construção do Modelo de Classes. a. Se o passo de Revisão do Modelo de Classes, descrito no procedimento da construção de Modelo de Classes não foi executado, então, deve-se executar esse passo.
> 2. Identificar as classes de software que ajudem a executar o caso de uso em questão (classes de fronteira, classes de controle, classes de acesso a dados etc.).
> 3. Identificar os objetos que criam e destroem outros objetos.

### Seção 6 — Revisão (texto integral)
> "Os Diagramas de Sequência representam o detalhamento dos casos de uso que deram origem e, portanto, devem ser revistos em relação à descrição de casos de uso considerados.
> 1. Verificar se o diagrama de sequência elaborado representa o caso de uso correspondente. No caso da divergência, ajustar o caso de uso ou o diagrama de sequência para ficarem consistentes (as opções apresentadas a seguir são exemplos e não necessariamente esgota as alternativas). a. O diagrama de sequência deu uma solução melhor; nesse caso, deve-se alterar a descrição do caso de uso. b. O modelo de casos de uso não foi consultado para a elaboração do diagrama de sequência; nesse caso, deve-se analisar o caso de uso e o diagrama de sequência e adequá-los um ao outro. c. A lógica do diagrama de sequência não está correta; nesse caso, deve-se corrigir o diagrama.
> 2. Verificar se foram introduzidas classes novas de negócio; se sim, incluir as classes novas no modelo de classes.
> 3. Verificar se os objetos do diagrama de sequência possuem as operações para atender as mensagens recebidas; se não, incluir as operações novas identificadas nas classes correspondentes, para poder atender as mensagens recebidas.
> 4. Verificar se as classes possuem os atributos importantes necessários para executar a operação (não precisa incluir contadores, por exemplo); se não, incluir atributos identificados nas classes."

### Seção 7.3 — trechos exatos sobre a convenção e as extensões
> "O caso de uso "Reservar quarto" tem início quando o ator Recepcionista aciona o sistema através do comando de reserva de quarto. O objeto Interface de Usuário interage com o ator, obtém os dados necessários, faz a consistência inicial desses dados e aciona o objeto de Controle do caso de uso, através da mensagem reservar quarto, com os dados de reserva consistentes."
> "Como a interação entre o ator e a Interface de Usuário depende do resultado projeto da interface do usuário, que ainda não foi realizado, não tem sentido ser incluída no Diagrama de Sequência. Em geral, o projeto das telas e da navegação nas telas é feito separadamente da lógica do caso de uso"
> "Então, apesar de não ser uma regra rígida, recomenda-se a construção do Diagrama de Sequência a partir do objeto de Controle do caso de uso, que recebe a mensagem com os dados necessários para a reserva. Esses dados são os parâmetros de entrada da operação reservar quarto."
> "Para construir o Diagrama de Sequência, é necessário compreender a descrição detalhada do caso de uso, observando as extensões juntamente com o caminho principal descrito através da sequência de eventos"
> - "A extensão 1 corresponde à consistência inicial feita pela Interface do Usuário, portanto não será representada no diagrama, pois os dados enviados pela interface do Usuário são consistentes;"
> - "A extensão 2 ... O cadastro pode ter sucesso ou não. Pela descrição do caso de uso, não se considera o insucesso do cadastro. No diagrama, o insucesso é informado, ao ator, através de uma mensagem. Essa alteração deve ser incorporada à descrição do caso de uso;"
> - "A extensão 3 é executada quando não existe nenhum quarto com as condições solicitadas pelo cliente. Nesse caso, o sistema apresenta mensagem e encerra o caso de uso."
>
> "A extensão 2 é representada após a verificação da existência do cadastro do cliente através do quadro OPT. Esse quadro representa a execução do caso de uso "Cadastrar cliente" que não está detalhado neste diagrama. A verificação do sucesso do cadastro é feita através do quadro ALT apresentado a seguir (cadastrou/não cadastrou). Se houver problema no cadastro, o sistema apresenta a mensagem de erro e encerra o caso de uso. Se for permitir mais tentativas de cadastro do cliente, deve-se incluir um quadro LOOP que pode contabilizar o número de tentativas."
> "A extensão 3 é representada através da parte lista vazia do quadro ALT interno (lista não vazia/lista vazia). Na parte lista não vazia ..., é dado o prosseguimento da reserva, cujo detalhe está descrito na Figura 6. Esse diagrama poderia estar embutido na Figura 5. A opção do uso do quadro de referência permite dar uma visão geral da lógica na Figura 5 e detalhamento da reserva propriamente dita na Figura 6."
> "As mensagens emitidas pelo sistema são enviadas para a Interface do Usuário que as apresenta ao ator."
> "As mensagens dos diagramas das Figuras 5 e 6 são operações das classes que são acionadas pelas classes solicitantes."
> "Observe-se que foram incluídas as classes Controle e InterfaceUsuario que não haviam sido identificadas durante a análise dos casos de uso. Para identificar todas as operações das classes, é necessário analisar todos os casos de uso, mesmo que não sejam construídos os diagramas de sequência correspondentes."

Notas de imprecisão do guia nesta parte:
- Guia, "Entendimento das extensões", Ext. 3: "Alternativa da aula: permitir que o ator mude os dados em vez de encerrar → loop" — **não está na apostila** (na apostila o LOOP é citado só para mais tentativas de cadastro).
- Na Fig. 5 da apostila os rótulos estão sem parâmetros ("procurar CPF", "procurar quarto", "lista quartos", "apresentar quartos", "número quarto", "apresentar mensagem m1/m2"); as assinaturas completas só aparecem na lista de operações. O guia escreve `procurar quarto(tipoQuarto, periodoReserva)` no passo 5 da Fig. 5 — o desenho não traz parâmetros.
- Fig. 4 (redação dos rótulos): Recepcionista → Interface "reservar quarto"; Interface → Recepcionista "solicitar dados reserva"; Recepcionista → Interface "dados reserva"; Interface → Controle "reservar quarto (dados reserva)".
- 7.2, frase de abertura não registrada no guia: "Se a construção do Modelo de Classes seguiu o procedimento apresentado na disciplina, as classes já foram identificadas nessa etapa. Se esse procedimento não foi aplicado, deve ser utilizado um procedimento para identificação das classes, selecionado pelos projetistas."
- 7.4 exato: "Após a verificação do Diagrama de Sequência em relação à descrição do caso de uso "Reservar quarto", concluiu-se que os dois modelos estão coerentes, a menos do teste para verificar se o cadastro do cliente foi realizado sem erro no Diagrama de Sequência. Se essa opção for adotada, a descrição do caso de uso "Reservar quarto" deve ser alterada para ser coerente com o Diagrama de Sequência."

---

## 5 construcao modelo atividades 13-10-2026 (doc. Selma Melnikoff)

### Seção 2 — redação exata
> "O Modelo de Atividade pode ser construído para: 1. Detalhar as operações das classes; deve-se basear nos modelos de casos de uso, classes e de interação; 2. Descrever os processos de negócio; deve-se basear em documentos de descrição do negócio."
> Passos: "1. Definir a operação da classe ou o processo de negócio a ser detalhado. 2. Construir o Diagrama de Atividade. 3. Verificar se o Diagrama de Atividade está aderente à descrição da operação ou do processo de negócio a ser detalhado."

### Seção 3 — Escopo (exato)
> "No caso de detalhamento de operação da classe, devem-se selecionar as operações, cujas descrições não fiquem muito claras, quando forem feitas através de texto ou pseudocódigo. Em geral, são operações que possuem lógicas complexas ou lógicas que envolvem concorrência. No caso da descrição do processo de negócio, devem-se selecionar os processos de negócio que sejam mais relevantes para o objetivo do negócio."

### Seção 4.2 — passos exatos (processo de negócio)
> 1. Identificar os participantes do processo a ser descrito;
> 2. Posicionar o participante, que dispara o processo na raia mais à esquerda do diagrama;
> 3. As raias dos demais participantes devem ser acrescentadas à direita, à medida que as atividades dos participantes forem sendo definidas.
> 4. Ações, atividades e transições devem ser representadas nas respectivas raias dos participantes, para descrever a lógica do processo de negócio.

### Seção 5 — Revisão (exato)
> "O Diagrama de Atividade deve ser revisto em relação à descrição das operações das classes ou da descrição dos processos de negócio."
(Os detalhes do guia "linha a linha", "aderência primeiro, crítica depois" e a lista de notação com "verbo no infinitivo" não estão no documento.)

### Exemplo 6.2 (seguro) — detalhes do texto que o guia não traz
- "Ao receber a solicitação, em geral, a seguradora poderia verificar se o segurado está com a situação em ordem: seguro contratado e pagamento em dia (não está no diagrama). 1. Se sim, a seguradora recolhe o automóvel e entrega para a oficina. 2. Se não, recusa o pedido."
- Perda total: "avisa a seguradora que cobra a franquia do segurado (não está representado). **Franquia é um valor que sempre vai ser cobrado do segurado, quando ele aciona a seguradora.** Após o pagamento da franquia, a seguradora deposita o valor segurado na conta do segurado. Termina o processo."
- Sem perda total: "1. A oficina conserta o automóvel e espera a liberação pela seguradora (**espera na barra de bifurcação**). 2. A seguradora cobra a franquia do segurado. O segurado, ao receber a cobrança paga a franquia, dentro do tempo esperado. Esse processo termina quando as duas atividades que chegam à barra de junção forem executadas." (o texto diz "barra de bifurcação" para a espera da oficina; o guia não menciona.)
- Frase final exata: "Como pode ser observado, o diagrama de atividade pode apresentar maior ou menor detalhe do processo, dependendo do escopo a ser representado. O diagrama de atividade pode mostrar, também, os problemas que existem no processo de negócio."

### Exemplo 6.1 — detalhe exato
- "Nesse diagrama, a operação reservarSessões está pronta para ser iniciada, mas só inicia quando chega a solicitação de reserva feita pelo participante."
- "Se existirem dados inconsistentes ou não existir vaga em alguma sessão, a operação emite a mensagem de dados inconsistentes e finaliza."
- "Após a geração do boleto, é apresentado o objeto Inscrição, que teve o estado alterado para estado com reservas. Note que o objeto tem formato diferente das atividades." "Observe que esse diagrama tem 3 estados finais."
- Figura 1 é "retirado da referência [2]" (Bezerra, 3ª ed., 2015).

---

## 11 modelo de estados 30-09-2026

### Hotel — versão do slide "Reserva de Quarto de Hotel" (nomes de estado diferentes; o guia só traz a outra versão)
> 1. Um cliente pede reserva de quarto no hotel.
> 2. Se existir um quarto disponível, é criado um objeto Ocupação com estado **reserva provisória** e é disparada a cobrança da taxa de reserva. 1. Quando o cliente paga a taxa, seu estado vai para **reservado**.
> 3. Se não existir quarto disponível, o objeto Ocupação fica no estado **pendente**. 1. Se um quarto for liberado, o sistema procura um objeto Ocupação com estado pendente. Seu estado vai para reserva provisória e é disparada a cobrança da taxa. 2. Quando o cliente pagar a taxa, o estado do objeto Ocupação vai para reservado.

(No slide seguinte, "Estados do Objeto Ocupação", os nomes são "reserva provisória", "quarto reservado", "reserva pendente" — o guia usa só estes. O slide também mostra o diagrama de classes parcial do hotel junto.)

### Frase exata de definição de "Estado de objeto de software"
> "Um objeto de software também tem um estado em um instante e realiza transições para outros estados, em função do evento recebido."

### Figura "Elementos do DTE" (rótulo como aparece)
`estado 1 —— evento 1 (atributo) [condição 1] / [ação | atividade] ——> estado 2`, com estado inicial e estado final indicados. (O slide de "Transição" usa a forma `evento (lista-parâmetros) [guarda] / ação`, com legendas "nome do evento", "condição que deve estar satisfeita", "ação a ser executada na transição".)

### ContaBancaria — pergunta do slide
"E se quantia < saldo ou quantia > saldo?" (motiva o ponto de junção).

### Exercício proposto no slide "Ciclo de Vida"
> "Procure identificar os próximos estados de cada estado e o evento que causa essa transição, para descrever o ciclo de vida do objeto Portão."

---

## 12 modelo de atividades 06-10-2026

### Figura "DS → DA" (slide "1. Modelagem de Operação")
Diagrama de sequência genérico com `a: classe1`, `c: classe3`, `b: classe2` criado por `<<create>>` e destruído por `<<destroy>>`, mensagens `metodo1`, `metodo2`, `metodo3`; **cada ocorrência de execução (foco de controle) aponta para um "Diagrama de Atividades" próprio** — ilustra "detalha o foco de controle de um Diagrama de Sequência".

### Exemplo reservarSessoes — versão do slide (difere da versão do doc. 5)
> "O Sistema de Gerência de Eventos (seminário, congresso, workshop, etc.) dá suporte para a organização de um evento que pode conter sessões técnicas tais como palestras, workshop, mesa redonda."
> "A classe Inscricao desse sistema tem uma operação que reserva as vagas em sessões técnicas selecionadas pelo participante e emite um boleto da inscrição."
> "Ao receber a solicitação de reserva de vaga nas sessões técnicas, a operação analisa os conflitos de seus horários, reserva-as, calcula o valor e pede confirmação do usuário. Se o usuário confirmar, gera boleto; se o usuário cancelar, libera as sessões técnicas reservadas."
Legendas na figura: "**Objeto resultante**" (Inscrição com reservas); "Método reservarSessoes — Classe Inscricao".

### Representações informais (nomes exatos das caixas)
- Reparo de buracos: Registrar buraco → Validar prioridade do buraco → Preencher OS → Programar reparo do buraco → Reparar buraco.
- Floricultura virtual: Registrar pedido → Embalar produtos do pedido → Empacotar produtos do pedido → Entregar pedido → **Registrar entrega do pedido** (guia: "Registrar entrega").

### Outros detalhes de redação
- "Raias de Natação (swimlines): recurso para modelar interação entre elementos." / "Swimlines para delimitar as ações dos participantes".
- "São apresentados dois exemplos de diagramas de atividades com **níveis diferentes de detalhamento**: a. Seguradora de automóvel b. Compra em uma loja".
- Figura de elementos rotula: estado inicial, transição, condição, **objeto com estado**, barra de bifurcação (fork), barra de junção (join), estado final.

---

## Comentarios Processos Negocio 19-10-2026

- Frase de abertura exata: "Esse documento tem a finalidade de relacionar a modelagem do processo de negócio com os modelos desenvolvidos até agora no projeto da disciplina."
- "Observe-se que podem existir participantes além dos atores do sistema, em processos de negócio. Depende no nível de automação dos processos."
- Detalhes da descrição do ambiente ausentes no guia: "**O sistema apresenta os produtos que satisfaçam as características ao comprador, para que ele selecione o produto desejado.**" Cor das flores: "cores mistas, vermelhas, brancas etc."; Preço: "faixas de preços definidas pela floricultura"; Presentes: "composição de flores ou plantas com complementos".
- Tabela 1, cabeçalho e origem exatos: "Tabela 1 – Casos de Uso Principais das Funções e Atores" (colunas: No | Função/Caso de Uso Principal | Atores (caso de uso principal)). "Os casos de uso considerados são os casos de uso principais das funções que foram consideradas no enunciado da **2ª questão da Prova 2**. Esses casos de uso serão utilizados pelos atores, para utilizar o Sistema FlorDigi." "Observe-se que, a definição dos casos de uso foi baseada na descrição do ambiente (parte do enunciado da prova)."
- Seção 4 exata: "A descrição do processo de negócio deve ser feita para definir, mais precisamente, o ambiente em que o sistema vai ser utilizado. O texto da seção 1 e a figura 1 da seção 2 são as opções possíveis da descrição. O diagrama de atividade pode ser uma outra alternativa de descrição, que introduz maior detalhamento, para apresentar a interação entre os participantes do processo de negócio."
- (A Fig. 2 é imagem; o texto só diz "Esboço do Diagrama de Atividade — Versão 1" e remete a "diagrama atividade floricultura v1.pdf". O detalhamento de raias/fluxo no guia não é verificável pelo texto extraído.)

---

## 13 integracao Modelos 21-10-2026

Sem lacunas relevantes: o guia (P3·01) cobre todo o texto do PDF. Únicos detalhes de redação:
- O slide "Recursos para Modelagem" lista 6 modelos (casos de uso, classes, interação, estados, atividades, deployment) com a chave "Modelos básicos".
- O slide "Uso de Modelos Básicos de UML": funções → Modelo de Casos de Uso; classes → Modelo de Classes; ambos → "Modelo Dinâmico" (interação entre objetos).
- Rótulos dos DS como aparecem: "fim de 10 seg", "rep", "pedir dado", "armazenar dado"; "fim_60seg", "enviar dados 60 seg", "montar mensagem", "transmitir mensagem", "fim TX da mensagem", "fim TX".

---

## 14 projeto de software 03-11-2026

Sem lacunas de conteúdo. Redações exatas úteis:
- "Produtos Gerados na Análise: Como os modelos gerados durante a fase de análise são usados na fase de projeto? Principais modelos da fase de análise em UML — Casos de uso, Classes, Estados, Interação."
- Projeto de Arquitetura (exato): "Os casos de uso permitem identificar os sub-sistemas do sistema. As classes permitem preencher os sub-sistemas. As classes permitem definir os componentes da arquitetura, através da afinidade entre elas."
- Projeto de Componentes (exato): "Os componentes podem ser definidos a partir do Diagrama de Classes. A análise do Modelo de Classes permite decompor uma classe de análise em classes de projeto, ou para agrupar as classes em componentes. Os Diagramas de Sequência e de Transição de Estados podem ser usados para identificar métodos das classes."
- Projeto de Interface (exato): "Os casos de uso apresentam a visão inicial da Interface Humano-Computador (IHC). Os Diagramas de Sequência pode ser base do projeto da IHC ou servem para rever a IHC. A navegação de telas pode ser representada através de Diagramas de Transição de Estados. As interfaces com sistemas externos são identificadas através das classes de interface."
- Projeto de Dados (exato): "Os casos de uso permitem entender o uso de dados pelo sistema. As classes persistentes definem os dados a serem armazenados no Banco de Dados. O projeto de banco de dados consiste em organizar os dados a serem armazenados, para que o seu acesso e sua atualização sejam eficientes."
- Abstração (slide hotel, exato): "Funções do sistema: fornecem a visão macroscópica do funcionamento do sistema. Casos de uso: fornecem o detalhamento das funções, do ponto de vista dos atores. Classes: são elementos básicos do sistema que permitem a execução dos casos de uso. Diagramas estudados: cada um deles fornece uma visão específica do sistema." (os exemplos "reservar quartos", "registrar as despesas da estadia" e a ilustração da classe Conta no guia não estão no PDF.)
- Modularidade, item 4 exato: "Manutenção: 1. Significa fazer mudanças, teste e depuração. 2. A organização por componentes ajuda essas atividades."

---

## 15 projeto de arquitetura 09-11-2026

Sem lacunas de conteúdo. Redações exatas:
- Objetivos: "Estilo: é a forma como um sistema é estruturado. Padrão: é a descrição de um estilo através de regras pré-estabelecidas."
- "Estilo de arquitetura de software é um conceito derivado da construção civil. Um estilo permite reconhecer a estrutura do software. Padrão de arquitetura é um estilo de arquitetura descrito de uma forma padronizada."
- Definição exata: "A arquitetura de um sistema "intensive-software" é a estrutura ou as estruturas do sistema, composta pelos elementos de software, as propriedades externas e visíveis destes elementos e a relação entre a estrutura(s) e as propriedades externas."
- Princípios, como aparecem (2 slides). "Alguns Princípios": A arquitetura deve mapear os requisitos · A arquitetura é a base da construção · Dados são importantes para o projeto das funções · Módulos devem funcionar independentemente · Módulos devem ser fracamente acoplados e também com o ambiente externo · Interfaces devem ser cuidadosamente projetadas · Interfaces com o usuário são a chave do negócio. "Princípios": A arquitetura fornece uma visão de alto nível do sistema (estrutura e funcionamento) · A arquitetura evidencia as decisões de projeto que podem causar impactos no desenvolvimento e no sistema · A representação da arquitetura de software melhora a comunicação entre os participantes do desenvolvimento.
- MVC, problema (exato): "A IHC deve **agir** imediatamente com as operações realizadas com os dados." / Solução: "MVC divide uma aplicação interativa em três elementos: o view, o model e o controller."

---

## 16 projeto IHC 16-11-2026

### Itens ausentes ou com redação diferente no guia
- Slide do Yourdon: "Atualmente é interface humano-computador" — citação: "... a interface homem-máquina é uma parte do sistema que causa maiores reações emocionais do usuário" (Yourdon).
- Definição exata de inferência (o guia resume): "(Inferência é uma dedução feita com base em informações ou um raciocínio que usa dados disponíveis para se chegar a uma conclusão.)"
- Tópicos relevantes (exato): "1. Usabilidade — Requisito não funcional relacionado com facilidade de uso e aprendizagem de uso do sistema. 2. Balanceamento de tarefas — Distribuição de tarefas entre usuário e sistema."
- Slide "Processo de Elaboração de uma Arquitetura" nesta aula (e na 17): Casos de Usos → Diagrama de Classes → Diagrama de Sequência → **Padrão MVC** → **Padrão Camadas**, agrupados como "**modelos de análise**" (os três primeiros) e "**padrões de arquitetura**" (os dois últimos). (Na aula 15 os dois últimos aparecem como "Tabela MVC" e "Modelo em Camadas".)
- Análise e modelagem: a anotação do slide é "Não lembra casos de uso?" ao lado de "Eventos iniciadores de tarefa, metas da tarefa, procedimento a realizar, finalização da tarefa".
- Regra 1: a anotação "**Quando for possível.**" fica entre os itens d e e no slide (o guia a liga ao item e; a posição no PDF é ambígua).
- Regra 2d: a anotação "Vocabulário do negócio" fica ao lado de d/e.
- Recuperação de erro (exato): "Antes da codificação, devem ser definidos: Erros a serem detetados; Condições de erro que podem ser recuperadas; Condições que não podem ser recuperadas."
- Tempo de resposta (exato): "Intervalos de tempo muito curtos (menores que 0,5 seg), para resposta do usuário, podem causar: Erros frequentes. Falta de tempo para pensar adequadamente."
- Atributos visuais: "Cuidado com cores, fundos e formatos!" — exemplos: FUNDO REVERSO, COR, PADRÃO DE LINHAS, TEXTURA, HACHURAS, FORMAS (o guia omite "COR").
- Resumo (perguntas do slide): "O que é importante para projetar a IHC? Quais são as atividades para desenvolvimento da IHC? Como se pode obter uma boa IHC?"

---

## 17 Projeto Dados 22-11-2026

Sem lacunas de conteúdo. Redações exatas:
- Atividades típicas: a chave "Definição inicial dos dados" abrange 1. Levantamento e 2. Análise; "Projeto de dados" fica no 3. Projeto.
- "Objetos transientes — Existe somente durante uma seção de uso do sistema. Objetos de controle e de fronteira são transientes. Objetos persistentes — Têm existência que perdura ao longo das sessões de uso do sistema. Objetos de entidade são persistentes."
- "As atividades de desenvolvimento de banco de dados estão integradas nas atividades de desenvolvimento de sistema."
- Fases como no slide: Banco de Dados: Análise/Modelagem Dados · Projeto BD · Implement. BD · Teste Acesso Dados; Sistema de Software: Análise de Requisitos · Projeto · Implement. · Teste.
- Resumo (perguntas): "Quais são as atividades do projeto de dados? O que é classe persistente? Qual é o principal objetivo do projeto de dados?" (O slide **não define** "classe persistente" explicitamente; só define objetos transientes/persistentes.)

---

## 18 teste software 23-11-2026

### Diferenças/lacunas
- Teste exaustivo, redação do slide: "Existem aproximadamente 10^14 **passos** possíveis que devem ser executados nesse programa" (no texto extraído aparece "1.014", superscrito perdido); "2 loops aninhados que executa de 1 a 20 vezes cada um, **dependendo das condições especificadas na entrada**"; "Depois de algumas declarações básicas de dados"; o processador "consegue **desenvolver**, executar e avaliar o resultado de um caso de teste em 1 mseg". O slide **não** traz as linhas de 1 s e 1 µs da tabela do guia (são do simulador).
- Regressão — contexto omitido no guia: "**Durante os testes de integração e de validação, podem ocorrer inclusão, eliminação e alteração, da parte do software em teste, causando problemas na parte que já estava funcionando.**" Depois: "Testes de regressão realizam a reexecução de um subconjunto de testes já realizados, após alterações de software, para assegurar que não ocorreram efeitos colaterais." Slide "Importância dos documentos": "A avaliação deve ser feita baseando-se nos documentos de projeto e de teste. O uso de ferramentas para automação de testes auxiliam nos testes de regressão. Os dados de entrada e de saída e o procedimento são armazenados no ambiente de teste. Testes são realizados e os resultados são avaliados automaticamente."
- Exemplos de testes de sistema — **lista do slide**: "Teste de recuperação de falhas · Teste de segurança de acesso · Teste de carga · Teste de desempenho". Depois há slides próprios para "Testes de Estresse" e "Teste de Carga" (este define "Desempenho: relacionado ao uso de recursos do sistema"). O guia lista "recuperação, segurança, estresse, carga/desempenho".
- Segurança de acesso: título "(Security)"; "Por que? Porque podem existir pessoas com más intenções: funcionários descontentes ou hackers..."
- Estresse (exato): "Executar com a demanda não típica de recursos. Submeter o software a taxas de funcionamento maior que as projetadas (se necessário): aumentar a taxa de interrupções; aumentar a taxa de entrada de dados; exceder o limite da memória; derrubar o sistema operacional; aumentar o acesso a disco."
- Carga (exato): "Testar a carga do software durante a sua execução, no contexto do sistema integrado. Teste de carga e de estresse são difíceis de realizar manualmente, precisa-se de uma ferramenta que simule cenários com múltiplos usuários."
- Princípio 6 — anotações laterais do slide: "**O que e quando testar?**", "**Viabilidade de testar requisitos**", "**Como testar?**" (correspondência sugerida pela posição: testabilidade ↔ viabilidade de testar requisitos; planejamento ↔ o que e quando testar; casos de teste ↔ como testar). Redação exata: "a. Avaliação da testabilidade: pode ser feita desde a fase de análise. b. Planejamento de teste: 1. Pode ser iniciado quando o modelo de requisitos estiver completo e completado quando o modelo de projeto estiver definido. c. Casos de teste: 1. Contém dados de entradas e saída e procedimentos para teste. 2. Podem ser completados quando o modelo de projeto estiver consolidado."
- Princípio 12b exato (o guia omite a justificativa): "Modelos bem feitos e revisados: **estruturam o software e deixa a sua lógica clara**."
- Princípio 3: anotação "Análise de documentos e códigos" (= revisões técnicas). Princípio 5: anotação "Será comentado posteriormente". Princípio 8b: anotação "Custo maior".
- Avaliação da qualidade (exato): "Permite a construção de software de forma a manter o nível de qualidade especificado inicialmente." Qualidade: "**De forma intuitiva**, software que apresentou poucos erros durante os testes, realizados através de bom plano de testes, tem probabilidade de ter qualidade melhor."
- Figura da estratégia (rótulos exatos): Código → Unidade → "Teste de algoritmos e estrutura de dados"; Projeto → Integração → "Teste de interface entre unidades"; Requisitos → Validação → "Teste de requisitos de software"; Sistema → Teste de Sistema → "Teste de requisitos de sistema".
- Teste de integração (exato): "É realizado através do teste dos casos de uso. O teste de um caso de uso avalia a integração das operações das classes acionadas apenas por esse caso de uso. Portanto, é necessário testar todos os casos de uso do sistema." / "Devem-se testar dois tipos de integração — Integração por componentes — Integração por casos de uso. A definição dos testes devem considerar resultados de projeto: diagramas de componentes e diagramas de sequência que consideram classes e componentes."
- Resumo (perguntas): "Qual é o objetivo principal de teste? Por que é importante organizar os testes? É possível prever a duração de testes? O que é estratégia de teste? Os tipos de testes foram bem compreendidos?"


---

# PARTE F — Exercício 6 (arquitetura SGRB): enunciado-modelo e relatórios do grupo

## Modelo do enunciado do Exercício 6

Fonte: "6 descrição de arquitetura 10-11-2026 -modelo.docx" (o mesmo texto do enunciado aparece no início dos 3 relatórios, .docx e .pdf).

Cabeçalho: "PCS3213 – Engenharia de Software / Sistema de Gerência de Reparo de Buracos - 2026 / Exercício 6 – Enunciado / Elaboração do Modelo de Arquitetura".

### Enunciado (redação exata)
"Aplicar o procedimento para a construção de um modelo de arquitetura para os casos de uso do Sistema de Gerência de Reparo de Buracos.

Para a construção de um modelo de arquitetura serão utilizados dois "Patterns" ou modelos arquitetônicos: o modelo MVC e o modelo em camadas, e serão realizadas as seguintes atividades:
1. Identificação dos elementos do modelo MVC: utilizando os conceitos básicos deste modelo;
2. Identificação dos módulos da arquitetura em camadas: utilizando os conceitos básicos do modelo em camadas e os elementos do modelo MVC;
3. Elaboração de um modelo de arquitetura: na fase final do exercício, os grupos devem elaborar um modelo web cliente – servidor, considerando um modelo padrão.

Para o desenvolvimento do exercício, é necessário elaborar os diagramas de sequência dos casos de uso "Cadastrar cidadão", "Registrar buraco", e "Preencher ordem de serviço".
Esses diagramas de sequência serão utilizados na definição da arquitetura em camadas.
As descrições detalhadas desses casos de uso estão apresentadas no Apêndice A;"

### Procedimento (redação exata, com a numeração dos itens)

**1. Definição dos elementos do modelo MVC** — "Os elementos do modelo MVC são os seguintes:"
- **1a.** "View: são os elementos ou classes correspondentes às interfaces humano computador ou as telas do sistema. Cada tela pode estar associada a um ou muitas classes (funções) do Model;"
- **1b.** "Controller: estas classes realizam a sincronização entre as classes da View e as classes do Model. Desta forma, qualquer ação realizada pelo usuário do sistema nas telas do View é associada com uma classe (função), do Model."
- **1c.** "Model: são as classes processadoras ou classes de negócios que executam as funções apresentadas nas telas do View. No Model estão os acessos ao banco de dados;"

**2. Identificação dos elementos do MVC** — "Utilize os casos de uso do Apêndice A e os diagramas de sequência elaborados pela equipe. Para cada caso de uso, identifique os elementos do MVC:"
- **2a.** "Para a identificação das classes ou telas do View, utilize a sequência de eventos de cada caso de uso do apêndice A. Considere a existência de uma tela quando há uma ação do usuário e uma resposta do sistema. Crie um nome adequado para a tela e, para isso, relacione o nome com o a ação e a resposta do sistema. Preencha a coluna 1 da tabela 1."
- **2b.** "Relação entre o diagrama de sequência e o MVC. A relação entre o diagrama de sequência e o modelo MVC está na divisão do diagrama de sequência em domínios e os elementos de cada domínio correspondem aos elementos do MVC. Na figura a seguir, pode-se observar duas linhas tracejadas, dividindo o diagrama de sequência em três áreas. A área da esquerda, denominada de domínio do View, corresponde aos usuários externos do sistema, onde estão as telas do View; a área central corresponde ao domínio do Controller, onde estão as classes de controle; a área da direita corresponde ao domínio do Model, onde estão as classes de negócio."
  - Figura do item 2b (imagem): duas linhas verticais vermelhas tracejadas; à esquerda "Domínio do View" com o ator "Usuário"; ao centro "Domínio do Controller" com a linha de vida ":Controle"; à direita "Domínio do Model" com "Laboratório" e "Medicamento". Mensagens visíveis (cortadas): Usuário → :Controle "[cad]astrar [medica]mento"; :Controle → Laboratório "buscar laboratório".
- **2c.** "Utilizando a explicação do item b, identifique as classes dos domínios do Model e do Controller e preencha a coluna 2 e 3 da tabela 1. Mantenha o nome do controller como "Controller" ou nomeie, simplesmente, com o nome de "Controlador"."

**3. Definição das camadas do modelo de arquitetura em camadas**
- **3a.** "Camada de apresentação: constituída dos módulos que representam as telas do sistema;"
- **3b.** "Camada de lógica de negócios: constituída dos módulos que processam as funções do sistema, denominados de módulos de negócio. Nessa camada podem-se alocar classes complementares que operam internamente no sistema (opcional);"
- **3c.** "Camada de persistência: constituídas dos módulos que representam os bancos de dados utilizados pelos módulos da camada de lógica de negócio."

**4. Identificação dos módulos da arquitetura em camadas**
- **4a.** "As classes da coluna View da tabela 1 são consideradas módulos da camada de apresentação. As classes View tem a mesma responsabilidade dos módulos da camada de apresentação. São as telas;"
- **4b.** "As classes da coluna Controller e da coluna Model são consideradas módulos da camada de lógica de negócio. Cabe ressaltar que as classes Controller realizam funções internas do sistema e as Classes model realizam funções que podem ser observadas externamente pelos usuários;"
- **4c.** "As classes da camada de persistência são criadas a partir dos módulos de negócios da camada de lógica de negócios; para cada módulo de negócio crie uma classe de dados ou de persistência."
- **4d.** "Com as informações do item a, b, c preencha a tabela 2."

**5. Modelo da arquitetura do Sistema de Gerência de Reparo de Buracos** — "Utilize a Figura 1 como base para criar um modelo de arquitetura para o Sistema de Gerência de Reparo de Buracos. Aloque os módulos da tabela 2 na figura 1."

### Modelo do relatório (formato pedido)
"Sistema de Gerência de Reparo de Buracos — Relatório do Modelo de Arquitetura (3 relatórios por grupo)" [destacado em amarelo]. "Cada subgrupo terá X membros do grupo." Tabela "Participantes do Grupo": colunas **Nº USP | Nome** (3 linhas vazias).

Seções do relatório:
1. **"1. Identificação dos elementos do modelo MVC"** — **"Tabela 1 – Elementos ou Classes do MVC"**, 3 colunas: **View (IHC) | Controller | Model**. Primeira célula da coluna View já vem com "Tela de " (para completar); 7 linhas no total.
2. **"2. Identificação dos módulos dos elementos da arquitetura em camadas"** — **"Tabela 2. Elementos da arquitetura em camadas"**, 3 colunas: **Apresentação | Lógica de Negócios | Persistência**; 3 linhas vazias.
3. **"3. Modelo de Arquitetura em Camadas"** — **"Figura 1. Elementos da arquitetura em camadas"**. Imagem-modelo: dois blocos lado a lado, **"Cliente (Front)"** à esquerda e **"Servidor (Backend)"** à direita, cada um dividido em três faixas horizontais (cinza claro → escuro) rotuladas ao centro, entre os blocos: **Apresentação**, **Lógica de Negócios**, **Persistência**. Embaixo, uma seta horizontal de duas pontas (canal de comunicação) ligada a cada bloco por uma seta vertical dupla.
4. **"4. Modelo de Arquitetura Tecnológica em Camadas"** — itens (redação exata):
   - **a.** "Utilize o link: https://roadmap.sh/dashboard para identificar tecnologias referentes à arquitetura do item 3;"
   - **b.** "Selecione as tecnologias adequadas para implementar os elementos de cada camada da arquitetura da figura 1;"
   - **c.** "Aloque os nomes das tecnologias utilizando o modelo da figura 1"
   (O modelo não traz rótulo de figura para este item.)

### Apêndice A (resumo fiel)
- **Cadastrar cidadão** — Ator: Cidadão. Evento iniciador: solicitação de cadastro do cidadão. Pré: tela inicial com solicitação de cadastro. Sequência: 1 Cidadão solicita seu cadastro. 2 Sistema solicita os dados do cidadão. 3 Cidadão fornece os seus dados (nome, CPF, RG, endereço, número do celular). 4 Sistema verifica se cidadão está cadastrado. 5 Sistema verifica a consistência dos demais dados. 6 Sistema armazena os dados do novo cidadão e apresenta a mensagem de confirmação. Pós: cidadão cadastrado e mensagem apresentada. Extensões: 1 (passo 4) cidadão está cadastrado → mensagem de cidadão já cadastrado e termina; 2 (passo 5) erros no preenchimento → apresenta os erros e volta para o passo 3. Inclusões: Buscar cidadão (passo 4).
- **Registrar buraco** — Ator: Cidadão. Pré: Cidadão autenticado. Sequência: 1 solicita registro de buraco. 2 Sistema solicita os dados do buraco. 3 Cidadão fornece os dados (endereço do buraco, dimensão aproximada, localização na via (meio ou meio-fio), nível de obstrução de trânsito na via (alto, médio, baixo) e uma foto do buraco (opcional)). 4 Sistema verifica se o buraco não está cadastrado. 5 Sistema armazena os dados do buraco e apresenta confirmação do registro. Pós: buraco registrado, confirmação apresentada. Extensão: 1 (passo 4) buraco já cadastrado → sistema contabiliza a reclamação, apresenta mensagem e encerra. Inclusões: Buscar buraco (passo 4).
- **Preencher Ordem de Serviço** — Ator: Funcionário de Manutenção. Descrição: "Atribui os recursos necessários na ordem de serviço do buraco considerado." Pré: Funcionário de Manutenção autenticado. Sequência: 1 solicita preenchimento da OS. 2 Sistema apresenta o conjunto de OS que precisam ser preenchidas. 3 Funcionário seleciona uma OS. 4 Sistema acessa os dados do buraco. 5 Funcionário analisa os dados do buraco e preenche a OS com os recursos necessários (material, equipamentos, equipe, veículo). 6 Sistema verifica se existem os recursos necessários. 7 Sistema armazena a OS com recursos alocados e apresenta para o Funcionário. Pós: OS preenchida com os recursos e apresentada. Extensões: 1 (passo 2) não existem OS a ser preenchidas → mensagem e encerra; 2 (passo 6) não existem todos os recursos → a. mensagem de recursos não suficientes; b. Funcionário altera o preenchimento da OS; c. sistema desvia para o passo 6. Inclusões: 1 Listar Ordens de Serviço sem preenchimento (passo 2); 2 Buscar Buraco (passo 4).

---

## Relatórios do grupo

Estrutura comum aos 3 relatórios (.docx e .pdf têm o mesmo conteúdo): repetem o enunciado e o Apêndice A; após "Relatório do Modelo de Arquitetura" acrescentam a linha "Caso de uso: <nome>"; mantêm literalmente "Cada subgrupo terá X membros do grupo."; tabela de participantes preenchida (Cadastrar cidadão: 2 membros; Registrar buraco e Preencher OS: os mesmos 3 membros). Cada relatório tem, na seção 1, um parágrafo introdutório, o diagrama de sequência ("Diagrama de Sequência – <caso de uso>") e uma linha "Parâmetros:"; na seção 4 acrescentam uma figura rotulada **"Figura 2. Tecnologias da arquitetura em camadas"**.

Texto introdutório (igual nos 3, trocando nome/ator): "Diagrama de sequência do caso de uso <X> (ator: <ator>), dividido nos domínios do View, do Controller e do Model. As classes do domínio do Controller e do domínio do Model correspondem às colunas 2 e 3 da Tabela 1."

Convenção gráfica dos diagramas: cabeçalhos vermelhos "Domínio do View | Domínio do Controller | Domínio do Model" separados por duas linhas verticais vermelhas tracejadas; ator (boneco) no domínio do View; ":Controlador" no domínio do Controller (barra de ativação contínua do início ao fim); objetos do Model com nome sublinhado; mensagens síncronas com seta cheia, retornos tracejados com seta aberta; numeração sequencial contínua (inclusive dentro dos fragmentos).

### 1. Cadastrar cidadão

**Diagrama de sequência** — linhas de vida: **Cidadão** (ator, domínio do View) | **:Controlador** (Controller) | **:Cidadão** (Model).
1. Cidadão → :Controlador: `solicitarCadastro()`
2. :Controlador ⇢ Cidadão: `formulário de cadastro`
3. Cidadão → :Controlador: `cadastrarCidadão(dadosCidadão)`
4. :Controlador → :Cidadão: `buscarCidadão(CPF)`
5. :Cidadão ⇢ :Controlador: `resultado da busca`
- **alt** [cidadão já cadastrado]
  6. :Controlador ⇢ Cidadão: `mensagem "cidadão já cadastrado"`
- ---- [cidadão não cadastrado]
  7. :Controlador → :Cidadão: `verificarConsistência(dados)`
  8. :Cidadão ⇢ :Controlador: `resultado da verificação`
  - **alt** (aninhado) [dados inconsistentes] volta ao passo 3
    9. :Controlador ⇢ Cidadão: `erros de preenchimento`
  - ---- [dados consistentes]
    10. :Controlador → :Cidadão: `criar(dados)`
    11. :Controlador ⇢ Cidadão: `mensagem de confirmação`

Linha abaixo do diagrama: "Parâmetros: cadastrarCidadão(dadosCidadão): dadosCidadão = nome, CPF, RG, endereço e número do celular (passo 3)."

**Tabela 1 – Elementos ou Classes do MVC**

| View (IHC) | Controller | Model |
|---|---|---|
| Tela de Cadastro do Cidadão | Controlador | — |
| Tela de Confirmação do Cadastro | Controlador | Cidadão (buscarCidadão, verificarConsistência, criar) |

**Tabela 2. Elementos da arquitetura em camadas**

| Apresentação | Lógica de Negócios | Persistência |
|---|---|---|
| Tela de Cadastro do Cidadão | Controlador do Cadastro de Cidadão | DB Cidadão |
| Tela de Confirmação do Cadastro | Módulo Cidadão | |

**Figura 1 (módulos)**

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | Tela de Cadastro do Cidadão; Tela de Confirmação do Cadastro | (vazia) |
| Lógica de Negócios | Controlador do Cadastro de Cidadão | Módulo Cidadão |
| Persistência | (vazia) | DB Cidadão |

Seta de comunicação embaixo sem rótulo.

**Figura 2 (tecnologias)** — mesma figura nos 3 relatórios:

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | HTML5 + CSS3; React; React Native | API REST; Zod |
| Lógica de Negócios | Next.js; TypeScript | Node.js; Next.js; TypeScript |
| Persistência | localStorage | MongoDB; Prisma; Amazon S3 |

Rótulo sob a seta de comunicação: "HTTPS · REST/JSON · autenticação por token (JWT)".

### 2. Registrar buraco

**Diagrama de sequência** — linhas de vida: **Cidadão** (ator) | **:Controlador** | **:Buraco** (Model).
1. Cidadão → :Controlador: `solicitarRegistroBuraco()`
2. :Controlador ⇢ Cidadão: `formulário do buraco`
3. Cidadão → :Controlador: `registrarBuraco(dadosBuraco)`
4. :Controlador → :Buraco: `buscarBuraco(endereço)`
5. :Buraco ⇢ :Controlador: `resultado da busca`
- **alt** [buraco já cadastrado]
  6. :Controlador → :Buraco: `contabilizarReclamação()`
  7. :Controlador ⇢ Cidadão: `mensagem "reclamação registrada"`
- ---- [buraco não cadastrado]
  8. :Controlador → :Buraco: `criar(dados, cidadão)`
  9. :Controlador ⇢ Cidadão: `confirmação do registro`

Linha: "Parâmetros: registrarBuraco(dadosBuraco): dadosBuraco = endereço do buraco, dimensão aproximada, localização na via (meio ou meio-fio), nível de obstrução (alto, médio, baixo) e foto opcional (passo 3)."

**Tabela 1**

| View (IHC) | Controller | Model |
|---|---|---|
| Tela de Registro de Buraco | Controlador | — |
| Tela de Confirmação do Registro | Controlador | Buraco (buscarBuraco, criar, contabilizarReclamação) |

**Tabela 2**

| Apresentação | Lógica de Negócios | Persistência |
|---|---|---|
| Tela de Registro de Buraco | Controlador do Registro de Buraco | DB Buraco |
| Tela de Confirmação do Registro | Módulo Buraco | |

**Figura 1 (módulos)**

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | Tela de Registro de Buraco; Tela de Confirmação do Registro | (vazia) |
| Lógica de Negócios | Controlador do Registro de Buraco | Módulo Buraco |
| Persistência | (vazia) | DB Buraco |

**Figura 2 (tecnologias)** — idêntica à de Cadastrar cidadão (HTML5 + CSS3, React, React Native | API REST, Zod; Next.js, TypeScript | Node.js, Next.js, TypeScript; localStorage | MongoDB, Prisma, Amazon S3; "HTTPS · REST/JSON · autenticação por token (JWT)").

### 3. Preencher ordem de serviço

**Diagrama de sequência** — linhas de vida: **Funcionário de Manutenção** (ator) | **:Controlador** | **:OrdemServiço**, **:Buraco**, **:Recurso** (Model, nessa ordem da esquerda para a direita).
1. Funcionário → :Controlador: `solicitarPreenchimentoOS()`
2. :Controlador → :OrdemServiço: `listarOSPendentes()`
3. :OrdemServiço ⇢ :Controlador: `OSs pendentes`
- **alt** [não há OS a preencher]
  4. :Controlador ⇢ Funcionário: `mensagem "não há OS a preencher"`
- ---- [há OS a preencher]
  5. :Controlador ⇢ Funcionário: `lista de OSs`
  6. Funcionário → :Controlador: `selecionarOS(idOS)`
  7. :Controlador → :Buraco: `buscarBuraco(idBuraco)`
  8. :Buraco ⇢ :Controlador: `dados do buraco`
  9. :Controlador ⇢ Funcionário: `OS com os dados do buraco`
  10. Funcionário → :Controlador: `preencherOS(recursos)`
  - **loop** [até os recursos serem suficientes]
    11. :Controlador → :Recurso: `verificarRecursos(recursos)`
    12. :Recurso ⇢ :Controlador: `resultado da verificação`
    - **alt** [recursos insuficientes] (um só operando, sem "else")
      13. :Controlador ⇢ Funcionário: `mensagem "recursos insuficientes"`
      14. Funcionário → :Controlador: `alterarOS(recursos)`
  15. :Controlador → :OrdemServiço: `alocarRecursos(recursos)` (após o loop, dentro do operando [há OS a preencher])
  16. :Controlador ⇢ Funcionário: `OS preenchida`

Linha: "Parâmetros: preencherOS(recursos): recursos = material, equipamentos, equipe e veículo (passo 5)."

**Tabela 1**

| View (IHC) | Controller | Model |
|---|---|---|
| Tela de Ordens de Serviço Pendentes | Controlador | OrdemServiço (listarOSPendentes) |
| Tela de Preenchimento da OS | Controlador | Buraco (buscarBuraco) |
| Tela de Confirmação da OS | Controlador | Recurso (verificarRecursos); OrdemServiço (alocarRecursos) |

**Tabela 2** (linhas lidas horizontalmente como estão no relatório)

| Apresentação | Lógica de Negócios | Persistência |
|---|---|---|
| Tela de Ordens de Serviço Pendentes | Controlador da Ordem de Serviço | DB Ordem de Serviço |
| Tela de Preenchimento da OS | Módulo Ordem de Serviço | DB Buraco |
| Tela de Confirmação da OS | Módulo Buraco | DB Recurso |
| | Módulo Recurso | |

**Figura 1 (módulos)**

| Camada | Cliente (Front) | Servidor (Backend) |
|---|---|---|
| Apresentação | Tela de Ordens de Serviço Pendentes; Tela de Preenchimento da OS; Tela de Confirmação da OS | (vazia) |
| Lógica de Negócios | Controlador da Ordem de Serviço | Módulo Ordem de Serviço; Módulo Buraco; Módulo Recurso |
| Persistência | (vazia) | DB Ordem de Serviço; DB Buraco; DB Recurso |

**Figura 2 (tecnologias)** — idêntica às outras duas.

---

## Diferenças em relação à solução do guia

Comparação com "Módulo P3·04 — Exercício 6" do GUIA-PROVA.md. Em geral o guia reproduz a solução do grupo (mesmas telas, mesmos nomes de módulos/DBs, mesma alocação e mesmas tecnologias). Divergências encontradas:

### Forma de entrega
1. **Um relatório por caso de uso × visão consolidada.** O grupo fez 3 relatórios separados, cada um com Tabela 2 e Figura 1 só do seu caso de uso. O guia apresenta a Tabela 2 e a Figura 1 consolidadas dos 3 casos (7 telas + 3 controladores no cliente; 4 módulos + 4 DBs no servidor). Também traz a quebra por caso de uso, que coincide com o grupo.
2. **Rótulo da figura de tecnologias.** O grupo chamou de "Figura 2. Tecnologias da arquitetura em camadas". O guia chama de "Figura 1 com tecnologias". O enunciado (item 4c) diz só "utilizando o modelo da figura 1", sem numerar a nova figura.
3. **Tabela 1 com coluna "Caso de uso".** A Tabela 1 do guia tem uma 1ª coluna "Caso de uso"; o próprio guia avisa que no relatório ela não vai. O grupo usou só as 3 colunas do modelo (View (IHC) | Controller | Model).

### Diagramas de sequência
4. **Extensões.** O guia lista os fluxos principais e diz que as extensões ficam "fora do desenho" (recomendando desenhá-las como **alt** no relatório). O grupo desenhou todas as extensões: alt aninhados em Cadastrar cidadão, alt em Registrar buraco e alt + **loop** + alt em Preencher OS. Por isso a numeração das mensagens difere (grupo: 11, 9 e 16 mensagens; guia: 9, 7 e 13).
5. **Rótulos de retorno.** Grupo: "resultado da busca" / "resultado da verificação" (genéricos). Guia: "não encontrado" / "dados consistentes" (Cadastrar), "não cadastrado" (Registrar), "recursos disponíveis" (Preencher OS).
6. **Parâmetros.** Grupo: `cadastrarCidadão(dadosCidadão)`, `buscarCidadão(CPF)`, `registrarBuraco(dadosBuraco)`. Guia: `cadastrarCidadão(dados)`, `buscarCidadão(cpf)`, `registrarBuraco(dados)`. O grupo também acrescentou a linha "Parâmetros:" explicando o conteúdo do parâmetro.
7. **Nome da função de listagem de OS.** Grupo: `listarOSPendentes()` (diagrama e Tabela 1). Guia: `listarOSsemPreenchimento()` (diagrama e Tabela 1). O Apêndice A chama a inclusão de "Listar Ordens de Serviço sem preenchimento" e não decide o nome da mensagem; o guia diz que "nomes de mensagem são sugestão".
8. **Mensagem `alterarOS(recursos)`.** Existe só no diagrama do grupo (mensagem 14, extensão 2b: "Funcionário de Manutenção altera o preenchimento da ordem de serviço"). O guia só descreve a extensão em texto.
9. **Mensagens de extensão nomeadas.** Grupo: `mensagem "cidadão já cadastrado"`, `erros de preenchimento`, `mensagem "reclamação registrada"`, `mensagem "não há OS a preencher"`, `mensagem "recursos insuficientes"`. O guia não dá nomes de mensagem para as extensões (exceto `contabilizarReclamação()`, igual nos dois).
10. **Rótulos da resposta final.** Grupo, Preencher OS msg 9: "OS com os dados do buraco"; guia: "OS + dados do buraco". Iguais em: "formulário de cadastro", "formulário do buraco", "mensagem de confirmação", "confirmação do registro", "lista de OSs", "OS preenchida", "dados do buraco".

### Tabelas 1 e 2
11. **Funções na coluna Model.** Grupo: sem parâmetros, ex.: "Cidadão (buscarCidadão, verificarConsistência, criar)". Guia: com parâmetros, ex.: "Cidadão · buscarCidadão(cpf), verificarConsistência(dados), criar(dados)". Conteúdo igual, exceto pelo nome listarOSPendentes × listarOSsemPreenchimento (item 7).
12. **Tabela 2 de Preencher OS.** O grupo lista **Módulo Buraco** e **DB Buraco** explicitamente nesse relatório. Na tabela consolidada, o guia põe "(Módulo Buraco, já listado)" e não repete o DB Buraco na linha de Preencher OS, mas na quebra "por caso de uso" diz "3 módulos (OS, Buraco, Recurso) e 3 DBs", o que coincide com o grupo.
13. **Nome da tela na Tabela 2.** O grupo escreve por extenso "Tela de Ordens de Serviço Pendentes"; a tabela consolidada do guia abrevia "Tela de OSs Pendentes" (na Tabela 1 e na Figura 1 o guia usa o nome completo).
14. **Linhas da Tabela 2.** O grupo dispõe os itens em linhas lado a lado sem correspondência (ex.: "Tela de Confirmação da OS | Módulo Buraco | DB Recurso"). O guia agrupa por caso de uso, com itens separados por ";".

### Figuras
15. **Figura 1 (módulos).** A alocação é igual: telas na apresentação do cliente, controlador na lógica do cliente, módulos na lógica do servidor, DBs na persistência do servidor, e apresentação do servidor e persistência do cliente vazias. A única diferença é ser por caso de uso (grupo) × consolidada (guia).
16. **Figura de tecnologias.** As mesmas tecnologias e o mesmo rótulo de comunicação "HTTPS · REST/JSON · autenticação por token (JWT)". O guia acrescenta comentários que **não estão na figura do grupo**: MongoDB com os 4 DBs como coleções e índice geoespacial 2dsphere; Prisma = acesso ao banco; S3 = fotos; localStorage guarda só o token; API REST via API Routes do Next.js e Zod como validação/contrato; papéis de React (web, prefeitura) e React Native (app do cidadão); e alternativas (Vue/Angular/Flutter, Express/NestJS, Spring Boot, Django/FastAPI, PostgreSQL + PostGIS/MySQL). O guia também anota que a apresentação do servidor fica "vazia no slide 8"; o grupo a preencheu com API REST e Zod.

### Pontos que o enunciado decide
- Nome do Controller na Tabela 1 = "Controlador": grupo e guia seguem o item 2c.
- Uma classe de persistência por módulo de negócio (item 4c): o grupo cumpre em todos os relatórios (Cidadão→DB Cidadão; Buraco→DB Buraco; OS, Buraco, Recurso→3 DBs). O guia também.
- Controller e Model na Lógica de Negócios (item 4b): ambos cumprem.
- Nenhuma divergência entre grupo e guia contraria a redação do enunciado. As diferenças são de nomes, de nível de detalhe e de forma de entrega.
