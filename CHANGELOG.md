# Registo de versões — Treino Bruno

Cada alteração ao código da app tem uma versão nova, registada aqui e marcada no GitHub com uma tag (`vX.Y.Z`).
As actualizações só de dados (pesagens, treinos) não mudam a versão: ficam no histórico de commits como `Dados: …`.

As tags e os Releases são criados automaticamente pelo GitHub (`.github/workflows/versoes.yml`) sempre que a versão muda.

Numeração: **X** = mudança grande na app · **Y** = funcionalidade nova · **Z** = correcção ou ajuste pequeno.

## v1.22.0 — 8 Dez 2026
**Repetições por série no ginásio**, a pedido do Bruno, para não ter de as escrever no chat:
- **Duas caixas por série:** uma para o peso e outra para as repetições. Quando a caixa das repetições está vazia, mostra a cinzento o valor do plano (10 ou 12). Fica guardado no telemóvel em `reps-<dia>`, separado das cargas.
- **"Copiar cargas para o Claude":** o texto passa a mostrar peso × repetições em cada série (ex.: 20 kg × 12 · 25 kg × 12).
- **Registo:** o campo `reps` aceita uma lista por série. O resumo mostra "12 repetições por série" quando são todas iguais, ou a lista quando mudam. O volume levantado usa as repetições de cada série.
- **Treino A de 8 Dez registado:** supino reto 20 · 25 · 35 kg, Chest Incline 25 · 30 · 35 e voador 15 · 20 · 25, todos a 12 repetições; Shoulder Press 20 · 20 · 20; elevação lateral 3 · 3 · 3; tríceps 15 · 20 · 20. Falta juntar os dados do relógio.

## v1.21.0 — 8 Dez 2026
**Treino A passa a usar as máquinas do ginásio do Bruno (Technogym)**, a pedido dele:
- **Supino inclinado com barra → Supino inclinado na máquina** (Chest Incline). Era esta a máquina a que se chamava "supino na máquina".
- **Supino na máquina → Voador na máquina** (Pectoral Machine), em 3 × 12, porque o ginásio não tem Chest Press.
- **Desenvolvimento na Smith → Desenvolvimento na máquina de ombros** (Shoulder Press).
- **Fichas novas:** cada exercício novo tem vídeo MoveKit (incline-machine-chest-press, machine-pec-fly, selectorized-overhead-press-machine), como fazer, erros, benefícios e mapa de músculos.
- **Cargas de 8 Dez já escritas no telemóvel:** passam sozinhas para os exercícios novos. A Chest Incline estava nas caixas do supino na máquina, o voador nas do inclinado e a Shoulder Press nas da Smith.
- **Registo de 1 Dez corrigido:** o supino na máquina passa a Chest Incline e a Smith passa a Shoulder Press. O supino reto com barra continua no plano.

## v1.20.0 — 7 Dez 2026
**Plano de natação, fase 2 · Consistência (9 Dez a 15 Jan, 15 sessões)**, a pedido do Bruno: distâncias moderadas para cumprir e sentir-se bem, em vez de metas altas.
- **Distâncias:** 700 m nas primeiras semanas, a subir cerca de 50 m por semana até 800–850 m em Janeiro. Ficam abaixo do que o Bruno já fez nos melhores dias (1000 m).
- **Três tipos de sessão, à vez:**
  - Base contínua: blocos de crawl com bruços pelo meio, cada vez mais longos.
  - Técnica: piscinas soltas de crawl com braçada longa, mais blocos curtos.
  - Ritmo leve: uma escada de piscinas, com crawl enquanto der e bruços para recuperar.
- **Sem sprints fortes nem pernas de costas.** Os blocos finais são curtos, porque eram os que ficavam esquecidos.
- **Mínimo para contar:** cada sessão diz qual é o mínimo para os dias difíceis (aquecimento e bloco principal).
- **Semanas de festas:** só 2 sessões, com a sexta 25 Dez e a sexta 1 Jan livres.
- **Teste de 10 minutos a 15 Jan,** com o objectivo de pelo menos 13 piscinas.
- **No separador Plano:** as fases aparecem com título. Na ficha do dia aparece "fase 2 · sessão X de 15".
- **Conquistas:** "Plano de natação completo" passa a contar só a fase 1. Há uma conquista nova, "Fase da consistência completa". "Teste batido" aponta para 15 Jan.
- **Dados:** natação de 7 Dez (sessão 12, teste de 10 min: 300 m) e pesagem de 5 Dez.

## v1.19.0 — 3 Dez 2026
**O stiff adaptado sai do Treino B e entra a cadeira flexora deitada**, a pedido do Bruno (poupa a zona lombar):
- **Ficha nova:** vídeo MoveKit (lying-leg-curl), como fazer, erros a evitar, benefícios e mapa de músculos (parte de trás da coxa; glúteos e gémeos a ajudar).
- **Treino B:** passa a ser abdutora, flexora sentada, flexora deitada, extensora, leg press e panturrilha.
- **Registo de 3 Dez:** as cargas que estavam no stiff (25 · 25 · 25 kg) passam para a flexora deitada, que foi o que se fez. Ficam a aparecer como sugestão no próximo Treino B.
- **Sem internet:** se o vídeo não carregar, aparece o desenho da cadeira flexora.
- O stiff continua guardado na app, caso volte a ser preciso.

## v1.18.4 — 3 Dez 2026
- **Resumo do treino de ginásio:** quando um exercício foi feito com outro número de repetições, aparece por baixo do nome, por exemplo "12 repetições por série". O peso levantado do treino já entrava com essas repetições.
- **Dados:** primeiro treino de pernas (Treino B, 3 Dez).

## v1.18.3 — 1 Dez 2026
- **Correcção:** o separador Progresso → Treinos ficava vazio depois do primeiro treino de ginásio, porque a tabela de actividades esperava uma distância em todos os registos.
- **Progresso → Treinos:** nova secção **Ginásio** com o número de treinos, o tempo, o peso total levantado (carga × repetições) e as calorias. Na tabela de actividades, os treinos de ginásio aparecem como "Ginásio A/B/C", com o peso levantado.

## v1.18.2 — 1 Dez 2026
- **Copiar cargas:** o botão passa a chamar-se "Copiar cargas para o Claude" e copia logo o resumo. Basta colá-lo na conversa. A partilha do iPhone não mostrava o Claude como destino.
- **Resumo do treino de ginásio:** mostra por baixo de cada exercício o que foi feito em vez dele, quando houve troca de máquina (por exemplo, "feito: na máquina de ombros"). As cargas já não partem para a linha seguinte.
- **Dados:** primeiro treino de ginásio (Treino A, 1 Dez).

## v1.18.1 — 30 Nov 2026
- **Mapa de músculos:** se a app já estava aberta antes de haver imagens novas, a lista de imagens ficava desactualizada e aparecia o mapa antigo, por exemplo na bicicleta. Agora, quando falta uma imagem, a app vai buscar de novo a lista ao servidor.
- **Caixas de carga por série:** passam a aparecer também nos dias de ginásio futuros que ainda não têm registo, para já as poderes ver e preparar.

## v1.18.0 — 30 Nov 2026
**Registo da carga de cada série no próprio telemóvel:**
- **No treino do dia:** cada exercício do ginásio tem caixas "Série 1, 2, 3" por baixo, para escrever a carga à medida que fazes. A prancha regista segundos e o abdominal repetições.
- **Sugestão:** cada caixa vazia mostra a carga da última vez, a cinzento.
- **Na ficha:** as mesmas caixas aparecem por baixo das séries, ligadas às da lista.
- **Guardado:** fica guardado neste telemóvel (`cargas-<dia>`) e não se perde ao fechar a app.
- **Enviar ao Claude:** um botão no fim da lista abre a partilha do iPhone com o resumo pronto, por exemplo "Supino reto com barra: 20 · 22,5 · 25 kg". Depois de o Claude registar o treino, as caixas dão lugar ao resumo.
- **"Última vez":** passa a contar também as cargas escritas no telemóvel em dias que o Claude ainda não registou.

## v1.17.3 — 30 Nov 2026
**A app actualiza-se sozinha quando há versão nova:**
- O GitHub Pages deixa o iPhone guardar a app até 10 minutos, por isso as mudanças demoravam a aparecer.
- Ao abrir a app, ou ao voltar a ela, a app vê no servidor se há versão nova. Se houver, recarrega logo, sem pedir o código.
- Nunca recarrega com uma ficha de exercício aberta. Nesse caso, espera pela próxima vez que voltares à app.

## v1.17.2 — 30 Nov 2026
**A primeira ficha já não mostra o desenho antigo antes do vídeo:**
- Ao desbloquear a app, a chave dos vídeos é preparada logo em segundo plano. Antes só era preparada ao abrir a primeira ficha, o que atrasava o vídeo.
- Enquanto o vídeo e o mapa de músculos carregam, aparece um espaço cinzento a brilhar em vez do desenho antigo. Depois aparece a imagem do exercício e, logo a seguir, o vídeo.
- O desenho só aparece se o vídeo não carregar de todo, por exemplo sem internet.

## v1.17.1 — 30 Nov 2026
**Ficha do exercício com o mesmo estilo de vidro do resto da app**, em vez do fundo preto:
- **Fundo:** o mesmo azul de água do ecrã inicial.
- **Topo:** o nome, os músculos e as séries ficam num cartão de vidro em destaque.
- **Secções:** cartões translúcidos, com um ícone ao lado de cada título.
- **Cores por secção:** Erros a evitar a vermelho (✕), Atenção a amarelo (!), Benefícios a verde (✓).
- **Como fazer:** passos numerados em círculos.
- **Vídeo e mapa de músculos:** com borda de vidro.

## v1.17.0 — 30 Nov 2026
**Músculos trabalhados com o boneco real dos vídeos MoveKit**, em vez do mapa desenhado:
- Cada ficha mostra o boneco de frente e de costas, com o músculo principal a vermelho e os que ajudam a rosa, para os 21 exercícios.
- A frente vem de um vídeo com o boneco parado de pé. As costas vêm do vídeo de encolhimento na Smith, sem a máquina e a barra.
- O vermelho original dos vídeos foi retirado e os músculos de cada exercício foram pintados por cima, mantendo as linhas do corpo visíveis.
- As imagens ficam encriptadas em `media/<id>.m`, como os vídeos. Se alguma faltar, aparece o mapa desenhado antigo.

## v1.16.1 — 30 Nov 2026
**Fichas dos exercícios mais detalhadas**, com os textos do MoveKit traduzidos para português:
- **Como fazer:** 6 passos detalhados por exercício.
- **Erros a evitar** (secção nova): os 4 erros mais comuns de cada exercício e o que cada um provoca.
- **Atenção, no teu caso:** os cuidados pessoais que já lá estavam continuam, como os joelhos, a lombar e começar leve.
- **Benefícios** (secção nova).
- **Ajustes:**
  - Passadeira: usar as barras só para equilíbrio.
  - Rosca: um braço de cada vez.
  - Bicicleta: no aquecimento, um ritmo em que ainda consegues falar.

## v1.16.0 — 30 Nov 2026
**Vídeos 3D reais em todos os exercícios do ginásio**, a partir do MoveKit Complete Pack comprado pelo Bruno (licença MK-LIC-92ZEK-6JVZF-N8RQR).
- **Ficha de cada exercício:**
  - Mostra o vídeo da animação em loop: um boneco 3D com o músculo trabalhado a vermelho, na máquina certa.
  - As dicas aparecem por baixo do vídeo.
  - O mapa dos músculos, os passos e os cuidados ficam como estavam.
- **Plano e treino do dia:** as miniaturas dos exercícios passam a ser imagens 3D, em vez dos desenhos.
- **Escolhas:**
  - Bicicleta: bicicleta estática normal, de spinning, a pedido do Bruno. O texto da ficha foi actualizado.
  - Rosca alternada: rosca com halteres, com a palma para cima, porque é a que mais trabalha o bíceps.
- **Privacidade e licença:**
  - Os vídeos ficam no repositório encriptados com o mesmo código de acesso dos dados, em `media/`, e só se vêem na app depois de pôr o código.
  - O pack completo fica guardado no repositório privado artilheiromz/movekit.
- **Leve:** os 21 vídeos foram reduzidos para 960 px e ocupam cerca de 4 MB no total.
- **Sem vídeo:** se não houver vídeo para um exercício, ou se a ligação falhar, mostra-se o desenho de antes.

## v1.15.2 — 27 Nov 2026
- **Plano de natação adiado uma semana:** a semana de 23 a 29 Nov fica como pausa, sem natação planeada.
  - Sessão 9 (Resistência): passa para 30 Nov.
  - Sessão 10 (Técnica + base): passa para 2 Dez.
  - Sessão 11 (Intervalos): passa para 4 Dez.
  - Sessão 12 (Novo teste + resistência): passa para 7 Dez.
  - O plano passa a terminar a 13 Dez (semana 6).
- **Ginásio:** continua a começar a 1 Dez.

## v1.15.1 — 20 Nov 2026
- **Dados sempre actualizados:** quando se volta à app (que o iPhone mantém aberta em segundo plano), ela vai buscar de novo os dados. Se o Claude tiver actualizado alguma coisa, como um treino, uma pesagem ou um recorde, o ecrã mostra logo a versão nova. Antes era preciso fechar a app de vez e voltar a abri-la.

## v1.15.0 — 19 Nov 2026
Correcções às ilustrações, a partir da revisão do Bruno:
- **Supino reto, supino inclinado e stiff:** a barra vê-se agora em perspectiva, de um disco ao outro. O disco do lado de lá aparece inteiro; o do lado de cá aparece transparente, para não tapar os músculos.
- **Desenvolvimento na Smith:** passa a mostrar as duas guias verticais da máquina, com a barra presa nos ganchos.
- **Cadeira flexora e extensora:** uma seta laranja mostra para onde vai a perna em cada uma: na flexora dobra para trás, na extensora estica para a frente. O movimento passou a ser em arco.
- **Setas de movimento:** aparecem em todos os exercícios novos e mostram o caminho da fase de força.
- **Panturrilha no leg press:** desenho novo com a máquina detalhada do leg press. Os joelhos ficam quase esticados, só os tornozelos mexem, e os gémeos aparecem como músculo principal.
- **Remadas:** um círculo no canto mostra a pega, triângulo (mãos juntas) ou barra (mãos afastadas). Na remada com barra, a barra vê-se em perspectiva.
- **Face pull:** desenho novo visto de trás, como na puxada, com a corda, os cotovelos altos e o deltoide posterior e o trapézio destacados.
- **Rosca alternada:** passa a ser vista de frente, com os halteres inteiros e o antebraço destacado.
- **Animações mais leves:** a perna e o braço do lado de lá deixam de usar um filtro pesado. Ficam mais escuros através da própria cor, e as animações correm mais fluidas.
- Todos os ossos mantêm o comprimento durante o movimento, sem braços nem pernas a encolher a meio.

## v1.14.1 — 19 Nov 2026
- **Prancha:** os antebraços estavam virados para os pés. Agora apontam para a frente, para o lado da cabeça, com os cotovelos debaixo dos ombros, como na prancha real. Corrigido também na animação simples.

## v1.14.0 — 19 Nov 2026
O estilo realista (v3), aprovado pelo Bruno, passa para **todos os exercícios do ginásio e aquecimentos**: 21 ilustrações.
- **Motor genérico:** um corpo realista de lado (ou de frente, na elevação lateral e na cadeira abdutora) é desenhado a partir das poses das animações. Inclui tronco, calções, pernas com sapatilhas, braços, cabeça de perfil e a perna e o braço mais afastados, mais escuros.
- **Músculos certos em cada exercício**, a partir do mapa de músculos da ficha:
  - vermelho forte para os principais, que brilham na fase de força;
  - rosado para os que ajudam.
  - Grupos incluídos: peito, ombros, deltoide posterior, trapézio, dorsais, lombar, abdominais, bíceps, tríceps, antebraço, glúteos, abdutores, quadríceps, posteriores da coxa e gémeos.
- **Equipamento realista em cada exercício:**
  - bancos e estofos com costuras;
  - torres com pilha de pesos e roldanas;
  - cabos, discos, halteres, rolos das cadeiras extensora e flexora;
  - bicicleta reclinada com volante;
  - passadeira com tapete.
- **Supinos e Smith:** o disco desenhado é o do lado de lá da barra, para não tapar o peito e os ombros. Deste lado vê-se só a ponta da barra.
- **Rosca alternada:** passa a ser vista de lado, com um braço a subir enquanto o outro desce.
- **Cadeira abdutora:** as pegas ficam mais para fora, para se verem os músculos do lado da anca.
- **Correcção:** as animações em ciclo (bicicleta, passadeira) podiam falhar no primeiro instante.
- A caixa "Vista de lado" deixa de aparecer nos exercícios novos, porque o desenho principal já mostra o movimento.

## v1.13.0 — 19 Nov 2026
Terceira versão das ilustrações detalhadas, agora em **dois exercícios** para comparar: **puxada pronada** (vista de trás) e **leg press 45°** (vista de lado, nova).
- **Novo kit de desenho mais realista:** cada braço, perna e peça da máquina tem sombreado próprio conforme a direcção da luz (brilho, meio-tom, sombra e luz reflectida), com sombras suaves de contacto e reflexos.
- **Músculos com volume:** gradiente próprio, fibras escuras e claras, e um brilho extra na fase em que fazem força.
- **Máquinas mais reais:** metal cromado nas guias e calhas, estofos com costuras, e discos de 20 kg no leg press, que sobem com a plataforma.
- **Leg press 45°:**
  - Mostra quadríceps e glúteos (principais), e posteriores da coxa e gémeos (ajudam).
  - O joelho dobra e estica de forma calculada, sem nunca trancar.
  - A perna mais afastada aparece por trás, mais escura.
- Os exercícios cuja ilustração principal já é de lado não repetem a caixa "Vista de lado".
- As imagens de cada ficha usam ids próprios, para várias imagens na mesma página não se misturarem.
- A animação foi limitada a cerca de 30 imagens por segundo, para poupar bateria.

## v1.12.0 — 19 Nov 2026
Segunda versão da amostra da **puxada pronada**, mais realista (ainda só neste exercício, para aprovação).
- **Máquina com mais pormenor:** roldana com raios, guias, pilha de placas numeradas com pino de selecção laranja, almofadas das coxas, pegas da barra e sombra no chão.
- **Músculos com mais anatomia:** fibras em leque no grande dorsal, trapézio e rombóides, eretores da coluna, infraespinhoso e redondo maior.
- **Movimento mais real:** as omoplatas descem e juntam-se ao puxar, e a cabeça inclina ligeiramente.
- **Corpo com mais pormenor:** tríceps com as duas cabeças, deltóide posterior com fibras, punhos com dedos, sapatilhas e calções com pregas.
- As etiquetas de dica afastam-se dos cantos arredondados do cartão.

## v1.11.0 — 19 Nov 2026
Amostra de ilustração detalhada, só na **puxada pronada**, para o Bruno aprovar antes de passar para os outros exercícios.
- **Desenho mais realista**, em vez do boneco:
  - corpo visto de trás com sombreado em tons de cinzento, ombros, braços e costas desenhados, e linhas anatómicas;
  - fundo branco, como nas ilustrações de ginásio.
- **Máquina completa:** torre, roldana, cabo, barra larga, banco, e a pilha de pesos, que sobe quando se puxa a barra.
- **Músculos:** a grande dorsal (principal) a vermelho, que acende na fase de esforço. O trapézio, os rombóides e os ombros (que ajudam) a vermelho claro.
- **Animação contínua e sequência de 3 imagens** (1 Início, 2 Meio, 3 Fim). A imagem da fase actual fica marcada enquanto a animação corre.
- **Frase da fase e notas de técnica:** "Peito para cima" e "Cotovelos descem".
- **Vista de lado:** a animação simples continua por baixo, numa caixa própria.
- Os outros exercícios continuam com a figura da v1.10.0.

## v1.10.0 — 19 Nov 2026
Animações dos exercícios muito melhoradas, a pedido do Bruno (as da v1.9.0 eram demasiado básicas).
- **Figura com volume:** corpo desenhado com formas cheias e contorno, em vez de traços. O braço e a perna do lado de lá aparecem mais escuros, para dar profundidade.
- **O músculo acende quando trabalha:** o músculo principal fica laranja forte na fase de esforço e mais suave na volta.
- **Ritmo correcto:** a fase de esforço é mais rápida (cerca de 1 s) e a volta mais lenta (2 a 3 s), como deve ser feito.
- **Frase da fase por baixo da animação**, que muda em tempo real. Por exemplo: "Empurra a plataforma" e "Desce até cerca de 90°".
- **Seta e linha tracejada** com o caminho e o sentido do movimento.
- **Notas de técnica em cima da figura**, por exemplo "Rabo no banco", "Não trancar os joelhos", "Costas direitas" e "Cotovelo parado".
- **Novo quadro "Músculos trabalhados"** em cada ficha: um mapa do corpo (frente e costas) com o músculo principal a laranja forte e os músculos que ajudam a laranja claro.
- **Não foram usadas fotos de terceiros.** Uma biblioteca "livre" de fotos foi analisada, mas não indica a origem das imagens, por isso ficou de fora: todas as ilustrações são desenho próprio.

## v1.9.0 — 18 Nov 2026
**Musculação** entra na app como novo tipo de exercício (cor laranja), com os treinos da academia do Bruno.
- **Plano de ginásio a partir de 1 Dez:** terça, quinta e sábado. Natação continua à segunda, quarta e sexta.
  - **Treino A (terça), peito, ombros e tríceps:** supino reto, supino inclinado, supino na máquina, desenvolvimento na Smith, elevação lateral e tríceps na polia.
  - **Treino B (quinta), pernas, sem agachamento, para poupar os joelhos:** cadeira abdutora, cadeira flexora, stiff adaptado, cadeira extensora, leg press 45° e panturrilha no leg press.
  - **Treino C (sábado), costas, bíceps e abdominais:** puxada pronada, remada baixa com triângulo, remada baixa com barra, face pull, rosca alternada, prancha e abdominal (crunch).
- **Estrutura de cada treino:**
  - aquecimento de 8–10 min (bicicleta reclinada com encosto, ou passadeira);
  - exercícios de 3 × 10 com descanso de 60–90 s;
  - alongamento de 5 min, com lista para ir marcando.
- **Ficha de cada exercício** (toca no exercício):
  - animação própria: uma figura que faz o movimento, com o músculo trabalhado a laranja;
  - músculos, séries, passos de "Como fazer", "Atenção" e equipamento;
  - última carga e recorde;
  - botões Anterior e Seguinte para usar no ginásio.
- **No dia de ginásio:**
  - checklist "Antes de começar";
  - números para marcar cada exercício feito;
  - resumo do treino registado: tempo, kcal, frequência cardíaca, volume levantado e cargas por exercício.
- **Separador Plano:** passa a "Plano de treino", com os dias de ginásio nas semanas e uma secção "Plano de ginásio" com os três treinos e as fichas.
- **Conquistas de musculação:**
  - Primeira série, Ciclo completo (A, B e C na mesma semana) e Habitué do ginásio (10/25/50 treinos);
  - Mais peso, Carga dobrada, 5 toneladas num treino, 50 e 250 toneladas no total, e Todos os exercícios;
  - geral: Semana de ferro (3 natação + 3 ginásio na mesma semana).
- **Recordes de musculação:** mais peso levantado num treino e treino de ginásio mais longo. Na Evolução, um cartão "Cargas máximas" por exercício.
- **Início:** mostra o treino de ginásio do dia e o próximo treino (natação ou ginásio). O cartão da semana conta os treinos de ginásio.
- **Registo de dados:** `{tipo:"musculacao", treino:"A", ex:{supino:[20,20,25], …}}`, com as cargas em kg por série.

## v1.8.2 — 11 Nov 2026
- Novos recordes pessoais: **Ritmo mais rápido a nadar** (por 100 m, sem contar paragens) e **Mais crawl num treino**. Os dois também contam para a conquista Superação.
- Tabela "Treino a treino": novas linhas **Ritmo a nadar** e **Crawl**.
- Plano: os blocos de pernas passam a explicar que se fazem **de costas e sem prancha** (braços junto ao corpo), porque o Bruno ainda não tem prancha.
- Dados: treino de 11 Nov (sessão 4).

## v1.8.1 — 11 Nov 2026
- A conquista genérica "Um número abaixo" deu lugar a duas conquistas concretas: **Calças 42** e **Calças 40**. Ficam por ganhar mostrando o tamanho actual (44), e são marcadas quando o Bruno disser que lhe servem.
- Dados: data de aniversário (para "Aniversário activo"), tamanho de calças actual, 4 piscinas seguidas só em crawl a 3 Nov e maior bloco de 6:49 a 9 Nov.

## v1.8.0 — 10 Nov 2026
Novas conquistas aprovadas pelo Bruno (inquérito de 10 Nov) e níveis bronze/prata/ouro.
- **Níveis**: as conquistas que se repetem contam as vezes e ganham uma insígnia de bronze, prata ou ouro (ex.: Sexta-feira de campeão 1×/5×/10×).
- **Gerais**: Sexta-feira de campeão, Sexta sem copos, Fim-de-semana activo, 2/4/8/12 semanas seguidas, Mês perfeito, Volta por cima, Regresso, Madrugador, Feriado no ginásio (feriados de Moçambique), Aniversário activo, 30/100/180/365 dias de jornada, Superação, Hat-trick (3 recordes no mesmo treino) e Mais do que o plano.
- **Natação**: 1,5 km e 30 minutos sem parar, Só crawl 4/8/16, Descanso de atleta, 1,5 km e 2 km num treino, Teste 350/400/500 m, Ritmo abaixo de 3:00 e 2:30, Piscina rápida (30 s) e relâmpago (25 s), Água fria e Mês aquático.
- **Caminhada e corrida**: 5 km a caminhar, 1/5/10/20 minutos a correr, 5 e 10 km a correr, Maratona acumulada.
- **Coração**: Coração mais forte, Semana de fogo, Fornalha e Zona de queima.
- **Corpo e peso**: −25/−30/−40 kg, abaixo de 130/120/110 kg, IMC abaixo de 45/40/35, gordura abaixo de 40/35/30%, −10 e −20 kg de massa gorda, visceral abaixo de 15/12 e zona saudável, Músculo protegido, Pesagem fiel 4/8/12 e Um número abaixo.
- Dentro de cada grupo, as conquistas já ganhas aparecem primeiro.
- Novos campos opcionais nos dados: `marcos` (registos que o Bruno conta no chat, como sexta sem copos ou roupa um número abaixo), `perfil.aniversario`, `crawlBloco`, `blocoTempo` e `corridaSeguida`.
- A conquista "Abaixo dos 140" passou a ter outro identificador interno, sem efeito para o Bruno.

## v1.7.1 — 10 Nov 2026
Privacidade, a pedido do Bruno.
- Removida a conquista "Sem desculpas" e todas as referências a dias de medicação na app (avisos no Início e nos Treinos), para não aparecerem em imagens partilhadas nem em capturas de ecrã.

## v1.7.0 — 9 Nov 2026
Cores das conquistas por tipo de exercício e imagem de evolução geral (a pedido do Bruno).
- **Uma cor por categoria**, para se perceber logo de que tipo é cada conquista. Dourado: Gerais (início, consistência, número de treinos). Azul: Natação. Verde-lima: Caminhada e corrida. Laranja: Musculação. Magenta: Crossfit. Violeta: Padel. Vermelho-coral: Coração (em qualquer exercício). Verde-água: Corpo e peso.
- Legenda das cores no topo das Conquistas e uma bolinha com a cor ao lado do nome de cada grupo. Só aparecem as categorias que já têm conquistas; Musculação, Crossfit e Padel aparecem sozinhas quando entrarem esses treinos.
- As categorias passam a viver num registo único (`CATS`): para um exercício novo basta acrescentar uma entrada, sem mexer nos ecrãs.
- Conquistas reorganizadas: Semana completa e Sem desculpas passam a Gerais; Primeira caminhada passa a Caminhada e corrida; o plano de 5 semanas passa a Natação ("Plano de natação completo").
- Novas conquistas gerais: **Início da jornada** (primeiro treino de qualquer tipo), **10, 25 e 50 treinos**.
- Imagem "Partilhar a minha evolução": o título passa a **Treino e exercício · desde 10 Out** (já não é só natação); a 2.ª caixa mostra o **total nadado** em vez das piscinas do último treino; "Actualizado a" passa a ser a data do último registo (treino ou pesagem) e não o dia em que se carrega no botão.

## v1.6.0 — 9 Nov 2026
Novo segmento **Evolução** no separador Progresso, ao lado de Corpo e Treinos.
- **Conquistas** ao estilo das medalhas do Apple Watch, em 4 grupos: Natação, Consistência, Coração e Peso (29 ao todo). As conquistadas aparecem a cores com a data; as que faltam aparecem a cinzento com o que falta (ex.: "Faltam 125 m"). São calculadas automaticamente a partir dos treinos e pesagens.
- Tocar numa medalha abre-a em grande, com a descrição, a data e o botão **Partilhar esta conquista**.
- **Recordes pessoais**: mais piscinas num treino, treino mais longo, mais tempo a nadar, maior bloco sem parar, piscina de crawl mais rápida, menos tempo parado, teste de 10 minutos, mais calorias, frequência cardíaca média mais baixa, semana com mais metros e maior perda de peso numa semana.
- **Treino a treino**: tabela dos últimos 4 treinos lado a lado, com o melhor de cada linha a negrito.
- Gráficos de tendência: tempo parado, frequência cardíaca média e piscinas por treino.
- Botão **Partilhar a minha evolução**: cria uma imagem (1080×1350) com os números principais, as últimas conquistas e os recordes, e abre a folha de partilha do iPhone (guardar nas Fotos, WhatsApp, etc.).
- Novos campos nos treinos: tempo parado, maior bloco sem parar e piscina de crawl mais rápida.
- "FC" passa a aparecer por extenso como **frequência cardíaca** em toda a app.
- Correcção: o texto do teste de 10 minutos dizia 28 Nov; passa a 30 Nov.

## v1.5.0 — 9 Nov 2026
Novos dias de treino a pedido do Bruno: natação à **segunda, quarta e sexta** a partir de 9 Nov.
- A sessão 3 (Resistência), que ficou por fazer no sábado 7 Nov, passa para segunda 9 Nov; as sessões seguintes seguem em segunda/quarta/sexta até ao novo teste, que passa para **segunda 30 Nov**.
- Caminhadas opcionais passam para **terça e sábado** (até 8 Nov continuam a aparecer à quarta e ao domingo, como estavam).
- Plano e gráficos de semanas passam a ter 5 semanas (a 5.ª é só a do novo teste); título do separador Plano passa a "Plano de natação".

## v1.4.0 — 6 Nov 2026
Cartão do corpo no Início pensado para motivar.
- Passa a chamar-se **"O meu progresso"** e mostra em destaque os **kg perdidos no total** desde a primeira pesagem (10 Out), com o peso actual ao lado.
- **Mini-gráfico do peso** desde 10 Out, com o ponto de partida e a última pesagem.
- Três mini-cartões novos: **% da meta** (com anel de progresso até aos 100 kg), **semanas seguidas a descer** e **kg perdidos por semana, em média**. Substituem a gordura perdida, a % de gordura e a gordura visceral, que continuam no separador Progresso.

## v1.3.0 — 6 Nov 2026
Disposição dos ecrãs igual ao mockup em vidro (a v1.2.0 só tinha mudado cores e efeitos).
- **Início:** sem a faixa de quadradinhos no topo; cartão do corpo com o peso em destaque, etiqueta da variação desde 10 Out e três mini-cartões (gordura perdida, % gordura, visceral); cartão da semana com barra de sessões feitas e piscinas, tempo e caminhadas; aviso da pesagem em cápsula. O cartão "Plano" sai do Início (continua no separador Plano).
- **Treinos:** faixa da semana numa única cápsula de vidro; cartão da sessão com o número de piscinas em destaque; botão compacto "Cartão para a piscina"; blocos do treino com número (passa a ✓ quando feito), intensidade no título e piscinas à direita; caixas de verificação redondas no estilo da app.
- **Plano:** o próximo treino aparece como "Próximo".
- Barra de separadores mais fina e etiqueta "Feito" mais verde.

## v1.2.2 — 6 Nov 2026
- Correcção: o iPhone continuava a mostrar o ícone antigo guardado em cache. Os endereços do ícone e do manifest passam a levar a versão (`?v=122`), para obrigar o Safari a ir buscar o ícone novo.

## v1.2.1 — 6 Nov 2026
- Novo ícone da app em vidro (proposta A): fundo de água azul com um painel de vidro e a linha de ritmo cardíaco a branco. Substitui o ícone anterior no ecrã principal, no ecrã do código e no separador do browser.
- Para o iPhone mostrar o ícone novo é preciso apagar o atalho e voltar a adicioná-lo ao ecrã principal.

## v1.2.0 — 6 Nov 2026
Novo visual em vidro, inspirado no estilo do iOS 26 (aprovado a partir do mockup de 6 Nov).
- Fundo de água azul com reflexos de luz e superfícies translúcidas desfocadas em todos os cartões, linhas do plano, blocos do treino, botões e selectores.
- Barra de separadores flutuante em cápsula de vidro, com o separador activo destacado.
- Dia seleccionado, selector Corpo/Treinos e etiqueta "Hoje" em branco sólido; "Feito" em verde-menta; caminhadas em lilás.
- Tipografia do sistema do iPhone (SF Pro); ecrã do código e botão "Entrar" no mesmo estilo.
- O cartão da piscina mantém o fundo preto, para ler bem no ecrã bloqueado.

## v1.1.1 — 5 Nov 2026
- Descansos explicados: nos blocos com repetições aparece "desc. 30 s **entre repetições**" (na página do treino e no cartão da piscina), e o cartão lembra "entre blocos: cerca de 1 min".
- Resumo do treino mostra a frequência cardíaca pós-treino (no fim, 1 min e 2 min depois), para acompanhar a recuperação.

## v1.1.0 — 3 Nov 2026
Ajustes depois do primeiro treino (teste de nível de 3 Nov).
- **Cartão para a piscina:** na página de cada treino por fazer há um botão que abre o treino em letra grande, com os blocos numerados. Pensado para tirar print e pôr como fundo do ecrã bloqueado, porque na piscina não dá para mexer no telemóvel com as mãos molhadas.
- **Plano das sessões 2 a 12 reescrito em piscinas** (ex.: "4 × 4 piscinas: 2 crawl + 2 bruços"), com menos blocos por sessão para ser fácil de memorizar. Volume ajustado ao teste (12 piscinas em 10 min): semana 1 ≈ 2400 m, semana 2 ≈ 2900 m, semana 3 ≈ 3300 m, semana 4 ≈ 3800 m.
- **Resumo do treino mais completo:** piscinas, tempo a nadar, ritmo a nadar, kcal activas, esforço, SWOLF, metros por estilo, tempo por zona de FC, hora e temperatura da água, e detalhe do teste de 10 min.
- Progresso: o teste de 10 min mostra também o número de piscinas.

## v1.0.0 — 2 Nov 2026
Primeira versão no GitHub Pages.
- App instalável no iPhone em ecrã inteiro (sem a barra do Claude), com ícone e nome "Treino".
- Ecrã de código de acesso; os dados (pesagens e actividades) ficam encriptados em `dados.enc.json` (AES-GCM, chave PBKDF2). Opção "Lembrar neste telemóvel" e botão **Bloquear** no Início.
- Site marcado para não ser indexado por motores de pesquisa.
- Número da versão visível no fundo do Início.

## Versões anteriores (dentro do Claude, antes do GitHub)
- **v0.3 — 2 Nov 2026:** nome mudado para "Treino Bruno"; ícone do separador Treinos passou de nadador para actividade genérica.
- **v0.2 — 2 Nov 2026:** menu de entrada (Início); Treinos dia a dia com faixa da semana e resumo dos dias feitos; Progresso com Corpo/Treinos, vista geral ou por data/semana; caminhadas opcionais (qua e dom); ritmo médio calculado a partir do ritmo do Apple Watch.
- **v0.1 — 2 Nov 2026:** primeira app: Hoje, Plano de 4 semanas de natação, Progresso com dados da balança de 10 a 31 Out.
