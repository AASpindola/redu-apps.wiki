## Downloads

Faça download do arquivo zip deste repositório através deste link: [Download ZIP](https://github.com/AASpindola/redu-apps/archive/master.zip)
Ou então clone o repositório para si: `git clone git@github.com:AASpindola/redu-apps.git`

**Play Framework:**

https://playframework.com/

**Mysql:**

https://www.mysql.com/

**Elastic Search:**

http://elasticsearch.org/

**Java 8:**

http://www.oracle.com/technetwork/java/javase/downloads/index.html

http://openjdk.java.net/

## Arquivo principal de configuração

Na pasta `redu-apps/conf` crie um arquivo `application.conf` seguindo o template, preenchendo os campos vazios.

```
# This is the main configuration file for the application.
# ~~~~~

# Secret key
# ~~~~~
# The secret key is used to secure cryptographics functions.
#
# This must be changed for production, but we recommend not changing it in this file.
#
# See http://www.playframework.com/documentation/latest/ApplicationSecret for more details.
application.secret="your application secret here"

# The application languages
# ~~~~~
application.langs="pt-BR, en"

# Global object class
# ~~~~~
# Define the Global object class for this application.
# Default to Global in the root package.
application.global=bootstrap.Global

# Router
# ~~~~~
# Define the Router object to use for this application.
# This router will be looked up first when the application is starting up,
# so make sure this is the entry point.
# Furthermore, it's assumed your route file is named properly.
# So for an application router like `conf/my.application.Router`,
# you may need to define a router file `my.application.routes`.
# Default to Routes in the root package (and `conf/routes`)
# application.router=my.application.Routes

# Database configuration
# ~~~~~
# You can declare as many datasources as you want.
# By convention, the default datasource is named `default`
#
# You can expose this datasource via JNDI if needed (Useful for JPA)
# db.default.jndiName=DefaultDS

db.default.user=root
db.default.url="jdbc:mysql://localhost/reduapps"
db.default.driver=com.mysql.jdbc.Driver
db.default.password="your password goes here"

db.default.jndiName=DefaultDS
jpa.default=defaultPersistenceUnit

# Evolutions
# ~~~~~
# You can disable evolutions if needed
# evolutionplugin=disabled

# Ebean configuration
# ~~~~~
# You can declare as many Ebean servers as you want.
# By convention, the default server is named `default`
#
# ebean.default="models.*"

# Logger
# ~~~~~
# You can also configure logback (http://logback.qos.ch/),
# by providing an application-logger.xml file in the conf directory.

# Root logger:
logger.root=ERROR

# Logger used by the framework:
logger.play=INFO

# Logger provided to your application:
logger.application=DEBUG

cloudinary {
  cloudname = "your cloud name"
  api {
    key = "your cloud key"
    secret = "your secret"
  }
}

#example: 127.0.0.1:9200
elasticsearch.server="address to the elasticsearch server"

#This is the encryption key used to save the User passwords to your database
encryption.key=""

```

## XML de Persistênca (EntityManager)

Na pasta `redu-apps/conf` crie uma pasta chamada `META-INF`. Dentro do `redu-apps/conf/META-INF` adicionar o arquivo `persistence.xml`.

```
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
             version="2.0">

    <persistence-unit name="defaultPersistenceUnit"
                      transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <non-jta-data-source>DefaultDS</non-jta-data-source>
        <properties>
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect" />
            <property name="hibernate.hbm2ddl.auto" value="update" />
            <property name="hibernate.connection.useUnicode" value="true" />
            <property name="hibernate.connection.characterEncoding" value="utf8mb4" />
        </properties>

    </persistence-unit>
</persistence>

```
## Banco de Dados

É necessário criar um database chamado `reduapps`. Isso pode ser feito através do comando `CREATE DATABASE reduapps` no console do MySQL, após ter logado com o usuário e a senha colocados no `application.conf`. 

## Cloudinary Service

É necessário ter uma conta no serviço do Cloudinary, e informar os dados da conta no `application.conf`. A conta pode ser criada em <http://cloudinary.com/>.

## Elastic Search

É necessário ter o Elastic Search rodando na máquina para executar o projeto. Mais informações podem ser obtidas em <http://www.elasticsearch.org/>.