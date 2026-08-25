# Instanciar Componentes

Verifica o frame selecionado em busca de elementos que não estão instanciados como componentes da biblioteca, e os substitui por instâncias corretas.

## Fluxo

1. **Inspecionar o frame selecionado** — Use `evaluate_script` com `buildTree` para mapear toda a hierarquia do frame, identificando os tipos de cada nó (FRAME, INSTANCE, TEXT, etc.). Marque claramente quais nós são INSTANCE e quais são FRAME.

2. **Identificar candidatos** — Procure por FRAMEs que parecem ser componentes de UI mas que NÃO são INSTANCE. Sinais de um componente não-instanciado:
   - Nome genérico como "Link", "Button", "Card", "Input", "FAQ", "Accordion", "Form", "Label" mas tipo é FRAME
   - Estrutura interna que imita um componente (ícone + texto, borda + conteúdo, label + input, checkbox + label, etc.)
   - Irmãos que já são instâncias do mesmo componente
   - Padrão repetido (vários frames com estrutura idêntica)

3. **Localizar o componente correspondente na biblioteca habilitada** — Use as estratégias abaixo, priorizando a primeira:

   **a) PRIORIDADE: Buscar via `assistant_component_search` com a library key habilitada:**
   - Use a ferramenta com as library keys visíveis no contexto `[Enabled Libraries: ...]`
   - Busque pelo nome do elemento identificado e variações semânticas (ex: para um campo de texto busque "input", "InputText", "text field"; para checkbox busque "checkbox", "form-checkbox", "check")
   - Esta é a ÚNICA forma confiável de encontrar componentes de bibliotecas externas publicadas
   - Componentes remotos NÃO aparecem no `figma.root` — nunca dependa apenas de `findAll`

   **b) Complementar: Buscar instâncias já existentes no arquivo:**
   - Use `page.findAll(n => n.type === 'INSTANCE')` para ver quais componentes remotos já estão em uso
   - Verifique `mainComponent` e sua `key` para importar via `figma.importComponentSetByKeyAsync(key)`
   - Útil para confirmar que um componente está acessível

   **c) Se nenhuma busca encontrar o componente:**
   - Pergunte ao usuário qual é o nome exato do componente na biblioteca
   - Peça que o usuário instancie um exemplo manualmente para que você possa inspecioná-lo
   - NÃO conclua que o componente não existe sem antes perguntar

4. **Importar e inspecionar o componente** — Após encontrar o componente via `assistant_component_search`:
   - Extraia a key do `assetId` (o hash antes do `/`) 
   - Importe com `figma.importComponentSetByKeyAsync(key)` para ter acesso ao component set
   - Analise `componentPropertyDefinitions` para entender:
     - Propriedades TEXT — quais textos são configuráveis e seus nomes (ex: `Label#249:2`, `Placeholder#257:11`)
     - Variantes VARIANT — estados/estilos disponíveis (ex: State=Default, Type=Primary)
     - Booleanos BOOLEAN — o que pode ser mostrado/ocultado (ex: `Show icon left`, `Show Label`)
     - Instance swaps — ícones ou sub-componentes substituíveis
   - Identifique a variante default correta para o caso de uso (ex: `Text State=Placeholder` para inputs vazios, `State=Default` para checkboxes desmarcados)

5. **Apresentar os achados ao usuário** — Antes de fazer alterações, liste:
   - Quais elementos foram identificados como não-instanciados
   - Qual componente da biblioteca corresponde a cada um (nome + biblioteca)
   - Qual variante será usada
   - Quais propriedades serão configuradas com o conteúdo existente
   
   Peça confirmação antes de prosseguir.

6. **Substituir por instâncias** — Para cada elemento identificado:
   - Obtenha a variante correta do component set importado (busque pelo id no array de children)
   - Crie instância com `variantComponent.createInstance()`
   - Configure propriedades via `setProperties()` preservando o texto original
   - Ajuste a largura para corresponder ao layout do container com `instance.resize(width, instance.height)`
   - Insira na mesma posição no parent com `container.insertChild(idx, instance)`
   - Remova o frame antigo
   - Se o componente já inclui label (como `form-checkbox`), remova também nodes de label separados que ficaram órfãos
   - Faça screenshot do container para verificar o resultado

## Importando componentes por key

Para importar um component set da biblioteca externa:

```javascript
// A key vem do assetId retornado pelo assistant_component_search
// Formato: "StateGroupId:KEY/nodeId" — extraia a KEY (hash)
const componentSet = await figma.importComponentSetByKeyAsync("hash_key_aqui");

// Acesse variantes pelo nome
const defaultVariant = componentSet.children.find(c => c.name.includes("State=Default"));

// Crie instância
const instance = defaultVariant.createInstance();
instance.setProperties({ "Label#326:0": "Meu texto" });