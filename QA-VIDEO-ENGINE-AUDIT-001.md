# QA-VIDEO-ENGINE-PLANO-001 — Revisão independente (Etapa 4) da consolidação documental + plano de execução do Video Engine (§16)

- **Objeto:** consolidação das 12 correções exigidas em `QA-VIDEO-ENGINE-AUDIT-001.md` incorporadas às seções originais `docs/VIDEO_ENGINE_AUDIT/00–15` + novo `16-PLANO-DE-EXECUCAO.md` (priorização §16.1 e planos técnicos A=G-02, B=G-01, C=G-08, D=G-03).
- **Veredito: REPROVADO** — a **consolidação documental está essencialmente incorporada** (12/12 itens presentes nas seções originais; resíduos apenas BAIXA), mas o **plano técnico não está pronto para implementação**: o Plano B, como escrito, quebra o Planejamento semanal (ALTA-01, provado por execução em SQLite temporário), e os Planos C/D e o F-13 têm lacunas de especificação MÉDIA que invertem critérios declarados. Pela regra desta auditoria, não se aprova com falha ALTA. O Plano A isolado está aprovável.
- **Ambiente/limites respeitados:** produção **25000 não acessada (nem `/api/health`)**; staging não acessado nesta rodada (leitura de código do checkout + execução local isolada foram suficientes; igualdade de versão local↔staging não reprovada por hash — limitação declarada); **nenhuma tarefa/render/aprovação/chamada LLM nova** (sondas locais com mocks e SQLite temporário em `%TEMP%`); nenhum código de produção ou documento auditado alterado. `ffprobe` inexistente na máquina: durações via binário `ffmpeg` do `imageio-ffmpeg` (mesmo método da auditoria anterior).
- **Evidências próprias:** `docs/qa/evidence/QA-VIDEO-ENGINE-PLANO-001/` (`probe1_docs.py/.txt/.json`, `probe2_code.py/.txt`, `probe3_mp4.py/.txt`, `probe4_plans.py/.txt`, `pytest_especialistas.txt`, `pytest_engine.txt`).

## Resumo por pergunta da missão

| # | Pergunta | Resposta curta |
|---|---|---|
| 1 | 12 correções incorporadas sem contradição remanescente? | **Incorporadas nas seções originais** (tabela abaixo). Resíduos documentais só **BAIXA** (§03 “único caminho”, §05→F-05, §08 sem `filtro_…`, nomes/dep §16). |
| 2 | Plano A (G-02) correto? 4 testes bastam? | **Desenho correto** contra o contrato real provado por simulação. Teste 3 (pós-render) precisa ser de integração com banco/handler; clone de revisão é resíduo BAIXA. |
| 3 | Plano B (G-01) viável? Semana-contêiner segura? | **NÃO como escrito (ALTA-01).** Contêiner ocupa segunda planejável: provado que `gerar_semana_automatica` devolve o contêiner sem gerar a semana real, `mes_id` trocado aparece errado em LISTAR/JOINs e `reservar_semana` aceita sobrescrever a peça avulsa. Faltam ainda teto/estilo/`pesquisa_json`/guardas. |
| 4 | Plano C (G-08): política implementável? Critérios distinguem lacuna de escalada inútil? | **Parcialmente.** Não-persistir é implementável, mas: sem `dsl_v2` o handler `roteiro_pronto` **cai no LLM** (provado); correção `aplicadas=0` não interrompe clones (executor ignora `lacuna`); aceite de integração contradiz o produtor que “mantém o raise”. |
| 5 | Plano D (G-03): mapa completo? Sequência preserva legado? | **Mapa bom, sequência insegura.** Lock único + desvio ingênuo = deadlock/recusa provada (falta parâmetro “lock já adquirido”); personalizado não converge nem é declarado legado; flip do default antes do F-13 aprova silêncio TTS; preview “fiel por construção” não decorre do mesmo motor. |
| 6 | Priorização §16.1 certa? Ferramenta nova para o que existe? Ordem respeita dependências? | **Não há duplicação tipo F-15** (F-15 estende `ajustar_peca` ✓; F-01 reusa via helper). Categorias razoáveis com ressalvas (F-14 é feature nova, não só UX). Ordem executável, mas declarações incompletas (F-09 sem F-04; saída do F-03 pressupõe F-04). |

---

## 1. As 12 correções — conferência item a item (texto + código)

Evidência: `probe1_docs.txt` (greps por seção) + leitura do código citado.

| # | Correção exigida | Incorporada? | Evidência própria |
|---|---|---|---|
| 1 | `ajustar_peca` backend sem UI/teste perdendo plano/DSL em §00/§09/§12; F-15 preservando `plano_visual`/`dsl_v2` | **SIM** | §00:19, §09:29, §12:30 com a ressalva completa; §14:65/F-15 estende preservando. Código: rota `api/main.py:3976`, def `api/marketing_ia.py:3782-3846` grava `roteiro_json=resposta` (só copy) e `status='rascunho'` (3830-3842) — plano/DSL perdidos. Grep em `web/src` e `tests/`: **zero** chamadores/teste. |
| 2 | Tipografia → ATENDE PARCIALMENTE consistente com §05 | **SIM** | §12:19 PARCIAL citando só `impacto-1/2`, `fonte=None`; §05:18 Parcial. Resíduo BAIXA-05 (§10.4 ✔ de legibilidade). |
| 3 | Briefing escopado ao Gestor; personalizado/semanal funcionais em §00/§03/§12 | **SIM, com resíduo** | §00:13, §03:7, §12:7 escopados. Resíduo: §03:30 ainda diz “É o **único** caminho…” para o semanal, contradito por §03:32 (personalizado) — BAIXA-01. |
| 4 | Iniciativa F-04b para G-08 em §14 | **SIM** | §14:19-20 (política única + fim dos clones no-op), ordem §14:80 e §16.1 nº 4. |
| 5 | F-13 com estratégia de alinhamento DEFINIDA (onsets; whisper fora do crítico) | **Texto SIM; engenharia NÃO (MÉDIA-03)** | §14:57 adota (b) onsets e §13:39 idem. Código: env `NOVO_SIMT_ALINHAMENTO_WHISPER` existe (`marketing_audio.py:21-22`), `faster-whisper` **não está em `api/requirements.txt` nem instalado** (probe), docstring 3-5. Porém `_medir_drift_legenda` (`marketing_producao.py:154-159`) só detecta transição silêncio→fala; fala contínua = `continuo_sem_onset` majoritário (§08:13). Onset não localiza palavra dentro de fala contínua — ver MÉDIA-03. |
| 6 | Dependências/ordem sem contradição (F-04→F-05; F-16 declara F-14; F-01 builder com arquivo:linha) | **SIM no essencial** | §14:25 F-05 dep F-04; §14:80 F-04 **antes** de F-05; §14:70 F-16 dep F-02/F-03/**F-14**; §16.1 idem (nº 6–7, 13). Builder: `especialistas_execucao.py:1876` `params.get("tema")` conferido; UI `GestorIA.tsx:1206-1208` manda `pedido` sempre e `tema` só se preenchido — o conserto `tema or pedido` fecha o caso. Resíduos BAIXA-03/04. |
| 7 | F-15 reutiliza `ajustar_peca` preservando plano/DSL | **SIM** | §14:65 + §16.1 nº 12 “Integração de existente”. Nenhuma ferramenta nova duplicando o endpoint. |
| 8 | Satélites storyteller/produtor rebaixados (JOIN `marketing_semanais` sem CREATE) | **SIM, verificado no repo** | §02:15 “não comprovados… provável quebra estática”. Grep executado: **nenhum `CREATE TABLE … marketing_semanais`** em `.py/.sql`; JOINs em `marketing_storyteller.py:503,519` e `marketing_produtor_video.py:658` (+ `marketing_planos_*` que têm CREATE próprio no planner satélite `:478,496` — sistema paralelo, não o núcleo). |
| 9 | Órfãs `filtro_ducking_loudnorm`/`parametros_voz_fish` inventariadas e no F-12 | **SIM com lacuna** | §05:27-28 inventaria as duas como “Ninguém em `api/`”; §14:54 F-12 manda fiar as três (`trilha_resolvida`+ducking+fish); §08:5 corrige `parametros_voz_fish`. Grep: `filtro_ducking_loudnorm` **ausente de §08** apesar de §15 anunciar §05/§08 — BAIXA-02. Código: defs `marketing_audio.py:87,120,147`, consumidores só em testes (`test_marketing_video_engine.py:818,830,993`). |
| 10 | §10 D suavizado + colisão B/cena2 + durações 20,3/18,7 vs ffprobe | **SIM** | §10:35 arco “sustentado sobretudo pelos textos… cena 1 ambígua”; §10:26 ferramentas×“Na bancada”. **ffprobe próprio** (`probe3_mp4.txt`): A 25,50 s, **B 20,30 s, C 18,70 s**, D 23,92 s — §10:10-13 confere. Frames lidos por esta auditoria: B/cena2 ferramentas cruzam o texto; D/cena1 duas telas sem leitura de “notebook cansado”. |
| 11 | §11 registra demo Prisma como representação | **SIM** | §11:13. Conferido no HTML preservado da auditoria anterior (`evidence/QA-VIDEO-ENGINE-AUDIT-001/prisma_home.html`): “deixa a música mais baixa” + nota “A tela do editor é uma representação; o vídeo final é real”. (Fetch próprio à página pública nesta rodada não reproduziu o bloco interativo no texto extraído — a frase está no HTML arquivado.) |
| 12 | F-03 touchpoints + dois locks; F-02 corrige o teste que perpetua G-02; evidência safe zones corrigida | **SIM no essencial** | §14:14 `_TrabalhoRender`/`_reservar`(2548)/`_executar`(2859) + §16.5 locks (`TRAVA_RENDERIZACAO` × `_LOCK`); teste perpetuante citado em §13:14, §14:8, §16:34; §12:25 safe zones = validador duro (`marketing_producao.py:360-362`) + `conferencia` dos logs. Resíduo: §14 F-03 não cita os locks (só §16 cita) — BAIXA-03. |

**Contradições remanescentes (todas BAIXA):** BAIXA-01 §03:30 “único caminho”; BAIXA-02 §08 sem `filtro_ducking_loudnorm`; BAIXA-03 §14 F-03 omite locks e §16.1 omite F-04 em F-09/saída-F-03; BAIXA-04 §16 usa dois nomes (`gerar_peca_avulsa` §16.1/§14 vs `gerar_peca_do_brief` §16.3); BAIXA-05 §10.4:52 “Tipografia ✔” (legibilidade) ao lado do PARCIAL de §12; BAIXA-06 §05:36 manda consolidar relógios de fala via “§14 F-05” (correto é F-13); BAIXA-07 §07:31 ainda lista satélite `marketing_produtor_video` como caminho legado vivo, contra §02 rebaixado.

---

## 2. Plano A (G-02) — desenho correto; testes quase completos

**Contrato real reconferido:** `criar_tarefa` converte `revisa_ordem`→`revisa_etapa`=**ID** (`especialistas_tarefas.py:241-248`); o executor monta `ordens={ordem:id}` e `saidas={str(id):saida}` (`:510-517`); `_dep` espera ordem (`especialistas_execucao.py:295-302`); o bug em `_peca_id_do_produtor:1224-1235` trata ID como ordem. O desenho do §16.2 (`saidas[str(rid)]` primário + `_dep(revisa_ordem)` fallback) está **correto contra esse contrato**.

**Simulação executada** (`probe4_plans.txt` §A, função proposta copiada na sonda — produção não alterada):

| Cenário | Atual | Proposto |
|---|---|---|
| Contrato real (`revisa_etapa=565, ordens={11:565}`, saída peça 9) | **0** | **9** ✓ |
| Teste atual (`revisa_etapa=11` como ordem) | 9 | **0** (falha — por isso o F-02 corrigir o teste é obrigatório, como o plano manda) |
| Builder antigo (`revisa_ordem=11`) | 9 | 9 ✓ |
| Sem `revisa_*` | 0 | 0 ✓ (fallback decide) |

**Sem quebrar o `roteiro_pronto`:** o rev_av desse modo recebe `peca_id` explícito (`:1860-1863`) e `_peca_id` o honra primeiro (`:760-763`); com a correção, `_peca_id_do_produtor` passa a devolver a peça do produtor — a mesma peça explícita. Nenhum caminho do plano altera esse ramo (§16.2 manda manter o fallback intacto). ✓

**Ressalvas BAIXA (não bloqueiam A):**
- **Teste 3 do plano é fraco como descrito:** `_peca_id_do_produtor` não consulta elegibilidade no banco; “9 renderizada, 13 elegível → retorna 9” só prova algo em teste de integração via `_h_mkt_rev_av`/`_peca_id` com `abrir`/SQLite (padrão dos testes existentes), não em dict unitário. Exigir esse nível no aceite, além dos testes 1/2/4.
- **Clone de revisão:** o executor clona o revisor com `revisa_etapa=int(origem_id)` = produtor **original**, não a etapa-correção (`especialistas_tarefas.py:618-620`, correção em `nova_id`). A proposta lê a saída do produtor original; hoje é benigno só porque a correção do produtor re-renderiza a **mesma** peça (`_peca_id` via `saida_anterior.peca_id`, `:764-766`). O plano deve declarar essa premissa (ou ler `revisa_correcao_de` quando presente) — afirmação “lê sempre a peça do produtor” é absoluta demais.
- `int(rid)` sem guarda quebra com `rid` não numérico vindo de ctx montado à mão; manter `try`/checar tipo como o `_dep` faz com `ordem`.

**Julgamento A: APROVÁVEL** com os ajustes BAIXA acima registrados na tarefa de implementação.

## 3. Plano B (G-01) — REPROVADO como especificado (ALTA-01 + MÉDIA-02)

O diagnóstico está certo (builder `:1875-1879`, handler `:698-729` chamando `gerar_semana_automatica`, reaproveitamento `marketing_ia.py:2288-2297`/tema próprio `:2300`) e as restrições de esquema conferem (`inicio UNIQUE` `:121`, `dia 0..5` + `UNIQUE(semana_id,dia)` `:131,149`, `criar_semana` exige segunda no mês `:663-688`). O problema é a **solução** “semana-contêiner”.

### ALTA-01 — Contêiner ocupa segunda-feira planejável e quebra o Planejamento (provado por execução)

§16.3(a): reutilizar a semana da segunda atual com dia livre **ou** inserir direto a próxima segunda livre (+7d, loop 52) “sem passar por `criar_semana`” e “sem tocar a semana real”. Execução em SQLite temporário com o código real (`probe4_plans.txt` §B, sem LLM — o ramo devolve a semana existente antes de qualquer chamada):

1. **Colisão com `gerar_semana_automatica`:** criado contêiner em 2026-11-02 (`status='planejada'`, 1 peça avulsa dia 0), `gerar_semana_automatica(abrir, hoje=2026-11-02)` **devolve o contêiner com 1 peça e status `planejada`** (ramo `:2297`: qualquer status fora de gerando/erro/parcial → `obter_semana`). A semana real daquela segunda **nunca é gerada** — silenciosamente. Prefixo “Avulsa:” no tema (§16.3 riscos) não muda esse ramo.
2. **`mes_id` válido ≠ mês da segunda:** inserido contêiner de 02/11 com `mes_id` de outubro (o bypass que o plano sugere), `listar_semanas` (JOIN por `mes_id`, `:1581-1587`) exibe `mes=10` para uma semana de novembro; o mesmo JOIN alimenta `obter_semana_atual` (`:3742-3745`), `reservar_semana` (`:2110-2115`, `mes_tema`/`trimestre_tema` errados para o plano semanal) e o snapshot “semana atual do trimestre” (`:1183-1189`). O plano diz apenas “`mes_id` válido (FK)” — não diz **como** obtê-lo para segundas futuras (mês seguinte/trimestre seguinte pode nem existir; `gerar_planejamento_inicial` só completa o trimestre da data dada, `:846-876`).
3. **Sobrescrita da peça avulsa:** com a peça avulsa em `rascunho`, `reservar_semana` **aceita** o contêiner (guard `:2124-2131` só recusa status fora de rascunho/erro) e marca `gerando`; uma regeneração posterior sobrescreve o dia via `ON CONFLICT(semana_id,dia) DO UPDATE` de `_gerar_pecas:2087-2092`. No ramo 1 (reusar a semana atual real) o mesmo vale em sentido inverso: a “avulsa” nasce dentro da semana editorial e disputa dia/snapshot/aprovações dela.

Correção exigida (qualquer desenho que satisfaça): ou o contêiner **não usa segundas futuras livres** (ex.: coluna/tabela própria de avulsa, ou segunda já encerrada com tratamento explícito), ou `gerar_semana_automatica`/`reservar_semana`/`obter_semana_atual`/`listar_semanas`/snapshot passam a **reconhecer e tratar** o contêiner (status/flag lida no backend, não só prefixo de tema), com `mes_id` resolvido pela data do candidato (lookup ano/trimestre/mês via `gerar_planejamento_inicial(candidate)` ou erro explícito) e re-leitura em caso de `IntegrityError` por concorrência no `UNIQUE(inicio)`. Sem isso, implementar o §16.3 literalmente corrompe o Planejamento.

### MÉDIA-02 — Contrato do handler incompleto (o que o plano omite)

- **Débito/teto:** o handler atual chama `_teto_e_registro_nucleo(ctx,"mkt_roteiro_direcao",modelo copy)` **antes** de gerar (`:703`; def `:274-288`: teto diário + orçamento + débito estimado 4000/2000). O §16.3 substitui o corpo por chamada síncrona mas **não manda preservar essa linha**; implementador reescrevendo o handler pode perdê-la e desligar a governança da etapa justamente no caminho novo (1 chamada `marketing-peca` com `_modelo_texto()`, `:344-345`, que nem é citado vs. o modelo de teto). Explicitar: manter `_teto…` no ramo avulso; `_esperar_status` (`:689-695,719-723`) só sai no ramo síncrono (não há timeout de etapa no executor — `executar_etapa:1804-1816` chama o handler direto —, então síncrono é viável; o risco (iii) do plano está superestimado, mas a latência de 1 copy em thread do executor bloqueia o ramo paralelo grupo=pesquisa? Não: etapa sequencial).
- **Correção sobre a mesma peça (item f) insegura:** regenerar “mesmo dia” via helper `ON CONFLICT` **sem guarda de status** sobrescreve peça aprovada/renderizada (o guard análogo existe em `reservar_semana:2124-2131` e no produtor `reaprovar_antes` `:1151-1162`). E o ramo é enunciado sem excluir o modo `usar_pauta_semana=true` (item 4), cuja saída **não tem `peca_id`** (`:728-729`) — clones de revisão desse modo (`_tratar_revisao` monta `saida_anterior` de `semana_id/peca_id/pecas`, `especialistas_tarefas.py:598-602`) precisam de regra própria declarada.
- **`pesquisa_json` do contêiner:** o revisor de conteúdo lê `JOIN marketing_semanas.pesquisa_json` (`:805-813`); `executar_semana` persiste a pesquisa (`marketing_ia.py:2198-2202`). O plano (d) chama `_pesquisar_com_conexao` mas não manda gravar `pesquisa_json` nem derivar `permitidas=ofertas_permitidas(campanhas)` para `revisao_do_texto` (como `_gerar_pecas:2070` faz) — anti-invenção a jusante operaria com `{}`.
- **Estilo:** default `corporativo` é válido (`TIPOS_ESTILO:54`, fallback `:1634-1635`) ✓, mas “estilo do parâmetro da tarefa” precisa validação contra `TIPOS_ESTILO` e `peca_plano` completo (`objetivo/estilo/dia` — `_mensagem_copy:1965-1966` e `_gerar_pecas:2060` quebram com campo ausente). O plano não enumera o dicionário.
- **Nome:** `gerar_peca_do_brief` (§16.3) vs `gerar_peca_avulsa` (§14/§16.1) — BAIXA-04.

**Julgamento B: REPROVADO.** Retrabalhar §16.3 com as correções ALTA-01/MÉDIA-02 antes de autorizar a missão de implementação.

## 4. Plano C (G-08) — política certa, especificação incompleta (MÉDIA-01)

Confirmado o diagnóstico: normal não persiste DSL inválida (`:1014-1029`, mantém a anterior), `roteiro_pronto` persiste inválida coletando lacunas (`:938-947`), clones Motion/Grafismo `roteiro_pronto` retornam “validado” sem corrigir (`:1045-1047,1089-1091`).

O que falta para a política “não persistir inválida nos dois modos + re-montagem determinística” ser implementável sem quebrar o fluxo:

1. **Sem DSL persistida, `roteiro_pronto` cai no LLM (provado).** As condições `:1045/:1089` exigem `roteiro.get("dsl_v2")`; sem ela (primeira execução inválida sob a política nova), `_h_mkt_motion` prossegue para `chamar_llm` — **executado** em SQLite temporário com mock (`probe4_plans.txt` §C: `chamar_llm` chamado em modo `roteiro_pronto` sem `dsl_v2`). O plano C não trata esse ramo: ou a re-montagem determinística entra **antes** do teste de `dsl_v2`, ou o custo/sem-LLM do modo é violado silenciosamente. (Efeito colateral irônico: correção via LLM poderia funcionar — mas não é o desenho aprovado.)
2. **Critério “lacuna acionável ≠ escalada inútil” não se fecha no executor.** Retornar `aplicadas=0`+lacuna no clone de correção não interrompe o ciclo: só o revisor com `decisao=reprovada` dispara clone (`especialistas_tarefas.py:573-595`) — Motion QA reprova de novo, clona de novo, até `MAX_RODADAS_REVISAO` escalar. O plano C (§16.4) limita arquivos a `especialistas_execucao.py`/`marketing_motion.py` e **não** especifica short-circuit no executor nem propagação da lacuna ao revisor. Como está, as rodadas continuam inúteis, só que rotuladas.
3. **Aceite contraditório:** integração promete tarefa inválida “termina em lacuna/escalada legível **sem erro de render**”, mas o item 3 **mantém o raise** do produtor (`ErroAgente` com erros, `:1196-1200`) e, sem DSL válida anterior, o produtor remonta do plano (`marketing_producao.py:325-326`) e falha na validação (`:360-362`). Para fixture de primeira execução inválida, ou o produtor vira lacuna/escalada pré-render, ou o aceite deve usar fixture com DSL prévia válida — escolher um.
4. **Atomicidade plano×DSL não especificada:** no normal, plano novo é persistido mesmo com DSL rejeitada (`:1012,1030`) — plano e DSL divergem. O plano C diz “não gravar `dsl_v2` nova (anterior mantida)” sem dizer se grava o plano resolvido novo; gravar `roteiro` inteiro com a DSL antiga reproduz a divergência do normal. Declarar a unidade atômica.
5. **Ferramenta citada com risco:** `ajustar_cena_ao_perfil` **levanta** `ValueError` em colisão de avatar bloqueante (`marketing_motion.py:891-893`) — o helper determinístico precisa capturar e virar lacuna. E o exemplo de teste “zoom fracionário recuperável por clamp” **não prova a mudança**: zoom já é quantizado na montagem do diretor `roteiro_pronto` (`:938-939`) e na produção (`marketing_producao.py:356-359`); usar fixture de safe-zone recuperável por `ajustar_cena_ao_perfil` (posições/textos `marketing_motion.py:887-895`).

O que está certo: limitar a re-montagem ao ramo com `correcoes_da_revisao` e a cenas inválidas preserva o normal (os ramos tocados são só `roteiro_pronto`); fail-fast do produtor com orientação é melhoria real. **Julgamento C: APROVÁVEL APÓS as correções documentais MÉDIA-01** — não implementar antes de reescrever §16.4 nos 5 pontos.

## 5. Plano D (G-03) — inventário bom; sequência precisa de desenho de lock (MÉDIA-04) e decisões faltantes

**Touchpoints conferidos no código** (contra §16.5): `_TrabalhoRender` frozen dataclass sem campos de motor (`marketing_ia.py:2491-2506`; instâncias em `_reservar:2576` e personalizado `:347` — extensão exige defaults ao final); `_reservar_renderizacao` valida cenas v1 (`:2548`) e grava nome-timestamp/status `renderizando` (`:2565-2575`); `_executar_renderizacao` legado (`:2859` + `_registrar_relatorio_conferente:2875`, def `:2791-2807` escreve `conferente_relatorio`); compositor `renderizar_roteiro` (`marketing_producao.py:298`, `_LOCK:32,302,470`) com conferência em `log["conferencia"]` (`:460-468`) que o caminho camadas do produtor **não** promove a `conferente_relatorio` (só `log_producao`, `especialistas_execucao.py:1201-1204`) — o rev_av lê a chave antiga (`:1244`), exatamente o ponto que o plano manda unificar ✓; preview via compositor (`api/main.py:3921-3955`); nomes `{id}-{ts}.mp4` × `peca-{id}-camadas.mp4` (`:1188`, sobrescreve) ✓; satélite produtor com render próprio/quebrado (§1.8).

**Por que “golden → lock → desvio → default” não preserva o legado de fato (MÉDIA-04):**

1. **Lock único sem parâmetro de reentrância quebra o passo seguinte — provado.** Hoje `TRAVA_RENDERIZACAO` (`marketing_ia.py:72`) é adquirida em `iniciar_renderizacao:2891` e liberada na **thread** de `_executar_renderizacao:2886`; `_LOCK` é adquirido dentro de `renderizar_roteiro:302` no mesmo call stack. Se o lock for unificado por alias e o desvio chamar `renderizar_roteiro` dentro de `_executar_renderizacao` (TRAVA já adquirida), o `acquire(blocking=False)` falha — **executado** (`probe4_plans.txt` §D: alias + TRAVA adquirida → `RuntimeError: Já existe uma renderização…`). O plano precisa especificar o desenho (ex.: `renderizar_roteiro(..., lock_adquirido=False)` ou troca do `_LOCK` interno), senão o passo 2 nasce quebrado. Agravante: no passo 1 isolado, workflow produtor (camadas) concorrendo com UI passa a **falhar a etapa** (`ErroAgente:1200`) em vez de renderizar em paralelo como hoje — mudança de comportamento não declarada.
2. **Personalizado nem converge nem fica legado declarado.** `_processar_personalizado` (`marketing_personalizado.py:263-316`) duplica `_executar_renderizacao` com `_TrabalhoRender(peca_id=0, avatar=None possível)` (`:347-362`). A tabela §16.5 o agrupa ao legado, mas a sequência (passos 0–4) nunca o menciona: no flip do default ele seguiria em `marketing_video.renderizar` para sempre, sem selo. Declarar: converge (cenas v1 → DSL sem plano, cobrir no golden “sem plano”) ou legado explícito com selo e data.
3. **Flip antes do F-13 aprova silêncio.** Compositor com TTS falho renderiza **silêncio estimado** (`marketing_producao.py:366-378`); legado vira erro (`_FalhaNarracao`, `:2878-2879`). §16.1 põe F-03 (nº 5) antes de F-13 “TTS falho = erro” (nº 9) sem gate entre o desvio (passo 2) e o default (passo 4). Ou o default só vira após F-13, ou o desvio já trata silêncio como erro.
4. **Produtor do workflow fora da convergência:** `_h_mkt_produtor` camadas (`:1182-1207`) chama o compositor direto, sem TRAVA/progresso, com semântica de erro própria (status `erro` `:1197` vs `_falhar_renderizacao` do legado que volta a `aprovada` e apaga arquivos `:2756-2762`, e `_concluir_renderizacao` condicionada a `video_arquivo=trabalho.video` `:2774-2788`). A tabela menciona a entrada, mas os passos não dizem se o produtor passa pela entry única (`iniciar_renderizacao` é async+thread — incompatível com o polling `_esperar_status:1215` sem redesenho). Também faltam `_validar_video_renderizado` (`:2876`) e o callback de progresso (inexistente na assinatura `renderizar_roteiro:298-300`).
5. **Preview “fiel por construção” é afirmação forte demais:** o endpoint usa `renderizar_preview` de frame único (`main.py:3955`), não o `renderizar_roteiro` completo (sem validação dura/animação/áudio — §07.2). Mesmo motor ≠ mesma normalização; fiel exige compartilhar ajustar/quantizar/validar no endpoint — dizer isso em vez de “por construção”.
6. **“Avatar já convergido” (BAIXA):** peça: sim (config oficial nos dois; compositor relê config em `marketing_producao.py:312-334`, legado usa snapshot da reserva `:2587` — divergência de timing) e personalizado admite `avatar=None`. Satélite `marketing_copywriter.py:36` tem **terceira** `TRAVA_RENDERIZACAO` morta (só definição) — inventariar como satélite morto, não como lock vivo.

**Julgamento D: mapa aprovável; sequência REQUER reescrita** com desenho de lock, destino do personalizado/produtor, gate F-13 e semânticas de conclusão/falha/progresso/validação unificadas — antes, golden pode e deve rodar (passo 0 isolado é seguro).

## 6. Priorização §16.1 — categorias, duplicação e dependências

- **Nenhuma iniciativa cria ferramenta nova para capacidade existente:** F-15 estende `ajustar_peca` ✓; F-01/F-03/F-12/F-13/F-16 são integrações declaradas com base real conferida (brief, compositor×legado, `trilha_resolvida`/`filtro_ducking_loudnorm` órfãos, `timestamps_por_palavra` sem chamador de produção — só `ancorar_evento`/testes, `marketing_audio.py:36,75-83` —, visão opt-in). F-08/F-09 são as únicas “Nova Tool” e o plano as declara sobre overlays/eventos DSL já existentes — honesto.
- **Categorias:** bug (F-02/F-10) ✓; integração ✓; arquitetura (F-04/F-05/F-06) ✓; visual (F-11) ✓. Ressalvas BAIXA: F-14 rotulado “UX” é na verdade **feature nova** (endpoints/UI por cena inexistentes, §12:29) — reclassificar para “nova capacidade/UX” para não subestimar esforço; F-18 “arquitetural/UX” é guarda-chuva vago (aceitável, mas declarar o núcleo observabilidade).
- **Ordem × dependências:** a sequência executável respeita as dependências materiais (F-04 nº6 antes de F-05 nº7; F-14 nº11 antes de F-16 nº13; F-13 nº9 antes de F-12 nº10; F-04b nº4 antes de F-03 nº5). Declarações incompletas (BAIXA, não quebram a ordem posicional): F-09 (§14 dep F-04 **e** F-13; §16.1 só F-13); linha “Saída/arquivo” do Plano D pressupõe F-04 (`video_arquivo` consistente) mas §16.1 dep. do F-03 só cita F-04b; F-17 ganha dep. F-03 só em §16.1 (§14 não declara) — consolidar as duas listas numa só fonte.

## Falhas por severidade (síntese)

### ALTA
- **ALTA-01 (Plano B)** — Semana-contêiner em segunda planejável: colide com `gerar_semana_automatica` (semana real nunca gerada, provado), `mes_id` de outro mês corrompe JOINs de listagem/reserva/snapshot (provado), peça avulsa sobrescrevível por regeneração/`ON CONFLICT` (provado `reservar_semana` aceita). §16.3 como escrito não pode ser implementado.

### MÉDIA
- **MÉDIA-01 (Plano C)** — §16.4: (i) sem `dsl_v2`, Motion/Grafismo `roteiro_pronto` caem no LLM (provado `especialistas_execucao.py:1045,1089`); (ii) `aplicadas=0`+lacuna não interrompe clones/escalada inútil (executor só reage a `decisao=reprovada`); (iii) aceite “sem erro de render” contradiz produtor que mantém raise; (iv) atomicidade plano×DSL e `ValueError` de `ajustar_cena_ao_perfil` não tratados; (v) fixture zoom fracionário já coberto hoje.
- **MÉDIA-02 (Plano B, contrato)** — Omitidos do §16.3: preservação de `_teto_e_registro_nucleo` (`:703,274-288`), guarda de status na regeneração da mesma peça, regra para modo semana na correção, persistência de `pesquisa_json` + `permitidas` para anti-invenção a jusante, validação de `estilo`/campos de `peca_plano`, tratamento de concorrência no `UNIQUE(inicio)`.
- **MÉDIA-03 (F-13)** — Estratégia “onsets como fonte” está **nomeada** (§14:57) mas tecnicamente insuficiente para timestamp por palavra em fala contínua (onset = transição silêncio→fala, `marketing_producao.py:155-159`); aceite (ii) sem método/limiar definidos não é mensurável sem ground-truth. Whisper fora do crítico está correto (env existe, dependência ausente de `requirements.txt`), mas então o escopo honesto é ancoragem **por segmento** + peso intra-segmento — reescrever resultado/aceite nesses termos ou provisionar o aligner.
- **MÉDIA-04 (Plano D)** — Sequência lock→desvio sem desenho de reentrância (deadlock/recusa provada); personalizado sem destino declarado; default antes do F-13 aprova silêncio TTS do compositor; produtor do workflow, `_validar_video_renderizado`, conclusões/falhas e progresso fora do desenho; preview “fiel por construção” sem compartilhar normalização/validação do endpoint.

### BAIXA
- **BAIXA-01** §03:30 “único caminho” (semanal) contradiz §03:32 personalizado.
- **BAIXA-02** §08 não inventaria `filtro_ducking_loudnorm` (só §05/F-12), contra o anunciado em §15.
- **BAIXA-03** §14 F-03 não cita os dois locks (só §16.5); §16.1 F-09 omite dep. F-04; saída do F-03 pressupõe F-04 não declarada.
- **BAIXA-04** Nome da função do F-01 diverge: `gerar_peca_avulsa` (§14, §16.1) × `gerar_peca_do_brief` (§16.3).
- **BAIXA-05** §10.4:52 “Tipografia ✔” (legibilidade) convive sem ponte com §12 PARCIAL (expressiva) — qualificar.
- **BAIXA-06** §05:36 consolidação de relógios de fala atribuída a “§14 F-05” (correto: F-13).
- **BAIXA-07** §07:31 lista `marketing_produtor_video` como caminho legado vigente, contra o rebaixamento de §02.
- **BAIXA-08 (Plano A)** Teste pós-render precisa ser integração com banco/handler; clone de revisor lê produtor original (premissas declaradas); guarda de tipo em `int(rid)`.
- **BAIXA-09 (Plano D)** “Avatar já convergido” absoluto (snapshot×relê config; personalizado `avatar=None`); terceira `TRAVA_RENDERIZACAO` morta em `marketing_copywriter.py:36` não inventariada.

## Lista exata de correções pendentes (para o autor, antes de nova revisão)

**Documentais (§00–§16):**
1. §03:30 remover “único caminho” (BAIXA-01). 2. §08:21 inventariar `filtro_ducking_loudnorm` órfão (BAIXA-02). 3. §14 F-03 citar os dois locks ou remeter a §16.5; §16.1 incluir F-04 nas deps de F-09 e declarar F-04 (ou não) na saída do F-03 (BAIXA-03). 4. Unificar nome `gerar_peca_avulsa` **ou** `gerar_peca_do_brief` em §14/§16.1/§16.3 (BAIXA-04). 5. §10.4 qualificar ✔ como legibilidade (BAIXA-05). 6. §05:36 trocar F-05→F-13 (BAIXA-06). 7. §07:31 rebaixar satélite `produtor_video` como em §02 (BAIXA-07). 8. §15:37 corrigir o mapa do que mudou em §08 (só `parametros_voz_fish`).

**Técnicas (reescrever os planos antes de implementar):**
9. **§16.3 (ALTA-01/MÉDIA-02):** redesenhar a peça avulsa sem ocupar segunda planejável **ou** com reconhecimento do contêiner em `gerar_semana_automatica`/`reservar_semana`/`obter_semana_atual`/`listar_semanas`/snapshot no backend; `mes_id` pela data do candidato (nunca de outro mês) com erro explícito se inexistente; guarda anti-sobrescrita (semana regenerada não apaga avulsa; correção não toca aprovada/renderizada); concorrência no `UNIQUE(inicio)`; `_teto_e_registro_nucleo` preservado, `_esperar_status` só removido no ramo síncrono; `pesquisa_json`+`permitidas` persistidos/derivados; `estilo∈TIPOS_ESTILO` e `peca_plano` completo; regra de correção separada para modo brief × modo semana.
10. **§16.4 (MÉDIA-01):** tratar `roteiro_pronto` sem `dsl_v2` sem cair no LLM (ou declarar o LLM); short-circuit/propagação de lacuna no executor para encerrar clones inúteis (ou admitir escalada após rodadas com causa propagada ao revisor); resolver contradição produtor-raise × aceite “sem erro de render”; declarar atomicidade plano×DSL; capturar `ValueError` de `ajustar_cena_ao_perfil`; trocar fixture de zoom por safe-zone recuperável.
11. **§14 F-13 (MÉDIA-03):** reescrever resultado/aceite como ancoragem por segmento (onset onde há pausa + peso intra-segmento) com método de medição do erro, **ou** provisionar aligner (dependência+env+custo) como decisão separada — não afirmar palavra-a-palavra via onsets.
12. **§16.5 (MÉDIA-04/BAIXA-09):** desenhar o lock único com param. de reentrância (provado necessário); declarar destino do personalizado (converge×legado selado) e do produtor do workflow (entry única×bypass declarado); gate do flip do default ao F-13 (TTS falho=erro); incluir `_validar_video_renderizado`, semântica única de concluir/falhar, callback de progresso na assinatura do compositor e normalização compartilhada do preview; qualificar “avatar convergido” e inventariar a TRAVA morta do copywriter.
13. **§16.2 (BAIXA-08):** teste 3 como integração handler+banco; premissa do clone (`revisa_etapa` original × `revisa_correcao_de`); guarda de tipo no `int(rid)`.

## Testes executados por esta auditoria

| Teste/sonda | Comando/artefato | Resultado |
|---|---|---|
| Docs × 12 correções | `probe1_docs.py` → `probe1_docs.txt/.json` | 12 itens presentes nas seções originais; resíduos BAIXA-01…07 |
| Código (ajustar/audio/satélites/schema/executor/locks/conferente) | `probe2_code.py` → `probe2_code.txt` | Linhas citadas neste relatório conferidas uma a uma |
| MP4s A–D (durações/streams) | `probe3_mp4.py` (ffmpeg `imageio-ffmpeg`) → `probe3_mp4.txt` | B **20,30 s**, C **18,70 s** ( §10 confere); frames B/cena2 e D/cena1 lidos |
| Prisma (frase da representação) | HTML arquivado `QA-VIDEO-ENGINE-AUDIT-001/prisma_home.html` + fetch público | “deixa a música mais baixa” + nota de representação literais conferem com §11:13 |
| Plano A (atual × proposto) | `probe4_plans.py` §A | Real: 0→9; teste atual: 9→0 (correção obrigatória); builder/sem-revisa preservados |
| Plano B (contêiner em SQLite temp, código real) | `probe4_plans.py` §B1-B3 | `listar_semanas` mes=10 p/ 02/11; `gerar_semana_automatica` devolve contêiner sem gerar; `reservar_semana` aceita/sobrescreve |
| Plano C (fallthrough LLM sem `dsl_v2`) | `probe4_plans.py` §C (mock `chamar_llm`, SQLite temp) | Motion `roteiro_pronto` sem DSL **chamou o LLM** |
| Plano D (lock alias) | `probe4_plans.py` §D (em processo) | `renderizar_roteiro` com TRAVA adquirida → `RuntimeError` imediato |
| Pytest existente focado | `pytest tests/test_especialistas.py -k "peca_id_do_produtor or roteiro_direcao or roteiro_pronto"` | **1 passed** (o teste que perpetua G-02 — comportamento atual documentado) |
| Pytest existente focado | `pytest tests/test_marketing_video_engine.py -k "preset or trilha or timestamp or ducking or transicao"` | **5 passed** |

Suíte completa não rodada (fora do escopo: revisão documental/de plano, sem alteração de código); nenhum teste existente alterado; nenhuma chamada de rede/LLM nas sondas (mock em §C; §B retorna antes de qualquer chamada de IA; chave dummy só em variável de ambiente do processo da sonda para satisfazer `exigir_chave` se alcançado).

## Limitações

- Sem acesso ao staging nesta rodada: nenhuma alegação depende de comportamento só observável lá (todas ancoradas em código do checkout executado localmente ou em evidência preservada da auditoria anterior, citada como tal); igualdade de versão checkout↔container staging não reprovada por hash de imagem.
- Interface/navegador: **não aplicável** — nenhuma alteração de código/UI nesta etapa; os screenshots e previews citados vêm das evidências anteriores.
- Planos C/D foram julgados como **especificação** (leitura + sondas de comportamento dos handlers/locks atuais); a viabilidade final só se prova na implementação com os testes de regressão que este relatório exige.
- Produção 25000: **não acessada** (mais estrito que o teto de `GET /api/health`).

## Veredito

**REPROVADO.** A consolidação documental das 12 correções está incorporada de verdade nas seções originais (resíduos apenas BAIXA-01…09) e o Plano A é aprovável — mas o pacote “consolidação + plano pronto para executar” não se sustenta: o Plano B (§16.3) quebra o Planejamento semanal como escrito (**ALTA-01**, provada por execução), e C/D/F-13 carregam contradições e omissões **MÉDIA-01…04** que precisam virar desenho antes de qualquer implementação. Corrigidos os itens 9–12 da lista acima (e os BAIXA documentais), basta reteste focado dos planos reescritos — não é preciso refazer a auditoria §00–§15.

---

# RETESTE FOCADO — Rodada 2 (adendo)

- **Objeto:** reescritas do autor (§00–§16) contra os itens 1–13 da rodada 1. Somente leitura; produção 25000 **não acessada (nem health)**; staging não acessado; sem tarefas/renders/LLM novos (sondas locais com mock/SQLite temporário); nenhum código ou documento auditado alterado por este reteste.
- **Evidências novas:** `docs/qa/evidence/QA-VIDEO-ENGINE-PLANO-001/probe_reteste.py/.txt`, `pytest_especialistas_reteste.txt`, `pytest_engine_reteste.txt`.

## Veredito por item

| Item (rodada 1) | Veredito | Evidência do reteste |
|---|---|---|
| 1 — §03 “único caminho” | **ENCERRADO** | §03:30 reescrito (“o personalizado é o outro”); grep “único caminho” = 0 ocorrências. |
| 2 — §08 `filtro_ducking_loudnorm` | **ENCERRADO** | §08:21 inventaria o órfão a fiar no F-12, junto de `trilha_resolvida`. |
| 3 — Locks no F-03; deps F-09/F-03 | **ENCERRADO** | §14:14 cita os dois locks + remete ao desenho §16.5; §16.1:25 F-09 dep **F-04**/F-13; §16.1:15 F-03 declara pressuposto F-04 no aceite de `video_arquivo` sem exigi-lo. |
| 4 — Nome único da função do F-01 | **ENCERRADO** | `gerar_peca_do_brief` em §14:11/§16.1/§16.3; grep `gerar_peca_avulsa` = 0 em §00–§16. |
| 5 — §10.4 tipografia qualificada | **ENCERRADO** | §10:52 “✔ **legibilidade**…; tipografia *expressiva por papel* é PARCIAL (§12)”. |
| 6 — §05 F-05→F-13 | **ENCERRADO** | §05:36 agora cita §14 F-13. |
| 7 — §07 satélite rebaixado | **ENCERRADO** | §07:31 com correção explícita (“não é caminho legado vigente”). |
| 8 — Mapa §15/§08 | **ENCERRADO** | §15:25 registra o acréscimo do `filtro_…` ao §08 na consolidação seguinte; §08:21 existe. |
| 9 — Plano B (ALTA-01/MÉDIA-02) | **ENCERRADO com ressalvas BAIXA** (ver §2 abaixo) | §16.3 redesenhado: segunda **encerrada** (−7d para trás) + `avulsa=1`, reconhecimento em reservar/listar/atual/snapshot, `mes_id` pela data, retry `IntegrityError`, `_teto` nos dois ramos, `pesquisa_json`+`permitidas`, estilo validado, guarda de status, helper único. ALTA-01 fecha por construção (ver §2). |
| 10 — Plano C (MÉDIA-01) | **ENCERRADO no desenho §16.4; PERSISTE BAIXA documental** | Guarda anti-LLM, atomicidade, short-circuit e aceite pré-render coerentes (§16.4:104-115). Resíduo: §14 F-04b (:20) **não foi atualizado** — ainda diz “fluxo normal mantém o comportamento atual”, contradito por §16.4:105 (muda o normal: plano novo não vaza). Corrigir §14 na implementação (BAIXA-R2-01). |
| 11 — F-13 (MÉDIA-03) | **ENCERRADO com ressalvas BAIXA** | Escopo por segmento honesto (§14:56-57, §08:13/26); método do aceite **executado** nesta rodada (probe abaixo). Resíduos: §13:39 ainda diz “não há aligner decidido” (BAIXA-R2-02); circularidade detector-referência a declarar (BAIXA-R2-03). |
| 12 — Plano D (MÉDIA-04/BAIXA-09) | **ENCERRADO com ressalvas BAIXA** | `lock_adquirido` resolve a recusa provada (simulação abaixo); personalizado legado **selado**; produtor bypass declarado com `on_progress`+validação; promoção de `conferencia`; gate de silêncio antes do flip; preview com helper sem promessa de fidelidade; TRAVA morta inventariada; avatar qualificado. Resíduos BAIXA-R2-04…06. |
| 13 — Plano A (BAIXA-08) | **ENCERRADO** | §16.2: guarda `try int(rid)` (:46-49), premissa do clone declarada (:61), teste 3 como integração handler+banco (:66), teste 4 com `rid` não numérico (:67). |

**Restam apenas BAIXA-R2 no total** — detalhadas por plano abaixo; nenhuma impede implementar fielmente o §16 detalhado, e nenhuma é ALTA/MÉDIA remanescente.

## 1. Documentais (itens 1–8): ver tabela — todos ENCERRADOS

Conferidos por leitura direta + greps (`probe_reteste` e varredura §00–§16): nenhuma contradição nova introduzida pelas reescritas nesses pontos. Únicos resíduos documentais do pacote inteiro: **BAIXA-R2-01** (§14 F-04b stale, item 10) e **BAIXA-R2-02** (§13:39 “não há aligner decidido” × decisão por segmento de §14:56).

## 2. Plano B novo — ALTA-01 fecha; caminhos restantes mapeados

O redesenho fecha a ALTA-01 **por construção**, e o reteste conferiu os leitores reais de `marketing_semanas` no código:

- **Segunda encerrada (nunca futura):** candidatos a partir de segunda-atual−7d para trás; peça avulsa tem `data` ≤ segunda+5 ≤ hoje−2 — nunca disputa a semana atual nem “próximas peças” (queries de dashboard filtram `data >= hoje`, `marketing_ia.py:3686`). A segunda ocupada pelo contêiner é uma segunda **sem linha** no passado: nenhuma semana real futura pode ser bloqueada silenciosamente.
- **`gerar_semana_automatica`:** o teste exigido (§16.3, testes de regressão) — `hoje=<segunda do contêiner>` → erro/conflito explícito, nunca devolve o contêiner — é o comportamento certo e implementável (a query `:2281` passa a selecionar `avulsa`/`status` e o ramo `:2288-2297` ganha o desvio explícito). Bloquear para sempre a geração retroativa daquela segunda é trade-off **declarado**, não corrupção silenciosa.
- **`reservar_semana`/`gerar_semana`/`iniciar_geracao_semana`:** todos passam pelo `reservar_semana` (`:2140,2146`) — recusa única em `avulsa=1` cobre os três caminhos ✓. `criar_semana` na mesma segunda continua `ConflitoMarketing` pelo `UNIQUE` (`:681`) — explícito ✓.
- **`listar_semanas` (exclui default), `obter_semana_atual` e snapshot (`:1183-1189`):** desenho declara `avulsa=0` nos três; leitores restantes (`obter_semana` por id, JOINs por peça em editar/aprovar/reservar-render `:1566,2388,2431,2526`, rev. de conteúdo `:808`) são **por peça/id** — a peça avulsa precisa deles para aprovar/renderizar a jusante, então incluí-los é correto, não vazamento. Satélites deprecados que leem `marketing_semanas` seguem mortos (§02) — fora do desenho, corretamente.
- **`mes_id` pela data:** executado (`probe_reteste.txt` §B): trimestre existente sem o mês completa **sem LLM** (`gerar_planejamento_inicial` ramo `:869-875`); `listar_semanas` passa a exibir mês/ano corretos. Resíduo **BAIXA-R2-07:** para candidato em trimestre **inexistente** (retrocesso longo), `gerar_planejamento_inicial(candidate)` tenta 1 chamada LLM estratégica (provado com mock: `chamar_json` chamado 1×, fallback local cria o trimestre 2021) — custo/efeito colateral não declarados em §16.3. Recomendado na implementação: lookup-only + erro explícito, ou declarar a chamada. Não corrompe (o `mes_id` sai certo nos dois ramos).
- **Exaustão do loop (260 tentativas):** comportamento não declarado (BAIXA-R2-08) — especificar `ErroMarketing` explícito ao esgotar.
- **Snapshot sem teste:** §16.3 declara o filtro no snapshot, mas a lista de testes não o asserta (BAIXA-R2-09) — incluir 1 assert (`_snapshot_planejamento` ignora contêiner como “semana atual do trimestre”).
- **Dia/concorrência:** retry por `IntegrityError` cobre a semana; para o `dia`, o helper com `ON CONFLICT DO UPDATE` (extraído de `_gerar_pecas:2087`) faria a 2ª tarefa concorrente **sobrescrever** silenciosamente em vez de falhar — mitigar com INSERT puro no ramo criação (guardado pelo check de status no ramo correção) (BAIXA-R2-10).
- **KPIs:** contadores de dashboard contam peças avulsas em `total_pecas` etc. (`:3679-3690`) — distorção menor, declarar ou filtrar `avulsa=0` (BAIXA-R2-11).
- `_teto_e_registro_nucleo` preservado nos dois ramos ✓ (§16.3 item 2, com mock assert nos testes); `_esperar_status` sai só no ramo síncrono ✓ (sem timeout de etapa no executor, `:1804-1816`); `pesquisa_json`+`permitidas` ✓; `estilo∈TIPOS_ESTILO` com fallback ✓; correção separada brief×semana com guarda `status∈(rascunho,erro)` ✓; falha de copy sem linha parcial declarada ✓.

## 3. Plano C novo — implementável; aceite consistente

- **Guarda anti-LLM:** reordenar os ramos dentro de `roteiro_pronto` (antes do early-return dependente de `dsl_v2`, `:1045,1089`) fecha o fallthrough provado na rodada 1 sem tocar o caminho LLM dos modos normais ✓.
- **Atomicidade:** gravar (plano, DSL) só se válida muda o normal (hoje vaza plano novo, `:1012,1030`) — é mudança declarada com teste (i) `roteiro_json` inalterado; `ajustar_cena_ao_perfil` com `ValueError` capturado → lacuna ✓ (`marketing_motion.py:891-893`). `_avatar_config` chega aos handlers (setada `:906-908`, persistida no `roteiro_json` via `_gravar_roteiro_peca:836-840`) ✓.
- **Short-circuit:** implementável no ponto real — clones de correção carregam `correcoes_da_revisao` nos parâmetros (`especialistas_tarefas.py:603-606`) e a escalada existente já cancela pendentes ao resolver (`:446-449`) e pausa a tarefa (`:586-595` + loop). Resíduo **BAIXA-R2-12:** o predicado “etapa de correção” não está definido no plano (recomendado: qualquer etapa com `correcoes_da_revisao` **ou** retornando a flag já na 1ª passagem do Motion — hoje, só-clone ainda queima 1 rodada); e o produtor “cancelado pela escalada” só se cancela na resolução humana — até lá está pendente/pausado, que é o comportamento do mecanismo reusado ✓ (precisar apenas na redação do aceite).
- **Aceite:** “escalada legível pré-render, produtor não executa” é **consistente** com o raise mantido como backstop (§16.4 item 5) ✓. Fixture de safe-zone por clamp substitui o zoom fracionário ✓ (testes i–v, §16.4:111).
- **PERSISTE (BAIXA-R2-01):** §14 F-04b não acompanhou — manter §14 como sumário exige sincronizar a entrada (atomicidade nos dois modos + arquivo `especialistas_tarefas.py`).

## 4. F-13 novo — método executável; escopo honesto (com 2 ressalvas BAIXA)

- **Executado** (`probe_reteste.txt` §F-13, detector real `_medir_drift_legenda`): WAV sintético 24 kHz com bursts em 1,0/3,0/5,0 s e estimativas +0,10 s → `segmentos_medidos=3, mediana=-0,11, maximo_abs=0,11` (≤0,15 ✓, granularidade da janela de 20 ms); segmento contínuo cai em `continuo_sem_onset=1` → cobertura declarável (i) ✓. O aceite (ii) é portanto **mensurável** com o detector existente sobre goldens com pausas.
- **Honestidade:** §14:56-57 não promete palavra-a-palavra (rejeita a promessa anterior explicitamente), escopo por segmento + peso intra-segmento; §08:13/26 já dizia que onset não cobre fala contínua e que “palavra a palavra” não pode ser afirmado; §12:23 PARCIAL inalterado ✓.
- **BAIXA-R2-02:** §13:39 “não há aligner decidido” está stale frente à decisão registrada em §14 — atualizar a frase.
- **BAIXA-R2-03:** declarar que (ii) mede desvio **estimador×detector** nos ancorados (pré-âncora); pós-âncora o drift zera por construção (detector é a referência operacional, não verdade independente) — com essa frase, o aceite fica epistemicamente honesto.

## 5. Plano D novo — deadlock resolvido no desenho; ownership fecha por caminho

Simulação da semântica proposta (`probe_reteste.txt` §D): detentor externo + `lock_adquirido=True` renderiza e **mantém** o lock; `False` dentro do detentor → recusa (comportamento atual provado na rodada 1); após liberar, `False` adquire/libera ✓. Ownership por caminho com o desenho §16.5:

| Caminho | Quem adquire | Quem usa | Quem libera |
|---|---|---|---|
| UI `iniciar_renderizacao` (legado ou desvio) | Thread do request (`:2891`) | `_executar_renderizacao` na thread; desvio chama compositor com `lock_adquirido=True` | `finally` do `_executar` (`:2886`) — **exige** que o `finally` interno de `renderizar_roteiro` (`:470`) também seja pulado com `True` (BAIXA-R2-04: o texto diz “não tenta readquirir”, explicitar “não libera”) |
| Produtor workflow (bypass declarado) | `renderizar_roteiro` (`False`, default) | Chamador síncrono, mesmo stack | `finally` interno (`:470`) ✓ |
| Personalizado selado | `criar_video_personalizado` (`:336`, mesmo objeto via alias) | `_processar_personalizado` legado | `finally` do `_processar` (`:316`) ✓ — selado mas **participa** do lock único (correto; declarar 1 frase) |

- **Import/alias:** a justificativa do plano (“`marketing_ia` já importa `marketing_producao` preguiçosamente”) está **errada** — grep = 0 imports; quem importa lazy é `especialistas_execucao.py:1184`. Verificado que a cadeia de `marketing_producao` (motion/dsl/resolver/compositor/audio) **não importa `marketing_ia`** → alias por importação no topo é viável sem ciclo, mas exige teste de import no aceite (BAIXA-R2-05).
- **Gate de silêncio × F-13:** desvio da UI trata `metodo_audio` “silencio*” com narração planejada como erro já no passo 2; flip do default só após F-13 (que vira a fonte: TTS falho = erro no compositor) ou com o gate provado (§16.5 passo 4) ✓ consistente. O produtor do workflow segue sem o gate até o F-13 — comportamento pré-existente (G-10), não agravado pela convergência; declarar explicitamente (BAIXA-R2-06, junto da promoção de `conferencia` no `_executar` do desvio, hoje só declarada para o `_h_mkt_produtor`).
- **Touchpoints:** tabela §16.5 agora cobre locks, `on_progress`, validação do MP4 nos dois caminhos, semânticas de falha/conclusão por entrada, preview com helper compartilhado **sem** “fiel por construção”, satélites mortos (incl. a 3ª TRAVA em `marketing_copywriter.py:36`) e avatar com timing de config qualificado ✓. Nenhum touchpoint faltante encontrado além dos BAIXA acima.

## Testes deste reteste

| Teste/sonda | Comando/artefato | Resultado |
|---|---|---|
| F-13 método do aceite (ii) | `probe_reteste.py` §F-13 (`_medir_drift_legenda` real, WAV sintético) | Medido: mediana −0,11 s (abs 0,11 ≤ 0,15); contínuo → `continuo_sem_onset`; cobertura declarável |
| Plano B `mes_id` retrospectivo | `probe_reteste.py` §B (SQLite temp, `chamar_json` mockado) | Trimestre existente: completa mês **sem** LLM; inexistente: 1 tentativa LLM mock → fallback local (BAIXA-R2-07) |
| Plano D lock/`lock_adquirido` + imports | `probe_reteste.py` §D + greps | Semântica simulada fecha nos 3 caminhos; assinatura atual sem o param (plano, não implementado); cadeia sem ciclo marketing_ia↔producao |
| Pytest focado (existente, inalterado) | `pytest_especialistas_reteste.txt` / `pytest_engine_reteste.txt` | **1 passed** / **5 passed** (mesmos resultados da rodada 1; código não mudou) |

Sem staging, sem browser (sem mudança de código/UI — não aplicável), sem suíte completa (fora do escopo documental). Produção 25000 não acessada.

## Veredito do reteste

**APROVADO COM RESSALVAS.** Itens 1–9, 11–13 **ENCERRADOS**; item 10 **ENCERRADO no desenho §16.4** com resíduo documental BAIXA em §14. A **ALTA-01 está fechada por construção** (segunda encerrada + flag reconhecida nos leitores certos), as quatro MÉDIA viraram desenho implementável com aceites consistentes, e o que resta é uma lista curta de **BAIXA-R2-01…12** (frases stale em §13/§14, declarações de custo/teste/atomicidade/lock-release/promotion a explicitar na tarefa de implementação) — nenhuma bloqueia implementar fielmente o §16. Recomendo registrar as BAIXA-R2 como notas obrigatórias da missão de implementação e sincronizar §13:39/§14 F-04b antes dela.
