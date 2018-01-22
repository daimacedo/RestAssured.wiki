# Automação de API REST utilizando Java e RestAssured

Cada vez mais estamos utilizando API's REST para fazer o meio de campo entre nossas aplicações e o servidor, então porque não automatizar essas tarefas de testes?

Manualmente é possivel realizar testes em APIs REST utilizando o [POSTMAN](https://www.getpostman.com/).

Há também uma [extensão do google chrome](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) que possibilita os testes, mas nem todas as funcionalidades da aplicação estão disponiveis na extensão. (E ela está sendo descontinuada, por isso sugiro que utilize a aplicação)

Há, o POSTMAN também possibilita que os testes de API sejam automatizados, mas a liberdade de criar e gerenciar seus casos de testes é bem mais restrito. Por isso vou mostrar como fazer isso utilizando Java + Junit + RestAssured

No final do post vou colocar alguns links sobre o POSTMAN e um "tutorial" legal deles falando (e mostrando na prática) sobre automação utilizando a ferramenta (Em inglês).

Dito isso, vamos ao que interessa:

A primeira coisa que vamos precisar é configurar o ambiente para desenvolver os testes

Essas são as ferramentas que vamos utilizar:

- [Java JDK 7+](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)
- [IDE Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/oxygen2)
- [Maven](https://maven.apache.org/download.cgi)

Após ter baixado o eclipse e "instalado" o JDK e o Maven, vamos abrir nossa IDE e:

- Criar um novo projeto Maven

File > New > Project > Maven > Maven Project

![https://github.com/daimacedo/TestGifs/blob/master/newProject.gif](fdsafasdf)































Download Postman
https://www.getpostman.com/

Blog Postman
http://blog.getpostman.com

Writing tests in Postman
http://blog.getpostman.com/2017/10/25/writing-tests-in-postman/

