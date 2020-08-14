### Introdução

  > Este componente será um recurso a mais presente nesse componente de edição de propriedades.

### Seu uso

  > Seu principal será para exibição de valores ao usuário, valores este que não desejamos que sejam alterados pelo mesmo.

### Exemplo

![View only input](https://raw.githubusercontent.com/code-easy-platform/properties-editor/master/docs/components-docs/ViewOnlyPropertiesEditor.png)

### Especificações técnicas
  
  * O componente será apenas para visualização de informações
  * O componente deverá estar dentro do componente `FieldWrapper` usado para dar algumas funcionalidades padrões aos campos do editor
  * O componente poderá receber as propriedades booleanas `valueHasError` ou `valueHasWarning`, para isso a label deve está sublinhada em amarelo ou vermelho indicando aviso ou erro de acordo com os atributos recebidos.
  * Para o caso de termos os dois atributos(`valueHasError` e `valueHasWarning`) como `true` a prioridade do componente deverá ser a indicação visual do erro
  * O componente poderá receber uma atributo `value`, para o componente este atributo deve ser:
     * Uma `string`
     * Não pode estar `undefined` ou `null`, deve ter pelo menos um texto vazio `""`



  