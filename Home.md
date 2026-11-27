## Sumário — TCC Elixir: Eucaliptos

* **[Página Inicial (Home)](Home)**

### 1. Arquitetura e Núcleo
* **[Arquitetura e Padrões de Projeto](Arquitetura-e-Padroes-de-Projeto)**
  * Padrões Identificados (Singleton, Observer, Template Method, Data-Driven)
  * Inventário Completo dos 21 Scripts
* **[Sistema de Progresso e Estado](Sistema-de-Progresso-e-Estado)**
  * Máquina de Estados (`ProgressoManager`)
  * Regras de Avanço (`AvancoProgresso`)
  * Ativação Dinâmica de Objetos (`AtivacaoProgresso`)

### 2. Jogabilidade e Física
* **[Movimentação, Estamina e Modos de Locomoção](Movimentacao-Estamina-e-Modos-de-Locomocao)**
  * Controle em Terceira Pessoa (`PlayerController`)
  * Modos de Locomoção (`modoLocomocao`)
  * Sistema de Estamina e Corrida
  * Sincronização de Animações
* **[Adaptação Visual e Física de Inclinação](Adaptacao-Visual-e-Fisica-de-Inclinacao)**
  * Alternância de Modelos (`VisualPlayer`)
  * Algoritmo de Inclinação por Raycast Duplo
* **[Sistema de Interação](Sistema-de-Interacao)**
  * Classe Base Abstrata (`Interactable`)
  * Seleção por Proximidade (`PlayerInteractor`)
  * Subclasses (`DialogoInteractable`, `TeleporteInteractable`, `ExemploInteractable`)

### 3. Narrativa e Dados
* **[Sistema de Diálogos e Estrutura JSON](Sistema-de-Dialogos-e-Estrutura-JSON)**
  * Esquema e Validação de Dados (`DialogoData`)
  * Controle de Fluxo e Escolhas (`DialogueManager`)
  * Interface de Diálogo (`DialogoUI`)

### 4. Interface, Atmosfera e Fluxo
* **[HUD, Prompts e Rastreador de Objetivos](HUD-Prompts-e-Rastreador-de-Objetivos)**
  * Barra de Estamina e Prompt 3D (`UIController`)
  * Rastreador de Marcos (`ObjetivoUI`)
* **[Sistema de Fotografias e Transições](Sistema-de-Fotografias-e-Transicoes)**
  * Exibição de Fotos e Flash (`FotoUI`)
  * Transições de Tela (`FadePreto`)
* **[Pós-Processamento Dinâmico (URP)](Pos-Processamento-Dinamico-URP)**
  * Saturação por Dia (`Saturacao`)
* **[Gerenciamento de Cenas, Cutscenes e Pausa](Gerenciamento-de-Cenas-Cutscenes-e-Pausa)**
  * Navegação de Menus (`MenuManager`)
  * Cutscenes em Vídeo (`CenaQuadrinho`)
  * Sistema de Pausa (`MenuPausa`)
