---
titulo: "BlueBell – Between the Two Worlds"
tipo: "Documento Central de Desenvolvimento (GDD + Documentação Técnica + Acompanhamento)"
versao: "0.2.0"
status: "Pré-produção e planejamento inicial"
desenvolvedor: "Alexandre Rodrigues Costa"
estudio: "Tirelli & Xande Comics"
criado_em: 2026-11-28
atualizado_em: 2026-11-28
tags: [bluebell, gdd, godot, csharp, gamedev]
---

# BlueBell – Between the Two Worlds

![Capa do quadrinho BlueBell nº 1](assets/capa-bluebell.jpg)

> **Documento Central de Desenvolvimento**
> Game Design Document, documentação técnica e acompanhamento de desenvolvimento em um só lugar.
> Este é um **documento vivo**: deve ser atualizado conforme o projeto evolui.

| Campo | Valor |
|---|---|
| **Projeto** | BlueBell – Between the Two Worlds |
| **Desenvolvedor** | Alexandre Rodrigues Costa |
| **Estúdio** | Tirelli & Xande Comics |
| **Universo de origem** | Quadrinho *BlueBell*, de Alexandre Rodrigues Costa ([GlobalComix](https://globalcomix.com/read/56591e86-8f1a-4d8d-b304-b836187b0e36/28)) |
| **Status** | Pré-produção e planejamento inicial |
| **Engine** | Godot Engine |
| **Linguagens** | C# (principal) · Godot Shading Language · Python (Blender) · GDScript (complementar) |
| **Repositório** | [github.com/xandoqa/BlueBell_Between-the-worlds](https://github.com/xandoqa/BlueBell_Between-the-worlds) (público durante a pré-produção) |
| **Versão do documento** | 0.2.0 |
| **Última atualização** | 2026-11-28 |

---

## Como usar este documento

Este documento é a **fonte oficial** de informação do projeto. O README do GitHub, o arquivo Word e o PDF são derivados dele.

### Legenda de status

Cada item relevante recebe uma etiqueta de status. Essa distinção é a regra mais importante do documento: **sugestão nunca vira decisão sem aprovação explícita**.

| Etiqueta | Significado |
|---|---|
| **[DEFINIDO]** | Decisão tomada pelo autor. Só muda com registro em [Registro de decisões](#32-registro-de-decisões). |
| **[PROPOSTA]** | Ideia do autor ainda não validada (precisa de protótipo, teste ou reflexão). |
| **[EM ABERTO]** | Tópico que ainda precisa ser definido. Há um espaço reservado para preenchimento. |
| **[SUGESTÃO]** | Ideia sugerida por terceiros ou por IA. Fica sempre em blocos “Sugestões, ainda não aprovadas”. |

### Regras de manutenção

- Ao tomar uma decisão, mude a etiqueta para **[DEFINIDO]** e registre-a em [Registro de decisões](#32-registro-de-decisões).
- Ao aprovar uma sugestão, mova o texto do bloco de sugestões para a seção principal e registre a decisão.
- Atualize o campo `atualizado_em` no topo e adicione uma linha ao [Histórico de atualizações](#39-histórico-de-atualizações).
- Espaços para preencher aparecem como `_A definir._` ou como campos vazios em tabelas.
- Se uma seção crescer demais, ela pode virar um arquivo separado em `docs/` (por exemplo, `docs/criaturas/`), com um link a partir daqui.

---

## Índice

**Parte I — Visão e identidade**

1. [Visão geral](#1-visão-geral)
2. [Conceito e proposta](#2-conceito-e-proposta)
3. [Objetivos do jogo](#3-objetivos-do-jogo)
4. [Identidade do projeto e relação com o quadrinho](#4-identidade-do-projeto-e-relação-com-o-quadrinho)
5. [Direção artística](#5-direção-artística)
6. [Referências visuais e de gameplay](#6-referências-visuais-e-de-gameplay)

**Parte II — Personagens e mundo**

7. [Protagonista: Joshua](#7-protagonista-joshua)
8. [Companheira de viagem: a baleia](#8-companheira-de-viagem-a-baleia)
9. [Mundo e universo](#9-mundo-e-universo)
10. [Organização dos mundos e ilhas](#10-organização-dos-mundos-e-ilhas)
11. [Mapa e geografia](#11-mapa-e-geografia)
12. [Fauna, criaturas e biologia](#12-fauna-criaturas-e-biologia)
13. [NPCs, cidades e sociedades](#13-npcs-cidades-e-sociedades)
14. [História e narrativa](#14-história-e-narrativa)

**Parte III — Gameplay**

15. [Exploração](#15-exploração)
16. [Sistema de voo e viagem com a baleia](#16-sistema-de-voo-e-viagem-com-a-baleia)
17. [Sistema de combate](#17-sistema-de-combate)
18. [Controles](#18-controles)
19. [Diário e sistema de descobertas](#19-diário-e-sistema-de-descobertas)
20. [Missões](#20-missões)
21. [Progressão](#21-progressão)
22. [Inventário, ferramentas e equipamentos](#22-inventário-ferramentas-e-equipamentos)
23. [Interface e UX](#23-interface-e-ux)
24. [Visão geral dos sistemas de gameplay](#24-visão-geral-dos-sistemas-de-gameplay)

**Parte IV — Produção técnica**

25. [Tecnologias e ferramentas](#25-tecnologias-e-ferramentas)
26. [Arquitetura técnica](#26-arquitetura-técnica)
27. [Organização do repositório e do projeto na Godot](#27-organização-do-repositório-e-do-projeto-na-godot)
28. [Pipeline de criação de assets](#28-pipeline-de-criação-de-assets)
29. [Decisões técnicas pendentes](#29-decisões-técnicas-pendentes)

**Parte V — Planejamento e acompanhamento**

30. [Planejamento de protótipos](#30-planejamento-de-protótipos)
31. [Roadmap de desenvolvimento](#31-roadmap-de-desenvolvimento)
32. [Registro de decisões](#32-registro-de-decisões)
33. [Registro de bugs e problemas técnicos](#33-registro-de-bugs-e-problemas-técnicos)
34. [Registro de testes](#34-registro-de-testes)
35. [Lista de tarefas](#35-lista-de-tarefas)
36. [Ideias futuras e alterações de escopo](#36-ideias-futuras-e-alterações-de-escopo)
37. [Riscos e limitações](#37-riscos-e-limitações)
38. [Referências](#38-referências)
39. [Histórico de atualizações](#39-histórico-de-atualizações)

---

# PARTE I — VISÃO E IDENTIDADE

## 1. Visão geral

**[DEFINIDO]** *BlueBell – Between the Two Worlds* é um jogo de **exploração, aventura, fantasia, descoberta, combate e interação com um mundo aberto**, com **câmera isométrica**, ambientado no universo do quadrinho *BlueBell*.

O jogador controla **Joshua**, um mago, biólogo e explorador que viaja entre ilhas e mundos acompanhado de sua **baleia**. A experiência gira em torno de explorar livremente, observar e registrar a vida do mundo em um **diário**, interagir com habitantes, cumprir missões e decidir o próprio ritmo da jornada.

| Item | Status | Descrição |
|---|---|---|
| Gênero | [DEFINIDO] | Aventura e exploração em mundo aberto, com fantasia e combate |
| Perspectiva | [DEFINIDO] | Câmera isométrica (ver nota técnica em [5.3](#53-nota-sobre-isométrica-e-a-perspectiva-de-a-link-to-the-past)) |
| Protagonista | [DEFINIDO] | Joshua — mago, biólogo e explorador |
| Companheira | [DEFINIDO] | A baleia: companheira e meio de transporte |
| Estrutura | [DEFINIDO] | Mundo aberto de ilhas, com possibilidade futura de outros planetas ou mundos |
| Plataforma-alvo | [EM ABERTO] | _A definir._ (PC é o candidato natural pelos controles de teclado e mouse) |
| Público-alvo | [EM ABERTO] | _A definir._ |
| Classificação indicativa | [EM ABERTO] | _A definir._ |
| Modelo de distribuição | [EM ABERTO] | _A definir._ |

### 1.1 Pitch curto

> _[EM ABERTO] Espaço para uma frase de apresentação (1–2 linhas) que resuma o jogo. Escreva quando a identidade estiver mais clara._

### 1.2 Pilares do jogo

**[DEFINIDO]** — derivados diretamente da proposta do autor:

1. **Liberdade de exploração** — o jogador não é excessivamente limitado por uma progressão linear.
2. **Curiosidade e descoberta** — o mundo recompensa quem observa, investiga e registra.
3. **Magia e ciência juntas** — Joshua une magia, biologia e exploração.
4. **A jornada com a baleia** — a baleia é parte central da mobilidade e da experiência, não só um elemento narrativo.

---

## 2. Conceito e proposta

**[DEFINIDO]**

- Criar um mundo rico em possibilidades, que incentive o jogador a **explorar, descobrir criaturas, interagir com habitantes, investigar ambientes, registrar informações e viajar entre ilhas e mundos**.
- A liberdade, a curiosidade e a descoberta são elementos centrais.
- O jogo usa o universo, os personagens, os conceitos visuais e os elementos de fantasia e exploração do quadrinho como base, mas tem **narrativa, progressão, mecânicas e construção de mundo próprias**.

### 2.1 Experiência desejada para o jogador

> _[EM ABERTO] Descreva em poucas frases o que o jogador deve sentir (ex.: maravilhamento, curiosidade, tranquilidade, tensão em certos momentos). Preencha depois dos primeiros protótipos._

### 2.2 O que o jogo NÃO é

> _[EM ABERTO] Lista útil para controlar escopo. Exemplo de formato: “Não é um jogo de sobrevivência com gestão de fome”, “Não é multiplayer”._

---

## 3. Objetivos do jogo

### 3.1 Objetivos de design

| Objetivo | Status |
|---|---|
| Oferecer exploração livre entre ilhas, a pé e com a baleia | [DEFINIDO] |
| Tornar o diário parte importante da progressão | [DEFINIDO] |
| Integrar exploração, investigação e registro à experiência | [DEFINIDO] |
| Combate com movimentação e mira independentes | [PROPOSTA] — precisa ser prototipado |
| Possibilidade de viajar para outro planeta ao longo da história | [PROPOSTA] |

### 3.2 Objetivos do projeto (produção)

| Objetivo | Status |
|---|---|
| Desenvolvimento gradual por uma pessoa, com apoio de IA | [DEFINIDO] |
| Aprender desenvolvimento de jogos e Godot durante o projeto | [DEFINIDO] |
| Priorizar ferramentas gratuitas e acessíveis | [DEFINIDO] |
| Repositório do jogo público durante a pré-produção (visibilidade pode ser revista) | [DEFINIDO] — DEC-009 |
| Chegar a um protótipo jogável antes de expandir o mundo | [SUGESTÃO] — ver [Roadmap](#31-roadmap-de-desenvolvimento) |

### 3.3 Definição de “primeira versão jogável”

> _[EM ABERTO] O que precisa existir para você considerar o primeiro marco concluído? (Há uma proposta de “fatia vertical” no [Roadmap](#31-roadmap-de-desenvolvimento), ainda não aprovada.)_

---

## 4. Identidade do projeto e relação com o quadrinho

**[DEFINIDO]**

- O jogo é **inspirado** no quadrinho *BlueBell*, publicado na GlobalComix.
- **Não é uma adaptação direta** da história do quadrinho. O roteiro do quadrinho não deve ser adaptado automaticamente para o jogo.
- Pode usar: universo, personagens, conceitos visuais, elementos de fantasia e exploração.
- Terá: narrativa, progressão, mecânicas e construção de mundo próprias.
- Não copia estética, personagens, cenários ou assets de outros jogos; outros jogos servem apenas como referência de inspiração.

### 4.1 Elementos do quadrinho disponíveis para o jogo

| Elemento do quadrinho | Uso no jogo | Status |
|---|---|---|
| Joshua (mago, biólogo, explorador) | Protagonista | [DEFINIDO] |
| A baleia | Companheira e transporte | [DEFINIDO] |
| A bolsa enorme de Joshua, cheia de ferramentas e objetos | Inventário, ferramentas, interação e identidade visual | [PROPOSTA] |
| Ilhas e mundos | Estrutura do mundo aberto | [DEFINIDO] |
| _Outros personagens_ | _A definir_ | [EM ABERTO] |
| _Lugares específicos_ | _A definir_ | [EM ABERTO] |

### 4.2 Cânone do jogo × cânone do quadrinho

> _[EM ABERTO] Decida como os dois se relacionam (ex.: mesma linha do tempo, linha paralela, antes/depois, sem relação explícita). Até lá, nada do quadrinho é considerado cânone do jogo automaticamente._

---

## 5. Direção artística

**[DEFINIDO]**

- Câmera isométrica.
- Identidade visual **própria**, baseada no universo *BlueBell*.
- Desenvolvida ao longo do projeto com artes conceituais, estudos de cenário, design de personagens, criaturas, arquitetura, ilhas e vegetação.

### 5.1 Observações a partir da capa do quadrinho (nº 1)

Registro do que aparece na capa, **apenas como ponto de partida** — não são decisões de direção de arte para o jogo:

- Paleta dominada por **azuis profundos e roxos**, com **laranja** forte como cor de destaque nos personagens.
- A baleia aparece em laranja, com uma **sela** roxa nas costas.
- Joshua aparece montado na baleia, com um lenço/cachecol longo ao vento e segurando um instrumento de cordas.
- Traço com contorno preto solto, manual, e preenchimento de cor chapada com gradientes suaves no fundo.
- Logotipo com “BLUE” em letras grossas pinceladas e “Bell” em caligrafia fina.

### 5.2 Ficha de direção artística

| Aspecto | Status | Definição |
|---|---|---|
| Estilo geral (ex.: pintado, cel-shading, low poly, pixel art) | [EM ABERTO] | _A definir._ |
| 2D, 3D ou híbrido | [EM ABERTO] | _A definir — ver [Decisões técnicas pendentes](#29-decisões-técnicas-pendentes)._ |
| Paleta principal | [EM ABERTO] | _A definir._ |
| Paleta por ilha/bioma | [EM ABERTO] | _A definir._ |
| Tratamento de contorno (outline) | [EM ABERTO] | _A definir._ |
| Iluminação e ciclo dia/noite | [EM ABERTO] | _A definir._ |
| Estilo de UI | [EM ABERTO] | _A definir._ |
| Tipografia do jogo | [EM ABERTO] | _A definir._ |
| Linguagem visual de criaturas | [EM ABERTO] | _A definir._ |
| Linguagem visual de arquitetura | [EM ABERTO] | _A definir._ |

### 5.3 Nota sobre “isométrica” e a perspectiva de *A Link to the Past*

Nota técnica para evitar confusão mais tarde: *The Legend of Zelda: A Link to the Past* não usa uma projeção isométrica no sentido estrito. Ele usa uma visão **top-down com perspectiva “três-quartos”** (vista de cima, com frentes de paredes e objetos visíveis). Uma câmera **isométrica** verdadeira gira o mundo em torno de 45° e mostra os eixos em diagonal (como em jogos de estratégia ou *Hades*).

As duas leituras são possíveis e mudam bastante a produção (tilesets, colisão, controles WASD, modelagem). Essa escolha está registrada como **[EM ABERTO]** em [Decisões técnicas pendentes](#29-decisões-técnicas-pendentes) — recomenda-se testá-la cedo, no primeiro protótipo de câmera.

### 5.4 Banco de artes conceituais

| ID | Tipo (personagem, criatura, ilha, prop…) | Arquivo | Ferramenta | Status | Notas |
|---|---|---|---|---|---|
| CA-001 | | | | | |

> Arquivos em `design/concept-art/`. Arquivos-fonte pesados (`.kra`, `.psd`) em `assets-source/`.

---

## 6. Referências visuais e de gameplay

| Referência | Tipo | O que se aproveita como inspiração | Status |
|---|---|---|---|
| *The Legend of Zelda: A Link to the Past* | Gameplay e perspectiva | Leitura visual do cenário, exploração, perspectiva, movimentação, sensação de aventura | [DEFINIDO] |
| Quadrinho *BlueBell* | Universo e visual | Personagens, conceitos visuais, fantasia, exploração | [DEFINIDO] |
| _Outras_ | | | [EM ABERTO] |

> Imagens de referência em `design/referencias/`. Lembrete: referência é inspiração; nenhum asset, personagem ou cenário de outro jogo deve ser copiado.

### Sugestões, ainda não aprovadas

Referências que podem valer a pena estudar (cada uma por um aspecto específico):

- **Exploração livre e aprendizado por observação:** *Outer Wilds*, *Tunic*.
- **Registro de criaturas e “catalogar o mundo”:** *Pokémon Snap*, *Beasts of Maravilla Island*.
- **Mira independente da movimentação em vista de cima:** *Enter the Gungeon*, *Hades* (para comparar a sensação com teclado e mouse).
- **Viagem aérea entre ilhas:** *Sea of Thieves* (navegação entre ilhas), *Sky: Children of the Light* (sensação de voo).

---

# PARTE II — PERSONAGENS E MUNDO

## 7. Protagonista: Joshua

### 7.1 Definido

**[DEFINIDO]**

- Nome: **Joshua**.
- **Mago, biólogo e explorador**.
- Viaja entre diferentes ilhas e mundos acompanhado de sua baleia.
- Personagem que combina **magia, ciência, biologia, exploração e aventura**.

### 7.2 Proposta

**[PROPOSTA]** A **bolsa enorme** de Joshua (presente no quadrinho), cheia de ferramentas, utensílios, objetos e recursos, poderá ser incorporada como parte do inventário, das ferramentas de exploração, da interação com o ambiente e da identidade visual.

### 7.3 Ficha do personagem

| Aspecto | Status | Definição |
|---|---|---|
| Aparência no jogo | [EM ABERTO] | _A definir._ |
| Personalidade dentro do jogo | [EM ABERTO] | _A definir._ |
| Motivação | [EM ABERTO] | _A definir._ |
| Habilidades | [EM ABERTO] | _A definir._ |
| Poderes mágicos | [EM ABERTO] | _A definir._ |
| Equipamentos | [EM ABERTO] | _A definir._ |
| Progressão do personagem | [EM ABERTO] | _A definir._ |
| Papel no combate | [EM ABERTO] | _A definir._ |
| Voz / forma de falar | [EM ABERTO] | _A definir._ |
| Animações necessárias | [EM ABERTO] | _A definir (lista ajuda a estimar trabalho de arte)._ |

### Sugestões, ainda não aprovadas

- **Ferramentas como habilidades:** em vez de “poderes” abstratos, cada habilidade pode ser um objeto da bolsa (lupa, rede, frasco de amostras, luneta). Isso reforça a identidade de biólogo e facilita o design de progressão (ganhar ferramenta = ganhar capacidade).
- **Magia como ferramenta de estudo:** feitiços que também servem para investigar (revelar rastros, acalmar criaturas, iluminar cavernas), não só para atacar.
- **Começo simples:** para o primeiro protótipo, Joshua precisa apenas de andar, mirar, uma ação de ataque e uma ação de interagir.

---

## 8. Companheira de viagem: a baleia

### 8.1 Definido

**[DEFINIDO]**

- A baleia acompanha Joshua.
- É **companheira** e **meio de transporte** entre ilhas.
- Não é apenas um elemento narrativo: é parte importante da exploração e da mobilidade.

### 8.2 Ficha da baleia

| Aspecto | Status | Definição |
|---|---|---|
| Nome | [EM ABERTO] | _A definir._ |
| Aparência no jogo | [EM ABERTO] | _A definir (na capa do quadrinho ela aparece laranja, com sela roxa)._ |
| Personalidade | [EM ABERTO] | _A definir._ |
| Como se comunica com Joshua | [EM ABERTO] | _A definir._ |
| Papel na história | [EM ABERTO] | _A definir._ |
| Habilidades/evoluções | [EM ABERTO] | _A definir._ |
| Necessidades (descanso, alimentação etc.) | [EM ABERTO] | _A definir — não estabelecer sem discussão._ |

### Sugestões, ainda não aprovadas

- **Vínculo como mecânica leve:** pequenas interações com a baleia (chamar, agradar, alimentar) podem criar vínculo sem virar um sistema de gestão obrigatório.
- **Baleia como “base móvel”:** a sela/costas da baleia pode funcionar como lugar para salvar o jogo, organizar a bolsa e ler o diário.

---

## 9. Mundo e universo

**[DEFINIDO]**

- Mundo aberto composto por diferentes **ilhas**, **ambientes** e **regiões**.
- Futuramente, outros **planetas ou mundos**.
- Existem “dois mundos” — a relação entre eles ainda será definida.

### 9.1 Bíblia do mundo (preencher progressivamente)

| Tema | Status | Notas |
|---|---|---|
| O que são os “dois mundos” | [EM ABERTO] | _A definir._ |
| Física do mundo (por que ilhas existem, como baleias voam) | [EM ABERTO] | _A definir._ |
| Sistema de magia | [EM ABERTO] | _A definir._ |
| Relação entre magia e ciência | [EM ABERTO] | _A definir._ |
| Tecnologia das sociedades | [EM ABERTO] | _A definir._ |
| Culturas e povos | [EM ABERTO] | _A definir._ |
| História antiga / lore | [EM ABERTO] | _A definir._ |
| Calendário, tempo, clima | [EM ABERTO] | _A definir._ |
| Glossário de termos do universo | [EM ABERTO] | _A definir._ |

---

## 10. Organização dos mundos e ilhas

**[DEFINIDO]** Cada ilha poderá ter características próprias, incluindo:

- Cidades desenvolvidas, habitadas, com estruturas sociais, atividades, serviços e interação.
- Florestas, ambientes naturais, regiões selvagens e áreas isoladas.
- Fauna, criaturas, espécies e ecossistemas que incentivem a investigação.
- NPCs, personagens, histórias, missões, descobertas e acontecimentos.
- Segredos, áreas desconhecidas e elementos que recompensem a exploração.

**[DEFINIDO]** Nem todas as ilhas terão cidades. Algumas poderão ser dedicadas à natureza, à fauna, a ambientes hostis, a mistérios ou a outras características.

### 10.1 Lista de ilhas

| ID | Nome | Mundo | Tipo (cidade, natureza, hostil, mistério…) | Tamanho | Status | Ficha |
|---|---|---|---|---|---|---|
| ILH-001 | _A definir_ | | | | [EM ABERTO] | |

### 10.2 Modelo de ficha de ilha

> Copie este bloco para cada ilha (ou use `docs/templates/ilha.md`).

```markdown
### ILH-000 — Nome da ilha
- Status: [EM ABERTO]
- Mundo:
- Conceito em uma frase:
- Bioma(s):
- Tem cidade? Qual?
- Fauna e criaturas principais:
- NPCs importantes:
- Missões:
- Segredos e recompensas de exploração:
- Perigos:
- Como se chega (pouso da baleia, requisitos):
- O que o diário pode registrar aqui:
- Arte conceitual:
- Notas:
```

---

## 11. Mapa e geografia

**[EM ABERTO]** O mapa geral, a organização geográfica das ilhas, os mundos e suas relações ainda serão definidos.

| Tema | Status | Notas |
|---|---|---|
| Quantidade de ilhas no primeiro mundo | [EM ABERTO] | _A definir._ |
| Disposição das ilhas (céu, mar, alturas diferentes?) | [EM ABERTO] | _A definir._ |
| Escala (tempo para atravessar uma ilha a pé) | [EM ABERTO] | _A definir._ |
| Distâncias entre ilhas | [EM ABERTO] | _A definir._ |
| Como o jogador vê o mapa | [EM ABERTO] | _A definir._ |
| Segundo mundo / outro planeta | [EM ABERTO] | _A definir._ |

> Rascunhos de mapa em `design/mapas/`.

### Sugestões, ainda não aprovadas

- **Comece com uma ilha só.** Escala de mundo aberto é o maior risco de um projeto solo. Uma ilha pequena, bem preenchida, ensina mais que dez ilhas vazias.
- **Mapa desenhado pelo jogador/diário:** o mapa poderia ser preenchido à medida que Joshua explora e registra, unindo mapa e diário.

---

## 12. Fauna, criaturas e biologia

**[DEFINIDO]** As ilhas terão fauna, criaturas, espécies e ecossistemas que incentivem a investigação. Joshua é biólogo, e o registro de criaturas no diário é parte central do jogo.

### 12.1 Bestiário

| ID | Nome | Ilha(s) | Comportamento (passiva, arisca, agressiva…) | Como é descoberta | Registro no diário | Status |
|---|---|---|---|---|---|---|
| CRI-001 | _A definir_ | | | | | [EM ABERTO] |

### 12.2 Modelo de ficha de criatura

```markdown
### CRI-000 — Nome
- Status: [EM ABERTO]
- Habitat / ilha:
- Ecossistema (o que come, quem a caça):
- Comportamento:
- Horário/condição em que aparece:
- Hostil? Como reage a Joshua?
- O que o jogador precisa observar para registrá-la:
- Informações desbloqueadas no diário:
- Uso na progressão (se houver):
- Arte conceitual:
- Animações necessárias:
```

### Sugestões, ainda não aprovadas

- **Registro em camadas:** a primeira observação revela o nome; observar comportamentos específicos revela mais páginas. Isso dá profundidade sem exigir muitas criaturas.
- **Para o primeiro protótipo:** 2 ou 3 criaturas com comportamentos simples (vagar, fugir ao se aproximar, atacar) são suficientes para testar o diário.

---

## 13. NPCs, cidades e sociedades

**[DEFINIDO]** Algumas ilhas terão cidades desenvolvidas, habitadas, com estruturas sociais, atividades, serviços e possibilidades de interação.

### 13.1 Cidades

| ID | Nome | Ilha | Sociedade/cultura | Serviços | Status |
|---|---|---|---|---|---|
| CID-001 | _A definir_ | | | | [EM ABERTO] |

### 13.2 NPCs

| ID | Nome | Local | Função (comerciante, guia, quest giver…) | Ligação com a história | Status |
|---|---|---|---|---|---|
| NPC-001 | _A definir_ | | | | [EM ABERTO] |

### 13.3 Modelo de ficha de NPC

```markdown
### NPC-000 — Nome
- Status: [EM ABERTO]
- Onde vive:
- Aparência:
- Personalidade:
- O que oferece ao jogador (serviço, missão, informação):
- Relação com Joshua:
- Diálogos principais:
- Rotina (se houver):
```

### Sugestões, ainda não aprovadas

- **Rotinas de NPC são caras.** Começar com NPCs estáticos com diálogos ramificados simples; rotinas por horário podem vir depois.

---

## 14. História e narrativa

**[DEFINIDO]**

- A história do jogo é **separada** da história do quadrinho.
- O roteiro do quadrinho **não** deve ser adaptado automaticamente.
- **Nenhuma história definitiva foi estabelecida.**

**Elementos a considerar na construção da narrativa** [DEFINIDO como premissas, conteúdo EM ABERTO]:

- Joshua como protagonista.
- A baleia como companheira e meio de transporte.
- A exploração de ilhas.
- A relação entre magia, biologia e descoberta.
- A existência de diferentes mundos.
- A possibilidade de viajar para outro planeta ao longo da história.
- A construção de cidades, sociedades, culturas e ambientes.
- A relação entre os dois mundos.

### 14.1 Estrutura narrativa

| Aspecto | Status | Definição |
|---|---|---|
| Premissa | [EM ABERTO] | _A definir._ |
| Conflito central | [EM ABERTO] | _A definir._ |
| O que significa “Between the Two Worlds” | [EM ABERTO] | _A definir._ |
| Tom (leve, melancólico, épico…) | [EM ABERTO] | _A definir._ |
| Estrutura (atos, capítulos, não linear) | [EM ABERTO] | _A definir._ |
| Antagonista(s) | [EM ABERTO] | _A definir._ |
| Final(is) | [EM ABERTO] | _A definir._ |
| Como a história convive com a liberdade de exploração | [EM ABERTO] | _A definir._ |

### 14.2 Personagens da história

| Nome | Papel | Primeira aparição | Status |
|---|---|---|---|
| Joshua | Protagonista | — | [DEFINIDO] |
| A baleia | Companheira | — | [DEFINIDO] |
| _A definir_ | | | [EM ABERTO] |

### 14.3 Eventos e linha do tempo

| Ordem | Evento | Local | Gatilho | Status |
|---|---|---|---|---|
| 1 | _A definir_ | | | [EM ABERTO] |

### 14.4 Lore

> _[EM ABERTO] Anotações livres de lore. Mover para a [Bíblia do mundo](#91-bíblia-do-mundo-preencher-progressivamente) quando consolidadas._

### 14.5 Diálogos

> _[EM ABERTO] Roteiros de diálogo podem ficar em `docs/narrativa/` e ser referenciados aqui._

---

# PARTE III — GAMEPLAY

## 15. Exploração

**[DEFINIDO]** O jogador poderá:

- Explorar ilhas livremente e investigar regiões.
- Descobrir criaturas e elementos do ambiente.
- Interagir com cidades, NPCs e habitantes.
- Realizar missões.
- Registrar descobertas no diário.
- Usar a baleia para viajar, pousar e explorar ambientes terrestres.
- Decidir quando continuar a jornada.

### 15.1 Elementos de exploração

| Elemento | Status | Notas |
|---|---|---|
| Áreas secretas | [DEFINIDO] (existem) | Forma de esconder/revelar: _a definir_ |
| Recompensas de exploração | [DEFINIDO] (existem) | Tipos: _a definir_ |
| Bloqueios de área (gating) | [EM ABERTO] | _Habilidades? Ferramentas? Conhecimento do diário?_ |
| Interações com o ambiente | [EM ABERTO] | _A definir._ |
| Ciclo dia/noite e clima | [EM ABERTO] | _A definir._ |

### Sugestões, ainda não aprovadas

- **Gating por conhecimento:** em vez de chaves e portas, algumas áreas só fazem sentido depois que o jogador aprende algo no diário (ex.: saber que uma criatura só aparece na chuva). Combina com a identidade de biólogo e com a liberdade de exploração.
- **Complexidade:** gating por conhecimento é elegante, mas difícil de comunicar ao jogador. Começar com gating por ferramenta (mais fácil de entender e implementar) e testar o outro depois.

---

## 16. Sistema de voo e viagem com a baleia

### 16.1 Proposta inicial

**[PROPOSTA]** — conforme definido pelo autor:

- Embarcar na baleia e voar entre ilhas.
- Explorar uma ilha pelo chão.
- Voar dentro de uma ilha, quando o ambiente e as condições permitirem.
- Pousar em diferentes regiões.
- Iniciar uma viagem para outra ilha.
- Liberdade para decidir quando continuar explorando, retornar, partir ou concluir atividades.

**[EM ABERTO]** O sistema ainda deverá ser projetado e testado. **Não há regras definidas** de combustível, energia, velocidade, altitude, limites ou controles.

| Parâmetro | Status | Definição |
|---|---|---|
| Controles de voo | [EM ABERTO] | _A discutir._ |
| Energia/combustível/cansaço | [EM ABERTO] | _A discutir (pode não existir)._ |
| Velocidade | [EM ABERTO] | _A discutir._ |
| Altitude e camadas | [EM ABERTO] | _A discutir._ |
| Limites do mundo | [EM ABERTO] | _A discutir._ |
| Onde é permitido pousar | [EM ABERTO] | _A discutir._ |
| Voo dentro da ilha: onde e quando | [EM ABERTO] | _A discutir._ |
| Câmera durante o voo | [EM ABERTO] | _A discutir._ |

### 16.2 Complexidade e caminho mais simples

| Aspecto | Dificuldade | Dependências |
|---|---|---|
| Viagem entre ilhas por menu/mapa (cena de transição) | Baixa | Sistema de cenas, salvamento de estado |
| Voo livre entre ilhas em tempo real | Alta | Streaming/carregamento de mundo, LOD, câmera, controles 3D, desempenho |
| Voo dentro da ilha | Média–alta | Colisão em altura, câmera, regras de pouso, design de nível pensado para vista aérea |
| Embarcar/desembarcar | Média | Máquina de estados do jogador, animações |

### Sugestões, ainda não aprovadas

- **Começar pela viagem “por mapa”:** chamar a baleia → abrir mapa → escolher ilha → curta cena de voo → carregar a ilha. Dá a sensação da baleia sem exigir mundo contínuo. O voo livre pode substituir essa etapa depois, sem jogar fora o resto.
- **Prototipar o voo dentro da ilha separadamente**, numa cena de teste vazia, antes de integrá-lo a uma ilha real.

---

## 17. Sistema de combate

### 17.1 Proposta inicial

**[PROPOSTA]** Combate baseado em **movimentação e mira independentes**: o jogador movimenta Joshua enquanto mira, o que dá mais liberdade durante o combate.

**[EM ABERTO]**

| Aspecto | Status | Definição |
|---|---|---|
| Tipo de ataque principal (magia à distância, corpo a corpo, ambos) | [EM ABERTO] | _A definir._ |
| Defesa (escudo, esquiva, barreira mágica) | [EM ABERTO] | _A definir._ |
| Uso de ferramentas em combate | [EM ABERTO] | _A definir._ |
| Recursos (mana, vida, munição) | [EM ABERTO] | _A definir._ |
| Inimigos e IA | [EM ABERTO] | _A definir._ |
| Combate com a baleia | [EM ABERTO] | _A definir._ |
| Peso do combate no jogo (central ou secundário) | [EM ABERTO] | _A definir._ |

### 17.2 Aspectos técnicos a prototipar

1. **Projeção do mouse no mundo:** com câmera isométrica/inclinada, converter a posição do mouse na tela para um ponto no chão (raycast da câmera contra o plano do chão em 3D, ou conversão de coordenadas em 2D).
2. **Mira circular:** cursor/retícula desenhada no mundo ou na tela; decidir se ela fica no chão (decal) ou é um elemento de UI.
3. **Movimento WASD relativo à câmera:** em vista isométrica, “W” precisa ir para “cima da tela”, não para o eixo Z do mundo — exige girar o vetor de entrada pelo ângulo da câmera.
4. **Orientação do personagem:** enquanto mira, o corpo olha para a mira ou para o movimento? Pede animação de andar de lado/para trás (“strafe”) ou blend de animações.
5. **Sensação (game feel):** velocidade ao mirar, tempo de recarga, resposta do projétil, feedback de acerto.

### Sugestões, ainda não aprovadas

- **Primeiro protótipo:** um único projétil mágico em linha reta, um alvo parado e um inimigo que anda até o jogador. Nada de defesa, combos ou recursos ainda.

---

## 18. Controles

### 18.1 Teclado e mouse

| Entrada | Ação | Status |
|---|---|---|
| W, A, S, D | Movimentação de Joshua | [DEFINIDO] |
| Botão direito do mouse (segurar/alternar) | Ativa o modo de mira, exibindo uma mira circular | [PROPOSTA] — segurar ou alternar: _a definir_ |
| Movimento do mouse | Direciona a mira | [PROPOSTA] |
| _A definir_ | Atacar | [EM ABERTO] |
| _A definir_ | Defender | [EM ABERTO] |
| _A definir_ | Usar ferramenta | [EM ABERTO] |
| _A definir_ | Interagir | [EM ABERTO] |
| _A definir_ | Abrir diário | [EM ABERTO] |
| _A definir_ | Abrir inventário/bolsa | [EM ABERTO] |
| _A definir_ | Chamar/embarcar na baleia | [EM ABERTO] |
| _A definir_ | Controles de voo | [EM ABERTO] |

### 18.2 Outros dispositivos

| Dispositivo | Status |
|---|---|
| Controle (gamepad) | [EM ABERTO] — mira por analógico direito exige design próprio |
| Remapeamento de teclas | [EM ABERTO] |

> Dica técnica: na Godot, cadastre todas as ações em **Project Settings → Input Map** com nomes de ação (ex.: `move_up`, `aim`) em vez de ler teclas diretamente. Isso facilita remapeamento e suporte a controle depois.

---

## 19. Diário e sistema de descobertas

### 19.1 Definido

**[DEFINIDO]**

- O diário de Joshua é **um dos sistemas mais importantes** do jogo.
- O jogador registra informações sobre o mundo, descobertas, criaturas, animais, ambientes, localidades, acontecimentos, personagens e outros elementos relevantes.
- O diário tem **importância na progressão**.
- Exploração, investigação e registro devem estar integrados à experiência, incentivando o jogador a observar o mundo, aprender sobre ecossistemas e descobrir o que for necessário para avançar.

### 19.2 Em aberto

| Aspecto | Status | Definição |
|---|---|---|
| Como uma descoberta é registrada | [EM ABERTO] | _A definir._ |
| Categorias do diário | [EM ABERTO] | _Candidatas: criaturas, lugares, pessoas, acontecimentos, plantas, magia._ |
| Como o diário afeta a progressão | [EM ABERTO] | _A definir._ |
| Visual do diário (estética de caderno de campo?) | [EM ABERTO] | _A definir._ |
| Recompensas por completar entradas | [EM ABERTO] | _A definir._ |

### Sugestões, ainda não aprovadas

As opções abaixo são **possibilidades**, não decisões. Elas podem ser combinadas.

| Opção de registro | Como funciona | Dificuldade | Começo simples |
|---|---|---|---|
| **A. Registro por proximidade/interação** | Chegar perto de algo e apertar “interagir” cria a entrada | Baixa | Ideal para o primeiro protótipo |
| **B. Observação com tempo** | Manter a mira/lupa sobre a criatura por alguns segundos sem assustá-la | Média | Barra de progresso simples |
| **C. Esboço/foto** | Modo câmera/caderno que enquadra o alvo; a qualidade do enquadramento importa | Alta | Começar com “alvo dentro do círculo = válido” |
| **D. Coleta de amostras** | Usar ferramentas da bolsa (frasco, rede) para obter informação | Média | Um item “amostra” por criatura |
| **E. Comportamentos em camadas** | Cada comportamento observado desbloqueia uma nova linha da entrada | Média–alta | Duas camadas: “visto” e “estudado” |
| **F. Conhecimento como chave** | Informações do diário abrem caminhos, diálogos ou soluções | Alta (design) | Uma única porta/diálogo que checa uma entrada |

**Base técnica sugerida (independente da opção):**

- Cada entrada do diário é um **dado**, não uma cena: um `Resource` da Godot (ex.: `JournalEntryData` com id, categoria, título, texto por camada, imagem) ou um arquivo JSON.
- Um único serviço global (`JournalService`, como Autoload) guarda quais entradas/camadas foram desbloqueadas e emite um sinal quando algo novo é registrado.
- A UI do diário só **lê** esse estado. Assim, a forma de registro (A–F) pode mudar sem reescrever o diário.
- O estado desbloqueado entra no sistema de salvamento.

---

## 20. Missões

**[DEFINIDO]** O jogador poderá realizar missões. **[EM ABERTO]** Estrutura, tipos e regras.

| Aspecto | Status | Definição |
|---|---|---|
| Tipos de missão | [EM ABERTO] | _A definir._ |
| Missão principal × secundárias | [EM ABERTO] | _A definir._ |
| Como o jogador recebe missões | [EM ABERTO] | _A definir._ |
| Registro de missões (no diário?) | [EM ABERTO] | _A definir._ |
| Recompensas | [EM ABERTO] | _A definir._ |

### 20.1 Lista de missões

| ID | Nome | Ilha | Quem dá | Objetivo | Recompensa | Status |
|---|---|---|---|---|---|---|
| MIS-001 | _A definir_ | | | | | [EM ABERTO] |

### Sugestões, ainda não aprovadas

- **Missões como dados:** assim como o diário, uma missão pode ser um `Resource` com etapas e condições (“registrar criatura X”, “falar com NPC Y”). Comece com missões de uma etapa só.

---

## 21. Progressão

**[DEFINIDO]** A progressão **não deve ser excessivamente linear**.

**[PROPOSTA]** A progressão poderá envolver exploração, registros no diário, missões, descobertas, habilidades, equipamentos e interação com os mundos.

| Eixo de progressão | Status | Notas |
|---|---|---|
| Conhecimento (diário) | [DEFINIDO] (diário influencia progressão) | Forma: _a definir_ |
| Ferramentas/equipamentos | [PROPOSTA] | _A definir._ |
| Habilidades/magia | [PROPOSTA] | _A definir._ |
| Acesso a novas ilhas/mundos | [PROPOSTA] | _A definir._ |
| Narrativa | [PROPOSTA] | _A definir._ |
| Níveis/experiência numérica | [EM ABERTO] | _A definir (pode não existir)._ |

---

## 22. Inventário, ferramentas e equipamentos

**[PROPOSTA]** A bolsa enorme de Joshua como base do inventário e das ferramentas de exploração.

| Aspecto | Status | Definição |
|---|---|---|
| Inventário limitado ou ilimitado | [EM ABERTO] | _A definir._ |
| Tipos de item (ferramenta, consumível, amostra, chave, equipamento) | [EM ABERTO] | _A definir._ |
| Equipamentos vestíveis | [EM ABERTO] | _A definir._ |
| Economia (dinheiro, troca) | [EM ABERTO] | _A definir._ |
| Crafting | [EM ABERTO] | _A definir (alto custo de design; avaliar com cuidado)._ |

### 22.1 Lista de ferramentas e itens

| ID | Nome | Tipo | Função | Onde se obtém | Status |
|---|---|---|---|---|---|
| ITM-001 | _A definir_ | | | | [EM ABERTO] |

---

## 23. Interface e UX

| Tela/elemento | Status | Notas |
|---|---|---|
| HUD (vida, recursos, mira) | [EM ABERTO] | _A definir._ |
| Diário | [EM ABERTO] | _A definir._ |
| Bolsa/inventário | [EM ABERTO] | _A definir._ |
| Mapa | [EM ABERTO] | _A definir._ |
| Diálogos | [EM ABERTO] | _A definir._ |
| Menu principal / pausa / opções | [EM ABERTO] | _A definir._ |
| Idiomas (PT-BR, EN…) | [EM ABERTO] | _A definir._ |
| Acessibilidade | [EM ABERTO] | _A definir._ |

### Sugestões, ainda não aprovadas

- **Localização desde cedo:** mesmo que o jogo saia só em um idioma, guardar textos em tabelas de tradução da Godot (CSV) desde o início evita retrabalho.
- **UI diegética:** diário e bolsa com aparência de objetos reais de Joshua reforçam a identidade do personagem (e combinam com sua experiência em design gráfico e ilustração).

---

## 24. Visão geral dos sistemas de gameplay

Mapa de dependências entre sistemas — útil para decidir a ordem de implementação.

| Sistema | Depende de | Dificuldade estimada | Status de design |
|---|---|---|---|
| Movimento do jogador | Câmera, Input Map | Baixa | [DEFINIDO] (WASD) |
| Câmera isométrica | Decisão 2D/3D | Baixa–média | [DEFINIDO] (isométrica), detalhes em aberto |
| Interação | Movimento | Baixa | [EM ABERTO] |
| Mira | Câmera, movimento | Média | [PROPOSTA] |
| Combate | Mira, vida/dano, IA de inimigos | Média–alta | [PROPOSTA] |
| Diário | Interação, dados, UI, salvamento | Média | [DEFINIDO] (conceito) |
| Inventário/bolsa | Dados, UI, salvamento | Média | [PROPOSTA] |
| Diálogos/NPCs | Interação, UI, dados | Média | [EM ABERTO] |
| Missões | Diálogos, diário, eventos | Média–alta | [EM ABERTO] |
| Salvamento | Todos os sistemas com estado | Média | [EM ABERTO] |
| Viagem entre ilhas | Cenas, salvamento | Baixa (por mapa) / Alta (voo livre) | [PROPOSTA] |
| Voo dentro da ilha | Câmera, física, design de nível | Alta | [PROPOSTA] |
| Mundo aberto (várias ilhas) | Tudo acima, otimização | Muito alta | [DEFINIDO] (objetivo) |

---

# PARTE IV — PRODUÇÃO TÉCNICA

## 25. Tecnologias e ferramentas

### 25.1 Definidas

| Ferramenta | Uso | Custo | Status |
|---|---|---|---|
| **Godot Engine** | Engine principal | Gratuita (MIT) | [DEFINIDO] |
| **C#** | Linguagem principal: toda a lógica do jogo (movimento, combate, diário, missões, IA, salvamento, UI) | Gratuita | [DEFINIDO] |
| **Godot Shading Language** | Shaders: identidade visual (contorno, cel-shading, cores chapadas, água, céu, nuvens, efeitos de magia) | Gratuita | [DEFINIDO] |
| **Python** | Automação do Blender (exportação em lote, padronização de nomes/escala, colisões, validação de assets) | Gratuita | [DEFINIDO] |
| **GDScript** | Complementar: leitura de tutoriais, ferramentas e plugins do editor, testes rápidos | Gratuita | [DEFINIDO] |
| **C++ (GDExtension)** | Reservado: só se um trecho específico tiver gargalo de desempenho em C# | Gratuita | [PROPOSTA] — não usar por enquanto |
| **Blender** | Modelagem 3D de cenários, objetos, estruturas, ambientes e outros assets | Gratuita | [DEFINIDO] |
| **Adobe Photoshop** | Arte conceitual, materiais visuais, ilustrações | Pago (assinatura) | [DEFINIDO] |
| **Krita** | Ilustração, arte conceitual, design de personagens, texturas, desenhos | Gratuita | [DEFINIDO] |
| **Git + GitHub** | Versionamento | Gratuito | [DEFINIDO] |
| **Claude e outras IAs** | Aprendizado, programação, documentação, revisão de código, bugs, organização | — | [DEFINIDO] |

### 25.2 Divisão de linguagens

**[DEFINIDO]** (ver DEC-008):

| Linguagem | Onde é usada | Onde não é usada |
|---|---|---|
| C# | Todos os sistemas do jogo, em `game/scripts/` | — |
| Godot Shading Language | Arquivos `.gdshader` em `game/assets/shaders/` | Lógica de jogo |
| Python | Scripts do Blender em `tools/blender/` (fora do projeto Godot) | Dentro do jogo |
| GDScript | Ferramentas do editor (`@tool`), plugins em `game/addons/`, protótipos descartáveis | Sistemas do jogo (evitar dividir um sistema entre C# e GDScript) |
| C++ (GDExtension) | Apenas se houver gargalo comprovado por medição | Qualquer outra coisa |

**Por que essa fronteira:** chamar código de uma linguagem pela outra na Godot funciona, mas é desajeitado (sem tipagem entre elas, chamadas por nome). Manter cada linguagem no seu papel evita esse atrito.

**Por onde começar:** C# na Fase 1; shaders a partir do primeiro estudo de estilo visual (DT-11); Python quando a exportação manual de assets do Blender começar a ficar repetitiva; GDScript conforme a necessidade de ler tutoriais.

### 25.3 Notas importantes sobre Godot + C#

- É preciso baixar a **versão .NET** da Godot (há duas versões no site: a padrão, só com GDScript, e a .NET, com suporte a C#). Também é necessário instalar o **.NET SDK**.
- A maior parte dos tutoriais e da documentação da comunidade está em **GDScript**. Traduzir exemplos para C# é simples (a API é a mesma, com nomes em PascalCase), e uma IA ajuda bem nisso — mas é bom saber disso desde o início.
- Historicamente, projetos C# na Godot 4 **não exportavam para Web (HTML5)**. Se publicar no navegador (por exemplo, para demos no itch.io) for importante, verifique a situação na versão atual da Godot antes de decidir.
- Editor de código recomendado para C#: **VS Code** (com extensões C# e godot-tools) ou **JetBrains Rider** (gratuito para uso não comercial).

### Sugestões, ainda não aprovadas

Ferramentas gratuitas que podem ajudar (adotar só se houver necessidade real):

| Ferramenta | Para quê | Por que considerar |
|---|---|---|
| **Git LFS** | Versionar arquivos grandes (`.blend`, `.kra`, `.psd`, texturas) | Evita que o repositório fique pesado; o `.gitattributes` incluído já prepara isso |
| **Obsidian** | Editar este documento | Gratuito, Markdown puro, funciona com a pasta `docs/` |
| **GitHub Projects / Issues** | Tarefas e bugs | Já incluído no GitHub; pode substituir as tabelas de tarefas/bugs quando o volume crescer |
| **Aseprite / LibreSprite** | Pixel art | Só se a direção de arte for pixel art (LibreSprite é gratuito) |
| **Audacity / LMMS / sfxr (jsfxr)** | Áudio e efeitos sonoros | Gratuitos; áudio ainda não foi planejado |
| **Dialogic (plugin Godot)** | Diálogos | Pode economizar muito tempo; verificar compatibilidade com C# |
| **Excalidraw / draw.io** | Diagramas de sistemas e mapas rápidos | Gratuitos |

---

## 26. Arquitetura técnica

**[EM ABERTO]** Nenhuma arquitetura foi implementada. Os itens abaixo são **sugestões** para orientar os primeiros protótipos.

### Sugestões, ainda não aprovadas

**Princípios**

1. **Cenas pequenas e reutilizáveis.** Na Godot, tudo é cena (jogador, inimigo, porta, ilha). Cada cena com uma responsabilidade.
2. **Dados separados de comportamento.** Criaturas, itens, entradas de diário e missões como `Resource` (`.tres`) — fáceis de criar no editor e de editar sem código.
3. **Comunicação por sinais.** Sistemas avisam uns aos outros por sinais/eventos (ex.: `CreatureObserved`), evitando que tudo dependa de tudo.
4. **Poucos Autoloads (singletons).** Apenas serviços realmente globais: `GameState`, `SaveService`, `JournalService`, `SceneLoader`.
5. **Máquina de estados para o jogador.** Estados como `Andando`, `Mirando`, `Interagindo`, `MontadoNaBaleia`, `Voando` evitam código cheio de `if`.

**Esboço de camadas**

```text
[1] UI ............... HUD, Diário, Bolsa, Mapa, Diálogos
                         (lê estado, envia comandos)
        |
        v
[2] Serviços globais . GameState, SaveService, JournalService,
    (Autoloads)          SceneLoader, QuestService
        |
        v
[3] Entidades ........ Player, Whale, Creature, NPC, Interactable
    (cenas)
        |
        v
[4] Dados ............ CreatureData, ItemData, JournalEntryData,
    (Resources/JSON)     QuestData, IslandData
```

**Convenções de código (C#)** — sugestão:

| Item | Convenção |
|---|---|
| Classes, métodos, propriedades | `PascalCase` |
| Campos privados | `_camelCase` |
| Arquivos `.cs` | Mesmo nome da classe |
| Pastas e cenas | `snake_case` (`player.tscn`, `creature_data.cs` pode seguir a classe) |
| Idioma do código | _Em aberto_ — recomendação: código em inglês, documentação em português |

---

## 27. Organização do repositório e do projeto na Godot

### 27.1 Estrutura do repositório

**[SUGESTÃO]** — ainda não aprovada. A pasta do projeto Godot fica separada dos arquivos-fonte de arte e da documentação.

```text
BlueBell_Between-the-worlds/
├── README.md                     # apresentação do projeto
├── .gitignore                    # ignora arquivos gerados (Godot/.NET/SO)
├── .gitattributes                # regras de Git LFS para arquivos grandes
├── docs/
│   ├── GDD_BlueBell_Between_the_Two_Worlds.md   # ESTE documento (fonte)
│   ├── GDD_BlueBell_Between_the_Two_Worlds.docx # exportado
│   ├── GDD_BlueBell_Between_the_Two_Worlds.pdf  # exportado
│   ├── assets/                   # imagens usadas nos documentos
│   └── templates/                # modelos de fichas e registros
├── design/
│   ├── concept-art/              # artes conceituais exportadas (PNG/JPG)
│   ├── referencias/              # imagens de referência
│   └── mapas/                    # rascunhos de mapa e geografia
├── tools/
│   └── blender/                  # scripts Python de automação do Blender
├── assets-source/                # arquivos-fonte de arte (via Git LFS)
│   ├── blender/                  # .blend
│   ├── krita/                    # .kra
│   └── photoshop/                # .psd
└── game/                         # projeto Godot (criado na Fase 0)
```

### 27.2 Estrutura interna do projeto Godot

**[SUGESTÃO]** — ainda não aprovada. Criar quando o projeto Godot for iniciado.

```text
game/
├── project.godot
├── BlueBell.csproj / BlueBell.sln     # gerados pela Godot .NET
├── scenes/
│   ├── main/                 # cena inicial, menus
│   ├── player/               # Joshua
│   ├── whale/                # baleia
│   ├── creatures/
│   ├── npcs/
│   ├── islands/              # uma pasta por ilha
│   ├── ui/                   # HUD, diário, bolsa, mapa
│   └── prototypes/           # cenas de teste descartáveis
├── scripts/
│   ├── autoload/             # GameState, SaveService, JournalService…
│   ├── player/
│   ├── combat/
│   ├── journal/
│   ├── data/                 # classes de Resource (CreatureData etc.)
│   └── utils/
├── data/                     # instâncias .tres (criaturas, itens, entradas)
├── assets/
│   ├── models/               # .glb exportados do Blender
│   ├── textures/
│   ├── sprites/
│   ├── materials/
│   ├── shaders/              # .gdshader (Godot Shading Language)
│   ├── audio/
│   └── fonts/
└── addons/                   # plugins de terceiros
```

> Regra prática: o Blender trabalha em `assets-source/blender/*.blend`, e só o **arquivo exportado** (`.glb`) vai para `game/assets/models/`.

---

## 28. Pipeline de criação de assets

**[SUGESTÃO]** — fluxo inicial, a ajustar quando a direção de arte for definida.

| Etapa | Ferramenta | Entrada | Saída | Onde salvar |
|---|---|---|---|---|
| 1. Referências e ideia | Krita / Photoshop | Briefing da ficha (ilha, criatura…) | Esboços | `design/concept-art/` |
| 2. Arte conceitual | Krita / Photoshop | Esboços | Concept final (PNG) + fonte (`.kra`/`.psd`) | `design/concept-art/` + `assets-source/` |
| 3. Modelagem | Blender | Concept | `.blend` | `assets-source/blender/` |
| 4. Texturização | Blender + Krita | Modelo | Texturas (PNG) | `game/assets/textures/` |
| 5. Exportação | Blender (+ scripts Python em `tools/blender/`, quando houver) | `.blend` | `.glb` (glTF 2.0) | `game/assets/models/` |
| 6. Importação | Godot | `.glb` | Cena herdada/configurada | `game/scenes/...` |
| 7. Teste no jogo | Godot | Cena | Ajustes de escala, colisão, material | — |

### 28.1 Padrões a definir

| Padrão | Status | Definição |
|---|---|---|
| Escala (1 unidade Blender = 1 metro na Godot) | [SUGESTÃO] | Recomendado manter 1:1 |
| Nomenclatura de arquivos | [EM ABERTO] | _Sugestão: `tipo_nome_variacao` (ex.: `prop_barril_01.glb`)_ |
| Orçamento de polígonos | [EM ABERTO] | _Depende do estilo visual_ |
| Resolução de texturas | [EM ABERTO] | _Depende do estilo visual_ |
| Colisões (geradas na Godot ou no Blender com sufixo `-col`) | [EM ABERTO] | _A definir no protótipo_ |
| Animações (Blender → Godot) | [EM ABERTO] | _A definir no protótipo_ |

### 28.2 Lista de assets

| ID | Asset | Tipo | Ferramenta | Responsável | Status | Arquivo |
|---|---|---|---|---|---|---|
| AST-001 | | | | Alexandre | | |

---

## 29. Decisões técnicas pendentes

Estas decisões **não foram tomadas**. Para cada uma, há opções e o impacto de cada caminho. O momento sugerido indica quando vale decidir.

| # | Decisão | Opções principais | Impacto | Quando decidir |
|---|---|---|---|---|
| DT-01 | **2D ou 3D?** | (a) 2D isométrico com tiles/sprites; (b) 3D com câmera ortográfica inclinada; (c) híbrido (cenário 3D, personagens 2D) | Define todo o pipeline de arte. O uso do Blender aponta para (b) ou (c), mas não decide sozinho | Antes da Fase 2 |
| DT-02 | **Isométrica verdadeira ou top-down 3/4 (estilo *A Link to the Past*)?** | Ângulo da câmera, rotação do mundo | Afeta design de níveis, leitura do cenário e controles WASD | No protótipo de câmera |
| DT-03 | **Câmera fixa ou rotacionável?** | Fixa / rotação em passos de 90° / livre | Rotação complica controles, oclusão e arte | No protótipo de câmera |
| DT-04 | **Versão da Godot** | Última versão 4.x estável .NET | Trocar de versão maior no meio do projeto é custoso | Fase 0 |
| DT-05 | ~~Só C# ou C# + GDScript?~~ | **Decidida em DEC-008:** C# principal, shaders, Python no Blender, GDScript complementar | — | Decidida |
| DT-06 | **Como as ilhas são carregadas?** | Uma cena por ilha com transição / mundo contínuo com streaming | Define se o voo livre entre ilhas é viável | Antes do protótipo de viagem |
| DT-07 | **Formato dos dados** | `Resource` (`.tres`) / JSON / misto | Facilidade de edição × portabilidade | No protótipo do diário |
| DT-08 | **Sistema de salvamento** | Arquivo JSON / Resource serializado / binário | Segurança, facilidade de depurar, versionamento de saves | Antes da fatia vertical |
| DT-09 | **Plataformas-alvo** | PC (Windows/Linux/macOS), Web, consoles | Web pode não ser possível com C#; consoles exigem parceiros | Antes da primeira demo pública |
| DT-10 | **Suporte a controle** | Só teclado e mouse / também gamepad | A mira com analógico precisa de design próprio | Após protótipo de combate |
| DT-11 | **Estilo visual** | Pintado, cel-shading, low poly, pixel art… | Custo de produção por asset | Junto com DT-01 |
| DT-12 | **Física do voo** | Física real (RigidBody) / movimento cinemático controlado | Sensação × previsibilidade | No protótipo de voo |
| DT-13 | **Idiomas** | PT-BR / EN / ambos | Estrutura de textos e UI | Antes de escrever muitos diálogos |
| DT-14 | **Licença e direitos** | Código e arte proprietários; acordos com o estúdio | Distribuição, parcerias e uso de assets de terceiros | Antes de qualquer publicação |
| DT-15 | **Política de assets de terceiros** | Só próprios / também CC0 (ex.: Kenney) para protótipos | Velocidade de prototipagem | Fase 1 |

---

# PARTE V — PLANEJAMENTO E ACOMPANHAMENTO

## 30. Planejamento de protótipos

**[SUGESTÃO]** Princípio: **um protótipo responde uma pergunta**. Ele é pequeno, feio e descartável. Só depois de responder à pergunta o sistema é reconstruído com qualidade.

| ID | Protótipo | Pergunta que responde | Escopo mínimo | Fora do escopo | Status |
|---|---|---|---|---|---|
| PRT-01 | Câmera e movimento | Qual perspectiva funciona melhor? WASD fica natural? | Cápsula andando num plano com obstáculos, 2–3 ângulos de câmera para comparar | Arte, animação | ⬜ |
| PRT-02 | Mira independente | Mover e mirar ao mesmo tempo é bom de jogar? | Botão direito ativa retícula, mouse mira, um projétil, alvo parado | Defesa, recursos, combos | ⬜ |
| PRT-03 | Interação e diário mínimo | Registrar coisas é divertido? Como deve funcionar? | 3 objetos/criaturas registráveis, tela de diário com lista e texto | Arte final, camadas, progressão | ⬜ |
| PRT-04 | Criatura com comportamento | Observar criaturas é interessante? | Uma criatura que vaga e foge quando o jogador se aproxima | Ecossistema completo | ⬜ |
| PRT-05 | Viagem com a baleia | A viagem entre ilhas passa a sensação desejada? | Chamar baleia → escolher destino → transição → nova cena de ilha | Voo livre, combate aéreo | ⬜ |
| PRT-06 | Voo dentro da ilha | Voar dentro de uma ilha é viável e divertido? | Cena de teste, decolar/voar/pousar | Integração com ilha real | ⬜ |
| PRT-07 | Salvamento | O estado do jogo sobrevive a sair e voltar? | Salvar posição, entradas do diário e ilha atual | Múltiplos slots | ⬜ |

### 30.1 Modelo de relatório de protótipo

```markdown
### PRT-00 — Nome
- Data:
- Pergunta:
- O que foi construído:
- Resultado (funcionou? foi divertido?):
- O que aprendi (técnico):
- Decisão tomada → registrar em Registro de decisões:
- Próximo passo:
```

---

## 31. Roadmap de desenvolvimento

**[SUGESTÃO]** — roadmap inicial, da pré-produção até um protótipo jogável. Não há prazos fixos: o projeto é desenvolvido por uma pessoa, em paralelo com outras atividades. Preencha as datas reais conforme avançar.

Regra principal: **não implementar todas as mecânicas ao mesmo tempo.** Cada fase termina com algo que funciona.

### Fase 0 — Fundação e organização

**Objetivo:** ambiente pronto e documentação central ativa.

- [x] Criar o documento central de desenvolvimento (este documento)
- [x] Subir documentação e estrutura de pastas para o repositório
- [ ] Configurar Git LFS para arquivos de arte
- [ ] Instalar Godot (versão .NET) e .NET SDK
- [ ] Configurar editor de código (VS Code ou Rider) com depuração C#
- [ ] Criar o projeto Godot vazio em `game/` e fazer o primeiro commit
- [ ] Decidir DT-04 (versão da Godot)

**Pronto quando:** um projeto Godot C# vazio roda e está versionado.

### Fase 1 — Aprendizado guiado na Godot

**Objetivo:** entender nós, cenas, sinais, física e input antes de construir o BlueBell.

- [ ] Fazer o tutorial oficial “Your first 2D game” e/ou “Your first 3D game” em C#
- [ ] Anotar aprendizados neste documento (seção de bugs/soluções e testes)
- [x] Decidir DT-05 (linguagens) — ver DEC-008
- [ ] Decidir DT-15 (assets de terceiros em protótipos)

**Pronto quando:** você consegue criar uma cena com personagem que anda, colide e reage a um sinal sem seguir tutorial.

### Fase 2 — Protótipo de câmera e movimento (PRT-01)

**Objetivo:** responder à pergunta da perspectiva.

- [ ] Testar 2–3 ângulos/projeções de câmera em greybox
- [ ] Movimento WASD relativo à câmera
- [ ] Decidir DT-01, DT-02, DT-03

**Pronto quando:** a perspectiva está decidida e registrada.

### Fase 3 — Protótipo de mira e combate básico (PRT-02)

- [ ] Modo de mira com botão direito e retícula circular
- [ ] Projétil simples e alvo
- [ ] Um inimigo simples que se aproxima
- [ ] Avaliar a sensação; registrar decisões

**Pronto quando:** mover e mirar ao mesmo tempo foi testado e há uma conclusão registrada.

### Fase 4 — Interação, criaturas e diário mínimo (PRT-03, PRT-04)

- [ ] Sistema de interação (aproximar + tecla)
- [ ] 2–3 criaturas com comportamento simples
- [ ] Diário mínimo baseado em dados
- [ ] Decidir DT-07 (formato dos dados)

**Pronto quando:** é possível encontrar uma criatura, registrá-la e lê-la no diário.

### Fase 5 — Baleia e viagem (PRT-05)

- [ ] Chamar/embarcar na baleia
- [ ] Viagem entre duas cenas de ilha (por mapa/transição)
- [ ] Decidir DT-06 (como as ilhas são carregadas)

**Pronto quando:** dá para ir da ilha A para a ilha B com a baleia.

### Fase 6 — Salvamento (PRT-07)

- [ ] Salvar e carregar posição, ilha atual e diário
- [ ] Decidir DT-08

### Fase 7 — Protótipo jogável (fatia vertical)

**Objetivo:** uma pequena experiência completa que represente o jogo.

- [ ] 1 ilha pequena com 1 área natural (e, opcionalmente, um pequeno povoado)
- [ ] 3–5 criaturas registráveis
- [ ] 1–2 NPCs com diálogo
- [ ] 1 missão curta ligada ao diário
- [ ] Combate básico
- [ ] Viagem com a baleia para uma segunda ilha (mesmo que pequena)
- [ ] Primeiros assets próprios substituindo o greybox
- [ ] Teste com outras pessoas e registro dos resultados

**Pronto quando:** alguém de fora consegue jogar 10–20 minutos sem ajuda e entende o que é o BlueBell.

### Depois do protótipo jogável

- Revisar escopo com base nos testes ([Alterações de escopo](#36-ideias-futuras-e-alterações-de-escopo)).
- Decidir o que entra na primeira versão completa.
- Só então: mais ilhas, voo dentro da ilha (PRT-06), segundo mundo, sistemas avançados.

### 31.1 Cronograma real

| Fase | Início | Fim | Observações |
|---|---|---|---|
| Fase 0 | 2026-11-28 | | Documentação criada |
| Fase 1 | | | |
| Fase 2 | | | |
| Fase 3 | | | |
| Fase 4 | | | |
| Fase 5 | | | |
| Fase 6 | | | |
| Fase 7 | | | |

---

## 32. Registro de decisões

Toda decisão relevante é registrada aqui, com data e motivo. Decisões não são apagadas: se mudarem, uma nova linha substitui a anterior (marque a antiga como “Substituída por DEC-xxx”).

| ID | Data | Decisão | Motivo | Alternativas consideradas | Status |
|---|---|---|---|---|---|
| DEC-001 | 2026-11-28 | Jogo baseado no universo *BlueBell*, com história própria, sem adaptar o quadrinho | Definição do autor | — | Ativa |
| DEC-002 | 2026-11-28 | Engine: Godot; linguagem principal pretendida: C# | Definição do autor | — | Ativa |
| DEC-003 | 2026-11-28 | Câmera isométrica, com *A Link to the Past* como referência de perspectiva e exploração | Definição do autor | — | Ativa (detalhes em DT-02) |
| DEC-004 | 2026-11-28 | Protagonista: Joshua (mago, biólogo, explorador) com sua baleia | Definição do autor | — | Ativa |
| DEC-005 | 2026-11-28 | Diário como sistema central, com papel na progressão | Definição do autor | — | Ativa |
| DEC-006 | 2026-11-28 | Repositório do jogo mantido privado | Definição do autor | — | Substituída por DEC-009 |
| DEC-007 | 2026-11-28 | Ferramentas de arte: Blender, Photoshop, Krita; priorizar ferramentas gratuitas | Definição do autor | — | Ativa |
| DEC-008 | 2026-11-28 | Linguagens: C# (lógica do jogo), Godot Shading Language (visual), Python (automação do Blender), GDScript (complementar: ferramentas, plugins, protótipos); C++ via GDExtension só em caso de gargalo comprovado | Cada parte do desenvolvimento usa a linguagem nativa da sua ferramenta; C# segue como base | C# puro; C# + GDScript em sistemas misturados | Ativa |
| DEC-009 | 2026-11-28 | Repositório público durante a pré-produção | O desenvolvimento ainda não começou; a visibilidade pode ser revista depois | Manter privado desde já | Ativa |
| DEC-010 | | | | | |

---

## 33. Registro de bugs e problemas técnicos

| ID | Data | Descrição | Como reproduzir | Gravidade (baixa/média/alta) | Status (aberto/em análise/resolvido) | Solução | Commit |
|---|---|---|---|---|---|---|---|
| BUG-001 | | | | | | | |

### 33.1 Problemas técnicos e soluções (base de conhecimento)

Para problemas que não são bugs do jogo — configuração, ferramenta, aprendizado — e que podem voltar a acontecer.

| ID | Data | Problema | Solução encontrada | Fonte/link |
|---|---|---|---|---|
| SOL-001 | | | | |

> Quando o volume crescer, considere migrar bugs para **GitHub Issues** (gratuito, já integrado ao repositório).

---

## 34. Registro de testes

| ID | Data | Versão/commit | O que foi testado | Quem testou | Resultado | Problemas encontrados | Ações |
|---|---|---|---|---|---|---|---|
| TST-001 | | | | | | | |

---

## 35. Lista de tarefas

### 35.1 Agora (próximas tarefas)

- [ ] Revisar este documento e corrigir/ajustar o que não estiver fiel à sua visão
- [ ] Instalar Godot .NET + .NET SDK + editor de código
- [ ] Escrever o pitch curto (seção 1.1)

### 35.2 Em seguida

- [ ] Concluir um tutorial oficial da Godot em C#
- [ ] Iniciar PRT-01 (câmera e movimento)
- [ ] Primeiros estudos de arte do Joshua e da baleia para o jogo

### 35.3 Backlog

- [ ] Definir os “dois mundos” (seção 9)
- [ ] Definir a primeira ilha (seção 10)
- [ ] Definir a forma de registro do diário (seção 19)
- [ ] Definir o papel do combate no jogo (seção 17)

### 35.4 Concluídas

- [x] Estruturar o documento central de desenvolvimento (2026-11-28)
- [x] Subir a documentação e a estrutura de pastas para o repositório (2026-11-28)
- [x] Adicionar o BlueBell ao README do perfil do GitHub (2026-11-28)
- [x] Definir as linguagens do projeto — DEC-008 (2026-11-28)

---

## 36. Ideias futuras e alterações de escopo

### 36.1 Ideias futuras (do autor)

| Data | Ideia | Seção relacionada | Status |
|---|---|---|---|
| 2026-11-28 | Viagem para outro planeta ao longo da história | 14 | [PROPOSTA] |
| | | | |

### 36.2 Sugestões, ainda não aprovadas

Ideias de terceiros/IA que não se encaixam em uma seção específica:

- **Modo foto/caderno de esboços** ligado ao diário, aproveitando sua experiência como ilustrador.
- **Música diegética:** na capa do quadrinho Joshua toca um instrumento de cordas; isso poderia virar uma interação (acalmar criaturas, chamar a baleia). Apenas ideia — o instrumento não foi mencionado na proposta do jogo.
- **Devlog público** (sem expor o repositório): publicar progresso em redes ou itch.io para criar público e manter motivação.

### 36.3 Alterações de escopo

Registre aqui tudo que for **cortado, adiado ou ampliado**, com o motivo.

| Data | Alteração | Tipo (corte/adiamento/ampliação) | Motivo | Impacto |
|---|---|---|---|---|
| | | | | |

---

## 37. Riscos e limitações

| ID | Risco | Probabilidade | Impacto | Mitigação sugerida |
|---|---|---|---|---|
| RSK-01 | **Escopo de mundo aberto grande demais** para uma pessoa | Alta | Alto | Começar com uma ilha; fatia vertical antes de expandir; registrar cortes de escopo |
| RSK-02 | Curva de aprendizado da Godot + game dev | Alta | Médio | Fase 1 dedicada a aprendizado; protótipos pequenos |
| RSK-03 | Menos material de estudo em C# do que em GDScript | Média | Baixo–médio | Traduzir exemplos com ajuda de IA; GDScript como linguagem complementar de leitura (DEC-008) |
| RSK-04 | Produção de arte 3D (modelagem, rig, animação) consome muito tempo | Alta | Alto | Definir estilo visual econômico (DT-11); greybox até a fatia vertical |
| RSK-05 | Sistema de voo complexo (câmera, física, carregamento) | Média | Alto | Viagem por mapa primeiro; voo livre só depois de validado |
| RSK-06 | Dependência de IA gerar código que você não entende | Média | Médio | Pedir explicações; revisar todo código antes de commitar; anotar aprendizados |
| RSK-07 | Perda de motivação em projeto longo | Média | Alto | Marcos curtos e visíveis; devlog; comemorar cada protótipo |
| RSK-08 | Arquivos de arte grandes no Git | Alta | Médio | Git LFS desde o início (`.gitattributes` incluído) |
| RSK-09 | Limitações de exportação com C# (ex.: Web) | Média | Médio | Verificar antes de prometer demos no navegador (DT-09) |
| RSK-10 | Indefinição prolongada da história bloquear o design | Média | Médio | Prototipar sistemas independentes da história (movimento, diário, voo) enquanto a narrativa amadurece |

---

## 38. Referências

### 38.1 Projeto

- Quadrinho *BlueBell* — GlobalComix: <https://globalcomix.com/read/56591e86-8f1a-4d8d-b304-b836187b0e36/28>
- GitHub do autor: <https://github.com/xandoqa>
- Repositório do projeto: <https://github.com/xandoqa/BlueBell_Between-the-worlds>

### 38.2 Documentação técnica

- Godot Engine: <https://godotengine.org>
- Documentação oficial da Godot: <https://docs.godotengine.org>
- C# na Godot (seção “Scripting → C#/.NET” da documentação oficial)
- Shaders na Godot (seção “Shaders” da documentação oficial)
- API Python do Blender: <https://docs.blender.org/api/current/>
- Blender: <https://www.blender.org>
- Krita: <https://krita.org>
- Git LFS: <https://git-lfs.com>

### 38.3 Jogos de referência

| Jogo | Aspecto de referência |
|---|---|
| *The Legend of Zelda: A Link to the Past* | Perspectiva, exploração, leitura do cenário |
| _A definir_ | |

### 38.4 Outras referências

> _[EM ABERTO] Livros, artigos, vídeos, GDC talks, artistas._

---

## 39. Histórico de atualizações

| Versão | Data | Autor | Alterações |
|---|---|---|---|
| 0.2.0 | 2026-11-28 | Alexandre Rodrigues Costa (com apoio de IA) | Definição das linguagens do projeto (DEC-008, encerra DT-05): seções 25.1 e 25.2, pasta `tools/blender/`, pipeline de assets, riscos e referências; repositório público durante a pré-produção (DEC-009) |
| 0.1.0 | 2026-11-28 | Alexandre Rodrigues Costa (com apoio de IA) | Criação do documento central: organização das definições iniciais, estrutura de GDD, decisões técnicas pendentes, plano de protótipos, roadmap até protótipo jogável, registros e modelos |
| | | | |
