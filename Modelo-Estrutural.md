# Composite

<img src="https://github.com/ricardohitalo/PCD-Project/blob/main/assets/composite.png">

```java
public abstract class Bloco {
    List<Questao> questoes;
    private Bloco proxNivel;
    
    public void proximoNivel(Bloco proxBloco){
        this.proxNivel = proxBloco;
    }
    
    public Bloco getProximoNivel(){
        return this.proxNivel;
    }
    
    public List <Questao> getListQst(){
        return questoes;
    }
    
    public int getQntQst(){
        return questoes.size();
    }
    
    public Bloco(){
        this.questoes = new ArrayList();
    }
    
    public void addQst(Questao qst){
        this.questoes.add(qst);
    }
    
    public void removeAll(){
        this.questoes.removeAll(questoes);
    }
    
    public void removeQst(Questao qst){
        this.questoes.remove(qst);
    }    
}

public class BlocoEasy extends Bloco{

    @Override
    public void proximoNivel(Bloco proxBloco) {
        super.proximoNivel(proxBloco); //To change body of generated methods, choose Tools | Templates.
    }    
}

public class BlocoNormal extends Bloco{
    
    @Override
    public void proximoNivel(Bloco proxBloco) {
        super.proximoNivel(proxBloco); //To change body of generated methods, choose Tools | Templates.
    }
}

public class BlocoHard extends Bloco{

    @Override
    public void proximoNivel(Bloco proxBloco) {
        super.proximoNivel(proxBloco); //To change body of generated methods, choose Tools | Templates.
    }   
}
```