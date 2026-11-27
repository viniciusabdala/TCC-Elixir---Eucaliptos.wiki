# Movimentação, Estamina e Modos de Locomoção

## `PlayerController.cs`
Controla a movimentação espacial, física vertical, estamina e troca de modos de locomoção do personagem controlado pelo jogador.

### Dependências e Entradas (Input System)
* Habilita e desabilita o mapa de ações `"Player"` do `InputActionAsset` nos métodos `OnEnable()` e `OnDisable()`.
* Lê as ações `"Move"` (`Vector2`) e `"Jump"` via `InputSystem.actions.FindAction`.
* Utiliza o componente `CharacterController` (`playerCharacterController`) para aplicar deslocamento com detecção de colisão.

### Movimentação e Rotação Relativa à Câmera
No método `PlayerMoveAndRotate()`:
1. Calcula o ângulo alvo somando a direção do input (`Mathf.Atan2(x, z) * Mathf.Rad2Deg`) com a rotação horizontal da câmera (`playerCamera.eulerAngles.y`).
2. Suaviza a rotação do jogador usando `Mathf.SmoothDampAngle` com o tempo de amortecimento definido por `playerRotateDampening`.
3. Move o personagem na direção frontal resultante multiplicada por `playerWalkSpeed * sprintMultiplier * Time.deltaTime`, somada ao vetor de deslocamento vertical (`verticalMove`).
<img width="1047" height="554" alt="Screenshot 2026-11-27 185136" src="https://github.com/user-attachments/assets/fc1d3882-4a5d-4f4b-8c69-9bc1f0d4fc4f" />
Figura 1 — Câmera em terceira pessoa acompanhando o protagonista Carlos Dias no modo de locomoção a pé (modoLocomocao = 0).

### Gravidade e Pulo (`Jump()`)
* Quando `playerCharacterController.isGrounded` é verdadeiro e `podeMover` está ativo, `verticalVelocity` é mantida em `-1f` para assegurar contato constante com o solo.
* O pulo (`verticalVelocity = jumpHeight`, padrão `7.0f`) só é permitido quando `playerJumpAction.WasPressedThisFrame()` ocorre e **`modoLocomocao == 0`** (a pé).
* No ar, `verticalVelocity` sofre aceleração gravitacional constante de `-9.81f * Time.deltaTime`.

### Modos de Locomoção (`TrocarModo()`)
Pressionar a tecla **`Q`** (enquanto `podeMover == true`) incrementa `modoLocomocao` em ciclo (`0 -> 1 -> 2 -> 0`), reconfigurando dinamicamente os parâmetros de movimento:

| `modoLocomocao` | Velocidade (`playerWalkSpeed`) | Amortecimento de Curva (`playerRotateDampening`) | Pulo |
| :---: | :---: | :---: | :---: |
| `0` | `4.0f` | `0.1f` | Permitido |
| `1` | `9.0f` | `0.3f` | Bloqueado |
| `2` | `12.0f` | `0.6f` | Bloqueado |

### Sistema de Estamina e Corrida (`Stamina()`)
* **Consumo:** Enquanto a tecla **`Left Control`** estiver pressionada e `staminaAtual > 0` (com `staminaMaxima = 100f`):
  * `sprintMultiplier` passa de `1f` para `1.8f`.
  * `staminaAtual` é reduzida à taxa de `25f` unidades por segundo.
  * O timer `tempoSemSprint` é zerado e o parâmetro `"IsRunning"` é definido como `true` no `Animator`.
* **Regeneração:** Ao soltar `Left Control` ou esgotar a estamina:
  * `sprintMultiplier` retorna a `1f` e `"IsRunning"` passa para `false`.
  * Após acumular `tempoParaRegenerar` (`2f` segundos), `staminaAtual` recupera `velocidadeRegeneracao` (`15f` unidades/segundo) até atingir `staminaMaxima`.
* **Notificação:** Dispara `OnStaminaChanged?.Invoke(staminaAtual, staminaMaxima)` a cada frame.

### Sincronização de Animações
O método auxiliar `AnimadorAtual()` seleciona automaticamente `bikeAnimator` (se ativo na hierarquia) ou `playerAnimator`, atualizando os parâmetros booleanos `"IsWalking"` (quando `playerMoveAmount.magnitude > 0.1f && podeMover`) e `"IsRunning"`.