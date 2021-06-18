# Chain of Resposability

### Diagrama de Classe
<img src="https://github.com/ricardohitalo/PCD-Project/blob/main/assets/chainOfResponsability.png">

O padrão chain of responsability aplicado ao projeto, tem como função passar para a próximo bloco de questões caso o jogador seja aprovado na etapa anterior.

```java
public void play(Bloco bloco){
        int nivel = 0;
        boolean verif;
        System.out.println("\nNome do jogador: ");
        player.setNome(ler.next());
        System.out.println("Responda as Questões: \n");
        switch(nivel){
            case 0:
                if(verif = playQsts(bloco, "easy")){
                    nivel++;
                    bloco = bloco.getProximoNivel();
                }else
                    break;
                
            case 1:
                if(verif = playQsts(bloco, "normal")){
                    nivel++;
                    bloco = bloco.getProximoNivel();
                }else
                    break;
            
            case 2:
                if(verif = playQsts(bloco, "hard"))
				break;              
                
        }
        System.out.println("\nFIM DO JOGO! O jogador " + player.getNome() + " teve um total de " + player.getAcertos() + " acertos e " + player.getErros() + " erros! \n");
    }
```
A verificação do resultado do jogador é feita pela função playQsts. É retornado um valor pra função "play", caso positivo o jogador passa de bloco, se não, o jogador é reprovado.

```java
public boolean playQsts(Bloco bloco, String blocoNome){
        int acertos = 0;
        for(int j = 0; j < bloco.getListQst().size(); j++){         
            System.out.println((j + 1) + "° questão do Bloco " + blocoNome + ": " + bloco.getListQst().get(j).getQst());
            player.setResposta(ler.next());
            if(player.getResposta().equals(bloco.getListQst().get(j).getResposta())){
                acertos += 1;
                player.setAcertos(player.getAcertos() + 1);
                System.out.println("\nRESPOSTA CORRETA!");
            }else{
                player.setErros(player.getErros() + 1);
                System.out.println("\nRESPOSTA ERRADA! R: " + bloco.getListQst().get(j).getResposta());
            }
        }
        if(acertos >= bloco.getQntQst() / 2){
            System.out.println("\nVoçê foi aprovado na etapa " + blocoNome + "! O jogador " + player.getNome() + " teve um total de " + player.getAcertos() + " acertos e " + player.getErros() + " erros! \n");
            return true;           
        }else{
            System.out.println("\nFIM DO JOGO! O jogador " + player.getNome() + " teve um total de " + player.getAcertos() + " acertos e " + player.getErros() + " erros e foi REPROVADO! \n");
            return false;
        }
        
    }
```