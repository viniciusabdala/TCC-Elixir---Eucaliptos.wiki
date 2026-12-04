# Direção Visual e Estética — Eucaliptos

## Estilo Gráfico

A direção artística de **Eucaliptos** combina cenários tridimensionais estilizados (**low-poly**) com retratos bidimensionais (**sprites 2D**) expressivos durante os diálogos[cite: 1]. O projeto tem como referências visuais e estruturais os jogos *Persona 5* (na apresentação visual e dinâmica social entre personagens) e *Lonely Mountains: Downhill* (na exploração e ambientação dos percursos).

---

## Ambientes e Cenários

* **Área Urbana:** Predominantemente composta por vias asfaltadas, calçadas de concreto, ciclovias, prédios residenciais e galpões industriais em tons frios e neutros, quebrados por edifícios de destaque coloridos para orientação espacial.
* **Praça Central:** Espaço público tradicional com calçamento claro, áreas gramadas, fonte de água azul viva ao redor da estátua central e estacionamento adjacente.
* **Bosque:** Região natural com relevo em verde folha, copas de árvores em variações de verde musgo e oliva, trilhas de terra marrom, cabanas rústicas de madeira escura e lago em azul celeste claro com ilha central.
* **Manifestação, Mural e Festival:** Ambientes temáticos diferenciados por elementos cênicos próprios, como faixas e cartazes na manifestação, pinturas murais e esculturas coloridas no espaço artístico, além de barracas e iluminação cênica no palco do festival.

---

## Paleta de Cores

### Área Urbana e Industrial
| Elemento / Categoria | Cor Predominante | Código Hex (Ref.) | Função Visual no Cenário |
| :--- | :--- | :--- | :--- |
| **Asfalto e Vias** | Cinza Chumbo Escuro | `#3F434A` | Superfície de circulação principal; oferece alto contraste para o veículo e as faixas. |
| **Calçadas e Praças** | Cinza Concreto Claro | `#B8BCC2` | Delimita áreas de pedestres e praças centrais, separando a pista das edificações. |
| **Faixas e Meio-Fio** | Amarelo Ocre / Branco | `#C98228` / `#D8DCE0` | Sinalização viária lateral e central para leitura rápida do trajeto. |
| **Edifícios Neutros** | Cinza Ardósia / Bege Areia | `#5A626A` / `#A89B7E` | Maioria das construções residenciais e galpões industriais. |
| **Edifícios de Destaque** | Azul Cobalto / Terracota | `#2D3896` / `#8C473C` | Marcos visuais urbanos usados para quebrar a monotonia arquitetônica e orientar o jogador. |
| **Água (Fontes)** | Azul Cerúleo Vivo | `#2489C8` | Ponto focal na praça central ao redor da estátua. |

### Área Natural e Bosque
| Elemento / Categoria | Cor Predominante | Código Hex (Ref.) | Função Visual no Cenário |
| :--- | :--- | :--- | :--- |
| **Relevo e Gramados** | Verde Folha / Verde Grama | `#3E8A2E` / `#4B9934` | Cobertura predominante das colinas, parques urbanos e clareiras do bosque. |
| **Copas das Árvores** | Verde Musgo / Oliva | `#4D6F22` / `#628228` | Variação tonal na vegetação low-poly para gerar profundidade e volume sem ruído visual. |
| **Trilhas e Solo** | Marrom Terra | `#664935` | Guia o caminho do jogador pelo bosque e acampamentos. |
| **Troncos e Cabanas** | Marrom Madeira Escuro | `#4A3224` | Estruturas rústicas, diurnas e fogueiras apagadas nas áreas rurais. |
| **Lago do Bosque** | Azul Gelo / Celeste Claro | `#9CBBD1` | Superfície ampla e clara que reflete o céu e destaca a ilha central. |
| **Céu (Skybox)** | Azul Atmosférico | `#5B8EC9` | Iluminação global diurna limpa, garantindo boa visibilidade em todo o mapa. |

### Personagens, Veículos e Interface (UI)
* **Protagonista (Carlos Dias):** Camisa social Azul Ciano Claro (`#5CC8E0`), gravata Azul Royal (`#1A3EB8`), calça e cabelos Preto Carvão (`#222428`) e pele bronzeada (`#C67D53`).
<img width="1920" height="1080" alt="carlos" src="https://github.com/user-attachments/assets/34158e4d-3148-49f6-bb0c-bff609e06c5d" />

---

* **Bicicleta Elétrica (EcoDrive):** Vermelho Rubi / Carmesim (`#C83232`) com detalhes em Branco (`#E6E9ED`) e Preto (`#222428`), garantindo contraste contra o asfalto cinza e a vegetação verde.
<img width="1043" height="556" alt="Screenshot 2026-12-04 174445" src="https://github.com/user-attachments/assets/a1688229-2d43-4d13-9b98-704fd3fdc807" />

---

* **Patinete Elétrico (EcoDrive):** Verde Lima Vibrante (`#6DC232`) com detalhes em Branco (`#E6E9ED`), diferenciando visualmente as opções de locomoção.
<img width="1041" height="553" alt="Screenshot 2026-12-04 174516" src="https://github.com/user-attachments/assets/214390f3-7fa8-4f42-bcc5-eadbafde9655" />

---

* **NPCs Secundários (ex.: Fortunato Gomes):** Tons terrosos e dessaturados — casaco Cinza Grafite (`#464E56`) com gola Marrom (`#735843`) e gorro Vinho (`#943A46`).
* **Interface de Diálogo (HUD):** Caixa de texto em Azul Marinho Acinzentado (`#2E3548` com leve transparência) e tipografia em Branco Puro (`#FFFFFF`).
<img width="1042" height="553" alt="Screenshot 2026-11-27 194909" src="https://github.com/user-attachments/assets/702b75b0-a828-404f-9627-778b4acfe848" />

---

## Atmosfera e Elementos de Interface (UI)

* **Saturação Dinâmica por Dia:** O sistema de pós-processamento ajusta automaticamente a saturação da câmera de acordo com o dia atual (`-10`, `-5`, `0`, `5`, `10`), acompanhando a evolução narrativa dos cinco dias.
* **Elementos de HUD:**
  * **Aviso de Interação:** Indicador visual com a tecla `E` exibido ao se aproximar de personagens ou objetos interativos.
<img width="1043" height="551" alt="Screenshot 2026-12-04 175023" src="https://github.com/user-attachments/assets/091abef9-2c2f-4a53-9d0f-8357254933a1" />

---

  * **Caixa de Diálogo:** Exibe o nome do interlocutor, o texto da fala, opções de resposta e o retrato (sprite 2D) do personagem (omitido ao interagir com placas ou objetos).
<img width="1040" height="550" alt="Screenshot 2026-11-27 194844" src="https://github.com/user-attachments/assets/33d0c00e-1d12-483a-8c4f-0c6388685952" />

---

  * **Janela de Objetivo:** Localizada no canto inferior direito da tela, informando continuamente a tarefa atual.
<img width="724" height="90" alt="Screenshot 2026-11-27 200901" src="https://github.com/user-attachments/assets/5f7289e2-6d63-45d7-9841-b171b5562efd" />

---

  * **Barra de Stamina:** Indicador na parte inferior central da tela que mostra a energia disponível para o uso do impulso (*boost*)[cite: 1].