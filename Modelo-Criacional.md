# Prototype
### Diagrama de Classe
<img src="https://github.com/ricardohitalo/PCD-Project/blob/main/assets/prototype.png">
A clonagem do objeto é feito por meio da implementação do Cloneable, que permite clonar uma instância de um objeto que tem essa função implementada.
``` java
public class Questao implements Cloneable{
    
    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone(); 
    }
    
}
```
No código abaixo, é feito a clonagem de 3 objetos do tipo Questâo.

``` java
public static void main(String[] args) throws CloneNotSupportedException {

        
        //INSTÂNCIA DE OBJETOS TIPO QUESTAO
        Questao qstEasy1 = new Questao("easy");
        Questao qstNormal1 = new Questao("normal");
        Questao qstHard1 = new Questao("hard");

        
        //CLONES DE OBJETOS DO TIPO QUESTAO
        Questao qstEasy2 = (Questao) qstEasy1.clone();
        Questao qstNormal2 = (Questao) qstNormal1.clone();
        Questao qstHard2 = (Questao) qstHard1.clone();
               
    }
```