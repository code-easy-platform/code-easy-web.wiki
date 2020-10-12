### Introdução

A Extension deverá ser um aplicativo desktop responsável por realizar a comunicação entre a aplicação web e a maquina física, onde deve estar instalado o nodejs. Este app não terá interface, mas terá uma integração com express para permitir as conexões com a camada de front que estará sendo executada no navegador web.   

### Como é usado

Você deve instalar este aplicativo na sua máquina e executá-lo. Depois, ao abrir a aplicação web ela irá se conectar automaticamente na extension, permitindo assim que faça builds e rode seus projetos de forma local.

### Como funciona

A aplicação web vai gerar toda a estrutura em formato JSON, a extension vai interpretar este json e converter para código JavaScript que será executado pelo nodejs.





