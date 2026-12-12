# PROJECT SILENT: THE ART OF ASSASSINATION

Jogo de stealth em terceira pessoa no navegador, inspirado nos clássicos do gênero: infiltre-se, observe as rotas, troque de disfarce, elimine os alvos sem levantar suspeita — ou assuma o barulho e arque com as consequências.

**Jogue agora:** https://castro7-7.github.io/Project-silent/

## Estado do jogo

Missões jogáveis:

- **Missão 01 — THE INVITATION:** mansão expandida (biblioteca, sala de troféus, lavanderia e despensa), 25 NPCs nomeados, 7 guardas em patrulha, disfarces, sistema de suspeita/alerta, corpos e esconderijos.
- **Missão 02 — THE LAST CHECK-IN:** hotel expandido (spa, sauna/vestiário, centro de convenções e sala de reuniões), cerca de 40 NPCs, 2 alvos, suíte VIP com cartão de acesso e 7 câmeras.
- **Missão 03 — RED CARPET:** gala expandida (jardim de inverno, estufa, lounge VIP e bar privativo), 55 NPCs, 12 guardas, 2 alvos, área VIP com passe dourado, 8 câmeras e fuga de limusine.

- **Missão 04 — THE PRIVATE PARTY:** residência de alto padrão de dois andares em festa privada noturna — rua com casas vizinhas, garagem para dois carros, quintal com piscina, churrasqueira coberta, cachorro (Rex) e portão dos fundos; interior completo nos dois andares com escada funcional, varanda e áreas privadas restritas. 45 NPCs (30 convidados, 4 moradores, 4 funcionários, 6 seguranças e o alvo Eduardo Salles com segurança particular e rotina dinâmica entre sala, jantar, churrasco, piscina e escritório). Oportunidades: bebida envenenável, válvula de gás da churrasqueira, lustre da sala e isolamento no escritório. Rotas de infiltração: portão principal, garagem, entrada de serviço, janelas escaláveis e portão dos fundos.

Em desenvolvimento:

- **Missões 05–08:** seladas por enquanto, em construção.

NPCs têm ações legíveis (comer, beber, conversar gesticulando, trabalhar, nadar, boiar e tomar sol — com roupa de banho na piscina/spa), os prédios têm telhado de verdade que esmaece ao entrar (dollhouse), a câmera fica sobre o ombro sem atravessar paredes nem revelar o mapa por cima, e o áudio é suave (ambiente de festa discreto, sem beeps estridentes; volume e mudo nas configurações).

Sistemas já implementados: arsenal (garrote, pistola silenciada e fuzil, com munição limitada), itens (moedas, garrafa arremessável, veneno e chave-mestra), armadilhas ambientais (lustres, gás, painel elétrico, interruptores, rádio/TV de distração, cofre, computadores, passagem secreta), câmeras que podem ser desativadas, hackeadas ou destruídas, áreas VIP com seguranças que reconhecem disfarces, salvamento de campanha e melhores avaliações no navegador, e suporte completo a mobile.

## Como jogar

Abra o link acima ou rode localmente (veja abaixo). Entre na missão e leia o resumo do briefing (alvo, onde ele fica, objetivo opcional e ponto de fuga). Durante a missão, o marcador na tela aponta o alvo com a distância; ao eliminar todos os alvos, o objetivo vira **FUJA DO LOCAL** e o marcador verde leva ao ponto de saída — fique no círculo verde por 2 segundos para finalizar e ver a avaliação. Tentar sair antes avisa que o alvo ainda está vivo.

### Teclado e mouse

- **WASD** — mover (relativo à câmera)
- **Mouse** — câmera; clique para atirar com o mouse travado, ou **X**
- **SHIFT** — correr (faz barulho — guardas ouvem)
- **C / CTRL** — agachar (mais lento, muito menos visível)
- **1 / 2 / 3** — trocar de arma (garrote, pistola silenciada, fuzil)
- **Q** — moeda de distração · **V** — garrafa arremessável
- **I / TAB** — inventário / objetivos
- **R (segurar)** — instinto: destaca o alvo e o ponto de fuga através das paredes

Guardas enxergam dentro de um cone de visão e paredes bloqueiam a vista. Em combate, a precisão deles varia com distância, seu movimento, postura e tempo de exposição — correr, agachar e quebrar a linha de visão fazem os tiros errarem de verdade. Entrar em área VIP ou restrita com o disfarce errado não vira tiroteio na hora: o guarda aborda, avisa com fala na tela e dá um prazo para sair — obedecer encerra o assunto, insistir (ou sacar uma arma) escala para combate. Civis que notam algo estranho olham, fogem ou avisam a segurança; quem investiga vai ao ponto da evidência, procura por um tempo limitado e desiste se você quebrar a linha de visão.

### Celular

Jogue em **paisagem**: joystick dinâmico no polegar esquerdo (empurre até a borda para correr), câmera ao arrastar o lado direito da tela e botões de ação completos à direita — usar, eliminar, atirar, arma, corpo, moeda, garrafa, agachar e correr, além de inventário, objetivos e tela cheia com trava de orientação. O jogo pausa sozinho se você trocar de aplicativo.

## Tecnologias

- HTML, CSS e JavaScript puro, sem etapa de build
- [Three.js](https://threejs.org/) para o 3D, com geometria e texturas procedurais geradas em código
- Física e colisão próprias (AABB), sem motor de física externo
- Roda direto no navegador, no computador e no celular

## Rodando localmente

Clone o repositório e sirva a pasta com qualquer servidor estático, por exemplo:

```bash
git clone https://github.com/Castro7-7/Project-silent.git
cd Project-silent
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.

## Estrutura

- `index.html` — o jogo inteiro (missões, sistemas, HUD e controles)
- `assets/three.min.js` — biblioteca Three.js vendorizada

---

Projeto em desenvolvimento ativo. Feedback e ideias são bem-vindos nas issues.
