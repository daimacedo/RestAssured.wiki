# Automação de API REST utilizando Java e RestAssured

Cada vez mais estamos utilizando API's REST para fazer o meio de campo entre nossas aplicações e o servidor, então porque não automatizar essas tarefas de testes?

Manualmente é possivel realizar testes em APIs REST utilizando o [POSTMAN](https://www.getpostman.com/).

Há também uma [extensão do google chrome](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) que possibilita os testes, mas nem todas as funcionalidades da aplicação estão disponiveis na extensão. (E ela está sendo descontinuada, por isso sugiro que utilize a aplicação)

Ah, o POSTMAN também possibilita que os testes de API sejam automatizados, mas a liberdade de criar e gerenciar seus casos de testes é bem mais restrito. Por isso vou mostrar como fazer isso utilizando Java + Junit + RestAssured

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

[[https://github.com/daimacedo/TestGifs/blob/master/newProject.gif]]

- Precisamos agora adicionar as dependencias abaixo no nosso arquivo POM.xml

Nota: A última versão de cada dependência pode ser encontrada [AQUI](https://mvnrepository.com/)
```
<dependencies>
	<dependency>
		<groupId>org.hamcrest</groupId>
		<artifactId>hamcrest-all</artifactId>
		<version>1.3</version>
		<scope>test</scope>
	</dependency>
	<dependency>
		<groupId>io.rest-assured</groupId>
		<artifactId>rest-assured</artifactId>
		<version>3.0.6</version>
	</dependency>
	<dependency>
		<groupId>com.github.fge</groupId>
		<artifactId>json-schema-validator</artifactId>
		<version>2.2.6</version>
	</dependency>
	<dependency>
		<groupId>io.rest-assured</groupId>
		<artifactId>json-path</artifactId>
		<version>3.0.6</version>
	</dependency>
	<dependency>
		<groupId>junit</groupId>
		<artifactId>junit</artifactId>
		<version>4.12</version>
		<scope>test</scope>
	</dependency>
</dependencies> 
```
[[https://github.com/daimacedo/TestGifs/blob/master/addDepencdency.gif]]

Agora dentro do package ```br.com.automation.APIRest``` vamos criar uma classe java TestAPI e já realizar alguns ```imports``` que iremos utilizar no decorrer do desenvolvimento

Imports:
```
import static io.restassured.RestAssured.*;
import io.restassured.RestAssured;
import io.restassured.response.Response;
import static org.hamcrest.Matchers.*;
import org.junit.Test;
```
[[https://github.com/daimacedo/TestGifs/blob/master/createClass.gif]]

Para o nosso teste vamos utilizar uma API que o postman disponibiliza [aqui](https://docs.postman-echo.com/).

Automatizaremos uma API de GET, mas nesse mesmo link tem várias outras APIs que podemos utilizar para brincar com os demais métodos HTTP. (GET,POST,PUT,DELETE,etc)

URI: https://postman-echo.com/get?foo1=bar1&foo2=bar2

Algumas premissas são importantes e devemos nos atentar a elas antes de iniciarmos nosso teste:

1- Nosso request será feito através do método GET (Vamos recuperar os recursos existente no servidor)

2- Essa URI possui parametros que são setados logo após o "?", esses parametros são **foo1=bar1&foo2=bar2**, onde "foo1" é nosso primeiro parametro com valor "bar1" e "foo2" é nosso segundo parametro com valor "bar2"

3- Essa URI utiliza protoloco https (Hyper Text Transfer Protocol Secure)


Bem, a primeira coisa que devemos fazer antes de colocar a mão no código é saber qual será o retorno dessa API (response, status http), para isso podemos utilizar o POSTMAN (ou até mesmo acessar a URI através do navegador web padrão), exemplo abaixo:

[[https://github.com/daimacedo/TestGifs/blob/master/getAPI.gif]]

Nessa requisição temos informações importantes que precisaremos utilizar, por exemplo o response e o status code

Status code = 200

Response

```{
  "args": {
    "foo1": "bar1",
    "foo2": "bar2"
  },
  "headers": {
    "host": "postman-echo.com",
    "accept": "*/*",
    "accept-encoding": "gzip, deflate",
    "cache-control": "no-cache",
    "cookie": "sails.sid=s%3AcTbadPltX_A_nHkwTUZ3wENmVScId_mc.R6TqTL5G2sdh5gUAIq%2FeQjXoflW55PF3RjbRHBwtIUA",
    "postman-token": "61898fbb-ae42-477f-a582-a955048ecaca",
    "user-agent": "PostmanRuntime/3.0.11-hotfix.2",
    "x-forwarded-port": "443",
    "x-forwarded-proto": "https"
  },
  "url": "https://postman-echo.com/get?foo1=bar1&foo2=bar2"
}
```

Agora sim vamos por a mão na massa:


A primeira coisas que precisamos fazer no nosso código Java é criar um novo método que vai rodar o nosso teste, então fica dessa forma:

```
        // A anotação @Test é uma tag do Junit que nos possibilita executar o teste e ter o retorno se o teste falhou ou passou
        @Test
	public void Teste() {
	}
```

Depois disso precisamos definir nossa URI base (sem os parâmetros) para poder realizar o GET request

```String uri = "https://postman-echo.com/get"; ```








Download Postman
https://www.getpostman.com/

Blog Postman
http://blog.getpostman.com

Writing tests in Postman
http://blog.getpostman.com/2017/10/25/writing-tests-in-postman/

Rest Status Code
http://www.restapitutorial.com/httpstatuscodes.html
