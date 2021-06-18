# Chain of Resposability

### Diagrama de Classe
<img src="https://github.com/ricardohitalo/PCD-Project/blob/main/assets/chainOfResponsability.png">

O padrão chain of responsability aplicado ao projeto, tem como função passar para a próximo bloco de questões caso o jogador seja aprovado na etapa anterior.

```java
switch(nivel){
            case 0:
                if(verif = playQsts(nivel))
                    nivel++;
                else
                    break;
                
            case 1:
                if(verif = playQsts(nivel))
                    nivel++;
                else
                    break;
            
            case 2:
                if(verif = playQsts(nivel))

                    //System.out.println("\nAnálise de Desempenho: Acertos: " + (player.getAcertos() / 6) * 100 + "%  | Erros: " + (player.getErros() / 6) * 100 + "%\n");
                break;              
                
        }
```
A verificação do resultado do jogador é feita pela função playQsts.

```java
public boolean playQsts(int bloco){
        for(int j = 0; j < blocos.get(bloco).questoes.size(); j++){
            System.out.println((j + 1) + "° questão do Bloco " + (bloco + 1) + ": " + blocos.get(bloco).questoes.get(j).getQst());
            player.setResposta(ler.next());
            if(player.getResposta().equals(blocos.get(bloco).questoes.get(j).getResposta())){
                player.setAcertos(player.getAcertos() + 1);
                System.out.println("\nRESPOSTA CORRETA!");
            }else{
                player.setErros(player.getErros() + 1);
                System.out.println("\nRESPOSTA ERRADA! R: " + blocos.get(bloco).questoes.get(j).getResposta());
            }
        }
        if(player.getAcertos() > blocos.get(bloco).questoes.size() / 2){
            System.out.println("\nVoçê foi aprovado na etapa " + (bloco + 1) + "! O jogador " + player.getNome() + " teve um total de " + player.getAcertos() + " acertos e " + player.getErros() + " erros! \n");
            return true;           
        }else{
            System.out.println("\nFIM DO JOGO! O jogador " + player.getNome() + " teve um total de " + player.getAcertos() + " acertos e " + player.getErros() + " erros e foi REPROVADO! \n");
            return false;
        }
        
    }
```