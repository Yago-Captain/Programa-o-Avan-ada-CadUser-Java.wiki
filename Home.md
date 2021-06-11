**BEM-VINDO AO WIKI**!!📖
>As páginas a seguir tem como objetivo ajudar a sua fome por conhecimento, ao mesmo tempo em que conhecem um pouco mais sobre o nosso projeto.<br/>
>As informações contidas nessas páginas foram feito por um grupo, reunindo informações dos mais diversos meios até chegar nesse resultado, espero que gostem.<br/>

<div align="center">

**Requisitos do projeto**

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/requisitos.png)<br/>

</div><br/>

_**SUMÁRIO**🔎<br/>_

**Uma breve introdução**🧾

A Aplicação: O Nosso projeto é um cadastro de usuários, é uma aplicação criada com a mentalidade de que possa ser reutilizada para diversos projetos que tenham a necessidade da implementação de algo do tipo.<br/>
Nossa aplicação é totalmente funcional, com tela de cadastros, tela de login, tela de ADM e uma tela logada, onde só pode ser acessada caso o usuário tenha se cadastrado previamente, a integração com o banco de dados foi configurada e é o que nos permite, além do padrão proxy, garantir que apenas usuários pré-cadastrados consigam logar.
Foi um projeto Feito em Java e utilizou os padrões Singleton, Proxy e Command.<br/>

[Singleton](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Singleton): Usamos o Singleton em algumas classes, para manter as variáveis da mesma em private, é um padrão importante, pois assim podemos controlar melhor o que as classes permitem.<br/>

[Proxy](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Proxy): O Proxy foi importante para a parte de login, onde permitimos o acesso, apenas a pessoas previamente cadastradas, sem o proxy não conseguiríamos programar essa parte, pois é exatamente esse padrão que garante a necessidade de um cadastro.<br/>

[Command](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Command): Provavelmente o padrão mais utilizado no projeto, onde ele foi utilizado tanto para salvar as informações no banco de dados quanto para a chamada de telas diferentes, um dos padrões mais importantes utilizados aqui.<br/>



**Padrões usados**:<br/>

[1. Singleton](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Singleton)📁<br/>

[2. Proxy](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Proxy)📁<br/>

[3. Command](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/wiki/Command)📁<br/>



<br/>
>Anotação<br/>
>[20:45] Antonia Vanessa Dias Araujo<br/>
O wiki do git deve conter no MÍNIMO 4 páginas::<br/>

>[20:46] Antonia Vanessa Dias Araujo<br/>

1 pagina  - apresentando a aplicação, os requisitos funcionais e quais os padrões que serão utilizados<br/>
>[20:47] Antonia Vanessa Dias Araujo<br/>
1 página  para apresentar cada um dos padrões utilizados na aplicação individualmente.<br/>

>Cada pagina de apresentação dos padrões deve conter : <br/>
>-a estrutura das entidades classes e objetos e sua relação ( diagrama de classe), com o nome, métodos e atributos usados na aplicação.<br/>
>-a explicação das relações entre as entidades <br/>
>-e o código relativo a implementação do padrão <br/>
>Referencia:https://refactoring.guru/pt-br/design-patterns<br/>
>prazo ate dia 11/06/2021