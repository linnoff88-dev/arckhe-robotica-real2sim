# robotica-real2sim

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![robotica-real2sim](guia/assets/banner.jpg)](https://inematds.github.io/robotica-real2sim/guia/)

**De uma foto da mesa a um gÃªmeo de simulaÃ§Ã£o, a dados de treino rotulados e Ã  prova do plano
antes de o robÃ´ real se mexer.** RÃ©plica aberta e local da ideia "Real2Sim" que o Google mostrou na
parte de robÃ³tica do Gemini 4 Argon (13/10/2026), feita com MuJoCo, o braÃ§o Franka Panda do MuJoCo
Menagerie e o Codex pela assinatura no lugar do Argon.

ðŸ‡§ðŸ‡· PortuguÃªs Â· [ðŸ‡ºðŸ‡¸ English](README.en.md) Â· [ðŸ‡ªðŸ‡¸ EspaÃ±ol](README.es.md) Â· [Guia ilustrado](https://inematds.github.io/robotica-real2sim/guia/)

## O que Ã©

O robotica-real2sim Ã© um projeto aberto que reproduz no seu computador a ideia que o Google mostrou na parte de robÃ³tica do Gemini 4 Argon: tirar uma foto de uma mesa e transformÃ¡-la numa simulaÃ§Ã£o fÃ­sica onde um braÃ§o robÃ³tico treina. Serve para quem quer entender e testar robÃ³tica com IA sem ter robÃ´. Ele monta o "gÃªmeo" da mesa, gera dezenas de tentativas rotuladas para treino e testa cada plano na simulaÃ§Ã£o antes de mandÃ¡-lo a um robÃ´ real. Precisa de Python, do MuJoCo (simulador gratuito) e, para ler a foto, do Codex.

> **RÃ©plica didÃ¡tica, nÃ£o o Argon.** O cÃ³digo aqui nÃ£o chama a API do Gemini. Ele reproduz o
> *fluxo* descrito pelo Google (foto â†’ cena MuJoCo â†’ gerador de movimento em malha fechada â†’
> episÃ³dios com variaÃ§Ã£o â†’ prova na fÃ­sica) com ferramentas abertas, e mede o que roda. O que o
> Google mediu com o Argon estÃ¡ em [docs/PESQUISA.md](docs/PESQUISA.md), com fonte.

## O que ele faz

```
foto.jpg â”€â”€(modelo de visÃ£o)â”€â”€> cena.json â”€â”€> gÃªmeo MuJoCo (Panda + mesa + objetos)
                                                 â”‚
            "tudo que Ã© redondo vai Ã  bandeja"   â”œâ”€â”€> gerador de movimento em malha fechada (IK)
                       â”‚                          â”œâ”€â”€> 50 episÃ³dios com variaÃ§Ã£o + anotaÃ§Ã£o em 4 nÃ­veis
                (Codex planeja)                   â””â”€â”€> filme do episÃ³dio (3 cÃ¢meras)
                       â–¼
                 plano.json â”€â”€> PROVA: 20 variaÃ§Ãµes na fÃ­sica â”€â”€> APROVADO / REPROVADO
```

| Etapa | Comando | O que sai |
|---|---|---|
| Foto â†’ cena | `./r2s.py foto foto.jpg cena.json` | objetos, tamanhos e posiÃ§Ãµes em metros, calibrados por uma folha A4 |
| Ver o gÃªmeo | `./r2s.py ver cena.json gemeo.png --camera cima` | imagem da simulaÃ§Ã£o para comparar com a foto |
| Filmar | `./r2s.py filmar cena.json ep.mp4 --cameras geral,cima,pulso` | MP4 com a fase escrita na tela |
| Dados | `./r2s.py episodios cena.json saida/ -n 50 --imagens` | `ep_NNNN.npz` (juntas, garra, TCP, objeto, imagens) + `ep_NNNN.json` (anotaÃ§Ã£o) |
| Planejar | `./r2s.py planejar cena.json "pedido" plano.json` | passos pegar â†’ destino escritos pelo Codex |
| Provar | `./r2s.py provar cena.json plano.json -n 20` | taxa de sucesso, falha por passo, APROVADO se â‰¥ 90% |
| Tudo | `./r2s.py tudo foto.jpg pasta/` | as quatro primeiras etapas de uma vez |

## Resultados medidos (14/10/2026, CPU ARM de 20 nÃºcleos, MuJoCo 3.15)

| Medida | Resultado |
|---|---|
| Foto â†’ cena (Codex, `gpt-6-luna`) | 4 objetos em ~9 s, cubo Ã  esquerda e bandeja Ã  direita como na foto |
| EpisÃ³dios `mesa-foto` (cubo â†’ bandeja, com variaÃ§Ã£o) | **50/50** em 12,4 s (15/10) |
| EpisÃ³dios `mesa-teste` | **50/50** em 10,3 s (15/10) |
| Cada objeto sozinho (cubo, lata, bola Ã— 2 cenas, 20 variaÃ§Ãµes) | **20/20** em todos |
| Plano do Codex "tudo que Ã© redondo vai para a bandeja", ingÃªnuo | **4/20 (20%) â†’ REPROVADO**: a bola cai em cima da lata |
| Mesmo plano com uma vaga por objeto | **19/20 (95%) â†’ APROVADO** |
| Mesmo plano com a bandeja 15% menor (`--pior-caso`) | 19/20, mas a bandeja do Codex ainda fica maior que a real |
| Plano do Codex na menor bandeja medida (15Ã—15, Argon) | **2/20 â†’ REPROVADO** |
| Testes (`python3 testes/rodar.py`) | 12/12 |

Arquivos: [resultados/](resultados/) (resumos, plano, provas e os 100 episÃ³dios).


**Codex Ã— Claude Ã— Gemini:** a mesma foto e o mesmo pedido rodaram no Codex, no Claude (`--motor claude`), no Gemini Robotics-ER 2 (`--motor gemini`) e no Gemini 4 Argon pela OpenRouter (`--motor openrouter`). Claude, ER e Argon mediram a mesa com fidelidade; o Argon foi o Ãºnico com cena fiel e plano aprovado (100%), em 7 s e por US$ 0,01. Detalhes em [docs/CODEX-VS-CLAUDE.md](docs/CODEX-VS-CLAUDE.md).

**Erro de medida:** a prova agora tambÃ©m varia o tamanho (`--var-tamanho 0.15`, `--pior-caso`), e `ferramentas/matriz_prova.py` roda cada ordem de plano na cena de cada modelo. SÃ³ 2 dos 8 pares passam em todos os modos (um deles na cena inflada do Codex); regra nova: sÃ³ vai ao robÃ´ o que passa no pior caso e na menor bandeja plausÃ­vel. Detalhes em [docs/ERRO-DE-MEDIDA.md](docs/ERRO-DE-MEDIDA.md).

**EsforÃ§o de raciocÃ­nio (`--esforco`):** o mesmo `gpt-6-luna`, 3 rodadas em cada faixa. Em esforÃ§o mÃ©dio, ele infla tudo 1,6Ã— nas 3 rodadas (cubo de 10 cm, maior que a garra; cuboâ€“bandeja ~78 cm). Em alto, acerta o tamanho (cubo de 6 cm, bandeja de 20 cm), mas espreme as distÃ¢ncias (~28 cm) e numa rodada esqueceu o cubo. O plano saiu igual nas 4 rodadas. Mais esforÃ§o troca o tipo de erro, nÃ£o acaba com ele.

**Astra, Sol e Fable (esforÃ§o alto, 3 rodadas cada):** os trÃªs acertaram a escala nas 9 rodadas (cuboâ€“bandeja 45â€“47 cm). O Astra foi o mais estÃ¡vel na medida (bandeja de 16â€“17 cm, 35â€“48 s). O Fable passou lataâ†’bola 20/20 nas 3 cenas, mas leva 2â€“3 min. Trocar de modelo pesou mais que trocar de esforÃ§o. Todos planejaram lataâ†’bola, e nenhum passa no pior caso: falta fÃ­sica (deitar a lata), nÃ£o modelo.

**Aprendizado prÃ¡tico:** (1) rode a visÃ£o 3 vezes, porque discordÃ¢ncia grande quer dizer medida ruim; (2) leia os avisos do `r2s.py foto` ("mais largo que a garra", "posiÃ§Ãµes reduzidas"); (3) prove no pior caso e na menor cena plausÃ­vel; (4) escolha primeiro o modelo da visÃ£o, depois o esforÃ§o, e no plano use o padrÃ£o (`medium`); (5) teste as duas ordens de passos; (6) fita mÃ©trica vale mais que trocar de modelo. **Lata deitada (`--deitar`):** na bandeja de 18Ã—22, as duas ordens de plano passam a aprovar no pior caso (19/20); na de 18Ã—18, uma piora, e na de 15Ã—15 a lata quase nÃ£o cabe. Quem escolhe entre em pÃ© e deitada deve ser a prova, cena por cena.

**PrÃ³ximos passos:** o braÃ§o real escolhido (Hiwonder SO-ARM101) segue no projeto [robotica-so101](https://github.com/inematds/robotica-so101), com o plano em [docs/PLANO-SO101.md](docs/PLANO-SO101.md). Pendente aqui: mesa real medida com fita mÃ©trica, prova no braÃ§o fÃ­sico, Claude Opus em esforÃ§o alto, mais sementes nas linhas que oscilam e a prova escolher sozinha entre lata em pÃ© e deitada.

## Instalar e rodar

```bash
git clone https://github.com/inematds/robotica-real2sim && cd robotica-real2sim
./instalar.sh                     # venv + MuJoCo + Panda do Menagerie + testes
./r2s.py filmar exemplos/mesa-teste/cena.json ep.mp4 --cameras geral,cima,pulso
./r2s.py provar exemplos/mesa-foto/cena.json resultados/mesa-foto/plano.json --sem-vagas
./r2s.py provar exemplos/mesa-foto/cena.json resultados/mesa-foto/plano.json
```

Sem monitor (servidor, WSL), a renderizaÃ§Ã£o usa `MUJOCO_GL=egl`; sem GPU, `MUJOCO_GL=osmesa`.
A etapa **foto â†’ cena** e **planejar** usam o Codex CLI (`codex login`). Sem ele, escreva a
`cena.json` Ã  mÃ£o (modelo em [exemplos/mesa-teste/cena.json](exemplos/mesa-teste/cena.json)) ou cole o
`PROMPT` de [real2sim/foto2cena.py](real2sim/foto2cena.py) em qualquer chat com visÃ£o.

## Como funciona por dentro

- **`cena2mjcf.py`** monta o MJCF com `MjSpec`: o Panda do Menagerie, uma mesa, luzes, trÃªs cÃ¢meras
  (geral, de cima, no pulso) e os objetos. Recusa cena fora do alcance do braÃ§o (0,25â€“0,80 m).
- **`gerador.py`** Ã© o gerador de movimento em malha fechada: a cada 20 ms lÃª onde o objeto estÃ¡,
  recalcula o alvo e resolve a cinemÃ¡tica inversa diferencial (mÃ­nimos quadrados amortecidos, postura
  de descanso sÃ³ no espaÃ§o nulo, comando integrado com anti-windup). Fases: aproximar, descer, fechar,
  subir, levar, baixar, abrir, recuar. Sucesso Ã© conferido pela fÃ­sica (objeto dentro do recipiente).
- **`episodios.py`** sorteia variaÃ§Ãµes (posiÃ§Ã£o Â±4 cm, giro Â±0,6 rad, massa Â±30%) e grava cada
  episÃ³dio com anotaÃ§Ã£o "em retrospecto" em 4 nÃ­veis: objetivo â†’ subtarefas (pegar, levar, soltar)
  â†’ primitivas com inÃ­cio e fim â†’ eventos (contato dos dois dedos, objeto levantado, sucesso). EpisÃ³dio
  que falhou fica com `peso_no_treino: 0`, como o controle de qualidade do exemplo ALOHA 2 do Google.
- **`provar.py`** pede o plano ao Codex, confere que sÃ³ cita objetos que existem, distribui vagas no
  recipiente e roda o plano N vezes com variaÃ§Ã£o. SÃ³ aprova acima do mÃ­nimo.

## O que o Google mostrou (resumo; fontes em [docs/PESQUISA.md](docs/PESQUISA.md))

- **ERQA** (raciocÃ­nio incorporado): 87%, acima de todo modelo de fronteira.
- **De uma foto**: bancada com 2 braÃ§os Franka FR3 â†’ gÃªmeo MuJoCo â†’ 77 tarefas â†’ gerador IK em malha
  fechada â†’ 4.500+ episÃ³dios â†’ ajuste de um VLA â†’ **56% â†’ 75%** de sucesso no robÃ´ real, **35 s â†’ 24 s**.
- **Spot** treina no gÃªmeo da lixeira com pedal antes de pisar na real; **SO-101** melhora a si mesmo
  (58,9 s â†’ 22,9 s â†’ 17,4 s) sob regras de um `AGENTS.md`; **ALOHA 2** ganha anotaÃ§Ã£o em 4 nÃ­veis
  (1 objetivo, 6 subtarefas, 17 primitivas) com controle de qualidade.
- **DroneBench** (Andon Labs): modelos escrevendo cÃ³digo para um drone de US$ 129 achar e seguir uma
  pessoa. Melhor modelo a 84% do caminho; ninguÃ©m fecha as 5 tarefas ainda.
- Acesso ao Argon: AI Studio (Ultra), Gemini API paga (`gemini-4-argon`), Antigravity.

## Perguntas que isso levanta

AutoaperfeiÃ§oamento recursivo, vigilÃ¢ncia barata, jailbreak de robÃ´, simulaÃ§Ã£o que mente, dono dos
dados, emprego, modelo que escreve a prÃ³pria prova e regulaÃ§Ã£o: cada uma ampliada, com fonte e com o
que este repositÃ³rio mediu, em **[docs/QUESTOES.md](docs/QUESTOES.md)**.

**Humanoides:** Real2Sim acelera o treino de humanoides? NÃºmeros da NVIDIA (GR00T N1, Isaac Lab com Unitree G1), onde a simulaÃ§Ã£o ajuda mais, o reality gap e onde este projeto entra, com fontes conferidas em **[docs/HUMANOIDES.md](docs/HUMANOIDES.md)**.

**Na prÃ¡tica:** como o robÃ´ recebe instruÃ§Ãµes (plano â†’ movimento â†’ motor), como sÃ£o os dados, como ele aprende no mundo real e o passo a passo para quem tem um **SO-101**, em **[docs/APRENDER.md](docs/APRENDER.md)**. Os episÃ³dios saem no formato do **LeRobot** com `./instalar.sh --lerobot` e `./r2s.py exportar <episodios> <saida>` (50 episÃ³dios com cÃ¢meras â†’ 4.361 quadros, 9,7 MB).

## PrÃ³ximos passos para quem quer ir ao real

1. Trocar o Panda por um **SO-101** (Menagerie tem `robotstudio_so101`; kit de ~US$ 100 a 500) e
   gravar com o **LeRobot**.
2. Converter os episÃ³dios para o formato do LeRobot e ajustar uma polÃ­tica aberta (OpenVLA, pi0).
3. Nunca mandar ao braÃ§o real um plano que nÃ£o passou por `r2s.py provar`.

## LicenÃ§a

MIT para o cÃ³digo deste repositÃ³rio. O modelo do Franka Panda vem do
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) (Apache-2.0) e Ã© baixado pelo
`instalar.sh`, nÃ£o redistribuÃ­do aqui. A foto de exemplo foi gerada por IA.

Feito pelo [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>