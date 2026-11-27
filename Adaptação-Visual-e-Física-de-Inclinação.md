# Adaptação Visual e Física de Inclinação

## `VisualPlayer.cs`
Gerencia a representação visual do jogador conforme o modo de locomoção ativo e calcula a inclinação longitudinal em terrenos inclinados sem depender de simulação de corpo rígido (`Rigidbody`).
<img width="1045" height="551" alt="Screenshot 2026-11-27 185213" src="https://github.com/user-attachments/assets/72a9e532-b250-486e-8b41-5977e39e0ace" />
Figura 1 — Modelo visual alternado para bicicleta, equipado com pontos de referência na roda dianteira e traseira para cálculo de inclinação.

---
<img width="939" height="517" alt="Screenshot 2026-11-27 200622" src="https://github.com/user-attachments/assets/8e392470-877a-4f87-9a91-24c2eb3b0e8f" />
Figura 2 — Ambiente natural com desníveis e trilha onde o ajuste angular por Raycast mantém o alinhamento do modelo ao terreno.


### Estrutura `ModeloDeLocomocao`
Configurada em um array (`modelos`) onde cada índice corresponde ao `modoLocomocao` do `PlayerController`:
* `nome` (`string`): Identificação do modelo.
* `modelo` (`GameObject`): Objeto visual ativado exclusivamente quando o índice correspondente está selecionado.
* `inclinaNoTerreno` (`bool`): Habilita ou desabilita o alinhamento ao relevo para este modelo.
* `rodaDianteira` e `rodaTraseira` (`Transform`): Pontos de referência utilizados para medir a diferença de altura do solo.

### Pré-cálculo de Coordenadas Locais (`Start()`)
Na inicialização, o script armazena `posicaoLocalBase = transform.localPosition` e converte as posições mundiais de `rodaDianteira` e `rodaTraseira` para o espaço local (`transform.InverseTransformPoint`), garantindo que o cálculo permaneça preciso independentemente da posição inicial do jogador no mundo.

### Algoritmo de Inclinação por Raycast Duplo (`Inclinar()`)
Executado no `LateUpdate()` para ocorrer após a movimentação do `PlayerController`:

1. **Projeção dos Pontos de Contato:** Converte `localDianteira` e `localTraseira` (somados a `posicaoLocalBase`) de volta para coordenadas globais usando o `Transform` pai (`raiz.TransformPoint`).
2. **Disparo de Raios:** Lança dois `Physics.Raycast` de cima para baixo (`Vector3.down`), partindo de `alturaDoRaio` (`1f`) acima de cada ponto, com alcance `alcanceDoRaio` (`3f`), filtrando apenas `camadasDoChao` e ignorando *triggers* (`QueryTriggerInteraction.Ignore`).
3. **Cálculo Trigonométrico:** Se ambos os raios atingirem o chão e a distância longitudinal (`distancia`) for maior que `0.01f`:
   * Calcula `diferencaDeAltura = hitFrente.point.y - hitTras.point.y`.
   * Obtém o ângulo em graus via `-Mathf.Atan2(diferencaDeAltura, distancia) * Mathf.Rad2Deg`.
   * Restringe o resultado ao intervalo `[-anguloMaximo, anguloMaximo]` (padrão `35f` graus).
4. **Suavização e Pivô Central:**
   * Interpola `anguloAtual` em direção ao ângulo alvo usando amortecimento independente da taxa de quadros: `1f - Mathf.Exp(-suavizacao * Time.deltaTime)` (com `suavizacao = 10f`).
   * Rotaciona o objeto no eixo X (`Quaternion.Euler(anguloAtual, 0f, 0f)`) e ajusta `transform.localPosition = posicaoLocalBase + meio - rotacao * meio`, fazendo com que a rotação ocorra ao redor do ponto médio (`meio`) entre as duas rodas.