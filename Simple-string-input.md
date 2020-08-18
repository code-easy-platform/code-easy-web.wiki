### Introdução

  > Um dos componente mais básico do editor. Permite a digitação de qualquer tipo de texto simples.

### Seu uso

  > Será usado principalmente para casos onde não é necessário edições complexas, servirá principalmente para digitação de nomes e valores que não são dinâmicos.

### Seu funcionamento

  > O componente tem um funcionamento simples, assim como os outros campos edição de texto, número ou seleção. Para configurá-lo corretamente basta na definição da propriedade informar no atributo `value` o valor que será exibido na `input`. Confira as demais propriedades que podem ser passadas ao componente [aqui](https://github.com/code-easy-platform/code-easy-web/wiki/default-props)

### Exemplo

![View only input](https://raw.githubusercontent.com/code-easy-platform/properties-editor/master/docs/components-docs/SimpleStringPropertiesEditor.png)

### Especificações técnicas
  
  * Este componente deve utilizar por padrão o `fieldWrapper` para dar alguns comportamentos extras
  * Deve permitir somente a edição de texto simples
  * Deve permitir a indicação de erro
  * Deve permitir a indicação de warning
  * Deve permitir auto focus se necessário
  * Deve permitir que seja desabilitado