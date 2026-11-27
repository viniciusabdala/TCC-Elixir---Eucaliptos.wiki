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
```
<img width="1042" height="553" alt="Screenshot 2026-11-27 194909" src="https://github.com/user-attachments/assets/7e35ff64-773a-4c8d-9d76-a3e706f778bd" />
Figura 1 — Exibição da fala de Carlos Dias no slot esquerdo (spriteEsquerda) da caixa de diálogo.

---

<img width="1040" height="550" alt="Screenshot 2026-11-27 194844" src="https://github.com/user-attachments/assets/a75f72f7-637e-45aa-a653-807b8d274b4d" />
Figura 2 — Exibição da fala de Fortunato Gomes no slot direito (spriteDireita) e atualização dinâmica do nome do falante na UI.