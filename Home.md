# TCC Elixir — Eucaliptos

Documentação oficial de **Game Design**, **Narrativa** e **Engenharia de Software** do projeto **Eucaliptos**, desenvolvido pela equipe **Elixir** (*"Tecnologia que engaja, sistemas que transformam"*).

## Visão Geral do Projeto
**Eucaliptos** é um jogo digital narrativo em 3D desenvolvido na **Unity** (C#) utilizando o **Universal Render Pipeline (URP)** e o **Unity Input System**. O projeto aplica a gamificação vinculada à proposta da **Driver**, uma locadora de bicicletas e patinetes elétricos. Na história, o jogador acompanha **Carlos Dias**, um funcionário de jornal enviado à cidade fictícia de Eucaliptos durante uma semana para realizar a cobertura fotográfica de diferentes pautas culturais e urbanas, utilizando os veículos da locadora para explorar a cidade.
<img width="948" height="519" alt="Screenshot 2026-11-27 185533" src="https://github.com/user-attachments/assets/71a53556-7828-45cb-b697-db8bd48aa1df" />
Figura 1 — Vista geral da praça central e do entorno urbano da cidade fictícia de Eucaliptos.

## Índice da Documentação

### Parte I — O Jogo (Game Design e Narrativa)
1. **[Sobre o Jogo e Narrativa](Sobre-o-Jogo-e-Narrativa)** — Proposta de gamificação com a Driver, sinopse e estrutura completa em 3 Atos (Dias 0 a 4).
2. **[Personagens e Cenários](Personagens-e-Cenarios)** — Elenco completo do protagonista, redação e moradores de Eucaliptos, além dos ambientes modelados.
3. **[Manual do Jogador e Controles](Manual-do-Jogador-e-Controles)** — Objetivo do jogador, mapeamento de teclas no Input System e funcionamento dos modos de locomoção da Driver.

### Parte II — Engenharia de Software e Arquitetura
4. **[Arquitetura e Padrões de Projeto](Arquitetura-e-Padroes-de-Projeto)** — Visão geral da arquitetura orientada a eventos, padrões implementados e inventário completo dos 21 scripts.
5. **[Sistema de Progresso e Estado](Sistema-de-Progresso-e-Estado)** — Funcionamento do `ProgressoManager`, estrutura `Dia` e `Momento`, avanços condicionais (`AvancoProgresso`) e ativação dinâmica de objetos (`AtivacaoProgresso`).

### Parte III — Jogabilidade e Física
6. **[Movimentação, Estamina e Modos de Locomoção](Movimentacao-Estamina-e-Modos-de-Locomocao)** — Detalhamento técnico do `PlayerController`, gravidade, pulo, consumo/regeneração de estamina e troca de velocidade.
7. **[Adaptação Visual e Física de Inclinação](Adaptacao-Visual-e-Fisica-de-Inclinacao)** — Funcionamento do `VisualPlayer`, alternância de malhas 3D e cálculo de inclinação por Raycast duplo.
8. **[Sistema de Interação](Sistema-de-Interacao)** — Arquitetura base de `Interactable`, seleção por distância no `PlayerInteractor` e implementações (`DialogoInteractable`, `TeleporteInteractable` e `ExemploInteractable`).

### Parte IV — Narrativa e Dados
9. **[Sistema de Diálogos e Estrutura JSON](Sistema-de-Dialogos-e-Estrutura-JSON)** — Fluxo de execução do `DialogueManager`, esquema de dados em `DialogoData`, validação em tempo de execução e exibição no `DialogoUI`.

### Parte V — Interface, Atmosfera e Fluxo
10. **[HUD, Prompts e Rastreador de Objetivos](HUD-Prompts-e-Rastreador-de-Objetivos)** — Atualização da barra de estamina, projeção 3D-para-2D de prompts no `UIController` e filtragem de marcos no `ObjetivoUI`.
11. **[Sistema de Fotografias e Transições](Sistema-de-Fotografias-e-Transicoes)** — Exibição de memórias/fotos com efeito de flash (`FotoUI`) e transições de tela por corrotina (`FadePreto`).
12. **[Pós-Processamento Dinâmico (URP)](Pos-Processamento-Dinamico-URP)** — Controle automatizado de saturação de cor por dia através do `Saturacao`.
13. **[Gerenciamento de Cenas, Cutscenes e Pausa](Gerenciamento-de-Cenas-Cutscenes-e-Pausa)** — Navegação entre telas (`MenuManager`), reprodução de vídeos (`CenaQuadrinho`) e congelamento de execução (`MenuPausa`).
14. **[História e Narrativa](https://github.com/viniciusabdala/TCC-Elixir---Eucaliptos/wiki/Historia) — Mostra toda a história de Eucaliptos.
15. **[Direção Visual e Estética](https://github.com/viniciusabdala/TCC-Elixir---Eucaliptos/wiki/Direcao-Visual) — Detalha a estética de Eucaliptos.
16. **[Personagens](https://github.com/viniciusabdala/TCC-Elixir---Eucaliptos/wiki/Personagens) — Detalha os personagens da trama de Eucaliptos.
## Índice da Documentação — Jogo Eucaliptos