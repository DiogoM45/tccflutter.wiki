# Parte Visual

---

# Parte Técnica

A página da Empresa não utiliza dados dinâmicos provenientes de arquivos externos ou listas em arquivos separados. Todo o conteúdo textual e de imagens está estruturado de forma linear e "hardcoded" diretamente no arquivo da página.

### 1. Gerenciamento de Estado e Layout (`PaginaEmpresa`)
A página é implementada como um `StatefulWidget`. O uso do estado não se deve à manipulação de dados variáveis, mas sim à necessidade de gerenciar o ciclo de vida do `ScrollController`. Este controlador é instanciado para permitir que a barra de rolagem (`Scrollbar`) funcione corretamente e seja arrastável na versão Web, sendo devidamente descartado no método `dispose`.

A estrutura de layout segue o padrão de leitura vertical:
1.  **Rolagem:** `Scrollbar` e `SingleChildScrollView` englobam todo o conteúdo. O padding superior de 80 pixels evita que os cartões fiquem ocultos sob o botão do menu principal.
2.  **Alinhamento:** Uma `Column` centralizada organiza os blocos (widgets) de cima para baixo.

### 2. Funções Construtoras Locais (Privadas)
Para evitar a repetição excessiva de código (já que a página possui sete blocos visuais distintos), foram criadas duas funções privadas dentro da própria classe `_PaginaEmpresaState`. Elas atuam como fábricas locais de widgets:

*   **`_criarCardTexto`:** Recebe três parâmetros obrigatórios: `titulo`, `texto` e `corBorda`. 
    *   Retorna um `Container` com largura fixa de 800 pixels, fundo roxo escuro (`Color.fromARGB(255, 39, 6, 39)`) e uma borda cuja cor é dinâmica.
    *   Internamente, utiliza uma `Column` com `crossAxisAlignment: CrossAxisAlignment.start` para garantir que o texto seja alinhado à esquerda, otimizando a leitura de parágrafos longos. O texto possui `height: 1.5` para espaçamento entre linhas.
*   **`_criarCardImagem`:** Recebe `caminhoImagem` e `corBorda`.
    *   Retorna um `Container` (largura de 500 pixels) com `clipBehavior: Clip.antiAlias`. Essa propriedade é crucial para que a imagem respeite o `borderRadius` do container, não vazando pelos cantos arredondados.
    *   Utiliza o `Image.asset` com `fit: BoxFit.cover` para preencher o espaço delimitado sem distorcer a imagem.

### 3. Montagem do Conteúdo no `build`
No método `build`, os blocos são chamados sequencialmente dentro da `Column` principal, alternando entre textos e imagens. Cada chamada passa as informações específicas que serão renderizadas. Exemplo:

`_criarCardTexto(`
  `titulo: 'Sobre a Empresa',`
  `texto: 'A Mechanical Bromance é uma empresa...',`
  `corBorda: const Color.fromARGB(255, 168, 83, 214),`
`)`

# Tabela de Funções e Componentes

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `PaginaEmpresa` | `paginas/pagina_empresa.dart` | Classe (StatefulWidget) | Inicializa a tela, gerencia o `ScrollController` e define a estrutura linear. |
| `_criarCardTexto()` | `paginas/pagina_empresa.dart` | Função Privada | Monta um container estilizado com título e parágrafo de texto, recebendo a cor da borda como parâmetro. |
| `_criarCardImagem()` | `paginas/pagina_empresa.dart` | Função Privada | Monta um container estilizado com uma imagem via `Image.asset`, garantindo o corte correto dos cantos arredondados. |
| `build()` | `paginas/pagina_empresa.dart` | Método de Ciclo de Vida | Orquestra a chamada sequencial das funções construtoras para montar o conteúdo na tela. |