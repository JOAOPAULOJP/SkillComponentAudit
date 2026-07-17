# Icon Audit

Primeira skill para Design System utilizando Codex + Figma MCP.

## Objetivo

Auditar o componente atualmente selecionado no Figma para identificar como os ícones foram implementados.

Esta primeira versão apenas analisa o componente e gera um relatório. Nenhuma alteração é realizada.

## O que a skill verifica

- Se existe um componente selecionado.
- Se existem instâncias do componente `Icon`.
- Se existem textos utilizando Material Symbols.
- Quantidade de ícones encontrados.
- Propriedades relacionadas aos ícones.
- Recomendações de padronização, quando aplicável.

## O que a skill NÃO faz

- Não modifica componentes.
- Não cria propriedades.
- Não remove instâncias.
- Não publica componentes.
- Não altera Auto Layout ou Variáveis.

## Como executar

1. Abra o projeto no Visual Studio Code.
2. Abra o Codex utilizando esta pasta como contexto.
3. Conecte o Codex ao Figma através do MCP.
4. Selecione um componente no Figma.
5. Solicite:

```
Execute a skill Icon Audit no componente selecionado.
```

## Resultado esperado

A skill retorna um relatório contendo:

- Nome do componente.
- Estrutura encontrada.
- Tipo de implementação dos ícones.
- Propriedades identificadas.
- Recomendações, quando existirem.