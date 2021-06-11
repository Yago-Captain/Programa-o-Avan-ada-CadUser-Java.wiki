**Singleton**📟<br/>

<div align="center">

**Diagrama de Classe**<br/>
*Estrutura*

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/Diagrama%2001.png)<br/>

</div><br/>

**Código relativo a implementação**<br/>

A classe DAO é responsável por possibilitar a conexão da aplicação com o banco de dados, inserir as informações desejadas pelo “Usuario” nas tabelas e outras respectivas funções, como a busca de dados no BD.<br/>

Como se trata de uma conexão com o BD, a mesma deve ter seus atributos inalterados para evitar o comprometimento da conexão. Então, usamos o Singleton, para manter as variáveis da mesma em “private” e “final”, para impedir sua alteração por qualquer outra classe ou objeto.<br/>
<div align="center">

![imagem](https://github.com/Yago-Captain/Programa-o-Avan-ada-CadUser-Java/blob/main/singleton.png)<br/>

</div>







