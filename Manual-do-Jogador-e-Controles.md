# Manual do Jogador e Controles

## Objetivo do Jogador
O jogador controla **Carlos Dias** durante sua semana de cobertura jornalística em **Eucaliptos**. Para progredir na história ao longo dos cinco dias (`Dia 0` a `Dia 4`), é necessário:
1. Acompanhar a instrução exibida no rastreador de objetivos no topo da tela (`ObjetivoUI`).
2. Deslocar-se pela cidade utilizando os veículos alugados na **Driver** (bicicleta e patinete elétrico) ou caminhando a pé.
3. Localizar e conversar com os personagens-chave de cada pauta para registrar fotografias (`FotoUI`) e avançar os marcos narrativos (`ProgressoManager`).

## Mapeamento de Controles

Os comandos são gerenciados pelo **Unity Input System** (`PlayerController`, `PlayerInteractor`, `DialogueManager` e `MenuPausa`):

| Comando / Tecla | Ação no Jogo | Contexto de Uso |
| :--- | :--- | :--- |
| **`W` `A` `S` `D` / Setas** (`Move`) | Movimenta o personagem na direção relativa à câmera | Exploração livre |
| **`W` / `S` (Eixo Vertical)** | Navega entre as opções de resposta | Durante escolhas de diálogo |
| **`Q`** | Alterna ciclicamente o modo de locomoção (`0`: A pé, `1`: Bicicleta, `2`: Patinete Elétrico) | Exploração livre |
| **`Left Control`** | Acelera / Corre (`sprintMultiplier = 1.8x`), consumindo estamina | Exploração livre (com estamina disponível) |
| **`Espaço`** (`Jump`) | Realiza salto (`jumpHeight = 7.0f`) | Exclusivo no modo a pé (`modoLocomocao == 0`) |
| **Tecla de Interação (`Interact`)** | Inicia conversa com NPC, ativa teleporte, avança falas ou fecha foto exibida | Próximo a um `Interactable` ou durante diálogos/fotos |
| **`ESC`** | Abre ou fecha o Menu de Pausa | Exploração livre (bloqueado durante diálogos, fades ou fotos) |

## Modos de Locomoção da Driver
A integração com o serviço da **Driver** reflete-se diretamente na mecânica de deslocamento do jogador (`PlayerController` e `VisualPlayer`):

* **Modo `0` — A pé:** Velocidade base `4.0`, curva ágil (`0.1`) e pulo habilitado. Ideal para circulação em locais fechados e aproximação precisa de NPCs.
* **Modo `1` — Bicicleta:** Velocidade base `9.0`, curva intermediária (`0.3`) e alinhamento físico automático ao relevo do terreno via Raycast duplo.
* **Modo `2` — Patinete Elétrico:** Velocidade base `12.0` e curva suavizada (`0.6`), indicado para deslocamentos rápidos entre bairros distantes.
<img width="1045" height="551" alt="Screenshot 2026-11-27 185213" src="https://github.com/user-attachments/assets/d678046d-5d32-4a41-b753-41a96514db6c" />
Figura 1 — Deslocamento de bicicleta (modoLocomocao = 1) pelas avenidas de Eucaliptos.