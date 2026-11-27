# Parte Visual

<img width="755" height="938" alt="Captura de tela 2026-11-27 192823" src="https://github.com/user-attachments/assets/24692714-e316-4892-80cd-a3aed952b999" />

<img width="103" height="77" alt="Captura de tela 2026-11-27 193005" src="https://github.com/user-attachments/assets/39440ecd-4f26-4e7c-97c9-a47467fe40d3" />

A estrutura Main cria a barra lateral, a principal forma de navegação entre as páginas, o leve filtro escuro sobre a tela fora da menu de navegação e o botão flutuante que contém o menu lateral com os botões de navegação vindos do JSON.

# Parte Técnica

O arquivo `main.dart` atua como o ponto de entrada da aplicação e o central da interface de toda a aplicação. Esse arquivo é responsável por inicializar o sistema, aplicar as configurações globais e gerenciar a troca de telas sem a necessidade de recarregar a aplicação.

### 1. Inicialização e Tema Global (`MyApp`)
A função `main()` chama o `runApp()`, que inicializa o widget `MyApp`. Este widget é um `StatelessWidget` (pois suas configurações não se alteram durante a execução) e configura o `MaterialApp`. 
Neste bloco, são definidas diretrizes globais, como a remoção da faixa de debug (`debugShowCheckedModeBanner: false`) e a aplicação da fonte customizada *Press Start 2P* (via pacote `google_fonts`) em toda a interface.

### 2. Gerenciamento de Estado (`_MyHomePageState`)
A parte central da lógica da aplicação reside no `StatefulWidget` `MyHomePage`. O estado (State) gerencia três variáveis principais:

*   `_dadosMenu` (Future): Armazena a promessa de carregamento dos dados do menu lateral.

*   `menuAberto` (bool): Controla a visibilidade do menu lateral e do fundo escurecido.

*   `paginaSelecionada` (String?): Armazena a chave de identificação da página atual, iniciando como nula.

**Otimização de Recursos (`initState`):**
A variável `_dadosMenu` é inicializada dentro do método `initState()`. Esta abordagem assegura que os dados do arquivo JSON (botões e ícones) sejam processados apenas uma vez na inicialização do aplicativo. Isso evita que o sistema releia o arquivo toda vez que um `setState` for acionado (por exemplo, ao abrir ou fechar o menu).

### 3. Construção do Menu Lateral (`construirBarraLateral`)
Esta função monta o menu retrátil, aplicando as cores de fundo (`Color.fromARGB(255, 184, 144, 153)`) e borda (`Color.fromARGB(255, 247, 249, 194)`).

*   A estrutura utiliza um `FutureBuilder` atrelado ao `_dadosMenu`.

*   Durante o carregamento, é exibido um `CircularProgressIndicator`. Caso ocorra falha ou os dados estejam vazios, mensagens de erro pré-definidas são renderizadas.

*   Após o carregamento, a lista de botões é iterada (via `.map()`), invocando a função `construirBotao` (localizada na pasta `construtores`).

*   O menu é envolvido por um `SingleChildScrollView`, permitindo rolagem vertical caso a lista ultrapasse a altura da tela.

*   O callback do botão executa um `setState` que atualiza a `paginaSelecionada` com o valor estipulado no JSON e define `menuAberto` como `false`, fechando o menu automaticamente.

### 4. Roteamento de Telas (`construirConteudo`)
Esta função gerencia a renderização da tela atual. A lógica verifica o valor da variável `paginaSelecionada` por meio de uma corrente de operadores ternários (`condição ? verdadeiro : falso`).

*   Caso o valor corresponda a `'inicio'`, a classe `PaginaInicio()` é instanciada. O mesmo ocorre para `'jogo'`, `'galeria'`, `'curiosidades'`, `'creditos'`, `'empresa'` e `'trailer'`.

*   Todo o conteúdo é envolto por um `Container` com decoração `LinearGradient` (cor `Color.fromRGBO(230, 132, 155, 1)`), garantindo que o fundo seja padronizado em todas as telas. Caso nenhuma página corresponda, um `SizedBox.shrink()` é exibido para manter a tela limpa.

### 5. Montagem de Camadas (`build` e `Stack`)
O método `build` retorna um `Scaffold` cujo corpo é um `Stack`. O `Stack` permite a sobreposição de widgets, operando em camadas de trás para frente:

1.  **Camada Base:** `construirConteudo()`, preenchendo toda a tela via `Positioned.fill`.

2.  **Camada Intermediária (Overlay):** Um `GestureDetector` com fundo semitransparente (`Colors.black54`). Renderizado apenas se `menuAberto` for verdadeiro. O toque nesta área executa um `setState` para fechar o menu.

3.  **Camada do Menu:** `construirBarraLateral()`, ancorado à esquerda (`left: 0`), renderizado apenas quando o menu está aberto.

4.  **Camada Flutuante:** O botão hambúrguer, ancorado no topo esquerdo (`left: 12, top: 12`), visível apenas quando o menu está fechado. Possui uma decoração própria (`Color.fromARGB(255, 164, 175, 122)`) e um callback que altera `menuAberto` para verdadeiro.

---

## Tabela de Funções e Componentes

| Nome da Função / Componente | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- |
| `main()` | Função | Ponto de entrada do Dart; inicializa a aplicação chamando `runApp`. |
| `MyApp` | Classe (StatelessWidget) | Configura o `MaterialApp`, o tema global e a fonte do sistema. |
| `initState()` | Método | Executado uma vez; carrega os dados JSON do menu (`carregarDadosBotoesEIcones`). |
| `construirBarraLateral()` | Função Construtora | Constrói o menu retrátil consumindo os dados do `FutureBuilder` e aplica o callback de navegação. |
| `construirConteudo()` | Função Construtora | Avalia a variável `paginaSelecionada` e retorna a classe da página correspondente (Roteamento). |
| `build()` | Método de Ciclo de Vida | Monta o `Scaffold` e o `Stack` de camadas, posicionando o conteúdo, o overlay, o menu e o botão hambúrguer. |
