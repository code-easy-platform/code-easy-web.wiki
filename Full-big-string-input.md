### Introdução

  > Um dos componente básico do editor. Permite a digitação de qualquer tipo de texto com várias linhas. E não tem a exibição de sua label.

### Seu uso

  > Será usado principalmente para casos onde não é necessário edições complexas como em comentários de código por exemplo, servirá principalmente para digitação valores de múltiplas linhas que não são dinâmicos.

### Seu funcionamento

  > O componente tem um funcionamento simples, assim como os outros campos edição de texto, número ou seleção. Para configurá-lo corretamente basta na definição da propriedade informar no atributo `value` o valor que será exibido na `input`. Confira as demais propriedades que podem ser passadas ao componente [aqui](https://github.com/code-easy-platform/code-easy-web/wiki/default-props)

### Exemplo

![View only input](https://raw.githubusercontent.com/code-easy-platform/properties-editor/master/docs/components-docs/FullBigStringPropertiesEditor.png)

### Especificações técnicas
  
  * Deve permitir somente a edição de texto simples de multíplas linhas
  * Deve permitir a indicação de erro
  * Deve permitir a indicação de warning
  * Deve permitir auto focus se necessário
  * Deve permitir que seja desabilitado

### Mais

  > Diferentemente dos outros campos, este não faz uso do `fieldWrapper` já que é totalmente direcionado para a digitação de textos maiores. Todas as propriedades usadas pelo `label` caso sejam definidas, serão ignoradas.