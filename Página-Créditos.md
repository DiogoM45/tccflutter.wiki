# Parte Visual

---

# Parte Técnica

A tela de Créditos foi projetada para ser responsiva e adaptável, organizando múltiplos cartões de identificação em uma grade (grid) fluida que se ajusta ao tamanho da tela do usuário.

### 1. Estrutura de Dados (Modelo e Dados)
*   **Modelo (`credito.dart`):** A classe `Credito` define a estrutura de cada perfil. Ela exige as propriedades `nome`, `cargo` e `caminhoImagem`. A propriedade `descricao` é do tipo `String?` (nula por padrão), tornando-a opcional. O construtor da classe é declarado como `const` para permitir a criação de listas imutáveis (constantes).
*   **Dados (`creditos.dart`):** Contém a lista `const List<Credito>` preenchida com as informações reais da equipe (Luan, Diogo, Kevin, Guilherme e Vinícius).

### 2. A Fábrica de Componentes (`construirCartaoCredito`)
Localizada na pasta `construtores`, esta função recebe um objeto `Credito` e retorna um cartão visual (`Widget`).
*   **Dimensões e Alinhamento:** Utiliza um `SizedBox` com largura fixa de 220 pixels. Isso garante que todos os cartões tenham o mesmo tamanho de base, independentemente do comprimento do texto interno, mantendo a simetria da grade.
*   **Tratamento de Imagem:** O `Image.asset` é configurado com `fit: BoxFit.cover` para preencher o quadro sem distorcer a imagem. Além disso, inclui um `errorBuilder` que renderiza um ícone genérico de usuário (`Icons.person`) caso o arquivo de imagem não seja encontrado, evitando a quebra do aplicativo.
*   **Renderização Condicional:** A descrição só é renderizada se não for nula e não estiver vazia. Isso é garantido pelo trecho `if (credito.descricao != null && credito.descricao!.isNotEmpty) ...[ ... ]`. O uso do Spread Operator (`...`) permite que o `SizedBox` e o `Text` da descrição sejam injetados na árvore de widgets apenas quando a condição for verdadeira.

### 3. Gerenciamento de Estado e Layout (`PaginaCreditos`)
A página é um `StatefulWidget`, pois gerencia o ciclo de vida de um `ScrollController` (iniciado no `initState` e destruído no `dispose`).
*   **Controle de Rolagem:** O `Scrollbar` e o `SingleChildScrollView` utilizam o mesmo `_scrollController`. O `physics: const AlwaysScrollableScrollPhysics()` garante que a rolagem funcione mesmo em telas grandes, mantendo a usabilidade da barra de rolagem no navegador.
*   **Espaçamento (Padding):** O padding superior (`top: 80.0`) é crucial para que o conteúdo não fique obstruído pelo botão flutuante do menu hambúrguer (presente no `main.dart`).
*   **Organização em Grade (`Wrap`):** Em vez de usar um `Column` vertical simples ou um `GridView` engessado, a página utiliza o widget `Wrap`. O `Wrap` posiciona os cartões lado a lado enquanto houver espaço na tela e, automaticamente, quebra para a linha de baixo quando o limite horizontal é atingido.
*   **Injeção de Conteúdo:** A lista de cartões é gerada por `creditos.map(construirCartaoCredito).toList()`. O `.map()` converte cada objeto `Credito` em um cartão visual, e o `.toList()` transforma o resultado em uma lista aceitável pelo `Wrap`.

---

## Tabela de Funções e Componentes

A tabela a seguir resume a responsabilidade de cada bloco estrutural do arquivo relacionado à página de Créditos.

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `Credito` | `modelos/credito.dart` | Classe (Modelo) | Define a estrutura de dados (nome, cargo, imagem e descrição opcional). |
| `creditos` | `dados/credito.dart` | Lista Constante | Armazena as informações reais dos membros da equipe. |
| `construirCartaoCredito()` | `construtores/construircreditos.dart` | Função Construtora | Recebe um objeto `Credito` e monta o cartão visual com moldura, imagem de fallback e textos. |
| `PaginaCreditos` | `paginas/pagina_creditos.dart` | Classe (StatefulWidget) | Gerencia o estado do `ScrollController` e orquestra o layout da tela. |
| `Wrap` | `paginas/pagina_creditos.dart` | Widget de Layout | Cria um grid responsivo que adapta a quantidade de cartões por linha de acordo com a largura da tela. |
| `errorBuilder` | `construtores/construircreditos.dart` | Propriedade de Widget | Captura falhas no carregamento da imagem e exibe um ícone substituto em vez de quebrar a tela. |

---