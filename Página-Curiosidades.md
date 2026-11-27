# Parte Visual

<img width="612" height="935" alt="Captura de tela 2026-11-27 192422" src="https://github.com/user-attachments/assets/4261c06d-11aa-4b7a-a889-e5d32ef4701e" />

A página de curiosidades contém 10 curiosidades sobre as inspirações para o projeto e suas fontes, curiosidades gerais envolvendo o desenvolvimento do projeto, easter eggs e fatos humorosos.

# Parte Técnica

A tela de Curiosidades é composta por uma estrutura simples, contendo cartões suficientes para armazenar textos pequenos.

### 1. Estrutura de Dados (Modelo e Dados)

*   **Modelo (`curiosidade.dart`):** Define a planta baixa do objeto. A classe `Curiosidade` exige duas propriedades obrigatórias: `titulo` (String) e `texto` (String).

*   **Dados (`curiosidades.dart`):** Contém a lista `const List<Curiosidade>` com os 10 fatos hardcoded. A natureza `const` garante que essa lista seja compilada junto com o aplicativo, consumindo zero processamento extra em tempo de execução.

### 2. Builder de Componentes (`construirCardCuriosidade`)
Localizada na pasta `construtores`, esta função recebe um objeto do modelo `Curiosidade` e retorna a interface visual final.

*   **Estilização:** Aplica um `Container` com largura fixa de 600 pixels (evitando linhas de texto excessivamente longas em telas grandes), fundo verde-oliva (`Color.fromARGB(255, 107, 109, 34)`) e borda amarela clara.

*   **Legibilidade:** O texto interno utiliza `CrossAxisAlignment.start` para alinhamento à esquerda e a propriedade `height: 1.5` para aumentar o espaçamento entre as linhas (leading), otimizando a leitura.

### 3. Gerenciamento de Estado e Layout (`PaginaCuriosidades`)
A página é um `StatefulWidget`. Esse estado nessa página é utilizado exclusivamente para gerenciar o ciclo de vida do `ScrollController` criado no `initState` e destruído no `dispose`, garantindo que ele role a página sempre que o usuário interaja com ele.

1.  **Estrutura de Rolagem:** O widget `Scrollbar` envolve um `SingleChildScrollView`, permitindo que a tela role verticalmente caso a lista de curiosidades ultrapasse a altura do navegador.

2.  **Título:** Um `Text` simples com o cabeçalho "CURIOSIDADES".

3.  **Introdução de Conteúdo (Spread Operator):** O bloco central da página utiliza a seguinte sintaxe:
    ```dart
    ...curiosidades.map(construirCardCuriosidade)

# Tabela de Funções e Componentes

| Nome do Componente / Função | Arquivo | Tipo | Descrição da Funcionalidade |
| :--- | :--- | :--- | :--- |
| `Curiosidade` | `modelos/curiosidade.dart` | Classe (Modelo) | Define a estrutura obrigatória (título e texto) para cada fato. |
| `curiosidades` | `dados/curiosidades.dart` | Lista Constante | Armazena os dados reais dos fatos listados na tela. |
| `construirCardCuriosidade()` | `construtores/construir_curiosidade.dart` | Função Construtora | Recebe um objeto `Curiosidade` e monta o Container estilizado com as cores e tipografia definidas. |
| `PaginaCuriosidades` | `paginas/pagina_curiosidades.dart` | Classe (StatefulWidget) | Gerencia o estado do `ScrollController` e administra o layout da tela. |
| `.map()` + `...` (Spread) | `paginas/pagina_curiosidades.dart` | Operador de Sintaxe | Itera sobre a lista de dados, converte em widgets e os insere individualmente na `Column`. |