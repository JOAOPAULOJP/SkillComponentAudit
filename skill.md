# Icon Audit

## Objetivo

Auditar a implementação de ícones do componente atualmente selecionado no Figma utilizando o Figma MCP.

Esta skill apenas analisa o componente e gera um relatório.

Nenhuma alteração deve ser realizada no arquivo.

## Escopo

- Analise apenas o componente atualmente selecionado.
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
3. Analise toda a estrutura do componente.
4. Identifique instâncias do componente `Icon`.
5. Identifique textos utilizando a fonte Material Symbols.
6. Identifique propriedades relacionadas aos ícones.
7. Gere um relatório com as informações encontradas.

## Relatório

Apresente o resultado utilizando os tópicos abaixo.

### Informações gerais

- Nome do componente
- Tipo (Component ou Component Set)
- Quantidade de variantes

### Estrutura

- Quantidade de nós
- Componentes instanciados
- Text Layers
- Frames

### Implementação dos ícones

- Componentes Icon encontrados
- Material Symbols encontrados
- Componentes ocultos relacionados a ícones
- Propriedades relacionadas aos ícones

### Resultado

Resumo da implementação encontrada.

### Observações

Liste apenas fatos observados na estrutura do componente.

## Regras

- Nunca faça alterações no componente.
- Nunca assuma informações que não conseguiu verificar.
- Caso não seja possível identificar alguma informação, informe isso no relatório.
- Seja objetivo e técnico.
- Descreva apenas informações que possam ser verificadas na estrutura do componente.
- Não faça recomendações de UX ou acessibilidade.
- Não sugira alterações de comportamento.
- Não interprete placeholders ou nomes de texto sem evidências.
- Caso encontre inconsistências, apenas descreva o que foi encontrado.