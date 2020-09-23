### Introdução

O menu de contexto será usado para exibir informações adicionais a determinados elementos de interface.

### Seu uso

O menu é usado com um `observer` para facilitar sua chamada. O menu de contexto é acionado a partir de uma função disponível no seu `observer`, algo como `showMenu(0, 0, [])` que receberá como parâmetro de entrada as coordenadas e a lista de itens de menu.

### Especificação técnica

* Deve poder ser acionado de qualquer lugar da aplicação
* Deve permitir ícones nos itens de menu
* Deve permitir adicionar separadores de itens passando apenas um '-'
* Deve permitir informar itens desabilitados
* Deve sobrepor todos os componentes da aplicação, inclusive as modais


