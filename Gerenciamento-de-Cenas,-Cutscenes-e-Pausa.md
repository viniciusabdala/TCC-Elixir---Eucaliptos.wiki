# Gerenciamento de Cenas, Cutscenes e Pausa

## `MenuManager.cs`
Fornece métodos públicos para vinculação direta aos eventos `OnClick` dos botões de interface nos menus do jogo:
* `Jogar()`: Carrega a cena `"CenaIntro"` via `SceneManager.LoadScene`.
* `Creditos()`: Carrega a cena `"Creditos"`.
* `Menu()`: Retorna para a cena `"Menu"`.
* `Sair()`: Encerra a execução do aplicativo (`Application.Quit()`).

---

## `CenaQuadrinho.cs` (Classe `CenaQuadrinhos`)
Controla cenas de narrativa visual baseadas em reprodução de vídeo (`VideoPlayer`).
* No `Start()`, oculta o botão de avanço (`botao.SetActive(false)`), assina o evento `videoPlayer.loopPointReached += AoTerminar` e inicia a reprodução (`videoPlayer.Play()`).
* Quando o vídeo atinge o final, `AoTerminar(VideoPlayer player)` exibe o botão na tela.
* O método público `IrParaDestino()` carrega a cena configurada em `cenaDestino`.
* No `OnDestroy()`, remove a assinatura de `loopPointReached` para evitar vazamento de memória.

---

## `MenuPausa.cs`
Gerencia a interrupção temporária da partida durante a exploração.
* **Acionamento**: Monitora `Keyboard.current.escapeKey.wasPressedThisFrame` no `Update()`.
* **Condição de Segurança**: Só permite abrir o menu de pausa quando `!interactor.Ocupado`, impedindo que o jogador pause durante diálogos, transições de fade ou exibição de fotografias.
* **Estado Pausado (`Pausar()`)**:
  * Ativa `painelPausa`.
  * Bloqueia `player.podeMover = false` e define `interactor.DefinirOcupado(true)`.
  * Pausa todo o áudio global (`AudioListener.pause = true`) e congela a simulação física e de tempo (`Time.timeScale = 0f`).
* **Retomada (`Continuar()` e `IrParaMenu()`)**: Restaura `Time.timeScale = 1f` e `AudioListener.pause = false` antes de devolver o controle ao jogador ou carregar `cenaMenu` (padrão `"Menu"`), garantindo que a próxima cena não inicie congelada.