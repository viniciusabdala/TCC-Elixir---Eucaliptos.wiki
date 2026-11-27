# HUD, Prompts e Rastreador de Objetivos

A camada de interface de jogabilidade (*Heads-Up Display* — HUD) é estruturada de forma reativa, atualizando seus elementos visuais exclusivamente por meio de eventos emitidos pelos controladores do jogador e pelo gerenciador de progresso.

## `UIController.cs`
Gerencia os indicadores contínuos da tela durante a exploração em terceira pessoa: a barra de estamina e o indicador contextual de interação (`promptE`).

### Dependências e Inicialização (`Awake()`)
* Obtém a referência da câmera ativa da cena através de `Camera.main` (`cameraPrincipal`).
* Garante que o ícone de interação inicie oculto (`promptE.gameObject.SetActive(false)`).
* Requer referências serializadas no *Inspector* para `PlayerController` (`player`), `PlayerInteractor` (`playerInteractor`), `Image` (`staminaBarFill`) e `RectTransform` (`promptE`).

### Sincronização de Eventos (`OnEnable()` e `OnDisable()`)
* Assina `player.OnStaminaChanged += AtualizarStamina` para receber valores atualizados de estamina.
* Assina `playerInteractor.OnAlvoMudou += AtualizarAlvo` para detectar quando um objeto interagível entra ou sai do foco do jogador.
* Remove ambas as assinaturas no `OnDisable()` para prevenir referências pendentes ao desativar o objeto.

### Atualização da Barra de Estamina (`AtualizarStamina()`)
* Recebe os parâmetros `float atual` e `float maxima` disparados a cada quadro pelo `PlayerController`.
* Calcula a proporção normalizada (`atual / maxima`) e a aplica diretamente à propriedade `staminaBarFill.fillAmount`.

### Projeção Espacial do Prompt de Interação (`LateUpdate()`)
* Executa no ciclo `LateUpdate()` para assegurar que tanto o movimento do jogador quanto o posicionamento da câmera já tenham sido processados no quadro atual.
* Quando `alvoAtual != null`:
  * Converte a coordenada tridimensional `alvoAtual.PosicaoDoPrompt` para coordenadas de tela bidimensionais via `cameraPrincipal.WorldToScreenPoint`.
  * Avalia a profundidade (`bool visivel = posicaoNaTela.z > 0f`), desativando `promptE` caso o ponto esteja atrás do plano da câmera.
  * Quando visível, posiciona o elemento de interface exatamente sobre o ponto projetado (`promptE.position = posicaoNaTela`).

---

## `ObjetivoUI.cs`
Controla o painel de instrução narrativa que orienta o jogador quanto à tarefa vigente em cada etapa da história.

### Estrutura `ObjetivoEntrada`
Classe serializável (`[Serializable]`) configurada na lista `objetivos` do componente:
* `valor` (`int`): Marco numérico de progresso a partir do qual o objetivo torna-se válido.
* `texto` (`string`, com atributo `[TextArea(1, 3)]`): Descrição textual da tarefa exibida ao jogador.

### Ciclo de Vida e Escuta de Progresso (`OnEnable()` e `OnDisable()`)
* Verifica a existência de `ProgressoManager.Instance`. Caso não haja instância na cena, emite `Debug.LogWarning`, oculta `painel` (`painel.SetActive(false)`) e encerra a inicialização.
* Caso o gerenciador esteja presente, assina `manager.OnProgressoMudou += Atualizar` e executa imediatamente `Atualizar(manager.Valor)` para sincronizar a UI com o estado inicial da cena.

### Algoritmo de Seleção de Marco (`Atualizar(int valorAtual)`)
1. Inicializa a variável local `ObjetivoEntrada escolhido = null`.
2. Percorre todos os itens da lista `objetivos` buscando a entrada que satisfaça simultaneamente `entrada.valor <= valorAtual` e `entrada.valor >= escolhido.valor`, garantindo que o objetivo exibido corresponda sempre ao marco mais recente já alcançado ou ultrapassado pelo jogador.
3. Valida se `escolhido != null` e se o texto não é nulo ou composto apenas por espaços em branco (`!string.IsNullOrWhiteSpace(escolhido.texto)`).
4. Atualiza a visibilidade do painel (`painel.SetActive(temTexto)`) e, quando ativo, concatena o campo `prefixo` (padrão `"Objetivo atual: "`) com `escolhido.texto` no componente `TMP_Text textoObjetivo`.
<img width="724" height="90" alt="Screenshot 2026-11-27 200901" src="https://github.com/user-attachments/assets/a54114e6-c03a-419a-9d92-e8dc4b7f9b3b" />

Figura 1 — Rastreador de objetivos (ObjetivoUI) exibindo "Objetivo atual: Fale com os locais" no canto inferior direito e barra de estamina (UIController) na base da tela.
