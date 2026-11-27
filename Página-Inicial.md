# Parte Visual

<img width="595" height="927" alt="Captura de tela 2026-11-27 191411" src="https://github.com/user-attachments/assets/544e38fc-e04e-4ef3-8709-c320932ad6eb" />

A página inicial contém um texto de boas vindas e introdução junto com cartões com ícones respectivos de cada página e seus nomes.

---

# Parte Técnica

A página inicial foi projetada para ser o cartão de visitas do projeto. Ela utiliza uma estrutura de layout estática, com o conteúdo principal fixado diretamente no código (hardcoded) e um sistema de grade responsiva para os ícones respectivos de cada página do projeto.

### 1. Gerenciamento de Estado e Layout (`PaginaInicio`)
A página é implementada como um `StatefulWidget`. O estado é utilizado exclusivamente para gerenciar o ciclo de vida do `ScrollController` como nas outras páginas.

### 2. Bloco de Boas-Vindas (Card Principal)
O primeiro elemento da `Column` é um `Container` configurado com:

*   **Dimensões:** Largura fixa de 800 pixels (`width: 800`).

*   **Estilização:** Fundo verde-oliva (`Color.fromARGB(255, 107, 109, 34)`) e borda amarela (`Color.fromARGB(255, 247, 249, 194)`).

*   **Conteúdo:** Uma `Column` interna com um título em destaque e um parágrafo de texto introdutório.

*   **Tipografia e Alinhamento:** O texto descritivo utiliza `textAlign: TextAlign.justify`. Esta propriedade distribui o texto uniformemente entre as margens da esquerda e direita.

### 3. Grade de Icons (`Wrap`)
Abaixo do card principal, foi implementado um widget `Wrap` para organizar os sete cartões de ícones. 

*   Diferente de um `Row` ou `Column` fixos, o `Wrap` posiciona os itens horizontalmente e, caso a tela não tenha largura suficiente para acomodar todos (como em dispositivos móveis), ele quebra a linha automaticamente, movendo os itens restantes para a linha de baixo como já explicado nas páginas anteriores.

*   O conteúdo de cada cartão é gerado iterativamente por chamadas diretas à função construtora `_construirCartaoIcone`.

### 4. Função Construtora Local (`_construirCartaoIcone`)
Função privada que recebe dois parâmetros: o ícone (`IconData`) e o título (`String`).

*   A função retorna um `Container` quadrado de 120x120 pixels, com as mesmas cores de fundo e borda do card principal.

*   Internamente, utiliza uma `Column` com `mainAxisAlignment: MainAxisAlignment.center`. Isso garante que o ícone e o texto fiquem perfeitamente centralizados verticalmente dentro do quadrado, independentemente do tamanho do texto.

---

## Tabela de Funções e Componentes

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `PaginaInicio` | `paginas/pagina_inicio.dart` | Classe (StatefulWidget) | Inicializa a tela, gerencia o `ScrollController` e define a estrutura linear. |
| `_construirCartaoIcone()` | `paginas/pagina_inicio.dart` | Função Privada | Monta os quadrados de atalho (120x120) recebendo o ícone e o texto, centralizando o conteúdo internamente. |
| `SingleChildScrollView` | `paginas/pagina_inicio.dart` | Widget de Layout | Permite que o conteúdo role verticalmente, impedindo que o layout quebre em telas menores. |
| `Wrap` | `paginas/pagina_inicio.dart` | Widget de Layout | Cria uma grade responsiva que ajusta os sete cartões de atalho em múltiplas linhas conforme a largura da tela. |