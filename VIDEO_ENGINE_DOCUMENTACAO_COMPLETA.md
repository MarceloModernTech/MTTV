# Video Engine do SIMT — Documentação Completa e Consolidada

> **Documento único de consolidação do projeto.** Consolida, com verificação no código e nas evidências atuais, toda a evolução do motor audiovisual de marketing do S.I.M.T. Web: diagnóstico inicial, planejamento, implementação em fases, identidade pixel-art, validações visuais, auditorias independentes e pendências. Não substitui os documentos-fonte (listados na §16) — ele os resume com fidelidade, distinguindo sempre: **implementado**, **validado tecnicamente**, **aprovado visualmente** e **pendente de aprovação artística**.
>
> Data da consolidação: 2026-12-25 · Ambiente de referência: staging 25001. **Produção (25000) não foi promovida nem alterada em nenhuma etapa **desta evolução do Video Engine** (deploy histórico anterior do pacote de motion está fora deste escopo). Informações não confirmáveis estão marcadas como tal (§§11–12).

---

## 1. Visão geral do projeto

### 1.1 Objetivo
Transformar cada trecho da narração de um vídeo de marketing em **composição visual concreta** — objeto, ação e cenário reconhecíveis, animados e sincronizados — produzida por um pipeline de IA especializada com aprovação humana, identidade visual própria (pixel-art predominante) e custo controlado.

### 1.2 Problemas que motivaram a evolução (diagnóstico inicial, doc 01 do plano diretor)
- A "direção" de uma peça era um enum fechado por cena (`visual` + `direcao`, DSL v1): sem camadas, posições, keyframes ou profundidade — teto expressivo do contrato, não defeito pontual.
- **Sem biblioteca de assets**: 5 fotos locais num manifesto + busca web sem persistência/cache + ~23 desenhos procedurais por palavra-chave. Resultado: vídeos com slides de texto e gráficos genéricos silenciosos.
- **Sem plano visual**: motion/grafismo improvisavam o conceito cena a cena, sem Diretor de Arte.
- **Sem música licenciada, sem alinhamento por palavra, sem revisão semântica** dos vídeos.
- **Sem interface** para ver assets, storyboard ou diagnóstico; disco do servidor a 92% sem tetos.

### 1.3 Visão do produto final desejado
Vídeos verticais 1080×1920 "com cara de produção própria do SIMT": mundo pixel-art coerente (cenário em camadas, objetos e personagens animados), tipografia expressiva por papel, avatar do apresentador presente e falando, legendas sincronizadas à narração, composição respeitando as áreas seguras de TikTok/Reels/Shorts — tudo planejado por um Diretor de Arte de IA, resolvido por curadoria determinística de assets, executado por um compositor declarativo validado e revisado por conferentes automáticos antes da aprovação humana.

### 1.4 Público e finalidade
Vídeos curtos de marketing/assistência técnica da Modern Tech para redes sociais (verticais), gerados na Central de Especialistas do SIMT com gate humano de aprovação antes da renderização.

### 1.5 Princípios (permanentes)
1. **IA propõe dados; código valida.** A IA nunca escreve código executável: emite JSON contra schemas fechados, aplicado por funções determinísticas.
2. **Nada de genérico silencioso**: elemento sem recurso vira **lacuna registrada** no plano/storyboard — nunca um placeholder disfarçado de sucesso.
3. **Sem sistema paralelo**: um motor único de especialistas (37 papéis), um workflow, um renderer legado preservado como fallback e um compositor novo atrás de flag por peça.
4. **Staging-first**: tudo é desenvolvido/testado em staging (25001); produção (25000) só com autorização/janela próprias.
5. **Custo sob controle**: modelos baratos medidos por etapa; geração de imagem desligada por padrão com teto por peça; nada de gasto sem autorização.
6. **Evidência sobre narrativa**: cada afirmação relevante deste documento aponta para código, teste executado ou artefato arquivado.

---

## 2. Histórico completo da evolução

### 2.1 Situação inicial do motor
O SIMT Web já tinha um pipeline de vídeo real (renderer Pillow/FFmpeg em `api/marketing_video.py`): roteiro do núcleo → direção v1 por enum → voz Fish em take único (≤900 chars) ou por cena → render com mídia em camadas (asset local de 5 itens → Wikimedia → procedural por palavra-chave) → aprovação humana. O vídeo de Natal refeito várias vezes pelo pipeline real (`docs/qa/evidence/video-natal-remake.mp4`) era o baseline visual: data grande, calendário/árvore temáticos, avatar presente — mas a cena de parceria podia cair no gráfico genérico e tudo era ilustração vetorial plana sobre fundos vazios.

### 2.2 Primeira auditoria e plano diretor
A auditoria integral da IA (QA-IA-AUD-001, duas rodadas) e a auditoria específica do pipeline de vídeo (`docs/qa/AUDITORIA_PRODUCAO_VIDEO.md`) classificaram as limitações (C/A-01…A-07) que viraram o **Plano Diretor** (`docs/marketing/video-engine/`, 14 docs + README): biblioteca antes de geração, Diretor de Arte + Curador determinístico, DSL v2 por camadas, compositor Pillow com gate para Remotion, revisão semântica por visão, matriz A–H. Auditado independentemente (QA-VIDEO-ENGINE-PLANO-001/R2, APROVADO COM RESSALVAS documentais). Marco intermediário relevante: QA-MARKETING-MOTION-001/R2 criou os agentes exclusivos Motion/Grafismo/Conferente (33→36 papéis), o gate vivo do conferente (`revisa_ordem`) e a anti-invenção sobre textos de impacto — base sobre a qual o Diretor de Arte foi depois inserido.

### 2.3 Implementação em fases (VM-001…VM-1004) — o que foi feito e o resultado
| Fase | Entrega | Resultado |
|---|---|---|
| 0 | Contratos e tetos (`marketing_dsl.py`, baseline arquivada) | schemas executáveis de plano/DSL/revisão; tetos nomeados |
| 1 | Biblioteca de assets | tabela aditiva, dedup por hash, busca lexical c/ sinônimos, seed do manifesto (5), limpeza diária; **recall base 8/28** (web off) |
| 2 | Geração de imagens | spike medido em staging: **3 imagens × US$ 0,0387** (gate ≤0,08), alfa real; cliente dedicado com tetos e prompt sanitizado |
| 3 | Diretor de Arte + Curador | papel `mkt_diretor_arte` (37º), plano visual por cena, curadoria em 4 camadas com lacuna explícita |
| 4 | DSL v2 | validador com limites duros, catálogo fechado de 11 comportamentos, tradutores v1↔v2 com perda declarada |
| 5 | Compositor por camadas | keyframes puros/determinísticos, câmera-mundo com parallax, preview 270×480 (**0,59 s** local, gate de 15 s) |
| 6 | Ações/sequências | sequências por estágios + spritesheet |
| 7 | Áudio | timestamps por peso falado (whisper adiado por disco), SFX por evento, ducking+loudnorm, trilha só com licença |
| 8 | Revisão semântica | frames-chave 1 ou 3/cena, defeitos roteados, máx. 2 rodadas de correção |
| 9 | Interface | aba "Biblioteca e storyboard" (grade, upload, storyboard, diagnóstico, preview) |
| 10 | Matriz A–H | execução determinística 14/26 inicial; **defeito real de busca corrigido** (sinônimo por substring: "dia" casava robô/`nvidia`) |

Auditoria integral: QA-VENGINE-IMPL-001 (R1 REPROVADO→correções→R2 APROVADO COM RESSALVAS pelo qa-reviewer).

### 2.4 Validação audiovisual real (D e H)
A matriz expôs os dois cenários fracos: **D 0/3** (sem asset/procedural para pássaro-céu-nuvens; fundo sem gradiente; sem folha animada) e **H** com cena-causa em lacuna. Causas diagnosticadas no motor (não no Diretor de Arte) e corrigidas de forma geral: procedurais nomeados novos, gradiente de fundo, `animacao_quadros`, escalonamento de elementos. D e H foram então **produzidos em vídeo real 1080×1920 com narração** e inspecionados frame a frame (QA-VISUAL-001: R1 APROVADO COM RESSALVAS → correções de evidência/sincronia → R2 APROVADO COM RESSALVAS). O QA-07 (fonte de legenda 37≠29 no container) foi encerrado com causa medida e correção de produto (quebra pela largura real de pixels).

### 2.5 Redefinição para identidade pixel-art (auditoria → plano → implementação)
A avaliação artística do usuário reorientou a direção: pixel-art como linguagem central, animações expressivas, tipografia criativa, avatar reintegrado, legendas sincronizadas e safe zones por plataforma. Antes de implementar, foi feita auditoria completa (`art-direction-v2/`, 13 docs): o plano foi **REPROVADO** na auditoria independente QA-ARTDIR-001 (evidência falsa da árvore, lip-sync não portável, sem caminho de produção, câmera/fps indefinidos), corrigido e **APROVADO COM RESSALVAS** em QA-ARTDIR-002. Sob ordem expressa de resolver as pendências, a identidade foi implementada (AD-P0…P5): dois passes no compositor, fontes OFL, avatar pixelado com lip-sync, legendas karaokê, safe zones validadas por extensão, caminho de produção com flag por peça — auditada em QA-ARTDIR-IMPL-001 (R1 REPROVADO por safe zone só-por-centro e zoom não imposto → correções → R2/R3 APROVADO COM RESSALVAS).

### 2.6 Validações visuais finais
Vídeos D/H/Natal re-renderizados com o código mais recente e inspecionados integralmente (QA-FINAL-VISUAL-001, APROVADO COM RESSALVAS): identidade pixel-art confirmada em frames, movimento real (asa, poeira→limpeza, neve), avatar falando/boca mudando nos renders narrados, legendas presentes; divergências de pontuação registradas sem edição (§10–11). A re-renderização **com narração** das correções finais segue pendente da recuperação do TTS `:free` (rate-limit observado em sondas repetidas).

---

## 3. Identidade visual definitiva planejada

> Fonte detalhada: `docs/marketing/video-engine/art-direction-v2/` (02–08). Status por item: **[implementado]** · **[implementado, aprovação artística pendente]** · **[parcial]**.

### 3.1 Linguagem: pixel art predominante + híbrido intencional — **[implementado; validação visual com ressalvas]**
O **mundo** (cenário, objetos, personagens) é pixel-art desenhado numa grade lógica única; a **interface** (tipografia, legendas, avatar detalhado) é vetorial moderna desenhada por cima, em resolução cheia. A combinação é deliberada: pixel art nunca é substituída por vetor no mundo, e texto nunca é "pixelizado" à força.

### 3.2 Paleta, escala, luz e perspectiva — **[parcial]**
- Canvas lógico 270×480 com upscale ×4 `NEAREST` (snap de posição à grade).
- Paleta por tema registrada no plano (`paleta_id`); no MVP o desvio de paleta é **relatado** no diagnóstico, não rejeitado (decisão do doc 03 do plano v2).
- Direção de luz e perspectiva únicas por cena (metadados planejados; enforcement completo depende da biblioteca de cenários, §5).

### 3.3 Tipografia expressiva — **[implementado; aprovação artística pendente]**
Fontes OFL no bundle (`api/marketing_fonts/`): Press Start 2P (títulos arcade), Silkscreen 400/700 (rótulos/legenda), Pixelify Sans variável 400–700 (texto complementar/legendas, via `set_variation_by_axes`), VT323 (tema tech), DejaVu como fallback. Papéis `titulo/complemento/legenda/cta/etiqueta/dialogo` com cor, sombra, volume em camadas, etiqueta com fundo e palavra-destaque.

### 3.4 Avatar — **[implementado tecnicamente; aprovação artística pendente]**
Presença contextual obrigatória no plano: abertura/encerramento sempre; miolo por decisão justificada (`ausente:<motivo>` visível no storyboard); presença efetiva ≥50% como regra do plano (D-AV4) — sem checagem proporcional automática no validador/conferente atual (só motivo obrigatório p/ ausente). Poses do legado + poses persistentes da UI; lip-sync por energia do WAV (procedural) e blink. Nos renders finais o avatar aparece pixelado (grade lógica + `NEAREST`) — nota do revisor: em instantes de voo ele pode sobrepor o objeto-herói.

### 3.5 Legendas sincronizadas — **[implementado; sincronia com narração real pendente de re-renderização]**
Segmentos de até 4 palavras por peso falado com `limites` por palavra (karaokê: palavra ativa destacada), pill com contraste, posição na faixa de legenda do perfil. Mecanismo de drift implementado e sondado sinteticamente (QA-ARTDIR-IMPL-001-R3); sem medição em nenhum MP4 atual (logs FINAL `segmentos_medidos=0`; logs PIXEL sem a chave) e sem gate automático <0,3s em código. Título ≠ legenda (a legenda é a narração; o título é síntese).

### 3.6 Animações e efeitos — **[implementado o mecanismo; catálogo expressivo parcial]**
Bounce, overshoot (easings back/elastic), squash & stretch (escala X/Y), wobble, anticipation/recoil/landing como presets compostos, float, shake, pop/in/out, spin (com regra pixel), blink/speak, walk/run/fly por folhas. Cada efeito com função narrativa declarada no plano; intensidades/durações validadas (§6).

### 3.7 Composição e safe zones — **[implementado no validador/plano; aprovação por plataforma pendente]**
Perfis TikTok/Reels/Shorts + variantes (refs. oficiais dez/2026 no doc 07 de `art-direction-v2`), âncoras por zona desde o planejamento, conferente por caixas ao longo da animação (detalhe §8).

---

## 4. Arquitetura técnica (como funciona hoje, no código)

### 4.1 Mapa de componentes (arquivos reais)
| Módulo | Responsabilidade |
|---|---|
| `api/especialistas.py` | Registro declarativo dos 37 papéis (incl. `mkt_diretor_arte`, `mkt_motion`, `mkt_grafismo`, `mkt_motion_qa`, `mkt_rev_av`) e roteamento de modelos |
| `api/especialistas_execucao.py` | Motor único: handlers, workflow `marketing_video`, gates de revisão/correção (máx. 2 rodadas), telemetria |
| `api/marketing_ia.py` | Núcleo de conteúdo: geração da semana/peças, roteiro v1, aprovação humana persistida, render **legado** (fallback) |
| `api/marketing_motion.py` | Skills + esquemas Motion/Grafismo, aplicar/conferir determinísticos, plano visual e montagem da DSL |
| `api/marketing_dsl.py` | Contratos: tetos, catálogos, easings, validadores (plano/DSL/revisão/asset), perfis de safe zone, presets, tradutores v1↔v2 |
| `api/marketing_curadoria.py` | Curador determinístico: biblioteca → web licenciada → geração (teto/peça) → procedural nomeado → **lacuna** |
| `api/marketing_assets_lib.py` | Biblioteca: schema/migração aditiva, hash/dedup, busca lexical, tetos de disco, limpeza, seed |
| `api/marketing_imagens_web.py` | Busca Wikimedia licenciada (allowlist, tetos de streaming) |
| `api/marketing_imagens_geradas.py` | Cliente de geração (gate por env, tetos, remoção de fundo) — **desligado por padrão** |
| `api/marketing_resolver.py` | **Resolver único** de camadas (asset_id/procedural/conceito) p/ preview e produção |
| `api/marketing_compositor.py` | Renderer por camadas Pillow: dois passes no modo pixel, keyframes puros, câmera, partículas, texto/legenda/avatar |
| `api/marketing_producao.py` | Orquestrador do caminho novo: TTS→frames→SFX→loudnorm→MP4, lock de 1 render, log de proveniência |
| `api/marketing_video.py` | **Renderer legado** (30 fps): avatar/poses/lip-sync, legendas, `SAFE_AREAS`, SFX em Python — fallback intacto |
| `api/marketing_audio.py` | Alinhamento por peso falado, biblioteca de áudio c/ licença, SFX por evento, ducking+loudnorm (filtergraph), voice-id Fish |
| `api/marketing_revisao_semantica.py` | Frames-chave, triagem por descrição, roteamento de defeitos, limite de correções |
| `api/marketing_storyboard.py` | Serviço de storyboard/diagnóstico da UI |
| `api/marketing_fonts/` | Bundle OFL (5 TTFs + 4 licenças) |
| `render/` | Workers Remotion do serviço paralelo existente (profile `render`, GPU) — **fora do caminho atual** do pipeline; citado nas decisões como alternativa descartada |
| `api/nuvem_ia.py` / `nuvem_voz.py` | Cliente OpenRouter único (texto/visão); TTS Fish `:free` (`sintetizar_wav`) |
| `api/main.py` | Endpoints (biblioteca, upload, storyboard, diagnóstico, preview) + limpeza diária de temporários no lifespan |
| `web/src/marketing/BibliotecaStoryboard.tsx` | Aba "Biblioteca e storyboard" na UI |

### 4.2 Pipeline atual (dois caminhos, um fallback)
```mermaid
flowchart TD
    A[Tema/pedido + pesquisa] --> B[Roteirista: roteiro + direção v1]
    B --> C[Diretor de Arte: plano_visual validado]
    C --> D[Curador determinístico]
    D --> E[Motion + Grafismo: refinam dentro do plano]
    E --> F[Conferente de Motion + anti-invenção]
    F --> G{Aprovação humana}
    G -->|aprovada| H{renderizador=camadas?}
    H -->|não| I[Renderer legado 30fps]
    H -->|sim| J[marketing_producao: TTS + compositor + SFX + loudnorm]
    I --> K[Revisão audiovisual]
    J --> K
    K -->|defeito| E
    K -->|ok| L[MP4 entregue]
```
No caminho novo, o **compositor** é função pura de frame (`compor_frame(cena, t, resolver, tamanho)`), o **orquestrador** (`marketing_producao`) deriva durações do TTS por cena, injeta segmentos de legenda e trilha de boca, valida cada cena (incl. safe zone quando há perfil) **antes** de renderizar e registra proveniência por camada no log.

### 4.3 Diretor de Arte e storyboard
O Diretor (`mkt_diretor_arte`, modelo Haiku 4.5 tipo `motion`) lê o roteiro completo e emite o `plano_visual` validado (§4.4): conceito, objeto, ação, ambiente, elementos por conceito, hierarquia/paleta/estilo, tipografia pretendida, avatar (modo+motivo), perfil de safe zone e intenções de animação. Falha do LLM vira lacuna por cena. O storyboard da UI (`marketing_storyboard.py` + aba) expõe por cena: frame de preview (compositor em 270×480; no modo pixel, a mesma passada lógica), narração, plano, assets com origem/lacuna e motion previsto — campo a campo com o `roteiro_json` persistido.

### 4.4 DSL (contrato declarativo)
- **v1** (legado): `direcao` (8 campos enum) + `visual` (transição/layout/sujeito/busca/destaques).
- **v2** (`marketing_dsl.py`): cena em camadas (`fundo/asset/personagem/texto/legenda/forma/particulas/grupo/efeito`), propriedades `pos{x,y,ancora}/escala(escala_x/y)/rotacao/opacidade/ordem_z/parallax/mascara/recorte`, animações com `de/para/easing/loop`, câmera-mundo, eventos (`sfx/destacar/emitir_particulas/mudar_texto`) ancoráveis em segundos ou palavra, `pixel_perfeito` e `safe_zone_perfil` por cena.
- **Limites duros**: 16 camadas, 20 eventos, 3 animações sobrepostas/camada, durações 0,1–12 s, escala 0,1–4, rotação ±180°, `asset_id` inteiro existente **ou** procedural nomeado (caminho/URL literal proibido), evento além da duração real **reprovado com motivo** (nunca clampado em silêncio no validador de cena; o clamp de posições críticas na montagem é explícito e limitado à área útil).

### 4.5 PixelCanvas, câmera e zoom
- **Dois passes** (`compor_frame(..., pixel=True)` ou cena com `pixel_perfeito`): mundo rasterizado em `tamanho/4` e ampliado com `NEAREST`; interface (texto/legenda/avatar) desenhada depois, em resolução cheia. Fora do modo pixel, passada única legada.
- **Câmera**: zoom/pan aplicados ao grupo de mundo; avatar e legendas ficam **fora** do mundo. No modo pixel, zoom só em degraus {1×, 2×} (snap em `estado_camera`, pan quantizado à grade 1/270×1/480); zoom contínuo é rejeitado pelo validador. Judder de snap em pans lentos é comportamento aceito e documentado.
- **FPS de saída**: 24 no caminho novo (legado: 30; preview: 4). Folhas amostradas por `int(t*fps_folha)`.
- **Encode**: H.264 `yuv420p` CRF 20 + AAC; o vazamento de croma em blocos de 4px é conhecido e aceito (não se promete "pixel-perfect" pós-encode, e sim grade alinhada antes dele).

### 4.6 Persistência e jobs
Pedir/aprovar/renderizar usam as tabelas existentes de peças (`marketing_pecas`: status, `roteiro_json`, `video_arquivo`, `render_erro`); o caminho novo grava `renderizador/identidade` no próprio `roteiro_json` e o MP4 em `peca-<id>-camadas.mp4` na pasta de mídia. A biblioteca de assets persiste metadados em SQLite + arquivos por hash no volume (`/data/marketing_assets_library/`). Tarefas da Central persistem telemetria e retomada por etapa. **Não há migração destrutiva**: schema novo é aditivo (`ALTER` por coluna ausente).

---

## 5. Biblioteca de assets

### 5.1 Resolução de um pedido (ordem fixa do curador)
`biblioteca local → imagem web licenciada (persistida) → geração (só com env + teto por peça) → procedural nomeado → lacuna registrada`. Temporários só resolvem no próprio escopo (`peca`/`job`); aprovados resolvem para qualquer peça. A IA pede **conceitos**, nunca caminhos.

### 5.2 Estado real por categoria
| Categoria | Estado real | Evidência/limite |
|---|---|---|
| Fotos/manifesto (seed) | 5 fotos (amd, nvidia, mouse, teclado CC BY-SA→temporário, headset) importadas no boot de teste | `api/marketing_assets/manifest.json`; são `foto`, não pixel-art |
| Cenários pixel-art | 3 geradores run-time 270×480 (céu entardecer, bancada, sala natal) | `sprite_procedural("cenario-*")` — **não são arquivos da biblioteca**, são desenhos por código |
| Objetos pixel-art | Geradores em grade: pássaro (folha), nuvens, poeira, notebook lento/limpo, calendário, coração, sol, árvore | `sprite_procedural()` no compositor |
| Personagens | Avatar do legado (12 poses PNG + referência + poses da UI em volume) e avatar procedural de interface | §7 |
| Gerados por IA | Árvore de Natal do spike (US$ 0,0387, pixel-art 1024) — arquivo preservado como evidência em `docs/qa/evidence/spike-geracao/arvore-natal.png` (não está na biblioteca/seed `api/marketing_assets/`; frames em QA-VISUAL-001) | Geração desligada por padrão; re-gerar exige autorização |
| Web licenciada | Wikimedia (CC0/PD/CC BY) com persistência + licença/autor quando usada | `marketing_imagens_web.py` + curador |
| Áudio | Categoria `audio` com gate de licença (trilha sem licença não resolve) | `marketing_audio.trilha_resolvida` |

### 5.3 Regras de pixel e ingestão
- Resolução lógica do mundo: sprites autorados/gerados na grade; no ingestão, pixel-art é salva **sempre PNG lossless**; validade de paleta é **relato de desvio** (não rejeição) no MVP.
- Ampliação: só `NEAREST`; escala de sprite no compositor usa tamanho de exibição proporcional (em modo pixel, a partir do canvas lógico ampliado — nitidez por construção no passe 1).
- Busca lexical por **palavra** (nunca substring solta: "dia" em "nvidia" e "ia" em "dia" não casam — regressões cobertas por teste), com sinônimos curados PT/EN e filtros de alfa/estilo/escopo.
- **Limitações conhecidas**: 16 nomes do catálogo de procedurais da curadoria ainda não têm gerador no compositor (resolvem `None` → lacuna no log de produção); não há biblioteca de cenários pixel como **arquivos** (são geradores); o PNG do spike está arquivado como evidência (docs/qa/evidence/spike-geracao/), não como asset da biblioteca.
- **Expansão natural**: cenários/objetos como arquivos PNG na grade (upload já suportado com `estilo=pixel-art`), folhas de personagens (técnico/robô) e reduzir assets fotográficos antigos para a grade quando entrarem em cenas pixel.

---

## 6. Sistema de animação

### 6.1 O que está implementado (executado e testado)
| Efeito | Mecanismo | Onde |
|---|---|---|
| Bounce / overshoot | easings `bounce_out`, `ease_out_back`, `ease_out_elastic` + `entrar_bounce` | DSL/compositor |
| Squash & stretch | `escala_x/escala_y` + preset `squash`/`landing` (expansão em keyframes) | DSL `expandir_preset_animacao` + estado |
| Anticipation / recoil | presets compostos (templates de keyframes na montagem) | idem |
| Wobble | comportamento senoidal amortecido de rotação | `estado_em_tempo` |
| Float / idle | `flutuar` (loop senoidal; preset idle = flutuar de baixa amplitude) | compositor |
| Shake / pop / spin / pulso | comportamentos existentes | compositor |
| Entradas/saídas | `entrar_pop`, `sair_slide`, keyframes de opacidade (sequências por estágios) | compositor + `montar_sequencia_estagios` |
| Transições | `transicao_saida` (slide/zoom/fade no legado; no compositor, via eventos/câmera entre cenas) | DSL |
| Câmera | zoom/pan por keyframes; parallax por camada; **pixel: zoom só {1,2}** | `estado_camera` |
| Folhas (walk/run/fly/blink) | `animacao_quadros{quadros,colunas,fps}` + recorte por tempo | compositor |
| Partículas | presets `confete/neve/poeira/faiscas/bolhas/vapor` com semente por cena | compositor |

### 6.2 Como são definidos, executados e validados
Definição declarativa na DSL (camada + `animacoes[]` com `inicio/duracao/easing/de/para/loop`), validação de catálogo/limites no DSL, execução determinística por `estado_em_tempo`/`estado_camera` (mesma entrada → mesmos pixels; testes comparam bytes). Presets compostos são **expandidos para keyframes** na montagem — a regra atual aplica animações em ordem sobrescrevendo a propriedade, portanto sequências sobre a mesma propriedade devem ser um único preset expandido, não camadas concorrentes.

### 6.3 Planejado, não implementado
- **Walk/run de personagens pixel** com folhas autoradas (hoje: só translação programática; deslizar sem ciclo é limitação registrada).
- **Speak por folhas** (bocas autoradas) — hoje o avatar procedural tem boca paramétrica (§7).
- Interpolação de rotação pixel-perfeita além de flip/90° (folhas pré-rotacionadas quando necessário).

---

## 7. Avatar e sistema de legendas

### 7.1 Avatar atual
- **Duas formas, papéis distintos**: (a) **procedural de interface** no compositor — desenhado em grade lógica e ampliado `NEAREST` (pixelado), com boca por energia do áudio (5 níveis) e piscada periódica; (b) **poses PNG do legado** (12 arquivos + referência + uploads da UI em volume persistente), usadas pelo renderer legado — nestas, boca/blink **não** funcionam (são imagens fixas).
- **Presença**: regra contextual do plano (`abertura/presente/mini/interagindo/ausente:<motivo>`), abertura/encerramento como desenho do plano (não checagem automática), presença ≥50% como regra sem medição proporcional em código; ausência sem motivo é rejeitada na validação do plano.
- **Posicionamento**: âncoras por zona de safe zone (inferior esquerda/direita recuadas pelo raio e fora da coluna de botões), tamanho ≈22% da altura do quadro × escala do plano.
- **Fonte oficial (correção QA-AVATAR-001)**: a pose **configurada na UI** é a fonte primária — o compositor resolve persistente (volume) > embutida > referência neutra via marketing_poses.caminho_imagem e pixeliza o arquivo real; só na ausência de PNG a aparência configurada no banco (vatar_pele/cabelo/roupa/fundo/estilo/oculos via _avatar_config injetada pelo orquestrador) desenha o procedural. Causa raiz anterior: _desenhar_avatar usava cores/estilo hardcoded e nunca lia poses nem a configuração — e o legado também ignorava a aparência quando a referência PNG existia. Prova visual: implementation/evidence/avatar-config/ (pose magenta de teste no volume de staging aparece no vídeo; arquivo removido após a prova). Limitação mantida: poses PNG não têm boca redesenhável (bob vertical sutil); lip-sync real só no procedural configurado.
- **Sincronização labial**: trilha RMS por quadro do WAV da narração (`_nivel_boca_trilha` no orquestrador; `_niveis_boca` no legado). Sem TTS, o orquestrador sintetiza a boca a partir dos segmentos planejados — movimento no ritmo da legenda, não da voz real (limitação declarada nos renders silenciosos).

### 7.2 Legendas
- Segmentação por peso falado (máx. 4 palavras/segmento, `limites` acumulados por palavra) calculada sobre a **duração real do áudio da cena**; pill com contraste, palavra ativa destacada (karaokê).
- **Papéis separados**: `titulo` (síntese), `complemento`, `legenda` (= narração segmentada), `cta`, `etiqueta` — validador/antiduplicação impedem legenda repetindo o título.
- **Sincronia**: mecanismo de drift implementado e sondado sinteticamente (onset por energia nos segmentos pós-pausa; fala contínua excluída da métrica); sem medição em nenhum MP4 atual (FINAL `segmentos_medidos=0`, PIXEL sem a chave) e sem gate automático <0,3s em código; whisper palavra-a-palavra é evolução futura (disco).

---

## 8. Safe zones e formatos

### 8.1 Perfis (pixels em 1080×1920, configuráveis — `marketing_dsl.PERFIS_SAFE_ZONE`)
| Perfil | Topo | Inferior | Esq. | Dir. | Coluna de botões |
|---|---|---|---|---|---|
| instagram-reels | 269 | 672 | 65 | 65 | x≥853, y≥1152 (227×768) |
| instagram-reels-aviso | 269 | 768 | 65 | 65 | idem |
| tiktok | 240 | 660 | 120 | 120 | x780–1080, y≥840 |
| tiktok-ancorado | 252 | 1014 | 120 | 120 | x840–1080, y≥360 |
| youtube-shorts | 288 | 672 | 48 | 192 | — |
| youtube-shorts-organico | 380 | 672 | 48 | 192 | — (topo orgânico medido; inferior de anúncio conservador) |
| **multi (padrão)** | **288** | **672** | **120** | **192** | x780–1080, y≥840 |

Área útil retangular do `multi`: 768×960 px (**35,6%** do quadro); com a coluna recortada, em "L" ≈ **33,4%**. Fontes e divergências (orgânico × anúncio, variantes por superfície) estão no doc 07 de `art-direction-v2/` — os números são **defaults configuráveis**, não constantes universais.

### 8.2 Como o sistema evita cobertura pela UI das plataformas
1. **No plano**: o Diretor recebe o perfil e declara zonas; elementos críticos usam `pos_zona` (âncoras resolvidas pelo perfil), não frações livres.
2. **No validador**: caixas estimadas (texto pela fonte real, legenda pelo maior segmento, avatar pelo diâmetro ancorado) precisam caber na área útil e fora da coluna — inclusive com a **escala efetiva máxima** das animações.
3. **No conferente**: as mesmas checagens na revisão de motion, com origem no Diretor de Arte.
4. **Na montagem**: posições legadas fora da área são clampeadas para dentro quando há perfil (nunca reprovadas em silêncio sem registro).
Limite conhecido: a trajetória completa (todos os instantes) é amostrada por validação pontual + inspeção de frames, não por varredura contínua quadro a quadro. **Divergência medida (QA-FINAL-VISUAL-001 MEDIO-01)**: nos renders finais preservados, títulos invadiram as margens do perfil `multi` com o validador aprovando — causa encontrada e corrigida depois (escala efetiva das animações × escala da camada; ver §10.3), mas **aqueles MP4s são pré-correção** e continuam como evidência histórica; a re-renderização com o validador atual é o passo de §13.

---

## 9. Fluxo operacional completo (campanha → vídeo)

| # | Etapa | Quem | Automação / revisão |
|---|---|---|---|
| 1 | Planejamento (trimestre/mês/semana) | Núcleo + Estrategista | Automática com gates existentes |
| 2 | Pesquisa e tema | Pesquisador/Analista | Fontes cadastradas/feriados |
| 3 | Roteiro + direção v1 | Roteirista (`gerar_semana_automatica`) | Anti-invenção determinística |
| 4 | Anti-invenção de conteúdo (`mkt_rev_conteudo`) | Revisão determinística de texto/impactos contra fontes aprovadas | Integrada após o conferente (passo 9) no workflow real; sem etapa de narração aqui — o TTS acontece na renderização (passo 10) |
| 5 | Direção de arte | Diretor de Arte (Haiku) → `plano_visual` | Schema validado; falha = lacuna |
| 6 | Storyboard | Serviço + UI (`BibliotecaStoryboard`) | Humano confere plano/preview |
| 7 | Seleção de assets | Curador determinístico | Biblioteca→web→geração(teto)→procedural→lacuna |
| 8 | DSL | Montagem (tradutor v1→v2 + elementos do plano) | Validador (limites, safe zone, pixel) |
| 9 | Motion/Grafismo | Especialistas (Haiku) dentro do plano | Conferente determinístico |
| 10 | Renderização | Legado **ou** compositor (`renderizador=camadas`) | Lock de 1 render; flag por peça |
| 11 | Sincronização | Legendas/boca pelos segmentos; SFX por evento | Mecanismo de drift logado (sem medição em render atual) |
| 12 | QA | Conferente + revisão semântica (triagem) | Defeito volta ao dono (máx. 2 rodadas) |
| 13 | Aprovação e entrega | Humano aprova a peça → MP4 (legado ou novo) | **Nenhuma publicação automática** |

**Limitações do fluxo hoje**: a flag `renderizador=camadas` precisa ser declarada na peça/roteiro (o workflow a repassa por parâmetro); peças antigas renderizam pelo legado; a revisão semântica por visão é opcional/desligada por padrão; sem TTS o vídeo sai silencioso com durações estimadas (registrado no log).

---

## 10. Testes e auditorias (todas as rodadas)

### 10.1 Linha do tempo de auditorias
| Relatório | Objeto | Veredito | O que efetivamente comprova |
|---|---|---|---|
| QA-IA-AUD-001 + R2 | Infraestrutura de IA (inventário, modelos, custos) | APROVADO COM RESSALVAS (após correção) | Roteamento OpenRouter único, telemetria, tetos; reprovou gate residual de transcrição na R1 |
| QA-VIDEO-ENGINE-PLANO-001 + R2 | Plano diretor (14 docs) | APROVADO COM RESSALVAS (documental) | Diagnóstico fiel ao código; correções de coerência incorporadas |
| QA-MARKETING-MOTION-001 (+R2) | Criação dos agentes exclusivos Motion/Grafismo/Conferente (33→36 papéis), gate vivo `revisa_ordem`, anti-invenção sobre impactos | APROVADO COM RESSALVAS (R2 só BAIXAs) | Base do conferente vivo e da anti-invenção atuais |
| QA-MOTION-MODELO-VOZ-001 (+R2), QA-MIDIA-AVATAR-MOTION-001 (+R2), QA-ROTEIRISTA-GRAFISMO-001 (+R2) | Motion/Grafismo segmentados, modelo Haiku, voz em take único, mídia em camadas, avatar | APROVADOS COM RESSALVAS após correções | Ênfase determinística de datas/valores, conferente vivo, fallback de mídia |
| QA-VENGINE-IMPL-001 (+R2) | Implementação integral Fases 0–10 | R1 REPROVADO (3 MÉDIA) → corrigido → **R2 APROVADO COM RESSALVAS** | Gates reproduzidos: spike US$ 0,116 ≤ teto, preview 0,30–0,59 s ≤ 15 s, recall 8/28, matriz D/H reprovadas pelo conferente (correto), zero segredos, UI sem erros de console |
| QA-VISUAL-001 (+R2) | Vídeos D/H reais 1080×1920 | R1 APROVADO COM RESSALVAS (M-01 frames zero-byte, M-02 log H-C4) → **R2 APROVADO COM RESSALVAS** (M-01/M-02/B-01/B-02 encerrados) | Movimento real provado por frames extraídos pelo revisor; drift de sincronia corrigido (sem padding) |
| QA-ARTDIR-001 | Proposta de identidade pixel-art | **REPROVADO** (4 ALTOS no texto) | Evidência falsa da árvore, lip-sync não portável, sem caminho de produção, câmera/fps indefinidos — todos corrigidos nos docs |
| QA-ARTDIR-002 | Proposta revisada | **APROVADO COM RESSALVAS** (varredura M-01…M-13 aplicada) | Direção e desenho aprovados como base; resíduos editoriais sanados |
| QA-ARTDIR-IMPL-001 (+R2/R3) | Implementação pixel-art | R1 **REPROVADO** (safe zone só por centro; zoom não imposto) → R2 APROVADO COM RESSALVAS → R3 APROVADO COM RESSALVAS (residual BAIXA corrigido) | Validador por extensão com fonte real, snap de zoom, avatar pixelado, resolver único, lock de produção — sondas reproduzidas |
| QA-FINAL-VISUAL-001 | QA visual dos vídeos finais | **APROVADO COM RESSALVAS** nos 3 eixos | Decode/contagens, frames próprios,boca/blink/asa, drift; notas do revisor × autor divergentes registradas (abaixo) |

### 10.2 Suites e contagens (o que cada número comprova)
- **Container de staging (`unittest`, Linux)**: 389 testes OK na rodada do container (engine 36, assets 11, fase2 45, motion 26, vídeo 61, especialistas 33, ia 131, rotas 38, personalizado 8); coletados atuais somam **391** (engine 38 após +2 testes) — rodadas distintas, não somar. Localmente as mesmas suítes passam, exceto `test_marketing_rotas` no Windows (PermissionError de teardown do tempdir — ambiental, 0 AssertionError) e skips sem ffmpeg no PATH.
- **Evolução de contagens**: motor novo 22 → 26 → 29 → 34 → 36–38 testes conforme fases; o crescimento reflete cobertura nova (DSL, compositor, curadoria, áudio, revisão, pixel), não inflação.
- **Testes NÃO comprovam sozinhos**: qualidade artística (juiz humano), sincronia fina com voz real (sem TTS na rodada final), LUFS medido de MP4 final.
- **Matriz A–H (referência)**: fixture congelada de 28 pedidos (doc 12 do plano). Baseline lexical sem web: **8/28**. Matriz executada pelo motor: **19/26 elementos resolvidos** (D 3/3, H 3/3 aprovados; lacunas de conteúdo registradas).

### 10.3 Notas visuais consolidadas (revisor × autor)
| Critério | Revisor (QA-FINAL) | Autor | Nota |
|---|---|---|---|
| Identidade visual | 7,5 | 8 | Δ −0,5 |
| Pixel art | 6,5 | 9 | Δ −2,5 (avatar vetorial nos renders anteriores à pixelização; predominância por área ≠ por elemento focal) |
| Tipografia | 6,5 | 8 | Δ −1,5 |
| Avatar | 5,0 | 7 | Δ −2,0 (mudo nos silenciosos; sobreposição em D) |
| Animações | 6,0 | 7 | Δ −1,0 |
| Composição | 5,5 | 7 | Δ −1,5 |
| Safe zones | 5,5 | 8 | Δ −2,5 (medição sobre os renders finais, pós-correção por extensão; causa: escala da camada × escala efetiva da animação — corrigida depois) |
| Legibilidade | 6,5 | 8 | Δ −1,5 |

---

## 11. Evidências visuais (todos os vídeos produzidos)

> FPS/duração/quadros abaixo vêm de logs e decodes registrados nas auditorias. **Atenção**: `tempo_total_s` nos logs é **tempo de render** (parede), não duração do vídeo. "Áudio" = narração presente no arquivo. Quando log e decode divergiram, registra-se a divergência.

| Vídeo | Caminho | Res. | FPS | Duração | Quadros | Áudio | Versão do motor | Objetivo | QA | Limitações |
|---|---|---|---|---|---|---|---|---|---|---|
| Natal legado (baseline) | `docs/qa/evidence/video-natal-remake.mp4` | 1080×1920 | 30* | 22,7 s | — | sim (job afd711d7) | Legado (Pillow/FFmpeg v1) | Baseline comparativo | Auditado (auditoria de produção) | Árvore procedural, parceria podia virar genérico |
| Natal "moderntech" | `docs/qa/evidence/video-natal-moderntech.mp4` | 1080×1920 | 30 | 22,0 s | 660 | sim | Legado | Tentativa anterior | Decode do auditor de consolidação (QA-CONSOLIDACAO-001) | Não re-inspecionado visualmente nesta consolidação |
| Matriz A preview | `docs/qa/evidence/matriz-ah/A_natal/preview.mp4` | 270×480 | 2 (slideshow) | ~4,5 s | 9 frames-chave | não | Compositor v2 (matriz) | Evidência de matriz | Conferente aprovada | Slideshow de stills, não é render contínuo |
| Matriz C preview | `docs/qa/evidence/matriz-ah/C_batata/preview.mp4` | 270×480 | 2 | ~1,5 s | 3 | não | idem | idem | idem | idem |
| Matriz H preview | `docs/qa/evidence/matriz-ah/H_acao_complexa/preview.mp4` | 270×480 | 2 | ~4,5 s | 9 | não | idem | idem | Aprovada após correções | idem |
| D vetorial | `docs/marketing/video-engine/implementation/evidence/D/video_d_1080x1920.mp4` | 1080×1920 | 10 | 17,4 s | 174 | **sim** (fish-free) | Compositor v2 + procedurais vetoriais | Provar voo com asa/travessia | QA-VISUAL-001 R1 aprov. c/ ressalvas | Vetorial plano; sem avatar/legendas |
| H vetorial | `docs/marketing/video-engine/implementation/evidence/H/video_h_1080x1920.mp4` | 1080×1920 | 10 | 18,3 s | 183 | **sim** | idem | Sequência problema→solução | idem | Ícone de notebook, sem cenário |
| Natal vetorial | `docs/marketing/video-engine/implementation/evidence/NATAL/video_natal_1080x1920.mp4` | 1080×1920 | 10 | 19,0 s | 189 quadros decodificados / 19,0 s (soma dos logs = 198; corte de cauda de 9 quadros pelo -shortest — QA-VISUAL-001-R2 R2-01) | **sim** | idem | Mesmo texto do remake | idem | Árvore procedural (spike não resolvido nesta renderização) |
| D pixel narrado | `docs/marketing/video-engine/implementation/evidence/PIXEL-D/video_d_pixel_1080x1920.mp4` | 1080×1920 | 24 | 17,2 s | 411 | **sim** | Pixel-art (1ª geração) | Identidade pixel + avatar/legendas | QA-ARTDIR-IMPL-001 (avatar vetor liso full-res) | Avatar não pixelado; títulos invadiam margens |
| H pixel narrado | `docs/marketing/video-engine/implementation/evidence/PIXEL-H/video_h_pixel_1080x1920.mp4` | 1080×1920 | 24 | 17,6 s | 420 | **sim** | idem | idem | idem | C2 poeira+zoom ilegível |
| Natal pixel narrado | `docs/marketing/video-engine/implementation/evidence/PIXEL-NATAL/video_natal_pixel_1080x1920.mp4` | 1080×1920 | 24 | 18,3 s | 437 | **sim** | idem | idem | idem | Árvore do spike via asset_id |
| **D final silencioso** | `docs/marketing/video-engine/implementation/evidence/FINAL-VISUAL-QA/D/video_d_pixel_1080x1920.mp4` | 1080×1920 | 24 | 16,8 s | 403 | **não** (só SFX) | Pixel-art final (avatar pixelado, snap, safe por extensão) | QA visual final | QA-FINAL-VISUAL-001 aprov. c/ ressalvas | Sem narração (TTS rate-limitado); avatar sobrepõe pássaro em instantes |
| **H final silencioso** | `docs/marketing/video-engine/implementation/evidence/FINAL-VISUAL-QA/H/video_h_pixel_1080x1920.mp4` | 1080×1920 | 24 | 14,8 s | 355 | **não** (SFX) | idem | idem | idem | Boca sintética por segmentos (sem voz real) |
| **Natal final silencioso** | `docs/marketing/video-engine/implementation/evidence/FINAL-VISUAL-QA/NATAL/video_natal_pixel_1080x1920.mp4` | 1080×1920 | 24 | 18,6 s | 445 | **não** (SFX) | idem | idem | idem | Coração em sangria lateral |
| Motion demos 01–05 | `docs/marketing-motion/videos/0*.mp4` | 1080×1920 | 30 | 18,2 s (01) / 15,5 s (02–05) | 546 (01) / 465 (02–05) | 01 com áudio; 02–05 sem áudio | Legado (era motion) | Demos anteriores de motion | Decode do auditor de consolidação (QA-CONSOLIDACAO-001) | Não re-inspecionados visualmente nesta consolidação |

**Não confirmado**: resolução/fps/duração exatos de `videos_validacao/` (fora do escopo de evidências do motor) — não re-decodificados nesta consolidação; os demais valores acima vêm de decodes dos auditores.

---

## 12. Estado atual do projeto

| Componente | Estado | Evidência | Limitações |
|---|---|---|---|
| Biblioteca de assets + curadoria | Implementado e validado | Testes + matriz 19/26 | 16 procedurais sem gerador; cenários são geradores, não arquivos |
| Geração de imagens (cliente) | Implementado, validação parcial | Spike US$ 0,116, gate ≤0,08/imagem | Desligado por padrão; arquivo do spike só em evidências (`docs/qa/evidence/spike-geracao/`), fora da biblioteca/seed |
| Diretor de Arte + plano visual | Implementado e validado | Handler testado, workflow em produção de staging | Depende de LLM; falha vira lacuna |
| DSL v2 + tradutores | Implementado e validado | Validador + roundtrip testados | Zoom v1 contínuo só remapeado no modo pixel |
| Compositor (passada única) | Implementado e validado | Matriz + vídeos vetoriais auditados | Texto dentro do mundo (legado) |
| Compositor pixel (dois passes) | Implementado, validação parcial | Vídeos PIXEL-*/FINAL-VISUAL-QA + testes de bloco | Avatar pixelado verificado em código/frames locais; re-render narrado pendente |
| Animações (bounce/squash/wobble/…) | Implementado, validação parcial | Testes de estado/presets + frames D/H | Walk/run por folhas ainda não autorados |
| Tipografia OFL por papel | Implementado, validação parcial | Bundle + acentos medidos; frames | Aprovação artística pendente |
| Avatar (procedural, lip-sync) | Implementado, validação parcial | Boca muda com trilha RMS (renders narrados auditados) | Silenciosos usam boca sintética; poses PNG sem boca/blink |
| Legendas karaokê | Implementado, validação parcial | Segmentos/limites; drift só sondado sinteticamente | Drift vs voz real não medido nos silenciosos |
| Safe zones | Implementado e validado (código) | Validador por extensão + conferente; frames conferidos | Trajetória completa amostrada, não varredura contínua; **MP4s preservados são pré-correção de escala efetiva** (títulos medidos invadindo o `multi` — QA-FINAL-VISUAL-001 MEDIO-01; re-renderização pendente) |
| Áudio (SFX/ducking/loudnorm) | Implementado, validação parcial | Filtergraph + mistura em Python testados | LUFS de saída não medido; whisper ausente (disco) |
| Revisão semântica por visão | Implementado (serviço), não exercitado ao vivo | Testes com mock/triagem | Exige gasto de visão — não autorizado até aqui |
| UI (biblioteca/storyboard/preview) | Implementado e validado | Navegador em staging + screenshots | Upload real pela UI não exercitado; biblioteca de staging inicia vazia (seed não semeado no staging) e peças antigas sem `plano_visual` mostram preview só com fundo/texto (limitações de `04_FASE9_UI.md`) |
| Caminho de produção do compositor | Implementado, validação parcial | Handler com flag testado (mock); renders via orquestrador | Nenhuma peça real renderizada pela flag ainda |
| Renderer legado | Implementado e validado (fallback) | Vídeos históricos + suítes | É o caminho padrão atual das peças |
| Aprovação artística dos vídeos | **Pendente** | MP4s preservados p/ avaliação do usuário | Decisão humana (§13) |
| Promoção a produção | **Bloqueado por dependência externa** (autorização) | — | Exige janela/autorização próprias |

---

## 13. Pendências e próximos passos

| # | Pendência | Motivo | Impacto | Dependência | Prioridade | Critério de conclusão | Próxima ação |
|---|---|---|---|---|---|---|---|
| 1 | Aprovação artística de D/H/Natal pixel | Qualidade subjetiva é decisão do usuário (§13 desta consolidação) | Bloqueia promoção da identidade a padrão | Usuário assistir aos MP4s | Alta | Usuário aprova ou pede ajustes | Apresentar os 3 MP4s finais |
| 2 | Re-renderização narrada com correções finais | TTS `:free` rate-limitado nas sondas | Sincronia real não demonstrada nos finais | Pool Fish `:free` recuperar | Alta | MP4s com voz + drift medido <0,3s | Reexecutar `producao_pixel.py` (já preparado) e re-inspecionar |
| 3 | Revisão por modelo de visão ao vivo | Custo não autorizado | Revisão semântica segue triagem+humano | Autorização de gasto (visão) | Média | Scores de visão arquivados por vídeo | Autorizar 1 chamada/vídeo quando desejado |
| 4 | Biblioteca de cenários/sprites como arquivos | Hoje cenários são geradores procedurais | Coerência/escala dependem de código | Style frames aprovados (item 1) | Média | ≥1 cenário por tema como asset aprovado | Curar lote inicial pós-aprovação |
| 5 | 16 procedurais sem gerador | Catálogos divergentes | Elementos viram lacuna | — | Média | Resolver devolve sprite ou lacuna registrada (já registrado no log) | Implementar geradores por demanda real |
| 6 | Walk/run/speak por folhas autoradas | Sem arte de ciclo | Personagens só deslizam/flutuam | Arte (geração autorizada ou desenho) | Média | Ciclo visível em vídeo-teste | Produzir folhas mínimas (técnico/robô) |
| 7 | Whisper p/ alinhamento por palavra | Disco a 92% (~500 MB) | Sincronia segue por peso falado | Espaço em disco | Baixa | Drift medido vs timestamps reais | Baixar modelo quando houver espaço |
| 8 | LUFS medido do MP4 final | Filtro aplicado, saída não medida | Masterização não comprovada | ffmpeg loudnorm print | Baixa | Medição arquivada por vídeo | Rodar `loudnorm` print nos MP4s |
| 9 | Upload real pela UI em staging | Só testado por serviço | Fluxo de curadoria manual não provado em tela | — | Baixa | 1 upload fictício aprovado/rejeitado via UI | Exercitar na aba Biblioteca |
| 10 | Promover compositor a padrão / publicar | Decisão de produto | Peças seguem no legado | Itens 1–2 | Alta (decisão) | Autorização expressa + janela | Não executar sem ordem |
| 11 | Lacunas de conteúdo da matriz (papai-noel, presentes, circuitos, cérebro digital, técnico em E, etiqueta-asset, moeda) | Sem asset/web/geração para esses conceitos | Elementos viram lacuna no storyboard | Biblioteca real ou geração autorizada | Média | Elementos resolvidos com origem registrada | Curar assets licenciados ou autorizar geração pontual |
| 12 | Smoke de UI pós-correções pixel (P-10) | Aba validada antes das correções de identidade | Regressão visual de UI não observada | — | Baixa | Aba reaberta em staging com screenshots | Reabrir "Biblioteca e storyboard" e arquivar capturas |

---

## 14. Infraestrutura, custos e restrições

- **Staging**: `novo_simt-web-1` (projeto `novo_simt`, compose.staging, porta **25001**), volume `simt_novo-simt-staging-data`. Health `GET /api/health` 200.
- **Produção**: `prod-web-1`, porta **25000** — **não acessada, não promovida, não alterada em nenhuma etapa**; deploy exige autorização/janela próprias.
- **Servidor**: 32 vCPU Xeon, ~23 GB RAM, GTX 1060 3 GB, disco 98G com **8,3G livres (92%)** — tetos conservadores em toda a entrega (biblioteca ≤512 MiB efetivo, piso de 1 GiB livre na ingestão, renders via pipe sem acumular frames).
- **Provedores/modelos**: OpenRouter único (texto/visão/TTS/transcrição). Custos medidos: Haiku 4.5 (motion/diretor) ~US$ 0,0055/par; modelos pagos baratos atuais conforme `api/nuvem_ia.py`. **Nenhuma chamada paga nova** nas etapas de validação recentes (Fish `:free` = custo zero quando disponível; rate-limit do pool gratuito observado e registrado).
- **Geração de imagens**: cliente implementado e **desligado por padrão** (`NOVO_SIMT_GERACAO_IMAGENS`); spike único US$ 0,116 dentro do teto de US$ 0,25. Habilitar exige autorização.
- **Restrições operacionais permanentes**: sem deploy automático; sem mensagens/e-mails reais em testes; sem segredos em repo/logs; escrita/envio sempre com aprovação humana persistida; automações da Central desligadas por padrão.

---

## 15. Decisões arquiteturais e justificativas

| Decisão | Justificativa | Alternativa descartada |
|---|---|---|
| Pillow como compositor principal | Provado, leve, sem dependência pesada; ganho de 2 passes medido ~2,6× | Remotion (licença/serviço, GPU) — só com benchmark que reprove o Pillow |
| IA escreve dados (DSL), nunca código | Auditável, validável, determinístico | Function-calling/agentes com tools (existem órfãos em `api/agents/`, fora do workflow) |
| Curador determinístico (não LLM) | Seleção de asset é regra (licença/teto/hash), não julgamento | Agente curador LLM — custo e não-auditabilidade |
| Biblioteca antes de geração | Reuso primeiro; geração é última camada com teto | Gerar tudo (custo, inconsistência de estilo) |
| Canvas lógico 270×480 + interface full-res | Nitidez de pixel por construção + híbrido intencional; custo de rasterização ÷16 no mundo | Renderizar tudo a 1080 e "pixelizar" depois (borra) |
| Zoom pixel só em degraus inteiros | Zoom contínuo destrói a grade (blocos 3/5px) | Zoom livre (visual atual dos renders pré-correção) |
| Safe zone `multi` conservadora como default | União das margens oficiais; configurável por destino | Perfil legado único (110/300/170) — insuficiente vs guias atuais |
| Renderizador novo atrás de flag, legado intacto | Reversibilidade por peça; vídeos históricos preservados | Troca big-bang do renderer |
| Embeddings/semântica adiados | Recall lexical medido (8/28 base) não justificou infraestrutura vetorial | Busca vetorial prematura |
| Whisper adiado | Disco a 92%; peso falado + onset medem o necessário | Baixar ~500 MB sem espaço |

---

### 15.1 Mapa de decisões históricas → status atual
| ID | Decisão original | Status hoje |
|---|---|---|
| D-01 | Evoluir Pillow com gate Remotion | **Executada**: Pillow em dois passes; Remotion segue contingência (`render/`, não usado) |
| D-02 | Spike Gemini 2.5 Flash Image ≤US$ 0,25 | **Executada**: mesmo modelo via OpenRouter já configurado (US$ 0,0387/imagem medidos); sem contratação nova |
| D-03 | Avatar por composição (revoga "sempre presente") | **Executada** com regra contextual + motivo p/ ausente (doc 06) |
| D-04 | Busca semântica adiada (gatilho = recall) | **Aberta**: recall lexical 8/28 base; embeddings aguardam medição de necessidade |
| D-05 | Crédito de licença em tela × só log | **Pendente de decisão**: hoje licença/autor ficam em metadados/log do asset; crédito visível em tela não implementado |
| D-06 | Música licenciada local + ducking | **Parcial**: gate de licença e mix existem; sem trilha licenciada no acervo (só SFX sintetizados nos renders) |
| D-07 | Teto de biblioteca + limpeza | **Executada**: teto efetivo 512 MiB + piso de 1 GiB livre + limpeza diária |
| D-AV1 | Canvas lógico 270×480 ×4 | **Executada** (AD-P0) |
| D-AV2 | Safe zone padrão multi/perfil | **Executada** como default `multi` configurável |
| D-AV3 | Fontes OFL iniciais | **Executada**: Press Start 2P, Silkscreen, Pixelify, VT323 no bundle |
| D-AV4 | Presença de avatar ≥50% | **Parcial**: regra no plano; sem checagem proporcional automática (§7.1) |
| D-AV5 | Cenários procedurais primeiro | **Executada** (3 cenários geradores); assets como arquivos seguem como expansão |
| D-AV6 | Saída 1080×1920 + preview 270×480 | **Executada** |
| D-AV7 | 24 fps + zoom em degraus | **Executada** (snap + validador) |
| D-AV8 | Estilo do avatar | **Decidido na prática**: procedural pixelado adotado; poses PNG ilustradas não usadas no compositor (lip-sync só procedural) |
| D-AV9 | Teto de camadas 12→16 | **Executada** |

---

## 16. Guia para futuros agentes e desenvolvedores

### 16.1 Mapa rápido: onde está cada coisa
- **Contratos**: `api/marketing_dsl.py` (tetos, catálogos, validadores, perfis, presets, tradutores). **Compositor**: `api/marketing_compositor.py` (`compor_frame` dois passes, `estado_em_tempo`, `sprite_procedural`, `_folha_passaro`, cenários, `_desenhar_texto/_legenda/_avatar`). **Produção**: `api/marketing_producao.py` + flag no handler em `api/especialistas_execucao.py` (`_h_mkt_produtor`). **Curadoria**: `api/marketing_curadoria.py` + `api/marketing_resolver.py` (resolver único). **Biblioteca**: `api/marketing_assets_lib.py`. **Legado**: `api/marketing_video.py` (avatar/legendas/SFX). **Planos anteriores**: `docs/marketing/video-engine/` (01–14) e `art-direction-v2/` (01–13) — este documento **não** os substitui como fonte primária em caso de divergência: vale o código + evidência mais recente.

### 16.2 Skills obrigatórias por tarefa
- Qualquer alteração de código: registrar em `docs/qa/CHANGELOG_QA.md` + `docs/qa/PENDING.md`, testar, e acionar o subagent **`qa-reviewer`** (nunca aprovar a própria mudança).
- UI/vídeo: skill `ui-debugger` (navegador, screenshots em `docs/qa/evidence/`) e inspeção de frames extraídos dos MP4s — endpoint 200 ou MP4 existente **não** conta como aprovado.
- Testes: suítes `tests/test_marketing_*.py` (unittest, um arquivo por vez; no container com `python -m unittest tests.<modulo>`).

### 16.3 Como gerar um vídeo de validação (staging)
1. Confirmar health 200 em 25001 e hashes dos módulos (sem git: `sha256sum` local × container).
2. Usar `docs/marketing/video-engine/implementation/evidence/producao_pixel.py` (ou `marketing_producao.renderizar_roteiro` via handler com `renderizador="camadas"`) dentro do container, com spike/DB temporários conforme o script.
3. Extrair frames com ffmpeg do container (instantes por cena), baixar MP4+logs+frames e inspecionar visualmente antes de qualquer afirmação.
4. Se o TTS `:free` falhar, declarar o render silencioso na evidência — nunca apresentar voz estimada como narração real.

### 16.4 Restrições que NÃO podem ser violadas
- Nunca acessar/alterar produção (25000) nem publicar sem autorização expressa.
- Nunca gerar imagens/chamadas pagas novas sem autorização (teto e gate por env).
- Nunca imprimir/persistir chaves, tokens ou QR codes; nunca enviar mensagens/e-mails reais em testes.
- Nunca apagar evidências de testes reprovados; nunca marcar aprovado sem reproduzir.
- Não remover funcionalidades/versões anteriores sem demonstrar obsolescência e registrar a substituição.

### 16.5 Decisões que NÃO devem ser tomadas unilateralmente
Promover o compositor a padrão, habilitar geração paga, trocar renderer/fontes fora do plano aprovado, alterar perfis de safe zone para menos conservadores sem conferência em dispositivo, ou publicar qualquer vídeo — tudo espera aprovação do usuário.

---

## 17. Glossário

| Termo | Significado |
|---|---|
| DSL v1 / v2 | Contrato declarativo da direção: v1 = enums por cena (`direcao`+`visual`); v2 = camadas com keyframes/eventos (`marketing_dsl.py`) |
| Plano visual | Saída do Diretor de Arte por cena (conceito/objeto/ação/elementos/avatar/safe zone) validada antes da montagem |
| Curador | Serviço determinístico que resolve cada elemento do plano (biblioteca→web→geração→procedural→lacuna) |
| Resolver | Função única que transforma camada DSL em imagem (`marketing_resolver.resolver_camada`) |
| Canvas lógico / PixelCanvas | Grade 270×480 onde o mundo pixel-art é desenhado antes do upscale ×4 |
| Dois passes | Mundo em baixa resolução ampliado `NEAREST` + interface desenhada em resolução cheia |
| Procedural nomeado | Desenho por código com nome estável (`sprite_procedural`), tratado como asset virtual resolvido |
| Lacuna | Registro explícito de elemento sem recurso — nunca substituído por genérico silencioso |
| Karaokê | Destaque da palavra ativa dentro do segmento de legenda pelos `limites` acumulados |
| Lip-sync (boca) | Níveis de abertura derivados da energia do WAV por quadro |
| Safe zone / perfil | Retângulos de margem por plataforma (ex.: `multi`) que elementos críticos não podem invadir |
| Style frames | Frames finais de referência aprovados pelo usuário que definem o alvo visual antes de escalar assets |
| Vertical slice | Uma cena ponta a ponta no caminho de produção real, provando a integração antes de escalar |
| Conferente | Validador determinístico (motion/safe zone/anti-invenção) que reprova com defeitos roteados ao dono |

---

*Consolidação gerada a partir de 43 documentos do projeto em `docs/marketing/video-engine/` (+ `art-direction-v2/` e `implementation/`), relatórios de QA relacionados ao motor em `docs/qa/reports/`, `docs/qa/CHANGELOG_QA.md`, `docs/qa/PENDING.md`, código atual e evidências arquivadas. Divergências de método (contagens de quadros, hashes, renders substituídos) estão registradas nas seções 10–12.*

.
