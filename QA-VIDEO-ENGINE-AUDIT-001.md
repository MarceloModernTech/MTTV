# QA-VIDEO-ENGINE-AUDIT-001 — Auditoria independente do relatório `docs/VIDEO_ENGINE_AUDIT/` (§00–§15)

- **Objeto:** relatório de auditoria do Video Engine (§00–§14; §15 pendente por desenho) + evidências em `docs/marketing/video-engine/implementation/evidence/video-engine-audit/` (MP4s/frames A–D, logs do fluxo normal, screenshots UI) + tarefa normal `7e3a8f3037cb439888b0909f0e8a1ec8` e peças 9/13/14/15 no staging.
- **Veredito: APROVADO COM RESSALVAS** — as teses centrais (G-01 briefing ignorado, G-02 revisor lê peça errada, dois renderizadores, transições/trilha/visão/paleta mortos no caminho novo) **confirmam-se com evidência própria**; há erros de classificação pontuais (matriz §12), omissões de caminhos reais e lacunas de roadmap que o autor deve incorporar (§ “Correções exigidas ao autor”). Nenhuma falha **crítica/alta**; as correções são localizadas e não invertem as conclusões.
- **Ambiente:** staging `192.168.2.100:25001` somente leitura (health + login de autenticação + GETs). **Produção 25000 não acessada** (nem health). Nenhuma tarefa nova, render novo, aprovação ou chamada paga por esta auditoria. Nenhum código de produção alterado; nenhum documento auditado alterado.
- **Evidências próprias:** `docs/qa/evidence/QA-VIDEO-ENGINE-AUDIT-001/` (sondas `probe_staging.py`, `probe_code.py`, `probe_g02.py`, `probe_wobble.py`, `probe_procedurais.py`, `probe_mp4.py`, `probe_transitions.py`, `probe_preview.py`, `probe_logs.py`, saídas `.txt/.json`, `tarefa_7e3a8f30_raw.json`, storyboards/diagnósticos das peças 9/13/14/15, previews GET, frames de fronteira, `prisma_home.html`, resultados pytest focados).

## Resumo por pergunta da missão

| # | Pergunta | Resposta curta |
|---|---|---|
| 1 | G-01 fecha? Há caminho pedido→roteiro subestimado? | **Fecha** para o workflow `marketing_video` normal. **Subestima escopo na matriz/resumo:** pedido dirige o roteiro no personalizado (texto verbatim e roteiro-ia, também via Assistente) e no semanal por tema — §03.3 cita, §12/§00 não qualifcam. Storyteller **não** é esse caminho. |
| 2 | G-02 fecha? Mascaramento `roteiro_pronto`? | **Fecha integralmente** (banco via API + código + reprodução). Mascaramento correto. Bônus: o teste existente perpetua o bug. |
| 3 | Matriz §12: linhas ATENDE sólidas? | 4/6 sólidas (cenários multicamada, avatar, narração, custo). **Tipografia ATENDE otimista** (→PARCIAL; contradiz §05). Safe zones sustentável, evidência citada errada. Briefing NÃO ATENDE correto só com escopo. |
| 4 | Auditoria visual §10 justa? | Notas A–D (ATENDE PARCIALMENTE) **corretas**; as 3 ressalvas confirmam-se nos frames. Wording de D generoso; B tem colisão texto×ferramentas não citada. Logs conferem. |
| 5 | Tools §05 amostragem? | Classificações conferem nas amostras sondadas (transições, trilha, timestamps, wobble, visão default, 49 procedurais, 4 receitas). Omite `filtro_ducking_loudnorm` órfão. |
| 6 | Prisma §11 fiel à página pública? | **Sim, substancialmente** (fetch HTML próprio: 8 funções literais, pastas, ElevenLabs/local, ajuste). Omite que a tela de edição demo é “representação”, como a própria página declara. |
| 7 | Roadmap §14 ataca causas-raiz? | Maioria sim. **G-08 sem iniciativa**; F-13 sem decisão de aligner (whisper desligado); ordem contradiz dependência F-05→F-04; F-16 depende de F-14 sem declarar; F-03/F-07 ambíguo. |

---

## 1. G-01 — Briefing ignorado (reconstrução própria)

**Caminho real (código):**
- Builder do fluxo normal: o Roteirista é criado só com `depende_de=[ord_estrat]` e **sem parâmetros** (`api/especialistas_execucao.py:1878-1879`).
- Handler `_h_mkt_roteiro_direcao` (`especialistas_execucao.py:698-729`): não lê `entrada_de`, `tema` nem `pedido` da tarefa; chama `marketing_ia.gerar_semana_automatica(abrir, por=por)` (linha 711) ou, em correção, `iniciar_geracao_semana` da semana anterior (709). O brief do Estrategista (saída da etapa 3) não tem consumidor.
- `gerar_semana_automatica` (`api/marketing_ia.py:2256-2306`): se a semana da segunda já existe gerada/parcial, devolve a existente (2288-2297); se não existe, escolhe tema por `_escolher_tema_semana(pesquisa, mês, trimestre)` (2300) — feriados/fontes/foco do mês, **nunca o pedido da tarefa**.

**Evidência própria (GET staging, `tarefa_7e3a8f30_raw.json`):** tarefa com `pedido`/`tema` de Natal; etapa 4 (`mkt_roteiro_direcao`) com `parametros={}`, saída `semana_id=3, tema="CPUs AMD Zen 6…"`, peças 7/8/9/13/14/15 reaproveitadas; etapas 5–7 operam sobre a peça 9 (`aprovada`). Estrategista (ordem 3) produziu brief de promoções de Natal — sem consumidor. Analista (ordem 2) citou “pesquisa da Nielsen, 70%” sem fonte consultada (etapa 1: `fontes_consultadas: 0`). Tudo confere com §03.2.

**Caminhos em que o pedido/tema REALMENTE dirige o roteiro — o relatório subestima ou omite?**

1. **Vídeo personalizado (UI Produção e Assistente):** texto do usuário vira cenas por parágrafo **verbatim** (`api/marketing_personalizado.py:199-248`), ou pedido livre vira roteiro via `gerar_roteiro_ia` (417-453; endpoint `main.py:4147-4149`), executado também pelo chat do Assistente (`web/src/AssistantOrderChat.tsx:1130-1131`). §02 (porta D) e §03.3 citam o personalizado, mas a linha §12 “Briefing → roteiro sob medida — NÃO ATENDE” e o §00 não escopam a afirmação ao workflow do Gestor. **Omissão de escopo (MÉDIA-06).**
2. **Planejamento semanal:** tema definido a montante (conversa de trimestre/mês) → `executar_semana` → `gerar_plano_semanal(pesquisa, semana["tema"], …)` (`marketing_ia.py:2203`) → `_gerar_pecas`/`_mensagem_copy` (2064-2066). §03.3 reconhece (“único caminho em que um tema escolhido a montante realmente vira roteiro”). Correto, mas a matriz não registra que a promessa funciona **nessa porta**.
3. **`ajustar_peca` (backend):** existe reescrita de peça por linguagem natural — ver MÉDIA-01. O relatório a ignora por completo.
4. **Storyteller satélite NÃO é caminho pedido→roteiro:** `gerar_roteiro_peca` recebe peça já aprovada e usa `objetivo=linha["titulo"]` (`api/marketing_storyteller.py:490-538`) — o “objetivo” é o título da peça preexistente. E suas queries juntam `marketing_semanais` (503-505, 519), tabela **sem nenhum `CREATE` no repo** (o núcleo usa `marketing_semanas`). Estática indica rota quebrada/não comprovada; não executei o POST (LLM pago + escrita fora do escopo). §02 (“storyteller/produtor ainda expõem endpoints de peça avulsa”) é enganoso — ver BAIXA-01.

**Conclusão Q1:** G-01 está provado para o fluxo normal auditado; o relatório erra por amplitude (matriz sem escopo), não por tese.

## 2. G-02 — Revisor AV lê a peça errada (ID × ordem)

**Fecha integralmente.** Evidência própria:

- **Banco (GET tarefa):** produtor = ordem 11, `id=565`, saída `peca_id=9` (`peca-9-camadas.mp4`); revisor ordem 12 com `revisa_etapa=565` e saída `{"decisao":"aprovada","peca_id":13}`. Exatamente o §13 G-02.
- **Código:** `criar_tarefa` converte `revisa_ordem`(builder) → `revisa_etapa`=**ID** (`especialistas_tarefas.py:241-248`). `_dep(ctx, ordem)` (`especialistas_execucao.py:295-302`) resolve `ordens[ordem]→id→saidas[str(id)]`. `_peca_id_do_produtor` (1230-1235) faz `_dep(ctx, int(revisa_etapa))` tratando **ID como ordem** → `ordens.get(565)=None` → `{}` → 0. Fallback em `_h_mkt_rev_av` (1240) → `_peca_id(ctx, roteiro_de=4)` (760-794) → primeira peça elegível **pós-render**: a 9 saiu da lista (`renderizada`), a próxima elegível é a 13 (`aprovada`).
- **Reprodução executada** (`probe_g02.py`): com o contrato real (`revisa_etapa=565, ordens={11:565}`) `_peca_id_do_produtor=0`; com o contrato do teste existente retorna 9. Ou seja, **`tests/test_especialistas.py:777-782` perpetua o bug**: passa `revisa_etapa=11` fingindo ser ordem (com `ordens={11:501}`) e aprova o comportamento errado. O relatório não cita esse teste; F-02 deve corrigi-lo para `revisa_etapa=<id>`.
- **Mascaramento no `roteiro_pronto` correto:** builder passa `peca_id` explícito ao revisor (`especialistas_execucao.py:1860-1863`); `_peca_id_do_produtor` retorna 0 e `_peca_id` honra `params["peca_id"]` primeiro (762-763). Nos A–D o revisor leu a peça certa **apesar** do bug.

## 3. Matriz §12 — ataque às linhas ATENDE (e às omissões)

Definição do próprio §12: ATENDE = “comprovado em fluxo real”. Ataque linha a linha:

| Linha §12 | Estado do relatório | Prova real encontrada por esta auditoria | Juízo |
|---|---|---|---|
| Cenários multicamada/profundidade | ATENDE | Frames A–D: receitas com 4–5 peças/cena, proveniência `receita_ambiente` no log da tarefa normal (`ambiente-01-nuvens`…, sonda `probe_logs.py`). Ressalva: metade inferior de B/D é fundo escuro vazio — “profundidade” é mais fraca em B/D que em A. | **ATENDE sustentável** (com a ressalva já declarada). |
| Tipografia expressiva | ATENDE | Frames provam **legibilidade** dos impactos. Mas os storyboards A–D (GET peças 13/14/15/9) têm camadas de texto só `impacto-1/2` com `fonte=None` (fallback), sem manchete/CTA/legenda expressiva exercitados; e §05 classifica a mesma tool como **Parcial**. | **Otimista demais → ATENDE PARCIALMENTE (MÉDIA-02).** |
| Avatar oficial | ATENDE | 16/16 cenas A–D com poses oficiais; log da tarefa normal: proveniência `referencia_oficial` + sha256 do PNG. | **ATENDE.** |
| Narração integrada | ATENDE | Logs A–D e tarefa normal: `metodo_audio=tts:fish-audio/s3-pro` em 16/16 + 4/4 cenas. Ressalva G-10 (silêncio aprovado em falha) está declarada na própria linha. | **ATENDE** (condicional à política G-10 já anotada). |
| Safe zones | ATENDE | Validador duro aborta o render (`marketing_producao.py:360-362`) e os 4 MP4s passaram; conferente de render aprovou (logs). Mas a evidência citada — “Motion QA aprovou A–D” — **não está na pasta de evidências** (só há `conferencia` do log de produção). | **Sustentável, evidência citada errada (BAIXA-08).** |
| Custo governado | ATENDE | Tarefa normal debitou ΔUS$ 0,0235 (log USO antes/depois) dentro dos tetos; guardas provadas nos checkpoints anteriores citados. | **ATENDE.** |
| Briefing → roteiro | NÃO ATENDE | Verdade só no workflow do Gestor; personalizado e semanal têm pedido→texto (§1 acima). | **Escopar a linha (MÉDIA-06).** |
| Ajuste em linguagem natural | NÃO IMPLEMENTADO | Existe backend `ajustar_peca` (ver abaixo) sem UI/teste/prova em MP4. | **Errado → NÃO COMPROVADO/PARCIAL backend (MÉDIA-01).** |
| Preview fiel (implícita nas linhas Continuidade/Preview) | PARCIAL | Preview GET peça13/cena3 (sonda própria) tem mesma composição do frame do MP4 (diff médio ~11/255; diferença = instante/câmera). Divergências de §07.2 conferem no código. | **PARCIAL correto.** |
| Paleta consumida | NÃO ATENDE | `paleta/hierarquia/tipografia_*` só no schema (`marketing_dsl.py:482-488`); grep em `marketing_motion.py`/`marketing_producao.py`/`marketing_compositor.py`: zero consumo. | **Correto.** |
| Transições | NÃO ATENDE (compositor) | `transicao_saida`: escrita em `marketing_dsl.py:799`, única leitura é volta v1 (840/856). MP4 D: diff entre quadros consecutivos salta 49,2 **num único frame** na fronteira 18,29 s (vizinhos ~2–6) — corte seco, sem rampa. | **Correto, provado em MP4.** |
| Trilha | NÃO ATENDE | Sem BGM em nenhum MP4 (streams AAC só voz+SFX); `trilha_resolvida` sem chamador (grep: só definição). | **Correto.** |

**MÉDIA-01 — “Ajuste em linguagem natural NÃO IMPLEMENTADO” é falso no backend.** `POST /api/marketing/peca/ajustar` (`api/main.py:3976-3978`) chama `marketing_ia.ajustar_peca` (`marketing_ia.py:3782-3846`), que reescreve a peça inteira (título/descrição/narração/cenas) via LLM a partir de feedback NL e volta a peça a `rascunho`. Não encontrei chamador em `web/src` nem teste em `tests/` (grep zero), e a função substitui `roteiro_json` só pela resposta de copy (perde `plano_visual`/`dsl_v2` refinados). Classificação honesta: **PARCIAL/NÃO COMPROVADO (backend sem UI, granularidade peça inteira, sem prova em fluxo)**. Consequência: §09.4 (“conversa … sem escrita”), §00 linha 19 e a linha §12 estão errados; e o F-15 deveria **estender** esse endpoint (preservando plano/DSL), não nascer do zero.

**MÉDIA-02 — Tipografia ATENDE.** Ver tabela. Agrava: §05.18 classifica Typography como **Parcial** (“sem ajuste automático…”), §12 promove a mesma capacidade a ATENDE sem evidência nova. O que os MP4s provam é legibilidade de impacto dentro da safe zone — não “tipografia expressiva por papel com fontes da marca” (critério §01.17).

## 4. Auditoria visual §10 — inspeção própria dos frames/MP4s

Método: li eu mesmo os 20 frames fornecidos (A–D × cena1_acao + cena1–4_meio), rodei ffmpeg sobre os 4 MP4s (`probe_mp4.py`) e um detector de fronteira temporal (`probe_transitions.py`).

- **Metadados:** os 4 MP4s são 1080×1920, h264, 24 fps, AAC mono 96 kHz. Durações ffmpeg: A 25,50 s; B 20,30 s; C 18,70 s; D 23,92 s (§10 registra B 20,2 / C 18,6 — diferença ~0,1 s de cauda/container; **BAIXA-05**).
- **Logs (banco via API + `logs-abcd.log`):** LUFS I/TP de §10 conferem (A −15,65/−1,07; B −15,46/−0,74; C −15,44/−1,15; D −15,22/−0,10); `metodo_audio` TTS pago em todas as cenas; drift com mediana ≤0,11 s **mas medido em apenas 1–2 de 3–5 segmentos/cena** (`continuo_sem_onset` majoritário) — a honestidade de §08.2 está correta; proveniência por camada e por receita presente no log da tarefa normal.
- **As 3 ressalvas confirmam-se:**
  1. *Elemento × avatar:* A/cena2 (avatar atrás do presente vermelho), B/cena2–3 (avatar sobre placa-mãe/SSD), C/cena1/cena4 (avatar dentro da vitrine/vaso), D idêntico a B. ✔
  2. *Luminária × texto:* A/cena3 — a luminária cobre a pontuação final de “Boas festas!”. ✔
  3. *Crops de zoom:* A/cena4 (estrela gigante cortada), B e D/cena4 (monitor ocupa o quadro), C/cena4 (recorte extremo). ✔
- **Notas A–D:** nenhuma avaliação numérica é dada no relatório (só ATENDE PARCIALMENTE por teste) e **essa nota está justa** nos 4 casos; o fundo detalhado de A não se repete em B/D (terço inferior escuro/vazio), o que o texto de B/D subestima levemente.
- **Generosidades/lacunas do §10:**
  - **D-storytelling “compreensível só pelos frames” (§10.35) é generoso.** O arco se sustenta pelos **textos** (“Lento” → “Na bancada” → “Voando/Rápido” → “Pronto”); visualmente a cena 1 não mostra um “notebook cansado” reconhecível — o elemento `problema` é o sprite `notebook(limpo=False)` (`marketing_compositor.py:1146-1147`), visualmente uma segunda tela sobre o monitor da receita; e o “final feliz” é texto sobre o monitor em zoom recortado. Começo/meio/fim parcial — a linha §12 (PARCIAL) está certa, a frase de §10 deve ser suavizada (**BAIXA-03**).
  - B/cena2: as ferramentas cruzam e cobrem parcialmente o texto “Na bancada” — colisão texto×elemento não citada (o relatório cita só avatar×placa-mãe). A/cena1: impacto sobre o sofá (legível, mas sobreposto). Mesma direção das ressalvas, só precisão.

## 5. Tools §05 — amostragem contra o código

| Alegação §05/§13 | Verificação própria | Resultado |
|---|---|---|
| Transições não consumidas no compositor | grep `transicao_saida` em `api/`: só `marketing_dsl.py:799` (escrita) e 840/856 (volta v1). Produtor concatena segmentos com `-c:v copy` (`marketing_producao.py:451-459`). + diff de fronteira no MP4 D. | **Confirmado.** |
| `trilha_resolvida` sem consumidor | grep: apenas definição (`marketing_audio.py:87`) + teste (`tests/test_marketing_video_engine.py:993-997`). | **Confirmado.** |
| `timestamps_por_palavra` sem chamador | grep em `api/`: definição + uso interno por `ancorar_evento` (75-83); nenhum chamador em produção. Produção usa `_segmentos_legenda` próprio (`marketing_producao.py:383`). | **Confirmado.** |
| `wobble` inválido | Sonda executada (`probe_wobble.py`): `expandir_preset_animacao("wobble")` → `validar_cena_v2` = `(False, ["camadas[6].animacoes[1].tipo: 'wobble' fora do catálogo …"])`; e `estado_em_tempo` executa wobble (rotação muda entre t=0,3 e 0,45). | **Confirmado exatamente.** |
| Visão desligada por padrão nos dois builders | `bool(params.get("visao_habilitada"))` nos builders normal (1906) e `roteiro_pronto` (1863); tarefa real: etapa 12 com `visao_habilitada=false`, `descricoes_visao=[]`. | **Confirmado.** |
| 49 procedurais | `len(PROCEDURAIS)=49`; sonda: 49/49 com sprite no compositor, 48 hashes distintos (`problema`≡`notebook`, alias intencional, `marketing_compositor.py:1146-1147,1193-1194`). | **Confirmado (com alias).** |
| 4 receitas | `_RECEITAS_CENARIO` (`marketing_motion.py:447-475`): `sala-natal`, `bancada-tech`, `loja`, `conceitual`; `_camadas_receita` devolve `[]` fora delas (488-507). | **Confirmado.** |
| Paleta não consumida | Schema declara `paleta/hierarquia/tipografia_pretendida/paleta_id/tipografia_tema` (`marketing_dsl.py:482-488`); zero hits de consumo em motion/produção/compositor (probe de grep). | **Confirmado.** |

- **BAIXA-02:** §05 omite duas tools órfãs do mesmo arquivo: `filtro_ducking_loudnorm` (`marketing_audio.py:120-139`, pronto, sem chamador em `api/`, só teste) e `parametros_voz_fish` (147-154, também sem chamador; §08.1 o cita como se integrado). O F-12 deveria citar o wiring desses dois, não só de `trilha_resolvida`.

## 6. Prisma §11 — fetch próprio

Baixei `https://prisma.alansantos.net/` (HTML salvo em evidência) e conferi as afirmações literais:
- Loop NL (“Você descreve o vídeo; o Prisma escreve o roteiro, anima, narra…”), timeline em etapas nomeadas (régua roteiro→corte→animação→som→export **e** passos Descreva→executa→revise/exporte), **“8 funções” literais** no painel (01 Roteiro … 08 Renderização MP4 9:16 ou 16:9), edição de gravações/brutos com antes/depois, voz clonada com alternativa local/ElevenLabs, marca salva uma vez, pastas `0-marcas/1-brutos/2-minha-voz/4-estilos/6-prontos`, entrega local no Claude Code/Codex (não SaaS) — **tudo presente na página**.
- **BAIXA-04:** a própria página declara na nota do demo *“A tela do editor é uma representação; o vídeo final é real”*. O §11 cita o ajuste “deixa a música mais baixa” sem essa ressalva — é uma ilustração encenada do fluxo, não evidência de uso real. Uma frase corrige.
- Nenhuma extrapolação indevida sobre implementação interna foi encontrada; as comparações de §11.2–11.4 são juízos apresentados como comparação, com lastro nas afirmações públicas.

## 7. Roadmap §14 — cada iniciativa ataca a causa que cita?

| G | Iniciativa | Julgamento |
|---|---|---|
| G-01 | F-01 | Ataca a raiz (handler consome brief + peça sob medida). **Lacunas:** não corrige o builder — Estrategista recebe só `params.tema` (`especialistas_execucao.py:1876`); com UI, “Instruções” (pedido) sem campo Tema deixa o brief nascer do fallback do Analista. E a dependência “F-02 primeiro” é preferível, não bloqueante (paralelável). |
| G-02 | F-02 | Correta e mínima (usar ID). Deve incluir corrigir o teste que perpetua o bug (`tests/test_especialistas.py:777`). |
| G-03 | F-03 (+F-07) | Direção certa, mas **“F-07 pode vir junto” é ambíguo**: migrar a UI ao compositor sem transições troca uma divergência por regressão (o legado tem transições de **entrada** com máscaras, `marketing_video.py:2403-2406`). F-03 também subestima os touchpoints: `_TrabalhoRender` não tem campo renderizador/plano (`marketing_ia.py:2576-2591`), `_reservar_renderizacao` valida cenas v1 (2548) e `_executar_renderizacao` é legado puro (2859). |
| G-04 | F-05 + F-06 (+F-08) | Atacam (posicional, paleta consumida, ambiente como composição). F-05 declara depender de F-04, mas a “ordem de ataque” (§14:77) joga F-04 para a consolidação final, **depois** de F-05/F-06 — contradição interna. |
| G-05 | F-16 | Ataca (visão ligada + gate semântico). Dependência omitida: o texto promete “correção/regeneração da cena via F-14”, mas F-14 não está nas Dependências. |
| G-06 | F-07 | Ataca, com a ressalva de desenho: legado faz máscara de entrada, não xfade entre segmentos; xfade por overlap alteraria durações/drift (o aceite diz “inalterados” sem explicitar a técnica). |
| G-07 (+G-10) | F-13 (+F-09) | **Incompleta (MÉDIA-04):** `timestamps_por_palavra` hoje cai no mesmo peso-falado (fallback, `marketing_audio.py:56-65`); alinhamento por WAV real exige env `NOVO_SIMT_ALINHAMENTO_WHISPER=1` + `faster-whisper` não instalado (docstring linhas 3-5). Sem decisão explícita de aligner, “sincronia real” não é entregue; e o aceite “drift medido ≥90%” mistura medir drift com alinhar. |
| G-08 | **—** | **Sem iniciativa (MÉDIA-03).** Evidência: no normal, DSL inválida não persiste (`especialistas_execucao.py:1014-1022`); no `roteiro_pronto`, persiste inválida (938-947) e motion/grafismo clonados são no-op (1045-1047, 1089-1091) → escalada inútil. §14 não tem item para política única/correção determinística. |
| G-09 | F-10 | Correta (incluir `wobble` no catálogo ou expandi-lo em keyframes). Nota: `arco` **não** vem de `expandir_preset_animacao` (retorna `[]`); é montado em `marketing_motion.py:590-601` — o teste parametrizado do F-10 precisa cobrir a montagem, não só o preset fn. |
| G-11 | F-04 | Ataca a fonte única; a observação empírica que o motivou veio de preparo externo (§02.3 admite) — o desenho (colunas × JSON) é o risco real, corretamentemirado. |
| G-12 | F-03/F-13/F-18 (parcial) | Nenhuma iniciativa de decomposição dos módulos-deus ou de aposentadoria das rotas satélite quebradas (§1.4); “converge depois” (F-13) deixa os três relógios. Aceitável como escopo, mas §13 não deve dizer que G-12 está “endereçado” sem qualificar. |
| G-13 | F-18 (fila) | Ataca. |

**Duplicações:** nenhuma iniciativa duplicada de forma inútil; F-15 duplicaria o `ajustar_peca` existente por desconhecimento (MÉDIA-01). **Ordem:** corrigir as dependências acima; F-02/F-10 como quick wins está certo.

---

## Falhas por severidade (síntese)

### Médio
- **MÉDIA-01** — §12/§09/§00: ajuste NL “NÃO IMPLEMENTADO” incorreto. `api/marketing_ia.py:3782-3846`, `api/main.py:3976-3978`; sem chamador UI nem teste; reescreve a peça inteira perdendo plano/DSL.
- **MÉDIA-02** — §12 Tipografia ATENDE otimista/inconsistente com §05 Parcial. Storyboards A–D: só `impacto-1/2`, `fonte=None`.
- **MÉDIA-03** — Roadmap §14 sem iniciativa para G-08 (`especialistas_execucao.py:938-947`, `1045-1047`, `1089-1091` vs `1014-1022`).
- **MÉDIA-04** — F-13 incompleta: aligner real desligado/sem dependência (`marketing_audio.py:3-5,36-65`); aceite confunde medição com alinhamento.
- **MÉDIA-05** — Dependências/ordem do roadmap contraditórias: F-05→F-04 vs ordem final; F-16→F-14 omitida; F-01 não corrige `tema≠pedido` no builder (`especialistas_execucao.py:1876`; `web/src/GestorIA.tsx:1206-1208`).
- **MÉDIA-06** — G-01 sem escopo na matriz/resumo: pedido→roteiro funciona no personalizado (verbatim/roteiro-ia; `marketing_personalizado.py:199-248,417-453`) e no semanal por tema (`marketing_ia.py:2203-2204`).

### Baixo
- **BAIXA-01** — §02 “storyteller/produtor expõem endpoints de peça avulsa” enganoso: objetivo = título de peça existente (`marketing_storyteller.py:532-533`), JOINs em `marketing_semanais` sem CREATE no repo (503-505,519). Rebaixar para “satélites deprecados, não comprovados (provavelmente quebrados)”.
- **BAIXA-02** — §05/§08 omitem `filtro_ducking_loudnorm` e `parametros_voz_fish` órfãos (`marketing_audio.py:120-139,147-154`).
- **BAIXA-03** — §10: D “só pelos frames” generoso (arco sustentado pelos textos; elemento `problema`≡`notebook(limpo=False)`, `marketing_compositor.py:1146-1147`); B/cena2 colisão ferramentas×texto não citada.
- **BAIXA-04** — §11 omite a nota da página: tela de edição do demo é representação.
- **BAIXA-05** — §10 durações B/C divergem ~0,1 s do `Duration` do ffmpeg (20,30/18,70 vs 20,2/18,6 registrados).
- **BAIXA-06** — F-03/F-07: legado tem transição de entrada por máscara (`marketing_video.py:2403-2406`), não xfade; fechar a ambiguidade “pode vir junto” (pré-requisito ou selo explícito) e listar touchpoints de `_TrabalhoRender`/reserva (`marketing_ia.py:2522-2591,2859`).
- **BAIXA-07** — G-02: teste existente perpetua o contrato errado (`tests/test_especialistas.py:772-782`); F-02 deve corrigi-lo.
- **BAIXA-08** — §12 Safe zones ATENDE: trocar evidência citada (“Motion QA aprovou A–D”, ausente da pasta) pelo validador duro de render (`marketing_producao.py:360-362`) + `conferencia` dos logs + testes de trajetória (QA-STAB-001).

## Correções exigidas ao autor (incorporar em §00–§14)

1. **§12/§09/§00 (MÉDIA-01):** reclassificar “Ajuste em linguagem natural” para **NÃO COMPROVADO/PARCIAL (backend)**, citando `ajustar_peca` (`marketing_ia.py:3782`, rota `main.py:3976`), ausência de UI/teste e perda de plano/DSL; ajustar §09.4 e a linha 19 do §00.
2. **§12 (MÉDIA-02):** Tipografia ATENDE → **ATENDE PARCIALMENTE**, alinhando com §05; evidência = legibilidade nos A–D (não papéis expressivos).
3. **§12/§00 (MÉDIA-06):** escopar Briefing→roteiro ao **workflow `marketing_video` (Gestor)**; registrar que personalizado e semanal têm pedido/tema → roteiro funcionais.
4. **§14 (MÉDIA-03):** criar iniciativa para G-08 (política única de DSL inválida + correção determinística/fail-fast no `roteiro_pronto`, encerrando clones no-op).
5. **§14 F-13 (MÉDIA-04):** explicitar o aligner (whisper com env+dependência **ou** ancoragem por onsets), custo/peso, e separar “drift medido” de “alinhamento”.
6. **§14 dependências/ordem (MÉDIA-05):** F-04 antes de F-05 (ou remover a dependência); declarar F-14 em F-16; incluir no F-01 a correção do builder (`tema` := `tema or pedido` para o Estrategista); F-02 paralelável ao F-01.
7. **§14 F-15 (MÉDIA-01):** reaproveitar/estender `ajustar_peca` preservando `plano_visual`/`dsl_v2`, em vez de handler novo do zero.
8. **§02 (BAIXA-01):** corrigir “peça avulsa” do storyteller/produtor; marcar como satélites deprecados não comprovados (tables legadas inexistentes no schema atual).
9. **§05/§08/F-12 (BAIXA-02):** inventariar `filtro_ducking_loudnorm` e `parametros_voz_fish` como órfãos; F-12 passa a citá-los.
10. **§10 (BAIXA-03/05):** suavizar D (“sustentado sobretudo pelos textos de impacto; cena 1 visualmente ambígua”); citar B/cena2 ferramentas×texto; padronizar durações pela fonte única (ffmpeg/ffprobe do arquivo).
11. **§11 (BAIXA-04):** uma frase — o demo de ajuste é ilustração declarada da página (“a tela do editor é uma representação”).
12. **§14 F-03/F-07 (BAIXA-06) e §13 G-02 (BAIXA-07):** fechar pré-requisito/selo de transições e touchpoints do `_TrabalhoRender`; registrar que `test_peca_id_do_produtor_tem_prioridade_sobre_elegibilidade` precisa ser corrigido no F-02. E **§12 Safe zones (BAIXA-08):** trocar a evidência citada.

## Testes executados por esta auditoria

| Teste/sonda | Comando/artefato | Resultado |
|---|---|---|
| Staging leitura (login + GETs) | `probe_staging.py` → `probe_staging_output.txt`, `tarefa_7e3a8f30_raw.json` | health 200; tarefa/etapas/peças conferidas (G-01/G-02) |
| G-02 reprodução | `probe_g02.py` | contrato real → 0; contrato do teste atual → 9 |
| Wobble ponta a ponta | `probe_wobble.py` | preset→montagem→`validar_cena_v2` rejeita; compositor executa |
| Contagens/catálogos | `probe_code.py`, `probe_procedurais.py` | 49/49 sprites (48 hashes, alias); 4 receitas; greps de consumidores |
| MP4s A–D | `probe_mp4.py` (ffmpeg) | streams/durações/hashes; frames 540×960 |
| Transição de fronteira (D) | `probe_transitions.py` + `transicao_D/` | spike único de diff (49,2) = corte seco |
| Preview × MP4 | `probe_preview.py` | GET preview 13/cena3 ≈ frame MP4 (diff ~11/255) |
| Prisma | fetch próprio `prisma_home.html` | afirmações literais conferidas (§6) |
| Pytest focado (existente) | `pytest tests/test_marketing_video_engine.py -k "preset or trilha or timestamp or ducking or transicao"` | **5 passed** |
| Pytest focado (existente) | `pytest tests/test_especialistas.py -k "peca_id_do_produtor or roteiro_direcao or roteiro_pronto"` | **1 passed** (o teste do bug, ver BAIXA-07) |

Suíte completa não rodada (fora do escopo de auditoria documental; os testes acima são os pertinentes às alegações amostrais). Nenhum teste foi alterado.

## Limitações

- Sem acesso direto ao banco/container do staging: leitura via API autenticada (GETs) + código do checkout local; a igualdade de versão local↔container é inferida pelo comportamento/logs idênticos ao código lido, não por hash de imagem.
- Rotas POST de storyteller/produtor satélite não exercitadas (geram LLM pago e escrita; proibidas nesta missão) — julgamento estático declarado.
- UI: inspecionei os screenshots fornecidos (2 de 7 em detalhe) e endpoints de preview/storyboard via GET; não naveguei com browser próprio.
- `ffprobe` não existe nesta máquina: usei o binário ffmpeg da wheel `imageio-ffmpeg` instalada em temp (`%TEMP%\opencode\qa-tools`, fora do repo) para `Duration`/streams — equivalente para os campos citados.
- Produção 25000: **não acessada** (mais estrito que o teto permitido de `GET /api/health`).

## Veredito

**APROVADO COM RESSALVAS.** O relatório está substancialmente correto nas causas-raiz e na maior parte das classificações — cometi verificação própria de G-01, G-02, transições, trilha, visão, paleta, contagens e MP4s, sem encontrar tese invertida. As ressalvas são as correções 1–12 acima (2 classificações da matriz a rebaixar/escopar, 1 iniciativa faltante, aligner do F-13 indefinido, dependências do roadmap a corrigir e precisões de §02/§10/§11). Após o autor incorporar as correções em §00–§14, o §15 pode registrar este veredito; não é necessário novo reteste de campo, apenas conferência documental das correções.
