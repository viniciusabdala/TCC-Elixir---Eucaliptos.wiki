# Sistema de Diálogos e Estrutura JSON

O módulo de diálogos é dividido em três camadas: modelo e validação de dados (`DialogoData`), controle de fluxo e entrada (`DialogueManager`) e apresentação visual (`DialogoUI`).

## `DialogoData.cs`
Responsável por converter arquivos `.json` (`TextAsset`) em estruturas navegáveis em memória.

### Esquema JSON Esperado
```json
{
  "inicio": "id_primeira_fala",
  "falas": [
    {
      "id": "id_primeira_fala",
      "personagem": "Carlos Dias",
      "sprite": "nome_do_sprite",
      "texto": "Conteúdo da fala exibida na caixa de diálogo.",
      "proximo": "id_segunda_fala",
      "escolhas": [
        {
          "texto": "Texto da opção 1",
          "proximo": "id_destino_1"
        }
      ]
    }
  ]
}