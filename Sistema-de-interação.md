# Sistema de Interação

O sistema de interação permite que o jogador interaja com NPCs, objetos e pontos de passagem de forma contextual, respeitando tanto a proximidade física quanto o estado da narrativa.

## `Interactable.cs` (Classe Base Abstrata)
Exige a presença de um `Collider` (`[RequireComponent(typeof(Collider))]`), configurando-o automaticamente como `isTrigger = true` no método `Reset()`.

### Propriedades e Critérios de Disponibilidade
* **`PosicaoDoPrompt`**: Retorna `pontoDoPrompt.position` se um `Transform` específico for atribuído no *Inspector*, ou `transform.position` como padrão.
* **`Disponivel`**: Verifica se `ProgressoManager.Instance` está dentro da faixa `[progressoMinimo, progressoMaximo]`.
* **Reatividade ao Progresso**: Assina `ProgressoManager.OnProgressoMudou` no `OnEnable()`. Caso o jogador já esteja dentro do colisor quando o progresso mudar, `AtualizarRegistro()` adiciona ou remove o objeto da lista do `PlayerInteractor` em tempo real.

---

## `PlayerInteractor.cs`
Componente anexado ao jogador responsável por gerenciar os alvos ao alcance e processar o comando de interação.

### Seleção de Alvo (`AtualizarAlvo()`)
* Mantém uma lista `interagiveisAoAlcance` alimentada pelos eventos `OnTriggerEnter` e `OnTriggerExit` dos objetos com tag `"Player"`.
* Quando `Ocupado == false`, percorre a lista e seleciona o `Interactable` com a menor distância ao quadrado (`(item.transform.position - transform.position).sqrMagnitude`), evitando o custo computacional de raiz quadrada.
* Sempre que o alvo mais próximo muda, atualiza `AlvoAtual` e invoca o evento `OnAlvoMudou`.
* No `Update()`, se `AlvoAtual != null` e `interactAction.WasPressedThisFrame()` (ação `"Interact"`) for acionada, chama `AlvoAtual.Interagir()`.

### Bloqueio de Estado (`Ocupado`)
O método `DefinirOcupado(bool valor)` permite que sistemas externos (`DialogueManager`, `FadePreto`, `FotoUI`, `MenuPausa`) suspendam temporariamente a seleção e execução de interações enquanto uma ação modal está em andamento.

---

## Implementações Concretas

### `DialogoInteractable.cs`
Gerencia pontos de conversa que podem mudar de conteúdo ao longo da história:
* Possui uma lista de `VariacaoDialogo`, onde cada entrada define `progressoMinimo`, `progressoMaximo`, um `TextAsset arquivo` e um `AvancoProgresso avancoAoTerminar`.
* Ao interagir, percorre as variações e seleciona **a primeira** cuja faixa corresponda ao progresso atual. Se nenhuma combinar, utiliza `arquivoDialogo` e `avancoAoTerminar` definidos como padrão.
* Inicia a conversa via `DialogueManager.Iniciar(arquivo, Interactor, avanco.Aplicar)`.

### `TeleporteInteractable.cs`
Transporta o jogador para um ponto específico da cena (`Transform destino`):
* Desativa temporariamente o `CharacterController` (`controller.enabled = false`) antes de chamar `jogador.SetPositionAndRotation(destino.position, Quaternion.Euler(0f, destino.eulerAngles.y, 0f))` e o reativa em seguida, evitando que a física interna do controlador impeça o reposicionamento.
* Executa `avancoAoUsar.Aplicar()` e limpa a lista de interagíveis do alcance (`Interactor.Limpar()`).

### `ExemploInteractable.cs`
Subclasse mínima utilizada para testes de prototipação, registrando `"Interagiu com: " + gameObject.name` no console da Unity.