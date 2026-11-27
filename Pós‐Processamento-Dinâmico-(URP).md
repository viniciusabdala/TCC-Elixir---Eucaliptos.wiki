# Pós-Processamento Dinâmico (URP)

## `Saturacao.cs`
Integra o sistema de progressão narrativa diretamente ao pipeline gráfico da Unity (*Universal Render Pipeline*), alterando a colorimetria da cena conforme o passar dos dias no jogo.

### Funcionamento Técnico
* **Inicialização (`OnEnable()`)**: Obtém a referência do override `ColorAdjustments` dentro do perfil do componente `Volume` (`volume.profile.TryGet(out ajuste)`). Caso o `Volume` ou o override não esteja configurado, emite um aviso e desativa o script (`enabled = false`).
* **Habilitação de Override**: Ativa programaticamente `ajuste.saturation.overrideState = true`.
* **Mapeamento por Dia (`Aplicar(int valor)`)**:
  * Calcula o dia atual pela divisão inteira `valor / 10`.
  * Limita o índice ao tamanho do array `saturacaoPorDia` utilizando `Mathf.Clamp(valor / 10, 0, saturacaoPorDia.Length - 1)`.
  * Aplica o valor correspondente a `ajuste.saturation.value`.

### Curva Padrão Configurada
No array `saturacaoPorDia = { -10f, -5f, 0f, 5f, 10f }`:
* **Dia 0 (`valor` 0 a 9):** Saturação em `-10f` (tons levemente dessaturados).
* **Dia 1 (`valor` 10 a 19):** Saturação em `-5f`.
* **Dia 2 (`valor` 20 a 29):** Saturação neutra em `0f`.
* **Dia 3 (`valor` 30 a 39):** Saturação em `+5f`.
* **Dia 4 em diante (`valor` >= 40):** Saturação em `+10f` (cores mais intensas).