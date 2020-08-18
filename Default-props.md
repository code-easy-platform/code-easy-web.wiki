### Introdução

  > Por padrão todas as input do editor algumas propriedades que sempre podem ser informadas.

### As propriedades

  * `id` - `string`: _Identificador único da propriedade_
  * `name` - `string`: _Valor que será usado na `label` da input caso o tipo de campo permita uma input_
  * `value` - `any`: _Valor usado na input que será exibida_
  * `group` - `string`: _Valor que é usado para gerar os agrupadores de propriedades, caso não seja informado nenhum valor a propriedade é exibida no topo do editor_
  * `type` - `TypeOfValues`: _Valor é selecionado a partir de um enumerador interno do editor que é exportado  do componente_
  * `propertieType` - `any`: _Atributo é usado principalmente para facilitar a manipulação das propriedades pela plataforma_
  * `fileMaxSize` - `number`: _Valor é usado somente nos campos do tipo `binary` para que seja possível limitar o tamanho dos arquivos que podem ser importados_
  * `information` - `string`: _Valor é usado para exibir uma tooltip ao usuário e informar algo relevante para a propriedade_
  * `focusOnRender` - `boolean`: _Atributo usado para que seja possível o foco automático em alguma input quando a input for exibida na tela_
  * `useOnChange` - `boolean`: _Útil para que seja possível controlar se as mudanças dentro da input será notificada no exato momento da mudança ou no `onBlur` da input. Deixa essa opção sempre que possível como `false` ajuda muito na performance_
  * `nameHasError` - `boolean`: _Pode ser indicado nesse atributo que a label da propriedade em questão tem um erro, dentro do editor a label vai ficar sublinha em vermelho. Esse atributo funciona apenas em campos que tenha label_
  * `valueHasError` - `boolean`: _Pode ser indicado nesse atributo que o value da propriedade em questão tem um erro, dentro do editor a input vai ficar com as bordas em vermelho_
  * `nameHasWarning` - `boolean`: _Pode ser indicado nesse atributo que a label da propriedade em questão tem um warning, dentro do editor a label vai ficar sublinha em amarelo. Esse atributo funciona apenas em campos que tenha label. Caso seja informado o atributo `nameHasError` o erro terá prioridade_
  * `valueHasWarning` - `boolean`: _Pode ser indicado nesse atributo que o value da propriedade em questão tem um warning, dentro do editor a input vai ficar com as bordas em amarelo. Caso seja informado o atributo `valueHasError` o erro terá prioridade_
  * `editNameDisabled` - `boolean`: _Desabilita a edição do campo name, só funciona em casos que o name pode ser editado_
  * `editValueDisabled` - `boolean`: _Desabilita a edição do campo value, só funciona em casos que o value pode ser editado_
  * `suggestions` - `ISuggestion[]`: _Usado para casos que é preciso ter sugestões nos campos, por exemplo, `selections` ou `expressions`_
  * `nameSuggestions` - `ISuggestion[]`: _Usado para casos que é preciso ter sugestões nos campos, por exemplo, `selections` ou `expressions`_
  * `onPickerNameClick` - `Function`: _Executada sempre que o picker ao lado da expression que representa o `name` é clicado_
  * `onPickerValueClick` - `Function`: _Executada sempre que o picker ao lado da expression que representa o `value` é clicado_