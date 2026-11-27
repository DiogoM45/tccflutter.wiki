# Introdução

Essa seção da wiki apresenta a arquitetura do projeto, que tem como principal aspecto a organização e funcionalidade das pastas do projeto e seus arquivos. Facilitando assim a localização de conceitos e "features" no projeto.

---

# Detalhamento das Pastas

## 1. `assets/` (Recursos Estáticos)
Fica fora da pasta `lib/` (que contém o código Dart), mas é extremamente necessária para a aplicação. Aqui ficam os arquivos que o app consome e assimila, mas não compila esses arquivos.

*   **`assets/json/`**: Contém os arquivos `botoes.json` e `icones.json`. Eles são a base do menu lateral dinâmico. O app lê esses arquivos em tempo de execução para construir a interface do app.

*   **`assets/imagens/`**: Armazena todas as mídias:

    *   `creditos/`: Fotos dos integrantes da equipe.

    *   `galeria/`: Subdividida em `interface/` (menus do jogo), `minigames/` (ações do jogo) e `personagens/` (modelos 3D e poses). Isso evita que centenas de imagens fiquem jogadas na mesma pasta.

    *   Imagens soltas na raiz (como `logo.jpeg`, `Mascote.jpeg` e `wasd.png`) usadas em telas específicas como a da Empresa e Gamificação.

## 2. `lib/modelos/` (As "Plantas" para Dados)
A pasta de **Modelos** contém os "moldes" ou "plantas" dos dados utilizados nas páginas de créditos, curiosidades e galeria. Aqui são definidas as classes que representam os elementos do mundo real do aplicativo.

*   **Como funciona:** Uma classe de modelo (como `credito.dart`, `curiosidades.dart` e `imagem_galeria.dart`) necessita de dados para montar os widgets e recursos do aplicativo, o arquivo de modelo apenas define quais propriedades aquele item deve ter (ex: `String nome`, `String caminhoImagem`). 

*   **O porquê:** Garantimos que o Dart vai avisar se tentarmos criar um novo integrante da equipe e esquecermos de preencher alguma informação obrigatória, evitando erros silenciosos.

## 3. `lib/dados/` (O "Banco de Dados")
A pasta de **Dados** atua como o "banco de dados local" da aplicação.

*   **Como funciona:** Aqui ficam as listas (`List<MeuModelo>`) preenchidas com as informações reais da aplicação (`credito.dart`, `curiosidades.dart`, `galeria.dart`). 

*   **O porquê:** Centralizar os dados nesta pasta significa que para alterar ou criar novos recursos, basta alterar os valores de dados no respectivo arquivo. 

## 4. `lib/construtores/` (Os assimiladores de dados)

A pasta de **Construtores** (Builders) é a criadora dos componentes visuais. 

*   **Como funciona:** Em vez de copiar e colar um bloco gigante de código visual (um `Container` com bordas e sombras) 20 vezes na tela, cria-se uma função aqui. Essa função recebe um modelo como parâmetro e devolve uma interface pronta. Existem construtores para botões (`construir_botoes.dart`), curiosidades (`construir_curiosidade.dart`), galeria (`construir_galeria.dart`), créditos (`construircreditos.dart`) e para o iframe de vídeo do YouTube da página de Trailer(`youtube_iframe.dart`).

*   **Destaque Técnico:** O arquivo `carregarjson.dart` fica aqui. Ele é o responsável por ler os arquivos da pasta `assets/json/` e transformá-los em listas que o Flutter consegue usar.

*   **O porquê:** Promove a reutilização de código. Se for necessário mudar a cor de todos os cards de créditos, se altera apenas o construtor. Isso também isola o design do resto da página, deixando as telas mais limpas.

## 5. `lib/paginas/` (As Telas do App)

A pasta de **Páginas** (Views/Screens) é a camada de visualização final que o usuário interage.

*   **Como funciona:** É aqui que as telas são montadas (`pagina_inicio.dart`, `pagina_jogo.dart`, `pagina_galeria.dart`, etc.). A página é responsável por gerenciar o estado (como a rolagem da tela via `ScrollController` para as páginas que possuem essa função, ou a aba selecionada via `setState` para as páginas com botão Choice Chip) e por exibir os dados chamando os construtores. 

*   **O porquê:** As páginas montadas com interferência de outras pastas/arquivos usam dos construtores para assimilar os dados montados conforme os modelos, e as páginas montadas de forma independente como a da Gamificação não se aplicam à essa forma.

## 6. `lib/main.dart` (A Estrutura)
O arquivo raiz da aplicação. Ele inicializa o aplicativo (`runApp`), configura o tema global (incluindo a fonte *Press Start 2P*) e controla o `Stack` principal que abriga o menu lateral dinâmico e o conteúdo de cada página. É ele quem decide qual página mostrar usando a variável `paginaSelecionada`.

---

## O Fluxo de Dados

A comunicação entre as pastas segue um fluxo unidirecional e organizado, muito comum em arquiteturas modernas de desenvolvimento. Podemos resumir o ciclo de vida de um componente da seguinte forma:

> **Fluxo:** `Modelo` > `Dados` > `Construtor` > `Página`

1.  O **Modelo** define as regras (ex: *"Toda imagem da galeria tem título, grupo e caminho"*).
2.  A **Página** importa os **Dados** (a lista real de imagens).
3.  A **Página** faz um loop (`.map()`) nessa lista e envia cada item para o **Construtor**.
4.  O **Construtor** pega o item (que segue o formato do **Modelo**) e monta a interface visual final (o Card que o usuário vê).

No caso do menu lateral presente em toda a aplicação, a Página consome os dados diretamente de um arquivo JSON (via `assets/`) através da função `carregarjson.dart`.*

---

## Tabela Resumo da Arquitetura

| Caminho da Pasta | Função Principal | Exemplos de Conteúdo no Projeto |
| :--- | :--- | :--- |
| **`lib/modelos/`** | Definir a estrutura e os tipos de dados. | `credito.dart`, `curiosidades.dart`, `imagem_galeria.dart` |
| **`lib/dados/`** | Armazenar os dados estáticos do projeto. | Listas com nomes da equipe, fatos e links de imagens. |
| **`lib/construtores/`**| Criar e estilizar componentes visuais reutilizáveis. | `construir_botoes.dart`, `youtube_iframe.dart`, `carregarjson.dart` |
| **`lib/paginas/`** | Montar o layout das telas e gerenciar a interação. | `pagina_galeria.dart`, `pagina_jogo.dart`, `pagina_trailer.dart` |
| **`assets/json/`** | Armazenar configurações de interface dinâmicas. | `botoes.json`, `icones.json` |
| **`assets/imagens/`**| Armazenar todas as mídias visuais do aplicativo. | `logo.jpeg`, pastas `galeria/`, `creditos/` |

