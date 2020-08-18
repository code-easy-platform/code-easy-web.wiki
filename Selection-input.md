### Introdução

  > Um dos componentes que permite a seleção de alguns valores recebidos como sugestão.

### Seu uso

  > Será usado para casos onde é necessário uma seleção em um determinado grupo de opções. Indicado para seleções que não são dinâmicas.

### Seu funcionamento

  > O componente tem um funcionamento simples, assim como os outros campos edição de texto ou seleção. Para configurá-lo corretamente basta na definição da propriedade informar no atributo `value` o valor que será exibido na `input`, além disso é necessário passar um grupo de sugestões no atributo `suggestions`. Confira as demais propriedades que podem ser passadas ao componente [aqui](https://github.com/code-easy-platform/code-easy-web/wiki/default-props)

### Exemplo

![View only input](https://raw.githubusercontent.com/code-easy-platform/properties-editor/master/docs/components-docs/SelectionPropertiesEditor.png)

### Especificações técnicas
  
  * Este componente deve utilizar por padrão o `fieldWrapper` para dar alguns comportamentos extras
  * Deve permitir somente a seleção de valoers informados no `suggestions`
  * Deve permitir a indicação de erro
  * Deve permitir a indicação de warning
  * Deve permitir auto focus se necessário
  * Deve permitir que seja desabilitado
  * Quando o atributo `value` estiver `undefined` a combo deve exibir o valor fixo `Select` indicando que algum valor deve ser selecionado











