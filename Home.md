Automação de API REST utilizando Java e RestAssured

Cada vez mais estamos utilizando API's REST para fazer o meio de campo entre nossas aplicações e o servidor, então porque não automatizar essas tarefas de testes?

Manualmente é possivel realizar testes em APIs REST utilizando o [POSTMAN](https://www.getpostman.com/).

Há também uma [extensão do google chrome](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) que possibilita os testes, mas não tem todas as funcionalidades da aplicação disponiveis e está sendo descontinuada, por isso sugiro que utilize a aplicação e não a extensão. :)

Há, o POSTMAN também possibilita que os testes de API sejam automatizados por lá, mas a liberdade de criar e gerenciar seus casos de testes é bem mais restrito. Por isso vou mostrar como fazer isso utilizando Java + Junit + RestAssured

No final do post vou colocar alguns links sobre o POSTMAN e um "tutorial" legal deles falando (e mostrando na prática) sobre automação utilizando a ferramenta (Em inglês).

Dito isso, vamos ao que interessa:



































Download Postman
https://www.getpostman.com/

Blog Postman
http://blog.getpostman.com

Writing tests in Postman
http://blog.getpostman.com/2017/10/25/writing-tests-in-postman/

