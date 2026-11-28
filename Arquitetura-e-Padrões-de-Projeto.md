# Arquitetura e Padrões de Projeto

A base de código localizada em `Assets/Scripts` é composta por **21 arquivos C#** organizados em torno de desacoplamento entre lógica de estado, entrada do usuário, mundo 3D e interface gráfica.

## Padrões de Projeto Identificados

### 1. Singleton
Utilizado para garantir instância única e acesso global controlado aos gerenciadores centrais da cena:
* **`ProgressoManager.Instance`**: Possui `[DefaultExecutionOrder(-100)]` para inicializar antes dos demais scripts da cena. Caso uma duplicata seja detectada no `Awake()`, o componente excedente é destruído (`Destroy(this)`).
* **`FadePreto.Instance`**: Centraliza o controle de transições de escurecimento de tela, evitando múltiplas corrotinas simultâneas através da trava booleana `ocupado`.

### 2. Observer (Eventos C#)
Os sistemas comunicam alterações de estado por meio de `event Action`, eliminando a necessidade de verificação contínua (`polling`) na interface:
* `ProgressoManager.OnProgressoMudou` (`Action<int>`): Assinado por `AtivacaoProgresso`, `ObjetivoUI`, `FotoUI`, `Saturacao` e `Interactable`.
* `PlayerController.OnStaminaChanged` (`Action<float, float>`): Assinado por `UIController` para atualizar o preenchimento da barra de estamina.
* `PlayerInteractor.OnAlvoMudou` (`Action<Interactable>`): Assinado por `UIController` para exibir ou ocultar o prompt de interação na tela.

### 3. Template Method / Polimorfismo
* **`Interactable`**: Classe base abstrata que exige um `Collider` (`[RequireComponent(typeof(Collider))]`), configura-o automaticamente como *trigger* no `Reset()`, gerencia o registro/remoção no `PlayerInteractor` e define o contrato abstrato `public abstract void Interagir()`.
* **Especializações**: `DialogoInteractable`, `TeleporteInteractable` e `ExemploInteractable` sobrescrevem `Interagir()` com comportamentos específicos.

### 4. Data-Driven Design (Orientação a Dados)
* **`DialogoData`**: Toda a estrutura de falas, personagens, retratos (`Talksprites`) e árvores de escolhas é externalizada em arquivos `.json` (`TextAsset`), desserializados via `JsonUtility.FromJson<DialogoData>`.

## Inventário Completo de Scripts

| Arquivo | Classe(s) / Estrutura(s) | Responsabilidade Principal |
| :--- | :--- | :--- |
| `ProgressoManager.cs` | `ProgressoManager` | Armazena e notifica o estado numérico da narrativa (`Dia` e `Momento`). |
| `AvancoProgresso.cs` | `AvancoProgresso` | Encapsula regras de transição de progresso, fade e troca de cena. |
| `AtivacaoProgresso.cs` | `AtivacaoProgresso`, `RegraDeAtivacao` | Ativa ou desativa `GameObjects` conforme faixas de progresso. |
| `PlayerController.cs` | `PlayerController` | Movimentação 3D, gravidade, pulo, estamina, corrida e modos de locomoção. |
| `VisualPlayer.cs` | `VisualPlayer`, `ModeloDeLocomocao` | Troca de modelos 3D e cálculo de inclinação do veículo/personagem no solo. |
| `PlayerInteractor.cs` | `PlayerInteractor` | Rastreia interagíveis no alcance, seleciona o mais próximo e dispara interação. |
| `Interactable.cs` | `Interactable` | Classe abstrata base para objetos interagíveis com filtro de progresso. |
| `DialogoInteractable.cs` | `DialogoInteractable`, `VariacaoDialogo` | Inicia diálogos contextuais baseados no progresso atual. |
| `TeleporteInteractable.cs` | `TeleporteInteractable` | Reposiciona o jogador para um `Transform` de destino e avança progresso. |
| `ExemploInteractable.cs` | `ExemploInteractable` | Implementação de teste que registra a interação no console (`Debug.Log`). |
| `DialogueManager.cs` | `DialogueManager` | Controla o fluxo de leitura, navegação de escolhas e encerramento de diálogos. |
| `DialogoData.cs` | `DialogoData`, `FalaData`, `EscolhaData` | Desserialização, indexação em dicionário e validação de integridade do JSON. |
| `DialogoUI.cs` | `DialogoUI` | Controla painéis, textos (`TMP_Text`), retratos laterais e destaque de escolhas. |
| `UIController.cs` | `UIController` | Atualiza barra de estamina e posiciona o prompt de interação na tela. |
| `ObjetivoUI.cs` | `ObjetivoUI`, `ObjetivoEntrada` | Exibe o texto do objetivo atual correspondente ao progresso atingido. |
| `FotoUI.cs` | `FotoUI`, `FotoEntrada` | Exibe imagens/fotos em tela cheia com efeito de flash em marcos específicos. |
| `FadePreto.cs` | `FadePreto` | Executa transições suaves de opacidade (`alpha`) com execução de callback. |
| `Saturacao.cs` | `Saturacao` | Ajusta a saturação do `Volume` URP conforme o dia atual do progresso. |
| `MenuManager.cs` | `MenuManager` | Carrega as cenas `CenaIntro`, `Creditos`, `Menu` e encerra a aplicação. |
| `MenuPausa.cs` | `MenuPausa` | Pausa o jogo via tecla `ESC`, congelando `Time.timeScale` e áudio. |
| `CenaQuadrinho.cs` | `CenaQuadrinhos` | Reproduz vídeo introdutório/cutscene e libera o botão de avanço ao final. |