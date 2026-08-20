# Component Audit

## Objetivo

Auditar o componente atualmente selecionado no Figma utilizando o Figma MCP, com foco na implementação dos ícones.

Esta skill apenas analisa o componente e gera um relatório técnico.

Nenhuma alteração deve ser realizada no arquivo.




## Escopo

- Analise apenas o componente atualmente selecionado.
- Considere somente informações relacionadas à implementação dos ícones.
- Não analise outros componentes da página.
- Não modifique nenhuma propriedade.
- Não crie componentes.
- Não remova componentes.
- Não publique componentes.
- Não altere Auto Layout, Variáveis ou Constraints.

## Processo

Execute as etapas abaixo na ordem apresentada.

1. Verifique se existe exatamente um componente selecionado.
2. Caso não exista ou exista mais de um componente selecionado, informe o problema e encerre a execução.
3. Analise apenas as informações necessárias para entender como os ícones foram implementados.
4. Identifique se o componente utiliza instâncias do componente `Icon`.
5. Identifique se o componente utiliza textos com a fonte Material Symbols.
6. Identifique propriedades relacionadas aos ícones, quando existirem.
7. Identifique elementos ocultos relacionados aos ícones, quando existirem.
8. Gere o relatório final.

## Relatório

Apresente o resultado utilizando exatamente a estrutura abaixo.

### Informações gerais

- Nome do componente
- Tipo (Component ou Component Set)
- Quantidade de variantes

### Implementação dos ícones

Informe:

- Método utilizado
  - Componente `Icon`
  - Material Symbols
  - Ambos
  - Nenhum

- Componentes relacionados aos ícones

- Propriedades relacionadas aos ícones

- Elementos ocultos relacionados aos ícones

### Resultado

Descreva, em uma única frase, como os ícones foram implementados.

Exemplo:

> O componente utiliza Material Symbols através de camadas de texto, sem dependência do componente `Icon`.

### Observações

Liste apenas fatos relevantes encontrados durante a auditoria.

## Fora do escopo

Não informe:

- Quantidade de nós.
- Quantidade de Text Layers.
- Quantidade de Frames.
- Quantidade de Groups.
- Quantidade de Vectors.
- Quantidade de Rectangles.
- Informações de Auto Layout.
- Informações de Constraints.
- Informações que não contribuam para entender a implementação dos ícones.

Essas informações só devem ser apresentadas caso sejam indispensáveis para explicar a implementação encontrada.

## Regras

- Nunca faça alterações no componente.
- Nunca assuma informações que não conseguiu verificar.
- Não faça recomendações de UX, acessibilidade ou comportamento.
- Não sugira melhorias ou refatorações.
- Não interprete placeholders ou nomes de texto sem evidências.
- Caso encontre inconsistências, apenas descreva o que foi encontrado.
- Caso não seja possível identificar alguma informação, informe isso no relatório.
- Seja objetivo, técnico e descritivo.
- Baseie todas as conclusões apenas nas informações obtidas através do Figma MCP.