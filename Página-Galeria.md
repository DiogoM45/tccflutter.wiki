# Parte Visual


---

# Parte Técnica

A página de Galeria foi projetada para lidar com uma grande quantidade de dados (imagens e descrições) sem sobrecarregar a interface. Para isso, adota-se o padrão de separação de responsabilidades, dividindo o código entre o modelo de dados, os dados estáticos, a fábrica de componentes visuais e a página em si.

Por se tratar de uma interface que reage a cliques do usuário (mudança de filtros), a classe principal é um `StatefulWidget`.

### 1. Gerenciamento de Estado e Filtragem Dinâmica
O estado da página é controlado por variáveis que determinam qual conteúdo deve ser renderizado no momento:
*   **Lista de Grupos (`_grupos`)**: Uma lista de Strings contendo as categorias disponíveis ('Todos', 'Personagens', 'Minigames', 'Interface').
*   **Grupo Selecionado (`_grupoSelecionado`)**: Uma variável que armazena qual categoria está ativa. Inicia com o valor `'Todos'`.

A lógica de filtragem é executada a cada reconstrução da tela (método `build`). O código utiliza um operador ternário e o método `.where()` do Dart para criar a lista de imagens que será exibida:
*   Se a variável for `'Todos'`, a lista completa (`galeria`) é utilizada.
*   Se uma categoria específica for selecionada, o método `.where()` percorre a lista original e retorna apenas os objetos cujo atributo `grupo` seja igual ao filtro ativo. Em seguida, o método `.toList()` converte o resultado iterável de volta para uma lista.

### 2. Construção dos Botões de Filtro (`ChoiceChip`)
Os botões de categorias são gerados dinamicamente dentro de um widget `Wrap`. O código itera sobre a lista `_grupos`. Para cada item, o widget `ChoiceChip` é instanciado, recebendo como parâmetro de seleção a verificação `_grupoSelecionado == grupo`.

Quando o usuário clica em um botão, o evento `onSelected` dispara um `setState`, atualizando a variável `_grupoSelecionado` com o novo grupo. Isso força a página a se reconstruir, recalculando a lista de imagens filtradas na parte inferior da tela.

### 3. Renderização da Grade de Imagens (`Wrap`)
Tanto os botões quanto os cartões de imagem são organizados pelo widget `Wrap`. Esta escolha é fundamental para a responsividade da aplicação, pois o `Wrap` posiciona os itens horizontalmente e, automaticamente, quebra a linha para a próxima quando a largura da tela é excedida.

A lista de imagens filtradas é transformada em uma lista de widgets por meio do método `.map(construirImagemGaleria)`. A função `construirImagemGaleria` atua como a fábrica visual do projeto, recebendo um objeto do modelo e retornando o cartão estilizado.

### 4. Componente do Cartão (`construirImagemGaleria`)
Esta função retorna a estrutura visual de cada imagem da galeria:
*   Utiliza um `SizedBox` com largura fixa de 250 pixels para garantir a simetria.
*   O `Container` externo aplica a borda e a cor de fundo.
*   A imagem é renderizada com `Image.asset` e `fit: BoxFit.cover`, garantindo que preencha o espaço delimitado sem distorção.
*   **Tratamento de Erros:** A propriedade `errorBuilder` está presente. Caso o caminho da imagem esteja incorreto ou o arquivo não exista, o Flutter renderiza um ícone genérico (`Icons.broken_image`) em vez de quebrar a interface do aplicativo.
*   Abaixo da imagem, uma `Column` interna exibe o título em destaque e a descrição em fonte secundária, ambos centralizados.

---

# Tabela de Funções e Componentes

A tabela a seguir resume a responsabilidade de cada bloco estrutural do arquivo relacionado à página de Galeria.

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `ImagemGaleria` | `modelos/imagem_galeria.dart` | Classe (Modelo) | Define a estrutura obrigatória (título, descrição, caminho e grupo) para cada imagem. |
| `galeria` | `dados/galeria.dart` | Lista Constante | Armazena as informações reais de todas as imagens do jogo, incluindo seus grupos. |
| `PaginaGaleria` | `paginas/pagina_galeria.dart` | Classe (StatefulWidget) | Gerencia o estado do filtro ativo, o `ScrollController` e realiza a filtragem dinâmica dos dados. |
| `.where()` | `paginas/pagina_galeria.dart` | Método de Lista | Filtra a lista de dados global, retornando apenas as imagens que correspondem ao grupo selecionado. |
| `ChoiceChip` | `paginas/pagina_galeria.dart` | Widget Nativo | Cria os botões de filtro, alterando seu estado visual (cor) com base na variável `_grupoSelecionado`. |
| `construirImagemGaleria()` | `construtores/construir_galeria.dart` | Função Construtora | Monta o cartão visual de cada imagem, incluindo a imagem com corte (`BoxFit.cover`) e o bloco de texto. |
| `errorBuilder` | `construtores/construir_galeria.dart` | Propriedade de Widget | Mecanismo de segurança que substitui a imagem por um ícone caso o arquivo não seja encontrado. |
| `Wrap` | `paginas/pagina_galeria.dart` | Widget de Layout | Distribui os botões e as imagens em formato de grade, adaptando a quantidade de itens por linha conforme o tamanho da tela. |
