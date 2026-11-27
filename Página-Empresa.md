# Parte Visual

<img width="616" height="931" alt="Captura de tela 2026-11-27 192114" src="https://github.com/user-attachments/assets/4e9561a6-7b53-44c9-ba45-8385c3e94491" />

A página da empresa apresenta através de widgets de texto e imagens em sequência um pouco dos conceitos da empresa criadora da gamificação, Mechanical Bromance, informando sobre seus valores, história, identidade visual e mascote.

---

# Parte Técnica

A página da Empresa não utiliza dados dinâmicos vindos de listas em arquivos separados. Todo o conteúdo de textos e de imagens está estruturado de forma linear e "hardcoded" diretamente no arquivo da página. 

### 1. Gerenciamento de Estado e Layout (`PaginaEmpresa`)
A página é implementada como um `StatefulWidget`. Com seu uso novamente envolvido com a necessidade de gerenciar o ciclo de vida do `ScrollController`. Este controlador serve para permitir que a barra de rolagem (`Scrollbar`) funcione corretamente e seja arrastável na versão Web, sendo devidamente descartado no método `dispose`.

1.  **Rolagem:** `Scrollbar` e `SingleChildScrollView` englobam todo o conteúdo. O padding superior de 80 pixels evita que os cartões fiquem ocultos sob o botão do menu principal.

2.  **Alinhamento:** Uma `Column` centralizada organiza os blocos (widgets) de cima para baixo.

### 2. Builders Locais 
Para evitar a repetição excessiva de código (Através de vários containers), existem duas funções exclusivas dentro da própria classe `_PaginaEmpresaState`. Elas atuam como builders locais de widgets:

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

| Nome do Componente / Função | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- |
| `PaginaEmpresa`| Classe (StatefulWidget) | Inicializa a tela, gerencia o `ScrollController` e define a estrutura linear. |
| `_criarCardTexto()` | Função Privada | Monta um container estilizado com título e parágrafo de texto, recebendo a cor da borda como parâmetro. |
| `_criarCardImagem()` | Função Privada | Monta um container estilizado com uma imagem via `Image.asset`, garantindo o corte correto dos cantos arredondados. |
| `build()` | Método de Ciclo de Vida | Administra a chamada sequencial das funções construtoras para montar o conteúdo na tela. |