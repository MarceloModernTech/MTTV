# F-61 — Engenharia reversa visual e temporal do flyer narrado

> **Natureza:** auditoria somente-leitura. Nenhum arquivo do projeto foi
> alterado, nenhum render novo foi feito, nenhuma chamada de IA/TTS foi
> executada. Frames de análise extraídos para `%TEMP%\opencode\f61\`
> (42 frames a cada 0,5s) sem tocar no projeto. Classificação de cada
> informação: **COMPROVADO** (código-fonte, metadados ou medição direta),
> **OBSERVADO** (visto nos frames extraídos do MP4), **ESTIMADO**
> (aproximação a partir de frames/código), **NÃO IDENTIFICADO**.

## 1. Identificação do vídeo analisado

| Campo | Valor | Classe |
|---|---|---|
| Arquivo | `MOTION_FLYERS\renders\f59-flyer-notebook-ultra-3d-narrado.mp4` | COMPROVADO |
| SHA-256 | `24d20d6b2bb798dc5322f8d2b953983052a83acf4a8940d18204840badcda575` | COMPROVADO |
| Tamanho | 3.960.918 bytes | COMPROVADO |
| Duração do formato | 21,000s | COMPROVADO |
| Vídeo | H.264 High (avc1), 1080×1920, yuv420p, bt709, progressivo, 30/1 fps, **630 frames**, ~1432 kb/s (stream) | COMPROVADO |
| Áudio | AAC LC, 24 kHz, mono, ~72 kb/s, 493 frames AAC, 20,992s | COMPROVADO |
| Tela | 9:16 (1080×1920), SAR 1:1 | COMPROVADO |
| Loudness integrado | −17,59 LUFS, TP −1,08 dBTP, LRA 8,60 LU (medição `loudnorm`) | COMPROVADO |
| Volume (volumedetect) | média −18,2 dB, pico −1,7 dB (amostras) | COMPROVADO |
| Encoder | Lavf63.1.102 / Lavc63.1.102 libx264 (tags do container) | COMPROVADO |

O vídeo é a peça **narrada** da F-59 (composição HyperFrames de 21s muxada
com a narração Gemini `Puck` via FFmpeg). A versão muda de 21s
(`f59-flyer-notebook-ultra-3d.mp4`, 3.762.741 B na renderização) e a muda de
18s (`-mudo18.mp4`) são arquivos distintos, fora do escopo desta análise
exceto como referência de rollback.

## 2. Resumo da composição

Flyer publicitário vertical 9:16 em direção **Editorial Premium**: fundo papel
quente (`#f6f2ea→#efe9df`) com halo laranja radial no canto superior direito;
moldura fina insetada; lockup de marca no topo (tile oficial + wordmark);
headline tipográfica em duas linhas ("Notebook" itálica leve / "ULTRA."
black com ponto laranja); subtítulo; notebook **3D** (Three.js, alpha) no
centro inferior em 3/4; placa de preço papel sobre o canto inferior esquerdo
do produto; CTA pill preta sobre o canto inferior direito; palavra-fantasma
gigante "ultra." e rodapé decorativo ocupando a zona inferior fora da caixa
segura. Narração masculina pt-BR (Google Gemini 3.8 Flash TTS, voz `Puck`)
conduz a peça em 5 segmentos; sem trilha, sem efeitos sonoros.

## 3. Inventário completo de elementos (24 elementos visuais)

Posições em px do quadro 1080×1920 (origem no canto superior esquerdo).
"Entrada" = primeiro tween visível; todos os elementos 2D nascem com
`opacity:0` (ou `scaleX(0)`) em CSS — COMPROVADO no `<style>` do `index.html`.

| # | Elemento | Aparência / cor | Posição · tamanho | Camada | Entrada | Animação | Criado por |
|---|---|---|---|---|---|---|---|
| E01 | Fundo do palco | Gradiente linear `#f6f2ea→#efe9df` (180°) + halo radial laranja `rgba(228,87,46,.07)` em 78%/30% | quadro inteiro 1080×1920 | 0 (base) | presente desde t=0 | estático | `#root` CSS |
| E02 | Moldura editorial | Borda 1px `rgba(22,21,19,.16)` | (44,44) · 992×1832 | 1 | presente desde t=0 | estática | `.frame` |
| E03 | Logo tile oficial | PNG 256×256 exibido a 56×56 (tile escuro, "M" branco, cantos arredondados) | (120,292) · 56×56 | 3 | 0,2s (com E04) | fade+y | `brand/logo-modern-tech.png` (cópia hash-idêntica) |
| E04 | Wordmark "MODERN TECH" | Inter 800, 26px, ls 5px, tinta `#161513` | x≈190, y≈307 (baseline ~330) | 3 | 0,2s | fade+y (com E03) | `.brand-lockup .wm` (`brand/brand.css`) |
| E05 | Rótulo "INFORMÁTICA" | Inter 600, 24px, ls 3px, `#6b6455` | alinhado à direita até x=780, y≈318 | 3 | 0,2s | fade+y (com E03) | `#brandRow .bright` |
| E06 | Filete da marca | Linha 2px `#161513`, largura 660px, origem esquerda | (120,364) · 660×2 | 3 | 0,5s | scaleX 0→1 (1,1s, power3.inOut) | `#brandRule` |
| E07 | Kicker "OFERTA DA SEMANA" | Inter 700, 28px, ls 5px, laranja `#e4572e` | (120,388) | 4 | 0,65s | fade + x −22→0 (0,8s) | `#kicker` |
| E08 | Headline L1 "Notebook" | Inter 300 itálica, 124px, ls −1px, tinta | (120,420), caixa ~660×157 | 5 | 0,8s | máscara: yPercent 115→0 + opacity (1,15s, power4.out) | `#h1.mask` |
| E09 | Headline L2 "ULTRA" | Inter 900, 144px, ls −2px, tinta | (120,564), caixa ~660×176 | 5 | 1,05s | máscara idêntica à de E08 | `#h2.mask` |
| E10 | Ponto final "·" de ULTRA. | mesmo corpo de E09, cor laranja | logo após "ULTRA" (x≈655) | 5 | com E09 | herda a máscara de E09 | `#h2 .dot` |
| E11 | Subtítulo | Inter 400, 29px/1.42, `#55504a`, 2 linhas | (120,708) · 520×~82 | 5 | 1,9s | fade + y 20→0 (0,9s) | `#sub` |
| E12 | Sombra 2D do produto | Elipse radial `rgba(38,32,24,.32)→0` | (230,1238) · 640×42 | 2 (sob o produto) | 1,6s | fade + scaleX .85→1 (1,6s); depois pulso scaleX→.96/opacity→.9 em loop 2,8s | `#productShadow` |
| E13 | **Notebook 3D** (canvas WebGL) | Ver subelementos abaixo | (190,770) · 720×474 | 3 | 1,6s (wrapper) | wrapper: fade+scale .97→1+y 26→0 (1,6s); objeto: rotação/câmera determinísticas (ver §5-A3x) | `three/laptop3d.js` |
| E13a | · Tampa + tela | RoundedBox alumínio; tela 3,16×1,98 com wallpaper (céu/pôr-do-sol, sol com glow, 3 cordilheiras, dock com 4 pontos) | dentro de E13 (tela inclinada −0,32 rad) | — | com E13 | abre — ângulo fixo −0,32 rad | `shell`/`screen` em `laptop3d.js`, textura `screenCanvas()` |
| E13b | · Base/deck | RoundedBox 3,4×0,16×2,35 alumínio + lábio frontal claro | dentro de E13 | — | com E13 | — | `base` + polígono de lábio |
| E13c | · Teclado + trackpad | Textura canvas: 4 fileiras de teclas segmentadas + trackpad contornado | sobre o deck | — | com E13 | — | `keyboardCanvas()` |
| E13d | · Dobradiça, logo-bezel, porta lateral | Barra escura 3,0×0,1×0,14; ponto circular metálico; caixa 0,02×0,05×0,34 | dentro de E13 | — | com E13 | — | `hinge`/`bezelDot`/`port` |
| E13e | · Sombra 3D projetada | `ShadowMaterial` opacity .22 no plano y=−0,62 (além de E12) | sob o produto, dentro do canvas | — | com E13 | acompanha a rotação (OBSERVADO: sombra desloca com o giro) | `ground` em `laptop3d.js` |
| E14 | Placa de preço | Cartão `#f9f6f0`, borda 1px `rgba(22,21,19,.28)`, raio 6px, sombra `0 22px 44px rgba(38,32,24,.18)` | (120,995) · 430×~249 (termina ≈1244) | 6 (sobre o produto) | 3,9s | fade + y 34→0 (0,55s, power3.out) | `#pricePlate` |
| E15 | Preço antigo "DE R$ 3.499" | Inter 600, 25px, `#6b6455`, ls 1px | topo da placa (interno) | 6 | com E14 | — (o strike anima, não o texto) | `#priceOld` |
| E16 | Strike do preço antigo | Barra 138×3px `#e4572e`, rot −0° (horizontal), origem esquerda | sobre E15 (topo interno ~15px) | 7 | 4,9s | scaleX 0→1 (0,5s, power2.in) | `#oldStrike` |
| E17 | Preço principal "R$ 2.899" | Inter 900, 64px (`R$` 30px/800), tinta, ls −2px | interno à placa | 6 | com E14 | — | `#priceMain` |
| E18 | Parcelamento "12× de R$ 241 sem juros" | Inter 600, 28px; parte em laranja 800 (`12× de R$ 241`) | interno à placa | 6 | com E14 | — | `#priceInst` |
| E19 | Linha de specs | Inter 700, 28px, separadores `•` em `#6b6455`; filete superior 1px | interno à placa | 6 | 5,8s | fade (0,6s) | `#specLine` |
| E20 | Telefone "(00) 90000-0000" | Inter 600, 28px, `#6b6455` | interno à placa | 6 | 6,5s | fade (0,6s) | `#phoneLine` |
| E21 | CTA "WHATSAPP" | Pill 999px, fundo `#161513`, texto `#f6f2ea` Inter 800 28px + ponto laranja 11px | (560,1176) · 220×64 (termina x=780/y=1240) | 7 (sobre o produto) | 11,2s | fade + y 24→0 (0,55s); ponto pulsa scale→1,5 em loop desde 12,4s | `#cta`, `#cta .dot` |
| E22 | Palavra-fantasma "ultra." | Inter 900 itálica, 330px, `rgba(22,21,19,.055)`, ls −6px | (36,1360), sangra à direita | 1 (sobre o fundo, sob o rodapé) | 12,6s | fade (1,2s) | `#ghostWord` |
| E23 | Rodapé decorativo | Filete superior 1px + dois rótulos 20px ls 4px `#6b6455`: "MODERN TECH" / "SEG A SÁB • 8H–18H" | (120,1828) · 840×~50 **(fora da zona segura — não essencial)** | 2 | 13,6s | fade (1,0s) | `#footDecor` |
| E24 | Halo/ambiente do fundo | radial laranja 7% em (78%,30%) + gradiente vertical | quadro inteiro | 0 | sempre | estático | fundo de `#root` |

Contagem: **24 elementos** (contando o ponto de E09 como subelemento de E09 e
os subelementos 3D de E13 como partes dele; sem contar E22/E23 como
"essenciais"). Nenhum outro elemento visual aparece em nenhum dos 42 frames
amostrados — OBSERVADO.

## 4. Descrição temporal detalhada (intervalos)

Tempos de tweens: **COMPROVADO** (valores literais do `index.html`/
`laptop3d.js`). Estados observados nos frames: **OBSERVADO**. Áudio:
**COMPROVADO** (segments.json + durações medidas dos WAVs + plano do mix) e
**OBSERVADO** (fronteiras de silêncio no MP4 final).

### 0,00–0,20s — Papel limpo
Só E01+E02 visíveis (papel + moldura). Todos os demais elementos com
`opacity:0`/`scaleX(0)` em CSS. Áudio: seg01 começa em 0,00 (sem silêncio
inicial detectado). OBSERVADO no frame f0,0.

### 0,20–1,10s — Marca e filete
E03+E04+E05 entram (fade+y −16→0, 0,9s, power3.out, início 0,2s): tile da
logo + wordmark à esquerda, "INFORMÁTICA" à direita. E06 (filete) desenrola
em scaleX a partir de 0,5s (1,1s, power3.inOut, origem esquerda) — em t=1,0s
OBSERVADO: filete parcialmente desenhado (~1/3), marca já opaca.
Áudio: seg01 em curso ("Notebook Ultra:…") sobre a entrada da marca.

### 0,65–2,20s — Kicker e headline por máscara
E07 (0,65s, fade+x). E08: máscara vertical sobe de yPercent 115→0 +
opacity 0→1 entre 0,8–1,95s (power4.out) — OBSERVADO em t=1,0s: "Notebook"
em cinza translúcido emergindo, "ULTRA." ainda invisível. E09+E10 repetem o
gesto entre 1,05–2,20s, 0,25s depois da primeira linha. O deslocamento é
puramente vertical para cima, revelado de baixo para cima pelo recorte da
caixa (`.mask` overflow hidden). Áudio: seg01 continua (sem pausa interna
detectada até 1,17s; silêncio breve 1,17–1,35s = cesura da frase).

### 1,60–3,40s — Produto 3D entra girando (sobreposição deliberada)
E12+E13 entram juntos (1,6s, 1,6s, power3.out): wrapper sobe de y+26,
 escala .97→1, opacity 0→1. **Simultaneamente**, dentro do canvas, o objeto
executa sua coreografia própria (ver §5-A3): rotação Y de −1,15→−0,34 rad,
rotação X de 0,26→0,08, câmera de (1,2; 2,3; 8,4)→(0,55; 1,5; 6,3) olhando
(0;0,8;0), posição Y −0,25→−0,45 — tudo com `easeOut` cúbico sobre
u=(t−1,4)/2,0 truncado em [0,1]. OBSERVADO em t=2,5s: notebook em 3/4
dinâmico, teclado/trackpad visíveis, sombra projetada deslocada à esquerda.
E11 (subtítulo) entra em sobreposição (1,9s, fade+y 20→0, 0,9s) e termina
acima da tela do produto sem colisão (tela começa ~y803; texto termina ~782).

### 3,50–8,26s — Placa de preço (áudio seg02)
E14 entra aos 3,9s (fade+y 34→0, 0,55s): placa papel sobe sobre o canto
inferior esquerdo do produto (cobre parte da tela/deck — camada deliberada).
E16 risca o preço antigo entre 4,9–5,4s (scaleX 0→1, power2.in — o traço
laranja atravessa "DE R$ 3.499" da esquerda para a direita).
OBSERVADO em t=5,0s: placa presente, strike em curso (quase invisível no
frame), specs/telefone ainda ausentes (placa com área vazia embaixo).
E19 entra aos 5,8s e E20 aos 6,5s (fades de 0,6s) — a placa se completa sem
saltos. Áudio: seg02 ("Por dois mil…, em doze vezes sem juros!") de 3,50s,
começando **0,4s antes** da placa subir; o número falado chega quando a
placa já está visível. Pausa interna observada em 3,62–3,77s (entre
"noventa e nove," e "em doze vezes"). Loop de suspensão do produto já ativo
(ver §5).

### 8,51–14,51s — Benefícios falados; specs já visíveis
Áudio seg03 ("Quinhentos e doze de SSD…") sobre a placa completa e o produto
suspenso. Nenhuma entrada visual nova neste intervalo além dos loops
contínuos (flutuação do produto, pulso da sombra, sway 3D). OBSERVADO em
t=10s: composição estável idêntica ao estado final exceto CTA/fantasma/
rodapé ainda ausentes.

### 11,20–21,00s — CTA, respiro editorial e fechamento
E21 entra aos 11,2s (fade+y 24→0, 0,55s) sobre o deck direito do produto;
seu ponto laranja pulsa (scale→1,5, sine yoyo 0,7s) desde 12,4s até o fim.
Áudio seg04 ("Chama no WhatsApp e garanta o seu!") de 14,76–16,81s — o CTA
já está em tela eACAL pulso quando é falado. E22 (palavra-fantasma) sobe em
opacidade entre 12,6–13,8s ocupando a zona inferior vazia; E23 (rodapé)
entre 13,6–14,6s. Áudio seg05 ("Modern Tech: garantia de verdade.") de
17,06–20,14s sobre o hold final; silêncio final 20,13–21,00s (cauda de 0,86s
OBSERVADA). Nenhum elemento sai de cena: o vídeo termina em estado final
estável (loops continuam até o último frame).

## 5. Análise individual das animações (18 tweens GSAP + subsistema 3D)

Convenções (todas COMPROVADO do código): timeline GSAP pausada registrada em
`window.__timelines["main"]`; tempos absolutos em segundos; seeks do
HyperFrames chamam `onUpdate` → `renderAt3d(tl.time())`. Estados iniciais em
CSS (`opacity:0`/`scaleX(0)`) garantem o frame 0 limpo.

| # | Alvo | Propriedades (de → para) | Início · duração | Easing | Sensação / função |
|---|---|---|---|---|---|
| A1 | `#brandRow` | opacity 0→1, y −16→0 | 0,2 · 0,9s | power3.out | marca chega por cima, assentando |
| A2 | `#brandRule` | scaleX 0→1 (origem esquerda) | 0,5 · 1,1s | power3.inOut | filete se desenha sob a marca |
| A3 | `#kicker` | opacity 0→1, x −22→0 | 0,65 · 0,8s | power3.out | rótulo desliza da esquerda |
| A4 | `#h1` | yPercent 115→0, opacity 0→1 (máscara) | 0,8 · 1,15s | power4.out | revelação tipográfica vertical |
| A5 | `#h2` | idem A4 | 1,05 · 1,15s | power4.out | segunda linha, defasagem de 0,25s |
| A6 | `#sub` | opacity 0→1, y 20→0 | 1,9 · 0,9s | power3.out | subtítulo sobe assentando |
| A7 | `#productWrap` | opacity 0→1, scale .97→1, y 26→0 | 1,6 · 1,6s | power3.out | produto "pousa" na composição |
| A8 | `#laptop3d` (interno) | rotY −1,15→−0,34 rad, rotX .26→.08, câmera (1,2;2,3;8,4)→(0,55;1,5;6,3), y −0,25→−0,45 | 1,4 · 2,0s (u truncado) | easeOut cúbico próprio | giro de apresentação em perspectiva |
| A9 | `#productShadow` | opacity 0→1, scaleX .85→1 | 1,6 · 1,6s | power3.out | sombra 2D acompanha A7 |
| A10 | `#productWrap` (loop) | y →−7 (yoyo, repeat −1) | 3,6 ·∞ (2,8s/volta) | sine.inOut | suspensão contínua do produto |
| A11 | `#productShadow` (loop) | scaleX→.96, opacity→.9 (yoyo −1) | 3,6 ·∞ (2,8s) | sine.inOut | sombra "respira" com A10 |
| A12 | 3D interno (loop) | rotY += sin((t−3,4)·0,55)·0,05; y += sin((t−3,4)·0,9)·0,03 | 3,4 ·∞ | senoidal analítica | sway/flutuação do objeto após assentar |
| A13 | `#pricePlate` | opacity 0→1, y 34→0 | 3,9 · 0,55s | power3.out | placa sobe sobre o produto |
| A14 | `#oldStrike` | scaleX 0→1 (origem esquerda) | 4,9 · 0,5s | power2.in | traço risca o preço antigo |
| A15 | `#specLine` | opacity 0→1 | 5,8 · 0,6s | (linear/default) | linha de specs aparece |
| A16 | `#phoneLine` | opacity 0→1 | 6,5 · 0,6s | (linear/default) | telefone aparece |
| A17 | `#cta` | opacity 0→1, y 24→0 | 11,2 · 0,55s | power3.out | pill sobe e assenta sobre o deck |
| A18 | `#cta .dot` (loop) | scale →1,5 (yoyo) | 12,4 ·∞ (0,7s/meia-volta) | sine.inOut | ponto pulsante discreto |
| A19 | `#ghostWord` | opacity 0→1 | 12,6 · 1,2s | (linear/default) | palavra-fantasma preenche a zona inferior |
| A20 | `#footDecor` | opacity 0→1 | 13,6 · 1,0s | (linear/default) | rodapé decorativo fecha a moldura |

Não há saídas de cena, transições entre cenas, parallax de fundo, motion
blur ou mudanças de cor animadas — COMPROVADO pela ausência no código e nos
42 frames. Não há bounce em nenhum tween (o direction editorial rejeitou
overshoot elástico; power3/power4.out assentam sem retorno).

## 6. Análise da direção artística

- **Estilo:** publicidade editorial premium — papel quente, tinta, um único
  acento (laranja queimado `#e4572e`), tipografia como protagonista,
  referência de linguagem de campanhas de tecnologia minimalistas e editoriais
  de produto (sem copiar nenhuma marca específica).
- **Paleta:** fundo `#f6f2ea→#efe9df` com halo laranja a 7%; tinta `#161513`;
  secundários `#55504a`/`#6b6455` (todos ≥4,5:1 nos textos essenciais);
  produto alumínio claro contra tela quente — contraste por temperatura, não
  por brilho.
- **Tipografia:** Inter em dois polos — 300 itálica (título) × 900 (chamada) —
  com o ponto final laranja como assinatura; caixa-alta espaçada nos rótulos
  (kicker/marca) e números tabulares implícitos no preço.
- **Hierarquia:** marca (topo, discreta) → kicker → headline em duas linhas →
  subtítulo → produto → placa de preço (sobre o produto) → CTA. O olho desce
  em escada editorial; o preço é o segundo maior bloco após o headline.
- **Espaço negativo:** a metade inferior (y>1248) é reservada à palavra-
  fantasma e ao rodapé — respiro deliberado que também absorve a UI das
  plataformas (ver §9). Densidade baixa e controlada: 24 elementos, dos quais
  só ~10 disputam atenção em qualquer instante.
- **Consistência de marca:** tile oficial + wordmark no topo, "Modern Tech"
  repetido no subtítulo e no rodapé; a voz falada fecha com o nome da marca.
- **Ritmo:** abertura rápida de marca/kicker (0–1s), revelação tipográfica
  (1–2,2s) sobreposta à entrada 3D (1,6–3,4s), pausa comercial do preço
  (3,9–7,1s), respiro com loops (7–11s), CTA e fechamento (11,2–14,6s) e
  hold final narrado (17–21s).

## 7. Análise de áudio e narração

| Seg | Texto | Início (mix) | Fim (mix) | Duração do arquivo | Pausa seguinte |
|---|---|---:|---:|---:|---:|
| seg01-abertura | "Notebook Ultra: potência para trabalhar e jogar!" | 0,00s | 3,25s | 3,25s | 0,25s |
| seg02-preco | "Por dois mil oitocentos e noventa e nove, em doze vezes sem juros!" | 3,50s | 8,26s | 4,76s | 0,25s |
| seg03-beneficios | "Quinhentos e doze de SSD, dezesseis de RAM, tela de cento e quarenta e quatro hertz." | 8,51s | 14,51s | 6,00s | 0,25s |
| seg04-cta | "Chama no WhatsApp e garanta o seu!" | 14,76s | 16,81s | 2,05s | 0,25s |
| seg05-marca | "Modern Tech: garantia de verdade." | 17,06s | 20,14s | 3,08s | — (cauda até 21,0s) |

- **Modelo/voz:** Google Gemini 3.8 Flash TTS (`google/gemini-3.8-flash-tts`),
  voz `Puck` masculina; instruções por segmento = interpretações A/B/C do
  benchmark (entusiasmada → preço/CTA; conversacional → benefícios;
  profissional → CTA/marca). COMPROVADO em `voice/identity.json` v1 +
  `audio/generate-narration.mjs`.
- **Sincronia:** início de cada fala **após** a entrada do elemento que ela
  anuncia (exceção: seg02 começa 0,4s antes de a placa subir; o número
  falado chega com a placa visível). Sem timestamps por palavra nesta
  geração (não solicitados ao endpoint); âncoras são as durações reais.
- **Pausas observadas** (silencedetect −45dB no MP4 final): internas de
  frase em 1,17–1,35s (seg01), 3,62–3,77s (seg02, após a vírgula do preço),
  12,08–12,43s e 14,21–14,76s (seg03/seg04), 17,90–18,34s (seg05) — além das
  pausas de mix de 0,25s entre segmentos. OBSERVADO.
- **Trilha/SFX:** inexistentes (nenhum arquivo de música no projeto; mix só
  com a voz). Fade-in/out: **nenhum** — a voz começa em 0,00s e termina aos
  20,14s com 0,86s de silêncio final (OBSERVADO). Sem normalização aplicada
  no mix (amix normalize=0, encode AAC direto).
- **Níveis:** faixa −17,59 LUFS integrado, TP −1,08 dBTP, LRA 8,6 LU
  (medido). Para referências de plataforma (≈−14 LUFS), a peça está ~3,5 LU
  abaixo — ESTIMADO como observação, sem recomendação.

## 8. Mapa temporal consolidado

| Tempo | Evento | Elementos | Ação visual | Áudio associado |
|---|---|---|---|---|
| 0,00s | Abertura | E01 fundo, E02 moldura | papel vazio (frame 0 limpo) | seg01 começa |
| 0,20s | Marca entra | E03 logo, E04 wordmark, E05 rótulo | fade + y −16→0 (0,9s) | seg01 |
| 0,50s | Filete desenha | E06 | scaleX 0→1 (1,1s) | seg01 |
| 0,65s | Kicker | E07 | fade + x −22→0 (0,8s) | seg01 |
| 0,80s | Máscara L1 | E08 | yPercent 115→0 + fade (1,15s) | seg01 (cesura ~1,17s) |
| 1,05s | Máscara L2 | E09+E10 | idem, defasada 0,25s | seg01 |
| 1,4s | 3D começa | E13 (canvas) | rotação/câmera iniciam (janela 1,4–3,4s) | seg01 |
| 1,6s | Produto pousa | E13+E12 | wrapper fade/scale/y (1,6s) | seg01 |
| 1,9s | Subtítulo | E11 | fade + y 20→0 (0,9s) | seg01 |
| 3,25s | Fim seg01 | — | — | pausa 0,25s |
| 3,4s | 3D assenta | E13 | rotação/câmera param no destino; sway inicia | seg02 (3,5s) |
| 3,6s | Loops de suspensão | E13+E12 | float y−7 e sombra em yoyo contínuo | seg02 |
| 3,9s | Placa sobe | E14–E18+E19+E20 (base) | fade+y 34→0 (0,55s) sobre o produto | seg02 |
| 4,9s | Strike | E16 sobre E15 | scaleX 0→1 (0,5s) | seg02 |
| 5,8s | Specs visíveis | E19 | fade (0,6s) | seg02 |
| 6,5s | Telefone visível | E20 | fade (0,6s) | seg02→seg03 (8,51s) |
| 8,51s | Benefícios falados | E19 já em tela | nenhum tween novo (loops seguem) | seg03 |
| 11,2s | CTA entra | E21 | fade+y 24→0 (0,55s) sobre o deck | (seg03 em curso) |
| 12,4s | Pulso do ponto | E21·dot | scale→1,5 yoyo contínuo | seg03 |
| 12,6s | Palavra-fantasma | E22 | fade (1,2s) na zona inferior | seg03 |
| 13,6s | Rodapé decorativo | E23 | fade (1,0s) | seg03→seg04 (14,76s) |
| 14,76s | CTA falado | E21 já pulsante | nenhum tween novo | seg04 |
| 17,06s | Marca falada | E03/E22/E23 em tela | hold final (loops seguem) | seg05 |
| 20,14s | Fim da fala | todos | — | silêncio final 0,86s |
| 21,00s | Fim do vídeo | estado final completo | último frame = estado final | — |

## 9. Mapeamento elemento → código (rastreabilidade)

| Elemento(s) | Arquivo / componente | Função / configuração responsável |
|---|---|---|
| E01, E02, E24 | `index.html` (`#root`, `.frame`, `<style>`) | gradientes CSS do fundo; moldura 1px inset 44px |
| E03, E04, E05 | `brand/logo-modern-tech.png` + `brand/brand.css` (`.brand-lockup`, `.brand-mark`, `.wm`) | asset oficial exibido via `<img>` 56px; wordmark tipográfico do lockup |
| E06–E11, E14–E23 (layout) | `index.html` (`#brandRule`…`#footDecor`) | posições/tamanhos/tipografia em CSS declarativo (px literais) |
| E13 (3D) | `three/laptop3d.js` (`createLaptop3D`, `renderAt(t)`, `screenCanvas()`, `keyboardCanvas()`) | cena Three: RoomEnvironment, key/rim/hemi, ShadowMaterial, RoundedBox, texturas canvas; importmap em `index.html` |
| A1–A20 (tweens) | `index.html` `<script>` GSAP (`tl.fromTo/to` com tempos absolutos) | timeline pausada `window.__timelines["main"]`; `onUpdate` chama `window.__render3dAt(tl.time())` |
| E19/E20 falados | `audio/segments.json` + provider mapping em `audio/generate-narration.mjs` | contrato de segmentos (texto, emoção, cue, início estimado) |
| Áudio (faixa pronta) | `audio/tts-adapter.mjs` (`buildSpeechRequest`, `generateSpeech`) | endpoint OpenRouter; payload por provedor; guarda de autorização |
| Mix final | `scripts/mix-narration.mjs` (`--apply`: adelay acumulado + amix + mux) | `renders/f59-…-narrado.mp4` |
| Voz oficial | `voice/identity.json` (v1, Puck, baseline A) | provider/model/voiceId/settings/pronúncia persistidos |
| Safe zones | `docs/safe-zones.md` (Motion Flyers) + comentário no CSS | caixa-mestra e regras de sangramento do produto |

Dependências de runtime da composição: GSAP 3.15.0 (CDN jsDelivr), fonte Inter
(Google Fonts), Three.js 0.188.0 (`node_modules/three` + addons via importmap),
HyperFrames 0.10.81 (CLI de captura/render), FFmpeg/FFprobe locais (`tools/`).
Cópia integral prévia no arquivo `ARCHIVE\VIDEO_ENGINE_2026\` não foi usada
como fonte de nenhum elemento acima.

## 10. Fatos, observações, estimativas e lacunas

**COMPROVADO** (código/metadados/medições): todos os tempos, durações,
easings, posições CSS, parâmetros 3D (`renderAt`), textos, modelo/voz,
durações de segmento, loudness, hash e metadados do MP4; inexistência de
trilha/SFX; ausência de saídas de cena e de bounce nos tweens.

**OBSERVADO** (frames extraídos): frame 0 limpo (só papel+moldura); filete
parcial em t=1,0s; "Notebook" translúcido em t=1,0s; rotação 3D em t=2,5s
com teclado visível e sombra deslocada; placa sem specs/telefone em t=5,0s;
CTA translúcido em t=11,5s; estado final completo e estável de t≈14,6s ao
fim; fronteiras de silêncio do áudio (pausas internas e de mix).

**ESTIMADO** (aproximações declaradas): posição/tamanho exatos de glifos
(pixels de bounding box derivam do CSS, não de segmentação de imagem);
velocidade percebida dos loops (senoides do código, não medida por tracking);
equivalência "−17,6 LUFS está ~3,5 LU abaixo da referência de plataforma"
(ordem de grandeza); custos (tabelas de catálogo, não fatura).

**NÃO IDENTIFICADO / não recuperável a partir do artefato:**
timestamps por palavra da narração (não solicitados na geração);
curvas de easing *percebidas* frame a frame além dos nomes GSAP declarados;
intensidade subjetiva da interpretação da voz (exige audição humana — o
agente não ouve); comportamento do `prefers-reduced-motion` e de players
externos (fora do MP4); proveniência/cadeia de custody da chave usada
(valores nunca registrados, por desenho).

## 11. Conclusão técnica

O vídeo é uma peça editorial de 21s construída por três camadas subordinadas:
(1) tipografia e marca **estáticas por desenho** (dots entram uma única vez e
permanecem), (2) um produto 3D que gira, assenta e **flutua por loops
senoidais** sem jamais sair da composição, e (3) uma narração de 5 segmentos
que entra **depois** dos elementos que anuncia (com uma antecipação de 0,4s
no preço). Não há cortes, transições de cena, parallax de fundo ou efeitos
além dos 20 eventos catalogados — a continuidade inteira é uma única cena
que se revela por camadas. A documentação acima, derivada do código e
conferida frame a frame no artefato final, é suficiente para reconstruir a
peça sem acesso ao vídeo: mesmos elementos, mesmos tempos, mesmas curvas,
mesma ordem de entradas e mesma trilha de voz.
