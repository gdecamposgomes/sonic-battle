# Sonic Battle — Jogo de Luta em Turnos para Terminal

Jogo de luta em turnos para o terminal, com **gráficos ASCII**, **trilha sonora e efeitos sonoros**, 10 personagens jogáveis e modos **Player vs CPU** e **Multiplayer local**.

Meu primeiro projeto, desenvolvido de forma autônoma no 1º semestre do SENAI. Foi selecionado para exposição no **Mundo SENAI 2025**.

## Visão geral

A cada rodada, o jogador escolhe uma ação (atacar, defender, curar ou usar o golpe especial) pressionando uma tecla. O primeiro a zerar o HP do oponente vence.

O jogo tem quatro opções no menu principal:

- **1 — Player vs CPU**: escolha seu personagem e enfrente um oponente sorteado, que decide sozinho quando atacar, defender, curar ou usar o especial.
- **2 — Multiplayer**: dois jogadores no mesmo teclado, cada um com seu personagem.
- **3 — Personagens**: galeria com a arte ASCII, a descrição e o som de apresentação de cada personagem.
- **4 — Sair**.

## Principais funcionalidades

- 10 personagens com HP, dano, cura e habilidades próprias.
- Golpe especial liberado a cada 3 turnos, único para cada personagem.
- Sistema de defesa que reduz o dano recebido em 25%.
- CPU com decisões baseadas em probabilidade e no HP atual (cura quando está com pouca vida e usa o especial quando disponível).
- Chance de erro nos ataques e valores de dano aleatórios dentro de uma faixa, para cada partida ser diferente.
- Barra de vida animada no terminal.
- Telas de título, seleção de personagem, início de luta, "GAME SET" e resultado, todas em arte ASCII.
- Trilha sonora sorteada entre 12 músicas de fase, além de efeitos sonoros de ataque, cura, vitória e derrota.
- Seleção aleatória de personagem com a tecla `R`.

## Personagens

| Personagem | Especial |
| --- | --- |
| **Sonic** | Sem especial, mas pode atacar duas vezes seguidas na mesma rodada |
| **Tails** | Canhão de plasma: vários disparos seguidos |
| **Knuckles** | Invoca um meteoro de dano muito alto (pode errar) |
| **Amy** | Deixa o oponente desorientado, fazendo-o perder a vez |
| **Cream** | Ataque que nunca erra, com a ajuda do Cheese |
| **Shadow** | Teletransporte e ataque surpresa de dano imprevisível |
| **Rouge** | Chute secreto de alto dano |
| **Blaze** | Bola de fogo que continua causando dano de queimadura |
| **Gamma** | Resistente, mas se autodestrói quando o HP fica baixo, causando dano ao oponente |
| **Chaos** | Maior dano de ataque do jogo, porém com pouca vida |

## Controles

Tudo é controlado pelo teclado, sem mouse. As teclas são exibidas na tela a cada turno.

| Tecla | Ação |
| --- | --- |
| `1`, `2`, `3`, `4` | Navegar pelo menu e escolher ações na luta (atacar, especial, defender, curar — as opções variam por personagem) |
| `1` a `9` e `0` | Escolher o personagem |
| `R` | Personagem aleatório |
| `ENTER` | Avançar nas telas |

## Estrutura do projeto

```
sonic-battle/
├── _sonicbattle.py      # código do jogo (menus, personagens, CPU e lógica de luta)
├── requirements.txt     # dependências Python
├── mus_*.mp3            # músicas (título, menu, seleção, fases, resultados)
└── sfx_*.mp3            # efeitos sonoros (ataques, especiais, cura, vozes dos personagens)
```

## Tecnologias utilizadas

- [Python 3](https://www.python.org/)
- [python-vlc](https://pypi.org/project/python-vlc/) para reprodução de músicas e efeitos sonoros
- [keyboard](https://pypi.org/project/keyboard/) para leitura das teclas em tempo real
- Arte ASCII para todos os gráficos

## Como executar localmente

### Pré-requisitos

- Windows (o jogo usa o comando `cls` para limpar a tela)
- Python 3.12 ou superior
- [VLC Media Player](https://www.videolan.org/vlc/) instalado (requisito do `python-vlc`)
- Todos os arquivos `.mp3` de música e efeitos na mesma pasta do script
- Terminal em tela cheia ou com fonte pequena, para a arte ASCII caber sem quebrar

### Passo a passo

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone <url-do-repositorio>
   cd sonic-battle
   ```
2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Inicie o jogo:
   ```bash
   python _sonicbattle.py
   ```
5. Pressione `ENTER` na tela de título e escolha um modo de jogo.

> A biblioteca `keyboard` lê as teclas globalmente. Se o jogo não responder ao teclado, tente executar o terminal como administrador.

## Reconhecimento

Projeto selecionado para exposição no **Mundo SENAI 2025**.

## Aviso

Este é um projeto de fã, sem fins lucrativos, feito para estudo. Sonic the Hedgehog e todos os personagens, músicas e sons pertencem à **SEGA**.

## Créditos

Desenvolvido por **Guilherme de Campos Gomes** — Curso de Desenvolvimento de Sistemas, SENAI Rio Claro.
