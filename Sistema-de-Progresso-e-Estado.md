# Sistema de Progresso e Estado

O avanço da história e o estado do mundo são governados por um sistema numérico centralizado que permite representar dias e etapas internas em uma única variável inteira.

## `ProgressoManager.cs`
Executa com prioridade `[DefaultExecutionOrder(-100)]` para garantir que sua instância esteja disponível antes do `OnEnable()` dos objetos dependentes.

### Representação Matemática do Estado
O campo serializado `valor` (inicializado em `0`) codifica duas informações simultaneamente:
* **`Dia` (`valor / 10`)**: Divisão inteira por 10 (ex.: valores de `0` a `9` correspondem ao Dia `0`; valores de `10` a `19` correspondem ao Dia `1`).
* **`Momento` (`valor % 10`)**: Resto da divisão por 10, representando a etapa específica dentro daquele dia.

### Métodos e Recursos de Depuração
* **`Avancar(int de, int para)`**: Verifica estritamente se `valor == de`. Caso verdadeiro, atualiza `valor = para`, dispara `Notificar()` e retorna `true`. Se `para <= de`, emite um aviso no console (`Debug.LogWarning`).
* **`EstaNaFaixa(int min, int max)`**: Retorna `true` se `valor >= min && valor <= max`.
* **`OnValidate()`**: Durante o modo *Play* no Editor da Unity, permite alterar o campo `valor` manualmente pelo *Inspector* e disparar imediatamente o evento `OnProgressoMudou` para testes de cena.

---

## `AvancoProgresso.cs`
Classe serializável (`[System.Serializable]`) acoplada a interações (como `DialogoInteractable` e `TeleporteInteractable`) para configurar transições de estado diretamente no *Inspector*.

### Campos Configuráveis
* `ativo` (`bool`): Habilita ou desabilita a execução do avanço.
* `de` (`int`): Valor de progresso exigido para que o avanço ocorra.
* `para` (`int`): Novo valor de progresso a ser atribuído.
* `cenaAoAvancar` (`string`): Nome opcional de uma cena a ser carregada via `SceneManager.LoadScene` após o avanço.
* `comFade` (`bool`): Se verdadeiro e houver um `FadePreto.Instance` ativo (com `ProgressoManager.Instance.Valor == de`), executa o avanço durante o escurecimento da tela.

---

## `AtivacaoProgresso.cs`
Componente anexado a gerenciadores de cenário para controlar a visibilidade e existência ativa de objetos conforme o andamento da história.

### Estrutura `RegraDeAtivacao`
Cada item na lista `regras` contém:
* `nome` (`string`): Identificador descritivo da regra no *Inspector*.
* `objeto` (`GameObject`): Referência ao objeto da hierarquia que será ativado ou desativado.
* `progressoMinimo` (`int`, padrão `0`) e `progressoMaximo` (`int`, padrão `9999`): Intervalo de validade da regra.
* `inverter` (`bool`): Inverte a lógica booleana (`naFaixa != regra.inverter`), permitindo fazer objetos desaparecerem em vez de aparecerem.

### Proteção de Hierarquia
Antes de alterar o estado de `regra.objeto`, o método `Aplicar(int valor)` verifica `transform.IsChildOf(regra.objeto.transform)`. Se o próprio script estiver dentro da hierarquia do objeto que seria desativado, a regra é ignorada com um `Debug.LogWarning`, evitando que o componente desligue a si mesmo e pare de escutar futuros eventos de progresso.