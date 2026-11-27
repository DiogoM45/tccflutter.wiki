# Parte Visual

<img width="612" height="928" alt="Captura de tela 2026-11-27 191715" src="https://github.com/user-attachments/assets/545674c5-528c-497d-b72c-41829c5bc5b6" />

A página da galeria utiliza uma maneira similar a da gamificação para filtrar seus conteúdos, que são todos diferentes fotos da gamificação e seus conceitos. Filtrando o conteúdo através de botões com os valores "Todos" para exibir todas as imagens, "Personagens" para exibir apenas as imagens envolvendo os dois personagens do jogo, um botão para "Minigames" para exibir imagens envolvendo somente os minigames e por fim um botão para exibir imagens referente a Interface do jogo.

# Parte Técnica

A página de Galeria foi projetada para lidar com uma grande quantidade de dados sem sobrecarregar a interface da página. Ela adota o padrão de separação de responsabilidades e, por precisar reagir aos cliques de filtro do usuário, utiliza um `StatefulWidget` para gerenciar a atualização da tela.

## 1. Estrutura de Dados (Modelo e Dados)

*   **Modelo (`imagem_galeria.dart`):** Define a planta baixa de cada item da galeria. A classe `ImagemGaleria` exige quatro propriedades: `titulo`, `descricao`, `caminhoImagem` e `grupo`. A propriedade `grupo` é essencial, pois é a chave utilizada para a filtragem.

*   **Dados (`galeria.dart`):** Contém a lista `const List<ImagemGaleria>` preenchida com todas as imagens do jogo. Cada item associa a imagem ao seu respectivo grupo (ex: 'Personagens', 'Minigames').

## 2. Builders de Componentes (`construirImagemGaleria`)

Localizada na pasta `construtores`, esta função recebe um objeto do modelo `ImagemGaleria` e retorna a interface visual desejada (o cartão da imagem).

*   **Dimensões e Alinhamento:** Utiliza um `SizedBox` com largura fixa de 250 pixels. Isso mantém a simetria do grid, independentemente do tamanho do texto de descrição.

*   **Tratamento de Imagem:** O `Image.asset` utiliza `fit: BoxFit.cover` para preencher o retângulo sem distorcer a imagem. Possui um `errorBuilder` que exibe um ícone (`Icons.broken_image`) caso o arquivo não seja encontrado, evitando que a aplicação quebre.

*   **Legenda:** Uma `Column` interna organiza a imagem, o título em destaque e a descrição em fonte secundária.

## 3. Gerenciamento de Estado e Layout (`PaginaGaleria`)
Esta é a camada que administra a interação do usuário e a renderização da grade montada.

*   **Controle de Rolagem:** Utiliza `Scrollbar` e `SingleChildScrollView` para permitir a rolagem vertical na versão Web assim como quase todas as páginas.

*   **Lógica de Filtragem:** O estado da página mantém a variável `_grupoSelecionado`. A cada reconstrução, um operador ternário verifica se o grupo é 'Todos'. Caso não seja, o método `.where()` é acionado para percorrer a lista global e retornar apenas os objetos cujo atributo `grupo` coincida com o filtro ativo.

*   **Botões de Filtro (`ChoiceChip`):** Os botões são gerados dinamicamente iterando sobre a array `_grupos`. O evento `onSelected` aciona o `setState` para atualizar a variável de filtro.

*   **Grade (`Wrap`):** A lista de imagens filtradas é transformada em widgets via `.map()` e inserida em um widget `Wrap`. O `Wrap` que assim como na maioria das páginas distribui os cartões lado a lado e, automaticamente, quebra a linha para a próxima quando o limite da tela é atingido.

---

# Tabela de Funções e Componentes

A tabela a seguir resume a responsabilidade de cada bloco estrutural do arquivo relacionado à página de Galeria.

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `ImagemGaleria` | `modelos/imagem_galeria.dart` | Classe (Modelo) | Define a estrutura obrigatória (título, descrição, caminho e grupo) para cada imagem. |
| `galeria` | `dados/galeria.dart` | Lista Constante | Armazena as informações reais de todas as imagens do jogo, incluindo seus grupos. |
| `construirImagemGaleria()` | `construtores/construir_galeria.dart` | Função Construtora | Monta o cartão visual de cada imagem, incluindo a imagem com corte `BoxFit.cover`, título e descrição. |
| `PaginaGaleria` | `paginas/pagina_galeria.dart` | Classe (StatefulWidget) | Gerencia o estado do filtro ativo e o `ScrollController`, realizando a filtragem dinâmica dos dados. |
| `.where()` | `paginas/pagina_galeria.dart` | Método de Lista | Filtra a lista de dados global, retornando apenas as imagens que correspondem ao grupo selecionado. |
| `ChoiceChip` | `paginas/pagina_galeria.dart` | Widget Nativo | Cria os botões de filtro, alterando seu estado visual com base na variável `_grupoSelecionado`. |
| `Wrap` | `paginas/pagina_galeria.dart` | Widget de Layout | Distribui os botões e as imagens em formato de grade, adaptando a quantidade de itens por linha conforme o tamanho da tela. |
