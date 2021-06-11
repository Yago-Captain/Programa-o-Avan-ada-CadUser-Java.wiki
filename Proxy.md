**Proxy**📟<br/>
<div align="center">

**Diagrama de Classe**<br/>
*Estrutura*

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/Diagrama%2002.png)<br/>

</div><br/>

**Código relativo a implementação**<br/>

O objetivo do Proxy é basicamente controlar o acesso a um objeto, e no nosso caso foi utilizado tanto na tela de cadastro para controlar como os dados chegariam ao banco de dados, quanto na tela de login, para controlar quem pode ou não logar no sistema baseado em cadastros prévios.<br/>

O Proxy foi utilizado de duas formas, inicialmente como Proxy de Registro na parte de cadastro, onde nós registramos os dados e conferimos se eles estão de acordo com os requisitos antes de salvar no banco de dados.<br/>

<div align="center">

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/proxy%2001.png)<br/>

</div>

E posteriormente como Proxy de proteção, onde nós utilizamos o proxy para checar se os dados inseridos na página de login existem no banco de dados, impedindo o login caso não exista e completando o login caso existam as informações no banco de dados.<br/>

<div align="center">

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/proxy%2002.png)<br/>

</div>

Classe DAO encontrando e salvando os dados<br/>
<div align="center">

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/proxy%2003.png)<br/>

</div>
<div align="center">

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/proxy%2004.png)<br/>

</div>