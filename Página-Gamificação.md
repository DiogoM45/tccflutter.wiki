# Parte Visual

<img width="616" height="935" alt="Captura de tela 2026-11-27 191528" src="https://github.com/user-attachments/assets/dbf6f02d-4530-4232-bbc8-3121f6227aff" />

A página da gamificação apresenta diferentes sequencias de widgets informando sobre os assuntos "Personagens", "Minigames", "Interface" e "Mecânicas", filtrando cada um dos assuntos + lista de widgets através de botões para filtrar.

---

# Parte Técnica

A página do Jogo tem como objetivo documentar e apresentar o jogo "Ultimate Clinic Simulator" (desenvolvido em Unity) para os usuários da aplicação Flutter. Com o grande volume de informações (personagens, minigames, menus e controles) a mesma lógica aplicada na página da galeria com botões ChoiceChip para filtragem foi aplicada aqui.

### 1. Gerenciamento de Estado e Variáveis de Controle
Para que a troca de abas funcione sem recarregar a página inteira e exista a opção de rolar a tela (como na maioria das páginas), a tela utiliza um `StatefulWidget`. O estado (State) gerencia a interação do usuário por meio de duas variáveis principais:

*   Uma variável inteira (iniciada em zero) que armazena o índice da aba atualmente selecionada.

*   Uma array de textos contendo os nomes das categorias: 'Personagens', 'Minigames', 'Interface' e 'Mecânicas'.

---

### 2. Construção Dinâmica dos Botões (ChoiceChip)
Os botões que permitem a troca de abas são gerados automaticamente com base na array de categorias. Para isso, a página utiliza um método de iteração avançado que extrai tanto o índice numérico (necessário para a lógica do estado) quanto o nome da categoria (necessário para o texto do botão). 

*   Cada botão utiliza o widget nativo `ChoiceChip`, que já possui o comportamento visual de seleção. Quando um botão é clicado, um `setState` é acionado para atualizar a variável de índice, fazendo com que a interface seja redesenhada com o novo conteúdo.

---

### 3. Roteamento Interno de Conteúdo (`switch`)
A renderização do conteúdo é feita por meio de uma função que atua como um roteador interno. Em vez de operadores ternários extensos como na página Main, utiliza-se uma estrutura de controle `switch` avaliando o índice da aba selecionada.

Cada caso (case) do `switch` retorna uma estrutura vertical (`Column`) independente, contendo os textos e imagens daquela seção específica do jogo:

*   **Personagens:** Apresenta o protagonista (Mab) e a cliente (Lana), detalhando a lore e o papel de cada um no jogo.

*   **Minigames:** Detalha as mecânicas interativas do jogo (Massagem, Manicure, Depilação, etc.), explicando os objetivos e as condições de vitória de cada um.

*   **Interface:** Explica os menus do jogo (Menu Inicial, Menu de Pausa e Lista de Afazeres) e como o jogador interage com eles.

*   **Mecânicas:** Descreve a movimentação do personagem, o sistema de câmera em primeira pessoa e a interação com objetos do cenário para iniciar os minigames.

---

### 4. Componentização de Textos (`_criarCardTexto`)
Como cada uma das abas contém dezenas de parágrafos e títulos, a página implementa uma função construtora local. Ela recebe obrigatoriamente um título e um texto, e retorna o bloco de interface já estilizado com as cores e bordas do projeto. Isso evita a repetição de código e mantém a consistência visual. As imagens são montadas a partir de "hardcoding".

---

# Tabela de Funções e Componentes

| Nome do Componente | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- |
| Variável de Índice | Variável de Estado | Armazena o número inteiro que identifica a aba ativa no momento. |
| Lista de Categorias | Lista de Strings | Armazena os nomes das abas para a construção dinâmica dos botões. |
| Iteração de Lista | Método | Permite extrair simultaneamente o índice e o texto da lista para alimentar os botões de seleção. |
| Roteador de Conteúdo | Função Privada | Atua via `switch`, retornando o bloco de informações correto (Personagens, Minigames, etc.) com base na aba selecionada. |
| Builder de Cards | Função Privada | Monta os blocos de texto estilizados (título e parágrafo) recebendo parâmetros, padronizando a leitura. |
| Imagens do Jogo | Widgets | Carregam as capturas de tela e artes do jogo feito em Unity armazenadas localmente no projeto. |

