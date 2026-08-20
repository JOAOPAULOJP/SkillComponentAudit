---
name: icon-migration
description: Migra ícones legados (prefixo ic_) de um componente selecionado para o componente Icon atual do Design System. Substitui instâncias, preserva layout, cor e variáveis, e gera relatório.
---

# Icon Migration

## Objetivo

Migrar ícones legados de um componente selecionado no Figma para o componente `Icon` atual do Design System.

Esta skill realiza alterações no arquivo. Ela identifica instâncias de componentes legados de ícone, localiza o componente `Icon` correspondente no Design System e executa a substituição.

## Contexto

Os componentes legados de ícone são identificados pelo nome, que sempre começa com `ic_`.

Exemplos de componentes legados:
- `ic_Person`
- `ic_Search`
- `ic_Close`

O componente `Icon` atual do Design System é o substituto correto para todos os ícones legados.

## Escopo

- Trabalhe somente no componente atualmente selecionado.
- Modifique apenas instâncias de ícones legados (`ic_*`).
- Não altere elementos que não estejam relacionados aos ícones legados.
- Não modifique o componente `Icon` do Design System.

## Processo

Execute as etapas abaixo na ordem apresentada.

### Etapa 1 — Validação da seleção

1. Verifique se existe exatamente um componente selecionado (Component ou Component Set).
2. Caso não exista ou exista mais de um, informe o problema e encerre a execução.

### Etapa 2 — Análise do componente

1. Analise a estrutura completa do componente selecionado, incluindo todas as variantes (se for um Component Set).
2. Identifique todas as instâncias cujo nome do componente principal (ou do Component Set pai do componente principal) começa com `ic_`.
3. Para cada instância legada encontrada, registre:
   - ID do nó
   - Nome do componente legado (ex: `ic_Close`)
   - Variante utilizada (ex: `Size=Small`)
   - Nome do ícone representado (extraído do nome, ex: `Close` de `ic_Close`)
   - Posição, tamanho e propriedades de layout relevantes
   - Visibilidade (visível ou oculto)
   - Variante do componente pai em que se encontra
   - **Cor do ícone:** Identifique a cor aplicada ao elemento visual do ícone legado (vetor ou texto). Registre o fill completo, incluindo:
     - Valores RGB e opacidade
     - Variável vinculada (`boundVariables.color`), se houver
     - Se o fill estiver na própria instância (override) ou herdado do componente principal

4. **Estratégia para capturar a cor correta:**
   - Primeiro, verifique os fills dos nós filhos visuais da instância legada (VECTOR, TEXT, GROUP > VECTOR).
   - Se os fills dos filhos forem overrides na instância, registre esses valores.
   - Se não houver override visível nos filhos, verifique se há outros elementos no mesmo nível (ex: texto "Label" ao lado do ícone) que indiquem a cor esperada — ícones frequentemente compartilham a cor do texto adjacente.
   - Registre a fonte da cor encontrada (override direto, herdado do componente, inferido do contexto).

5. Se nenhuma instância legada for encontrada, informe que nenhum ícone legado foi identificado e encerre sem fazer alterações.

### Etapa 3 — Localização do componente Icon

1. Localize o componente `Icon` no Design System (arquivo atual ou bibliotecas habilitadas).
2. Identifique as variantes e propriedades disponíveis do componente `Icon`.
3. Identifique a estrutura interna do componente `Icon` — especificamente, localize o nó de texto (Material Symbols) que renderiza o ícone, pois é nele que a cor será aplicada após a substituição.
4. Para cada ícone legado encontrado, determine qual variante ou configuração do componente `Icon` corresponde ao ícone representado.
5. Se não for possível determinar a correspondência para algum ícone legado, registre o caso para o relatório — não faça substituição por aproximação.

### Etapa 4 — Resumo pré-migração

Antes de realizar qualquer alteração, apresente um resumo contendo:

- Quantidade total de instâncias legadas encontradas
- Lista de substituições planejadas, indicando para cada uma:
  - Componente legado (nome e variante)
  - Componente `Icon` correspondente (nome e variante)
  - Variante do componente pai em que se encontra
  - Cor que será aplicada (valor RGB + variável vinculada, se houver) — **indicando o token de ícone que será usado após o mapeamento**
- Lista de itens que não puderam ser mapeados (se houver), com o motivo

**Aguarde confirmação explícita do usuário antes de prosseguir.**

### Etapa 5 — Execução da migração

Após confirmação do usuário:

1. Para cada instância legada mapeada com sucesso:
   - Registre a posição, tamanho, alinhamento, constraints e propriedades de Auto Layout do nó original.
   - Substitua a instância legada pela instância correspondente do componente `Icon` (via `swapComponent`).
   - Aplique a posição, tamanho, alinhamento, constraints e propriedades de Auto Layout registrados.
   - Preserve a visibilidade original do elemento.
   - **Aplique a cor ao nó de texto do `Icon`:**
     - Localize o nó TEXT (Material Symbols) dentro da nova instância do `Icon`.
     - Carregue a fonte do nó de texto antes de modificar fills (`figma.loadFontAsync`).
     - Identifique a variável de cor original do ícone legado.
     - **Aplique o mapeamento de tokens** (ver seção "Mapeamento de tokens de cor") para converter tokens `color/text/*` em tokens `color/icon/*`.
     - Crie um `SolidPaint` com a cor correspondente.
     - Vincule a variável (já mapeada) ao paint usando `figma.variables.setBoundVariableForPaint(paint, 'color', variable)`.
     - Atribua o paint ao `fills` do nó de texto.
   - Verifique visualmente (screenshot) se o ícone está visível e com a cor correta no contexto do componente.

2. Não altere instâncias que não puderam ser mapeadas.
3. Não altere elementos que não sejam ícones legados.

### Etapa 6 — Validação

1. Verifique se todas as instâncias legadas planejadas foram substituídas.
2. Verifique se não restam instâncias com nome começando em `ic_` no componente (exceto aquelas que não puderam ser mapeadas na Etapa 3).
3. Verifique se os ícones migrados estão visíveis e com a cor correta em cada variante.
4. Capture screenshots das variantes modificadas para verificação visual.

### Etapa 7 — Relatório final

Apresente o relatório com a seguinte estrutura:

#### Resumo

- Componente analisado: [nome]
- Total de instâncias legadas encontradas: [número]
- Total de instâncias migradas com sucesso: [número]
- Total de instâncias não migradas: [número]

#### Substituições realizadas

Para cada substituição:
- Variante do componente pai: [nome da variante]
- Componente legado: [nome e variante]
- Componente Icon: [nome e variante]
- Cor aplicada: [token original → token de ícone aplicado]
- Status: Migrado com sucesso / Falha (com motivo)

#### Itens não migrados

Para cada item não migrado:
- Componente legado: [nome e variante]
- Motivo: [descrição]

#### Observações

Liste apenas fatos relevantes encontrados durante a migração.

## Mapeamento de tokens de cor

Ao aplicar cor no componente `Icon`, **nunca copie diretamente** tokens `color/text/*` do ícone legado. Utilize a tabela de mapeamento abaixo para converter para o token `color/icon/*` equivalente.

### Tabela de mapeamento text → icon

| Token original (text) | Token correto (icon) | Variable ID (icon) |
|---|---|---|
| `color/text/default` (VariableID:5312:16990) | `color/icon/default` | VariableID:12265:1826 |
| `color/text/secondary` (VariableID:5312:16991) | `color/icon/secondary` | VariableID:12265:1828 |
| `color/text/bright` (VariableID:5494:164) | `color/icon/bright` | VariableID:12265:1830 |
| `color/text/link` (VariableID:5742:1518) | `color/icon/primary` | VariableID:12265:1827 |
| `color/text/primary` (VariableID:5944:1592) | `color/icon/primary` | VariableID:12265:1827 |

### Tokens que NÃO devem ser mapeados

Tokens de **feedback** (`color/feedback/*`) devem ser preservados como estão — são os tokens corretos para ícones em contextos de feedback (info, success, warning, danger).

Exemplos de tokens de feedback que devem ser mantidos:
- `color/feedback/feedback/info/softer` (VariableID:5484:214)
- `color/feedback/feedback/success/soft` (VariableID:5457:295)
- `color/feedback/feedback/warning/soft` (VariableID:5692:2285)
- `color/feedback/feedback/danger/soft` (VariableID:5457:298)

### Regra geral

1. Se o token original começa com `color/text/` → mapeie para o equivalente `color/icon/*` usando a tabela acima.
2. Se o token original começa com `color/feedback/` → mantenha como está.
3. Se o token original é de qualquer outro namespace → mantenha como está.
4. Se não houver variável vinculada (cor hardcoded) → aplique a cor RGB diretamente sem variável.

## Referência técnica — Vinculação de variáveis a fills

Para vincular uma variável de cor a um paint (fill ou stroke), use a API `figma.variables.setBoundVariableForPaint`. Não use `node.setBoundVariable('fills', ...)` — isso gera o erro "fills and strokes variable bindings must be set on paints directly".

Padrão correto:

```javascript
// 1. Obter a variável
const variable = await figma.variables.getVariableByIdAsync("VariableID:xxx:yyy");

// 2. Criar o paint base
let paint = figma.util.solidPaint({ r: 0.97, g: 0.98, b: 0.99 });

// 3. Vincular a variável ao paint (retorna novo paint)
paint = figma.variables.setBoundVariableForPaint(paint, "color", variable);

// 4. Aplicar ao nó
textNode.fills = [paint];
```

### Exemplo com mapeamento de token

```javascript
// Mapeamento text → icon
const TOKEN_MAP = {
  "VariableID:5312:16990": "VariableID:12265:1826", // color/text/default → color/icon/default
  "VariableID:5312:16991": "VariableID:12265:1828", // color/text/secondary → color/icon/secondary
  "VariableID:5494:164":   "VariableID:12265:1830", // color/text/bright → color/icon/bright
  "VariableID:5742:1518":  "VariableID:12265:1827", // color/text/link → color/icon/primary
  "VariableID:5944:1592":  "VariableID:12265:1827", // color/text/primary → color/icon/primary
};

// Ao aplicar a cor:
const originalVarId = "VariableID:5312:16990"; // token do legado
const mappedVarId = TOKEN_MAP[originalVarId] || originalVarId; // mapeia ou mantém
const variable = await figma.variables.getVariableByIdAsync(mappedVarId);
let paint = figma.util.solidPaint({ r, g, b });
if (variable) paint = figma.variables.setBoundVariableForPaint(paint, "color", variable);
textNode.fills = [paint];
```

## Regras

- O critério para identificar um ícone legado é exclusivamente o nome do componente (ou do Component Set pai) começar com `ic_`.
- Não substitua componentes que não sejam ícones legados.
- Não assuma correspondência entre ícone legado e componente `Icon` sem evidência concreta (nome do ícone, variante disponível).
- Não modifique o componente `Icon` do Design System.
- Não altere propriedades ou estrutura do componente além do estritamente necessário para a migração.
- Preserve posição, tamanho, alinhamento, Auto Layout, constraints e visibilidade dos elementos substituídos.
- **Sempre preserve a cor original do ícone legado, aplicando o mapeamento de tokens.** Ao encontrar um token `color/text/*`, converta para o token `color/icon/*` equivalente usando a tabela de mapeamento. Tokens de feedback (`color/feedback/*`) devem ser mantidos como estão. Se o ícone legado não tiver override de cor, utilize a cor do texto adjacente (ex: label) como referência — mas ainda assim aplique o mapeamento para o token de ícone correspondente.
- Mantenha o comportamento e as variantes existentes do componente.
- Sempre apresente o resumo pré-migração e aguarde confirmação antes de executar.
- Após a migração, valide o resultado visualmente e gere o relatório.
- Seja objetivo, técnico e descritivo no relatório.
- Caso encontre inconsistências, descreva o que foi encontrado sem fazer correções adicionais.
