# Parte Visual



---

## Parte Técnica

A implementação da página de Trailer exigiu uma solução arquitetural específica para a versão Web. Por padrão, o Flutter desenha sua interface em uma tela de pintura (canvas). Elementos nativos do navegador, como vídeos incorporados do YouTube, não são renderizados nativamente nesse canvas sem o uso de pontes específicas.

Embora existam pacotes de terceiros para reprodução de vídeo no Flutter, muitos apresentam falhas de implementação para a plataforma Web ou geram conflitos de dependências. Para garantir estabilidade e evitar problemas de compilação, optou-se por construir um widget customizado que interage diretamente com a API do navegador.

### 1. Estrutura e Proporção da Tela (`PaginaTrailer`)
A tela em si é um `StatefulWidget` que gerencia o ciclo de vida do `ScrollController` para permitir a rolagem vertical. O layout do vídeo é envelopado por um `Container` estilizado com as cores do projeto.

Para garantir que o vídeo mantenha suas proporções corretas (sem achatar ou esticar) em qualquer tamanho de tela, a interface utiliza dois widgets fundamentais:
*   **`ClipRRect`**: Aplica um corte nos cantos quadrados do iframe do YouTube, fazendo com que ele respeite o arredondamento do Container pai.
*   **`AspectRatio`**: Trava a proporção do vídeo em 16:9, que é o padrão de qualidade do YouTube, adaptando o tamanho do player dinamicamente conforme a largura da tela.

### 2. A Ponte com o Navegador (`YoutubeIframe`)
Para inserir o vídeo, foi criado um componente independente chamado `YoutubeIframe`. Ele utiliza duas bibliotecas específicas:
*   **`package:web`**: Fornece acesso direto aos elementos do DOM (Document Object Model) do navegador.
*   **`dart:ui_web`**: Permite registrar e integrar elementos HTML nativos dentro da árvore de widgets do Flutter.

### 3. Geração de Identificador Único (`_viewId`)
Antes de criar o elemento de vídeo, o estado do componente gera um identificador único concatenando o ID do vídeo com o timestamp atual (`DateTime.now().millisecondsSinceEpoch`). 
Isso é uma boa prática para evitar conflitos de cache e garantir que, caso o componente seja reconstruído ou existam múltiplos vídeos na mesma sessão, o navegador saiba exatamente qual elemento renderizar.

### 4. Construção do Elemento HTML Nativo (`_iframeElement`)
Dentro do `initState`, o código instancia um `HTMLIFrameElement` nativo do navegador. Através de operadores de cascata, ele configura as propriedades do player do YouTube:
*   O endereço de incorporação (`src`) é montado usando a URL padrão do YouTube mais o ID do vídeo fornecido.
*   As dimensões são definidas como 100% para preencher todo o espaço reservado pelo Flutter.
*   São habilitadas permissões nativas do navegador, como aceleração de hardware, autoplay, tela cheia (`allowFullscreen`) e picture-in-picture.

### 5. Registro e Renderização (`HtmlElementView`)
Após a criação do elemento HTML, o método `ui_web.platformViewRegistry.registerViewFactory` é invocado. Ele informa ao motor do Flutter Web: "Sempre que precisar desenhar o identificador X, utilize este elemento HTML que acabei de criar".

Por fim, o método `build` retorna o widget `HtmlElementView`. Este widget é o "buraco" na tela de pintura do Flutter, onde o iframe nativo criado pelo navegador será perfeitamente encaixado e exibido ao usuário com todas as funcionalidades originais do YouTube (play, pause, volume e qualidade).

---

## Tabela de Funções e Componentes

A tabela a seguir resume a responsabilidade de cada bloco estrutural do arquivo relacionado à página de Trailer.

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `PaginaTrailer` | `paginas/pagina_trailer.dart` | Classe (StatefulWidget) | Gerencia o layout da tela, a rolagem e envelopa o player com as proporções e bordas corretas. |
| `YoutubeIframe` | `paginas/pagina_trailer.dart` | Classe (StatefulWidget) | Componente isolado responsável por criar e gerenciar o elemento HTML do vídeo. |
| `_viewId` | `paginas/pagina_trailer.dart` | Variável de Estado | Gera uma string única (ID do vídeo + timestamp) para evitar conflitos de renderização no navegador. |
| `_iframeElement` | `paginas/pagina_trailer.dart` | Objeto Nativo Web | Instância do `HTMLIFrameElement` configurada com as permissões e o link de embed do YouTube. |
| `registerViewFactory` | `paginas/pagina_trailer.dart` | Método de Integração | Registra o iframe nativo no motor do Flutter Web associando-o ao `_viewId`. |
| `HtmlElementView` | `paginas/pagina_trailer.dart` | Widget | Renderiza o elemento HTML nativo dentro da árvore de widgets do Flutter, permitindo a interação do usuário. |
