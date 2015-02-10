public class **App**

Objeto que define um Applet que é indexado pelo _Elastic Search_.

## Construtores
**App**() 

    Usado pelo EntityManager, que precisa de um construtor vazio por usar o método [Class\<T\>.newInstance()](http://java.sun.com/javase/6/docs/api/java/lang/Class.html#newInstance%28%29)

## Métodos
    
**XContentBuilder** | buildXContent()
    
    Instancia um objeto que foi indexado pelo Elastic Search

**void** | buildFromJson(JsonNode json)

    Usa os dados de um JsonNode para preencher os atributos do objeto