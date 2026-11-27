# TCC Elixir — Eucaliptos

Documentação técnica oficial do código-fonte e dos ambientes do projeto **Eucaliptos**, desenvolvido pela equipe **Elixir** (*"Tecnologia que engaja, sistemas que transformam"*).

## Visão Geral do Software
**Eucaliptos** é um jogo narrativo em 3D desenvolvido na **Unity** (C#) utilizando o **Universal Render Pipeline (URP)** e o **Unity Input System**. A aplicação acompanha o protagonista **Carlos Dias** ao longo de dias e momentos de progressão narrativa, integrando exploração em terceira pessoa, múltiplos modos de locomoção com adaptação física ao terreno, interações contextuais por proximidade, diálogos ramificados em JSON e alterações visuais dinâmicas na cena.

![Visão geral da área urbana e praça central de Eucaliptos](https://raw.githubusercontent.com/viniciusabdala/TCC-Elixir---Eucaliptos/main/docs/imagens/praca-central.jpg)
*Figura 1 — Vista geral da praça central e do entorno urbano no editor da Unity.*

## Índice da Documentação

### Arquitetura e Núcleo
1. **[Arquitetura e Padrões de Projeto](Arquitetura-e-Padroes-de-Projeto)** — Visão geral da arquitetura orientada a eventos, padrões implementados e mapeamento completo dos 21 scripts.
2. **[Sistema de Progresso e Estado](Sistema-de-Progresso-e-Estado)** — Funcionamento do `ProgressoManager`, estrutura `Dia` e `Momento`, avanços condicionais (`AvancoProgresso`) e ativação dinâmica de objetos (`AtivacaoProgresso`).

### Jogabilidade e Física
3. **[Movimentação, Estamina e Modos de Locomoção](Movimentacao-Estamina-e-Modos-de-Locomocao)** — Detalhamento técnico do `PlayerController`, gravidade, pulo, consumo/regeneração de estamina e troca de velocidade.
4. **[Adaptação Visual e Física de Inclinação](Adaptacao-Visual-e-Fisica-de-Inclinacao)** — Funcionamento do `VisualPlayer`, alternância de malhas 3D e cálculo de inclinação por Raycast duplo.
5. **[Sistema de Interação](Sistema-de-Interacao)** — Arquitetura base de `Interactable`, seleção por distância no `PlayerInteractor` e implementações (`DialogoInteractable`, `TeleporteInteractable` e `ExemploInteractable`).

### Narrativa e Dados
6. **[Sistema de Diálogos e Estrutura JSON](Sistema-de-Dialogos-e-Estrutura-JSON)** — Fluxo de execução do `DialogueManager`, esquema de dados em `DialogoData`, validação em tempo de execução e exibição no `DialogoUI`.

### Interface, Atmosfera e Fluxo
7. **[HUD, Prompts e Rastreador de Objetivos](HUD-Prompts-e-Rastreador-de-Objetivos)** — Atualização da barra de estamina, projeção 3D-para-2D de prompts no `UIController` e filtragem de marcos no `ObjetivoUI`.
8. **[Sistema de Fotografias e Transições](Sistema-de-Fotografias-e-Transicoes)** — Exibição de memórias/fotos com efeito de flash (`FotoUI`) e transições de tela por corrotina (`FadePreto`).
9. **[Pós-Processamento Dinâmico (URP)](Pos-Processamento-Dinamico-URP)** — Controle automatizado de saturação de cor por dia através do `Saturacao`.
10. **[Gerenciamento de Cenas, Cutscenes e Pausa](Gerenciamento-de-Cenas-Cutscenes-e-Pausa)** — Navegação entre telas (`MenuManager`), reprodução de vídeos (`CenaQuadrinho`) e congelamento de execução (`MenuPausa`).