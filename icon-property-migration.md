# Icon Property Migration

## Objetivo

Migrar a implementação de ícones do componente atualmente selecionado no Figma, substituindo propriedades do tipo Instance Swap que utilizam ícones legados por uma propriedade `Icon name` utilizando Material Symbols.

Esta skill analisa o componente, apresenta uma prévia da migração, solicita confirmação e, após a confirmação, realiza a alteração.

## Escopo

- Analise apenas o componente atualmente selecionado.
- Identifique Instance Swap Properties utilizadas para representar ícones.
- Considere como ícone legado qualquer componente cujo nome começa com `ic_`.
- Substitua a implementação legada por uma propriedade `Icon name`.
- Utilize Material Symbols para a nova implementação.
- Utilize o token de tipografia `icon/font/font-icon` na camada de texto do ícone.
- Utilize os tokens semânticos de cor apropriados para a implementação do ícone.
- Preserve as propriedades existentes relacionadas à exibição do ícone.
- Preserve variantes, layout, espaçamento e demais propriedades não relacionadas aos ícones.
- Não analise ou modifique outros componentes da página.
- Não modifique o componente compartilhado `Icon`.
- Não modifique o componente Button.
- Não modifique componentes externos ao componente selecionado.

## Processo

Execute as etapas abaixo na ordem apresentada.

1. Verifique se existe exatamente um componente ou Component Set selecionado.
2. Caso não exista ou exista mais de um componente selecionado, informe o problema e encerre a execução.
3. Analise a estrutura do componente e identifique Instance Swap Properties relacionadas a ícones.
4. Para cada Instance Swap encontrada, identifique o componente atualmente utilizado.
5. Considere para migração apenas as Instance Swap cujo componente utilizado tenha nome iniciado por `ic_`.
6. Identifique o nome do ícone legado e determine o Material Symbol correspondente.
7. Identifique propriedades existentes que controlam a exibição do ícone e preserve seu comportamento.
8. Identifique a referência de cor utilizada pela implementação legada e determine o token semântico de cor apropriado para o novo ícone.
9. Apresente uma prévia das alterações que serão realizadas.
10. Aguarde a confirmação do usuário antes de modificar o componente.
11. Após a confirmação, substitua a implementação legada pela propriedade `Icon name` e pela implementação utilizando Material Symbols.
12. Configure a camada de texto do ícone para utilizar o token de tipografia `icon/font/font-icon`.
13. Configure a cor da camada de texto utilizando o token semântico de cor apropriado para o ícone.
14. Preserve a estrutura, variantes, layout, espaçamento e propriedades não relacionadas ao ícone.
15. Após realizar as alterações, valide a nova implementação.
16. Gere o relatório final com as alterações realizadas e eventuais itens que não puderam ser migrados.

## Relatório

Apresente o resultado utilizando os tópicos abaixo.

### Informações gerais

- Nome do componente
- Tipo (Component ou Component Set)
- Quantidade de variantes

### Implementação dos ícones

Informe:

- Instance Swap Properties encontradas
- Ícones legados encontrados
- Propriedades `Icon name` criadas
- Valores de Material Symbols utilizados
- Token de tipografia utilizado
- Tokens de cor utilizados
- Propriedades de visibilidade preservadas

### Resultado

Resuma a migração realizada.

### Observações

Liste apenas fatos relevantes encontrados durante a migração.

Caso algum ícone não possa ser migrado com segurança, informe o motivo.

## Fora do escopo

Não:

- Migre instâncias `ic_` que não estejam relacionadas a uma Instance Swap Property.
- Migre instâncias do novo componente `Icon`.
- Modifique o componente compartilhado `Icon`.
- Modifique o componente Button.
- Altere propriedades não relacionadas aos ícones.
- Altere o comportamento de UX ou interação.
- Crie variantes desnecessariamente.
- Faça alterações em componentes externos ao componente selecionado.

## Regras

- Nunca faça alterações antes da confirmação do usuário.
- Nunca assuma que toda Instance Swap Property representa um ícone.
- O componente utilizado pela Instance Swap deve começar com `ic_` para ser considerado legado.
- Nunca substitua um ícone quando o Material Symbol correspondente não puder ser determinado com segurança.
- Nunca faça uma substituição por aproximação.
- A camada de texto do ícone deve utilizar o token de tipografia `icon/font/font-icon`.
- Não aplique `Material Symbols Sharp` diretamente como configuração fixa de tipografia quando o token `icon/font/font-icon` estiver disponível.
- A cor da camada de texto deve utilizar o token semântico de cor apropriado ao contexto do componente.
- Não preserve automaticamente um token de cor legado quando existir um token semântico de ícone apropriado.
- Preserve as propriedades existentes que controlam a visibilidade do ícone.
- Preserve as variantes existentes.
- Preserve o layout, alinhamento e espaçamento do componente.
- Não modifique elementos que não estejam relacionados à migração do ícone.
- Não modifique componentes externos ao componente selecionado.
- Nunca assuma informações que não conseguiu verificar.
- Caso não seja possível realizar uma migração com segurança, mantenha a implementação original e informe o motivo.
- Seja objetivo, técnico e descritivo.
- Baseie todas as conclusões e alterações nas informações obtidas através do Figma MCP.