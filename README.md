<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bluebell-logo-branca.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/bluebell-logo-azul.png">
  <img src="docs/assets/bluebell-logo-azul.png" alt="BlueBell" width="320">
</picture>

# BlueBell – Between the Two Worlds

**Jogo de exploração, aventura e fantasia em mundo aberto, com câmera isométrica, baseado no universo do quadrinho *BlueBell*.**

![Status](https://img.shields.io/badge/status-pr%C3%A9--produ%C3%A7%C3%A3o-orange)
![Godot](https://img.shields.io/badge/Godot-.NET-478CBF?logo=godotengine&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Shaders](https://img.shields.io/badge/Godot_Shaders-478CBF?logo=godotengine&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-355570?logo=godotengine&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-F5792A?logo=blender&logoColor=white)
![Krita](https://img.shields.io/badge/Krita-3BABFF?logo=krita&logoColor=white)

Desenvolvido por **Alexandre Rodrigues Costa** · **Tirelli & Xande Comics**

</div>

---

> ⚠️ **Status atual: pré-produção e planejamento inicial.**
> Nenhum sistema de jogo foi implementado ainda. Tudo o que está descrito abaixo como mecânica ou sistema é **planejado**, não pronto.

## Sobre o projeto

*BlueBell – Between the Two Worlds* é um jogo de **exploração, aventura, fantasia, descoberta, combate e interação com um mundo aberto**. Ele é inspirado no universo do quadrinho [*BlueBell*](https://globalcomix.com/read/56591e86-8f1a-4d8d-b304-b836187b0e36/28), publicado na GlobalComix, mas **não é uma adaptação da história do quadrinho**: o jogo terá narrativa, progressão, mecânicas e construção de mundo próprias.

A proposta é um mundo que incentive o jogador a explorar, descobrir criaturas, conversar com habitantes, investigar ambientes, registrar o que encontra e viajar entre ilhas e mundos, com liberdade acima de uma progressão linear.

## O universo e o protagonista

O jogador controla **Joshua**, um **mago, biólogo e explorador** que viaja entre ilhas e mundos acompanhado de sua **baleia**. Joshua carrega uma bolsa enorme, cheia de ferramentas e objetos de viagem, e une magia, ciência e curiosidade na forma como enxerga o mundo.

A baleia não é só um elemento da história: ela é a companheira de Joshua e o meio de viajar entre as ilhas.

## Sistemas planejados

| Sistema | Ideia | Situação |
|---|---|---|
| 🏝️ Mundo aberto de ilhas | Ilhas com cidades, natureza, criaturas, segredos e, no futuro, outros mundos | Planejado |
| 🐋 Viagem com a baleia | Embarcar, voar entre ilhas, pousar e explorar a pé | Em conceito, a prototipar |
| 📔 Diário de descobertas | Registrar criaturas, lugares, pessoas e acontecimentos; o diário influencia a progressão | Em conceito |
| 🎯 Combate com mira independente | Mover com WASD enquanto mira com o mouse (botão direito ativa a mira) | Em conceito, a prototipar |
| 🧭 Missões e progressão aberta | Missões, descobertas, ferramentas e habilidades, sem linearidade excessiva | Em conceito |

**Referência de gameplay e perspectiva:** *The Legend of Zelda: A Link to the Past* — como inspiração de leitura de cenário, exploração e sensação de aventura. A identidade visual será própria, baseada em *BlueBell*.

## Tecnologias

### Linguagens

| Linguagem | Papel no projeto |
|---|---|
| **C#** | Linguagem principal: toda a lógica do jogo (movimento, combate, diário, missões, IA, salvamento, interface) |
| **Godot Shading Language** | Shaders da identidade visual: contorno, cel-shading, cores chapadas, água, céu, nuvens e efeitos de magia |
| **Python** | Automação do Blender: exportação em lote, padronização de assets e validação antes da Godot |
| **GDScript** | Complementar: ferramentas e plugins do editor, protótipos rápidos e leitura de tutoriais |
| C++ (GDExtension) | Reservado para gargalos de desempenho comprovados; não usado por enquanto |

### Ferramentas

| Ferramenta | Uso |
|---|---|
| [Godot Engine](https://godotengine.org) (.NET) | Engine principal |
| [Blender](https://www.blender.org) | Modelagem 3D de cenários, objetos e ambientes |
| [Krita](https://krita.org) | Ilustração, concept art, personagens e texturas |
| Adobe Photoshop | Concept art e materiais visuais |

## Estrutura do repositório

```text
.
├── docs/            # documento central de desenvolvimento (GDD), modelos e exportações
├── design/          # concept art, referências e mapas
├── tools/blender/   # scripts Python de automação do Blender
├── assets-source/   # arquivos-fonte de arte (.blend, .kra, .psd) via Git LFS
└── game/            # projeto Godot (a ser criado)
```

## Documentação

O documento central de desenvolvimento reúne visão, mundo, personagens, sistemas, arquitetura técnica, roadmap e registros do projeto:

- 📄 [`docs/GDD_BlueBell_Between_the_Two_Worlds.md`](docs/GDD_BlueBell_Between_the_Two_Worlds.md) — versão principal (Markdown, compatível com Obsidian)
- 📝 `docs/GDD_BlueBell_Between_the_Two_Worlds.docx` — versão Word
- 📕 `docs/GDD_BlueBell_Between_the_Two_Worlds.pdf` — versão PDF

## Objetivos e próximos passos

- [x] Estruturar a documentação central do projeto
- [ ] Configurar o ambiente (Godot .NET, .NET SDK, Git LFS)
- [ ] Aprender os fundamentos da Godot com C#
- [ ] Prototipar câmera e movimentação
- [ ] Prototipar mira e combate básico
- [ ] Prototipar interação, criaturas e diário
- [ ] Prototipar a viagem com a baleia
- [ ] Chegar a um protótipo jogável com uma ilha pequena

O roadmap completo está no documento central.

## Autoria e direitos

*BlueBell* e todos os personagens, conceitos e artes deste repositório pertencem a **Alexandre Rodrigues Costa** / **Tirelli & Xande Comics**. Todos os direitos reservados. Nenhum conteúdo deste repositório pode ser reutilizado ou redistribuído sem autorização.
