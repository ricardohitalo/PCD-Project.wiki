<img src="https://github.com/ricardohitalo/PCD-Project/blob/main/assets/prototype.png">

```java

public class Questao implements Cloneable{
    private String qst, resposta;
    
    
   
    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone(); 
    }
    
}
```