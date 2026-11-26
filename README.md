ï»¿# robotica-real2sim

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![robotica-real2sim](guia/assets/banner.jpg)](https://inematds.github.io/robotica-real2sim/guia/)

**De uma foto da mesa a um gêÂªmeo de simulaêÂ§êÂ£o, a dados de treino rotulados e êÂ  prova do plano
antes de o robêÂ´ real se mexer.** RêÂ©plica aberta e local da ideia "Real2Sim" que o Google mostrou na
parte de robêÂ³tica do Gemini 4 Argon (13/10/2026), feita com MuJoCo, o braêÂ§o Franka Panda do MuJoCo
Menagerie e o Codex pela assinatura no lugar do Argon.

ê°Å¸â¡Â§ê°Å¸â¡Â· PortuguêÂªs êÂ· [ê°Å¸â¡Âºê°Å¸â¡Â¸ English](README.en.md) êÂ· [ê°Å¸â¡Âªê°Å¸â¡Â¸ EspaêÂ±ol](README.es.md) êÂ· [Guia ilustrado](https://inematds.github.io/robotica-real2sim/guia/)

## O que êÂ©

O robotica-real2sim êÂ© um projeto aberto que reproduz no seu computador a ideia que o Google mostrou na parte de robêÂ³tica do Gemini 4 Argon: tirar uma foto de uma mesa e transformêÂ¡-la numa simulaêÂ§êÂ£o fêÂ­sica onde um braêÂ§o robêÂ³tico treina. Serve para quem quer entender e testar robêÂ³tica com IA sem ter robêÂ´. Ele monta o "gêÂªmeo" da mesa, gera dezenas de tentativas rotuladas para treino e testa cada plano na simulaêÂ§êÂ£o antes de mandêÂ¡-lo a um robêÂ´ real. Precisa de Python, do MuJoCo (simulador gratuito) e, para ler a foto, do Codex.

> **RêÂ©plica didêÂ¡tica, nêÂ£o o Argon.** O cêÂ³digo aqui nêÂ£o chama a API do Gemini. Ele reproduz o
> *fluxo* descrito pelo Google (foto ê¢â â cena MuJoCo ê¢â â gerador de movimento em malha fechada ê¢â â
> episêÂ³dios com variaêÂ§êÂ£o ê¢â â prova na fêÂ­sica) com ferramentas abertas, e mede o que roda. O que o
> Google mediu com o Argon estêÂ¡ em [docs/PESQUISA.md](docs/PESQUISA.md), com fonte.

## O que ele faz

```
foto.jpg ê¢ââ¬ê¢ââ¬(modelo de visêÂ£o)ê¢ââ¬ê¢ââ¬> cena.json ê¢ââ¬ê¢ââ¬> gêÂªmeo MuJoCo (Panda + mesa + objetos)
                                                 ê¢ââ
            "tudo que êÂ© redondo vai êÂ  bandeja"   ê¢âÅê¢ââ¬ê¢ââ¬> gerador de movimento em malha fechada (IK)
                       ê¢ââ                          ê¢âÅê¢ââ¬ê¢ââ¬> 50 episêÂ³dios com variaêÂ§êÂ£o + anotaêÂ§êÂ£o em 4 nêÂ­veis
                (Codex planeja)                   ê¢ââê¢ââ¬ê¢ââ¬> filme do episêÂ³dio (3 cêÂ¢meras)
                       ê¢âÂ¼
                 plano.json ê¢ââ¬ê¢ââ¬> PROVA: 20 variaêÂ§êÂµes na fêÂ­sica ê¢ââ¬ê¢ââ¬> APROVADO / REPROVADO
```

| Etapa | Comando | O que sai |
|---|---|---|
| Foto ê¢â â cena | `./r2s.py foto foto.jpg cena.json` | objetos, tamanhos e posiêÂ§êÂµes em metros, calibrados por uma folha A4 |
| Ver o gêÂªmeo | `./r2s.py ver cena.json gemeo.png --camera cima` | imagem da simulaêÂ§êÂ£o para comparar com a foto |
| Filmar | `./r2s.py filmar cena.json ep.mp4 --cameras geral,cima,pulso` | MP4 com a fase escrita na tela |
| Dados | `./r2s.py episodios cena.json saida/ -n 50 --imagens` | `ep_NNNN.npz` (juntas, garra, TCP, objeto, imagens) + `ep_NNNN.json` (anotaêÂ§êÂ£o) |
| Planejar | `./r2s.py planejar cena.json "pedido" plano.json` | passos pegar ê¢â â destino escritos pelo Codex |
| Provar | `./r2s.py provar cena.json plano.json -n 20` | taxa de sucesso, falha por passo, APROVADO se ê¢â°Â¥ 90% |
| Tudo | `./r2s.py tudo foto.jpg pasta/` | as quatro primeiras etapas de uma vez |

## Resultados medidos (14/10/2026, CPU ARM de 20 nêÂºcleos, MuJoCo 3.15)

| Medida | Resultado |
|---|---|
| Foto ê¢â â cena (Codex, `gpt-6-luna`) | 4 objetos em ~9 s, cubo êÂ  esquerda e bandeja êÂ  direita como na foto |
| EpisêÂ³dios `mesa-foto` (cubo ê¢â â bandeja, com variaêÂ§êÂ£o) | **50/50** em 12,4 s (15/10) |
| EpisêÂ³dios `mesa-teste` | **50/50** em 10,3 s (15/10) |
| Cada objeto sozinho (cubo, lata, bola êâ 2 cenas, 20 variaêÂ§êÂµes) | **20/20** em todos |
| Plano do Codex "tudo que êÂ© redondo vai para a bandeja", ingêÂªnuo | **4/20 (20%) ê¢â â REPROVADO**: a bola cai em cima da lata |
| Mesmo plano com uma vaga por objeto | **19/20 (95%) ê¢â â APROVADO** |
| Mesmo plano com a bandeja 15% menor (`--pior-caso`) | 19/20, mas a bandeja do Codex ainda fica maior que a real |
| Plano do Codex na menor bandeja medida (15êâ15, Argon) | **2/20 ê¢â â REPROVADO** |
| Testes (`python3 testes/rodar.py`) | 12/12 |

Arquivos: [resultados/](resultados/) (resumos, plano, provas e os 100 episêÂ³dios).


**Codex êâ Claude êâ Gemini:** a mesma foto e o mesmo pedido rodaram no Codex, no Claude (`--motor claude`), no Gemini Robotics-ER 2 (`--motor gemini`) e no Gemini 4 Argon pela OpenRouter (`--motor openrouter`). Claude, ER e Argon mediram a mesa com fidelidade; o Argon foi o êÂºnico com cena fiel e plano aprovado (100%), em 7 s e por US$ 0,01. Detalhes em [docs/CODEX-VS-CLAUDE.md](docs/CODEX-VS-CLAUDE.md).

**Erro de medida:** a prova agora tambêÂ©m varia o tamanho (`--var-tamanho 0.15`, `--pior-caso`), e `ferramentas/matriz_prova.py` roda cada ordem de plano na cena de cada modelo. SêÂ³ 2 dos 8 pares passam em todos os modos (um deles na cena inflada do Codex); regra nova: sêÂ³ vai ao robêÂ´ o que passa no pior caso e na menor bandeja plausêÂ­vel. Detalhes em [docs/ERRO-DE-MEDIDA.md](docs/ERRO-DE-MEDIDA.md).

**EsforêÂ§o de raciocêÂ­nio (`--esforco`):** o mesmo `gpt-6-luna`, 3 rodadas em cada faixa. Em esforêÂ§o mêÂ©dio, ele infla tudo 1,6êâ nas 3 rodadas (cubo de 10 cm, maior que a garra; cuboê¢â¬âbandeja ~78 cm). Em alto, acerta o tamanho (cubo de 6 cm, bandeja de 20 cm), mas espreme as distêÂ¢ncias (~28 cm) e numa rodada esqueceu o cubo. O plano saiu igual nas 4 rodadas. Mais esforêÂ§o troca o tipo de erro, nêÂ£o acaba com ele.

**Astra, Sol e Fable (esforêÂ§o alto, 3 rodadas cada):** os trêÂªs acertaram a escala nas 9 rodadas (cuboê¢â¬âbandeja 45ê¢â¬â47 cm). O Astra foi o mais estêÂ¡vel na medida (bandeja de 16ê¢â¬â17 cm, 35ê¢â¬â48 s). O Fable passou lataê¢â âbola 20/20 nas 3 cenas, mas leva 2ê¢â¬â3 min. Trocar de modelo pesou mais que trocar de esforêÂ§o. Todos planejaram lataê¢â âbola, e nenhum passa no pior caso: falta fêÂ­sica (deitar a lata), nêÂ£o modelo.

**Aprendizado prêÂ¡tico:** (1) rode a visêÂ£o 3 vezes, porque discordêÂ¢ncia grande quer dizer medida ruim; (2) leia os avisos do `r2s.py foto` ("mais largo que a garra", "posiêÂ§êÂµes reduzidas"); (3) prove no pior caso e na menor cena plausêÂ­vel; (4) escolha primeiro o modelo da visêÂ£o, depois o esforêÂ§o, e no plano use o padrêÂ£o (`medium`); (5) teste as duas ordens de passos; (6) fita mêÂ©trica vale mais que trocar de modelo. **Lata deitada (`--deitar`):** na bandeja de 18êâ22, as duas ordens de plano passam a aprovar no pior caso (19/20); na de 18êâ18, uma piora, e na de 15êâ15 a lata quase nêÂ£o cabe. Quem escolhe entre em pêÂ© e deitada deve ser a prova, cena por cena.

**PrêÂ³ximos passos:** o braêÂ§o real escolhido (Hiwonder SO-ARM101) segue no projeto [robotica-so101](https://github.com/inematds/robotica-so101), com o plano em [docs/PLANO-SO101.md](docs/PLANO-SO101.md). Pendente aqui: mesa real medida com fita mêÂ©trica, prova no braêÂ§o fêÂ­sico, Claude Opus em esforêÂ§o alto, mais sementes nas linhas que oscilam e a prova escolher sozinha entre lata em pêÂ© e deitada.

## Instalar e rodar

```bash
git clone https://github.com/inematds/robotica-real2sim && cd robotica-real2sim
./instalar.sh                     # venv + MuJoCo + Panda do Menagerie + testes
./r2s.py filmar exemplos/mesa-teste/cena.json ep.mp4 --cameras geral,cima,pulso
./r2s.py provar exemplos/mesa-foto/cena.json resultados/mesa-foto/plano.json --sem-vagas
./r2s.py provar exemplos/mesa-foto/cena.json resultados/mesa-foto/plano.json
```

Sem monitor (servidor, WSL), a renderizaêÂ§êÂ£o usa `MUJOCO_GL=egl`; sem GPU, `MUJOCO_GL=osmesa`.
A etapa **foto ê¢â â cena** e **planejar** usam o Codex CLI (`codex login`). Sem ele, escreva a
`cena.json` êÂ  mêÂ£o (modelo em [exemplos/mesa-teste/cena.json](exemplos/mesa-teste/cena.json)) ou cole o
`PROMPT` de [real2sim/foto2cena.py](real2sim/foto2cena.py) em qualquer chat com visêÂ£o.

## Como funciona por dentro

- **`cena2mjcf.py`** monta o MJCF com `MjSpec`: o Panda do Menagerie, uma mesa, luzes, trêÂªs cêÂ¢meras
  (geral, de cima, no pulso) e os objetos. Recusa cena fora do alcance do braêÂ§o (0,25ê¢â¬â0,80 m).
- **`gerador.py`** êÂ© o gerador de movimento em malha fechada: a cada 20 ms lêÂª onde o objeto estêÂ¡,
  recalcula o alvo e resolve a cinemêÂ¡tica inversa diferencial (mêÂ­nimos quadrados amortecidos, postura
  de descanso sêÂ³ no espaêÂ§o nulo, comando integrado com anti-windup). Fases: aproximar, descer, fechar,
  subir, levar, baixar, abrir, recuar. Sucesso êÂ© conferido pela fêÂ­sica (objeto dentro do recipiente).
- **`episodios.py`** sorteia variaêÂ§êÂµes (posiêÂ§êÂ£o êÂ±4 cm, giro êÂ±0,6 rad, massa êÂ±30%) e grava cada
  episêÂ³dio com anotaêÂ§êÂ£o "em retrospecto" em 4 nêÂ­veis: objetivo ê¢â â subtarefas (pegar, levar, soltar)
  ê¢â â primitivas com inêÂ­cio e fim ê¢â â eventos (contato dos dois dedos, objeto levantado, sucesso). EpisêÂ³dio
  que falhou fica com `peso_no_treino: 0`, como o controle de qualidade do exemplo ALOHA 2 do Google.
- **`provar.py`** pede o plano ao Codex, confere que sêÂ³ cita objetos que existem, distribui vagas no
  recipiente e roda o plano N vezes com variaêÂ§êÂ£o. SêÂ³ aprova acima do mêÂ­nimo.

## O que o Google mostrou (resumo; fontes em [docs/PESQUISA.md](docs/PESQUISA.md))

- **ERQA** (raciocêÂ­nio incorporado): 87%, acima de todo modelo de fronteira.
- **De uma foto**: bancada com 2 braêÂ§os Franka FR3 ê¢â â gêÂªmeo MuJoCo ê¢â â 77 tarefas ê¢â â gerador IK em malha
  fechada ê¢â â 4.500+ episêÂ³dios ê¢â â ajuste de um VLA ê¢â â **56% ê¢â â 75%** de sucesso no robêÂ´ real, **35 s ê¢â â 24 s**.
- **Spot** treina no gêÂªmeo da lixeira com pedal antes de pisar na real; **SO-101** melhora a si mesmo
  (58,9 s ê¢â â 22,9 s ê¢â â 17,4 s) sob regras de um `AGENTS.md`; **ALOHA 2** ganha anotaêÂ§êÂ£o em 4 nêÂ­veis
  (1 objetivo, 6 subtarefas, 17 primitivas) com controle de qualidade.
- **DroneBench** (Andon Labs): modelos escrevendo cêÂ³digo para um drone de US$ 129 achar e seguir uma
  pessoa. Melhor modelo a 84% do caminho; ninguêÂ©m fecha as 5 tarefas ainda.
- Acesso ao Argon: AI Studio (Ultra), Gemini API paga (`gemini-4-argon`), Antigravity.

## Perguntas que isso levanta

AutoaperfeiêÂ§oamento recursivo, vigilêÂ¢ncia barata, jailbreak de robêÂ´, simulaêÂ§êÂ£o que mente, dono dos
dados, emprego, modelo que escreve a prêÂ³pria prova e regulaêÂ§êÂ£o: cada uma ampliada, com fonte e com o
que este repositêÂ³rio mediu, em **[docs/QUESTOES.md](docs/QUESTOES.md)**.

**Humanoides:** Real2Sim acelera o treino de humanoides? NêÂºmeros da NVIDIA (GR00T N1, Isaac Lab com Unitree G1), onde a simulaêÂ§êÂ£o ajuda mais, o reality gap e onde este projeto entra, com fontes conferidas em **[docs/HUMANOIDES.md](docs/HUMANOIDES.md)**.

**Na prêÂ¡tica:** como o robêÂ´ recebe instruêÂ§êÂµes (plano ê¢â â movimento ê¢â â motor), como sêÂ£o os dados, como ele aprende no mundo real e o passo a passo para quem tem um **SO-101**, em **[docs/APRENDER.md](docs/APRENDER.md)**. Os episêÂ³dios saem no formato do **LeRobot** com `./instalar.sh --lerobot` e `./r2s.py exportar <episodios> <saida>` (50 episêÂ³dios com cêÂ¢meras ê¢â â 4.361 quadros, 9,7 MB).

## PrêÂ³ximos passos para quem quer ir ao real

1. Trocar o Panda por um **SO-101** (Menagerie tem `robotstudio_so101`; kit de ~US$ 100 a 500) e
   gravar com o **LeRobot**.
2. Converter os episêÂ³dios para o formato do LeRobot e ajustar uma polêÂ­tica aberta (OpenVLA, pi0).
3. Nunca mandar ao braêÂ§o real um plano que nêÂ£o passou por `r2s.py provar`.

## LicenêÂ§a

MIT para o cêÂ³digo deste repositêÂ³rio. O modelo do Franka Panda vem do
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) (Apache-2.0) e êÂ© baixado pelo
`instalar.sh`, nêÂ£o redistribuêÂ­do aqui. A foto de exemplo foi gerada por IA.

Feito pelo [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>