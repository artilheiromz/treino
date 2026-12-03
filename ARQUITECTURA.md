# Arquitectura — Treino Bruno

## Regra principal (pedido do Bruno, 9 Nov 2026)

A natação é só o início. A seguir vêm as caminhadas, que vão evoluir para corrida, depois musculação, talvez crossfit, e padel.

**Qualquer alteração à app tem de a deixar preparada para receber novos tipos de exercício sem reestruturar tudo.** Antes de escrever código novo, pergunta: "isto funciona igual quando houver corrida ou musculação?"

## Como deve crescer

O modelo de dados já é genérico. Cada registo em `atividades` tem um `tipo` (`natacao`, `caminhada`, …) e campos próprios desse tipo. Um tipo novo não muda pesagens, metas nem perfil.

O objectivo é que acrescentar um tipo novo seja **acrescentar uma entrada num registo de tipos** e não mexer em cada ecrã. A ideia é um objecto `TIPOS` em que cada tipo diz:

- **Identidade:** `nome`, `ico`, `cor`.
- **Resumo e tabela:** `resumo(a)`, para o cartão do dia, e `linha(a)`, para a tabela de actividades.
- **Agregados:** `stats(lista)`, com os totais por período.
- **Evolução:** `recordes(lista)` e `conquistas(lista)`.
- **Plano:** `plano`, opcional, com as sessões planeadas desse tipo.

Os ecrãs (Início, Treinos, Progresso, Evolução, Plano) percorrem `TIPOS` em vez de terem `if (tipo === "natacao") … else …`.

### Exemplos de campos por tipo (quando chegarem)

| Tipo | Campos típicos |
|---|---|
| Natação | distância, piscinas, ritmo /100 m, estilos, tempo parado, maior bloco |
| Caminhada / corrida | distância (km), ritmo /km, desnível, cadência |
| Musculação | exercícios × séries × repetições × carga, volume total |
| Crossfit | WOD, formato (AMRAP/EMOM/For time), rondas ou tempo |
| Padel | duração, sets/resultado, parceiro, intensidade |

Os campos comuns a todos (data, início/fim, duração, frequência cardíaca média e máxima, zonas, kcal e sensação) devem ser tratados uma só vez, de forma igual para todos os tipos.

## Pontos actuais ainda específicos da natação (v1.6.0)

Ficam para generalizar quando entrar o próximo tipo de exercício:

- `swims()` e `walks()`, mais ternários `tipo === "natacao" ? … : …` no Início, nos Treinos e na tabela de actividades.
- `agenda(d)` tem os dias de caminhada fixos (terça e sábado). O plano semanal deve passar a ser uma lista de dias por tipo.
- `PLANO` e o separador Plano são só de natação. Devem passar a ter um plano por tipo (ou sessões com `tipo`).
- `recordes()` e `conquistas()` (Evolução) são calculados só a partir dos treinos de natação e das pesagens.

## Cores das conquistas (v1.7.0)

As categorias estão no registo `CATS`, com uma cor por tipo de exercício e uma para as gerais:

| Categoria | Cor |
|---|---|
| Gerais (início, consistência, n.º de treinos) | dourado |
| Natação | azul |
| Caminhada e corrida | verde-lima |
| Musculação | laranja |
| Crossfit | magenta |
| Padel | violeta |
| Coração (qualquer exercício) | vermelho-coral |
| Corpo e peso | verde-água |

Um tipo novo usa a sua entrada em `CATS`. As conquistas com `cat` igual a esse tipo aparecem sozinhas, com a legenda. Uma conquista que vale para qualquer exercício vai para `geral` ou `coracao`.
- Os gráficos e tiles de Treinos estão divididos em "Natação" e "Caminhadas". Devem ser gerados a partir de `TIPOS`.

## Conquistas (v1.8.0)

- `conquistas()` devolve uma lista de `{id, cat, ic|txt, t, d, data, falta}`. As que se repetem têm também `niveis:[bronze, prata, ouro]` e `conta`.
- Funções de apoio genéricas, que servem para qualquer tipo: `segDe`, `addDias`, semanas cumpridas, meses perfeitos e `marcos(id)`.
- **Marcos manuais**: `DADOS.marcos = [{data, id}]`, para coisas que o relógio não mede. Exemplos: `sexta_sem_copos`, `calcas42` e `calcas40`.
- **Campos opcionais por treino**:
  - `crawlBloco`: piscinas seguidas só em crawl.
  - `blocoTempo`: duração do maior bloco sem parar.
  - `corridaSeguida`: minutos seguidos a correr.
- **Semana cumprida**: todas as sessões do plano dessa semana; se não houver plano, 3 ou mais treinos de qualquer tipo.

## Actualizar dados (várias conversas)

Os dados podem ser actualizados a partir de mais do que uma conversa com o Claude. Antes de mexer nos dados:

1. `git pull` no repositório.
2. Desencriptar o `dados.enc.json` do GitHub para a cópia local de trabalho, que nunca vai para o repositório.
3. Só depois acrescentar o que é novo, voltar a encriptar e fazer o commit.

Nunca editar a partir de uma cópia local antiga: isso apagaria os registos feitos noutras conversas.

## Musculação (v1.9.0)

- **`TIPOS`** é o registo dos tipos de exercício: natação, caminhada e musculação, com nome e cor. Um tipo novo (corrida, padel) acrescenta-se aqui e em `agenda()`.
- **`EX`** é a biblioteca de exercícios: nome, músculos, equipamento, passos e cuidados.
- **`ANIM`** guarda as animações:
  - cada uma tem poses-chave com pontos nomeados, que `poseEm()` interpola;
  - `desenharFig()` desenha a figura, de lado ou de frente, com o músculo destacado e o equipamento;
  - para criar uma animação nova, basta acrescentar uma entrada.
- **`GINASIO`** tem os treinos A, B e C, com o dia da semana, o aquecimento, os exercícios e os alongamentos. `GIN_INI` é a data de início.
- **Registo:** `ex` é um mapa `id → [kg por série]`; `reps` é opcional (10 por omissão). O volume é carga × repetições.


## Ilustrações realistas (v3)
- **Kit de desenho:** `gr`, `grN`, `cyl`, `sph`, `seg`, `membroD`, `liso`, `quadro`, `brilho`, `sombra`, `vinco`, `luz`, `fib`.
  - Cada imagem cria os seus próprios gradientes, com ids únicos (`RG`, `realRender`).
  - A luz vem de cima à esquerda.
- **Desenhos feitos à mão:** `REAL.puxada` (de trás) e `REAL.legPress` (de lado).
- **Restantes exercícios:** `GEN[id]` define:
  - enquadramento `box:[x0,y0,x1,chão]` nas unidades das poses (200×150);
  - `c` (-1 para quem está de barriga para baixo);
  - `fr:1` para vista de frente;
  - equipamento em `back` / `mid` / `front` / `farEq`;
  - opcionalmente `kf` / `base` / `baseX` para outras poses.
- **Poses:** vêm de `ANIM[id]` (com `META`). Os músculos vêm de `MUSC_MAPA[id]`.
- **Exercício novo:**
  1. Juntar a pose em `ANIM`.
  2. Juntar os músculos em `MUSC_MAPA`.
  3. Juntar uma entrada em `GEN`, que regista o exercício em `REAL` automaticamente.
- **Para o futuro:** fica em aberto, para outro dia, fazer renders 3D no Blender.


## Vídeos dos exercícios (MoveKit, v1.16.0)
- **Original:** o pack completo (588 vídeos, posters e metadata) está no repositório **privado** artilheiromz/movekit. `uso-treino.json` liga cada id da app ao vídeo MoveKit correspondente.
- **Na app:**
  - `media/<id>.v` é o vídeo MP4 a 960 px, encriptado.
  - `media/<id>.p` é o poster JPG a 640 px, encriptado.
  - Formato de cada ficheiro: [iv de 12 bytes][AES-GCM].
  - A chave sai de PBKDF2 (600 mil iterações) com o código de acesso e o sal de `media/index.json`.
- **Juntar ou trocar um vídeo:**
  1. Converter com ffmpeg: `-an -vf scale=960:-2 -c:v libx264 -crf 27 -movflags +faststart`; poster com `scale=640:-2`.
  2. Gravar como `<id>.mp4` e `<id>.jpg` numa pasta.
  3. Correr `node treino-dados/midia.js <pasta> treino/media`.
- **Funções:** `midiaURL(id,"v"|"p")` desencripta e devolve um blob URL. `ligarVideo` troca o desenho da ficha pelo vídeo. As miniaturas usam `data-mt` e são ligadas sozinhas, por MutationObserver.

## Mapa de músculos realista (v1.17.0)
- `media/<id>.m` é a imagem JPG (431×560) do boneco MoveKit de frente e de costas com os músculos pintados, encriptada como os vídeos.
- **Gerar:** os scripts ficam fora do repositório público (em `/home/claude/mm`):
  - `base.py` tira as duas bases dos vídeos (frente: abdominals-stretch-variation-two; costas: smith-machine-standing-shrugs, sem a máquina) e retira o vermelho original.
  - `render.py` tem os contornos de cada músculo (lado esquerdo, espelhado) e a tabela de principal/ajuda por exercício (`EXM`).
  - Gravar como `<id>.m.jpg` numa pasta e correr `node treino-dados/midia.js <pasta> treino/media`.
- **Na app:** `ligarMapa(ov,id)` troca o mapa desenhado (`mapaMusc`) pela imagem; se a imagem faltar, fica o desenho.

## Cargas por série (v1.18.0)
- O Bruno escreve no telemóvel a carga de cada série. Fica em localStorage, na chave `cargas-<AAAA-MM-DD>` = `{idExercício:[kg|null,…]}`.
- As caixas só aparecem em dias de ginásio até hoje que ainda não têm registo em `dados.enc.json`.
- Unidades: `UNID` define `prancha` em segundos e `abdominal` em repetições; os outros exercícios são em kg.
- O botão "Enviar cargas ao Claude" usa `navigator.share`; se não houver, copia o texto. O Claude regista essas cargas em `ginasio[].ex` como sempre.
- `historicoEx` junta as cargas locais de dias sem registo, para a "última vez" e o recorde.

## Exercícios trocados (v1.19.0)
- O Treino B usa `flexoraDeit` (cadeira flexora deitada) em vez de `stiff`. O `stiff` continua definido em EX/EX_MK, mas sai do plano.
- Um exercício novo precisa de entrada em `EX`, `EX_MK`, `MUSC_MAPA` e no plano (`GINASIO`), mais os ficheiros `media/<id>.v|.p|.m`. Para o desenho de recurso basta apontar `ANIM`, `GEN` e `META` para um exercício parecido.
- `treino-dados/midia.js` é o script que encripta os media; os scripts do mapa de músculos estão no repositório privado movekit, em `ferramentas/mapa-musculos`.
