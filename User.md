public class **User**

Usuário básico, o atributo _role_ determina qual é o seu papel na comunidade.

## Construtores
**User**(String email, String firstName, String lastName, String role, String password) 
   
    Instancia um objeto User com atributos básicos. Outros atributos relacionais são instanciados, porém vazios.


**User**() 

    Usado pelo EntityManager, que precisa de um construtor vazio por usar o método [Class\<T\>.newInstance()](http://java.sun.com/javase/6/docs/api/java/lang/Class.html#newInstance%28%29)

## Métodos
    
**User** | authenticate(String email, String password)
    
    Verifica os dados do usuário no banco de dados para efetuar o login.