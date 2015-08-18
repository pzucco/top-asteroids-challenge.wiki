
Top Asteroids AI Challenge 


Conteudo:
Sobre Top Asteroids
Regras Campeonato
Regras Gameplay
Regras Técnicas
Manual Gameplay
Manual Técnico
Instruções Python
Instruções Java
Instruções C++
Submissão
Premiação


Sobre Top Asteroids

Jogo de batalha de navas baseado no classico jogo Asteroids para batalha de IAs. Para participar é necessario baixar o pacote do jogo pelos links a seguir:

Download Top Asteroids Mac
Download Top Asteroids Win
Download Top Asteroids Linux (comming soon)

Regras Campeonato

Ocorrerá um campeonato com premiação de um iPad.
Serão rodadas de 8 participantes cada, na qual o vencedor passa pra próxima fase.
O vencedor é o bot que tiver o maior número de KILLs no final de 3 rodadas.
Caso haja empate, rodamos o round novamente até que um vencedor apareça.
A final terá 8 participantes e apenas aquele que tiver o maior número de KILLs no final de 3 rodadas, ganha.

Regras Gameplay

Vence a IA que obtiver mais Kills acumulados durante uma serie de partidas.

Regras Técnicas

* O participante tem a opção de escolher uma das 3 linguagens fornecidas
* O participante pode incluir novos fontes se julgar necessário
* Para participar, o participante deverá enviar todos fontes necessários para compilar seu, bot junto com instruções de como fazer, até a data limite.
O participante será desqualificado se o bot:
* Demorar mais de 30 ticks para responder
* Causar leaks ou exceder a memória (50mb max.)
* Utilizar mais de 2 threads (contando com a principal)
* Inviabilizar o andamento das partidas devido a crashes ou hangs
* Ler ou escrever arquivos
* Manipular prioridade do processo
* Utilizar qualquer tipo de conexão (fora a interface disponibilizada)
* Montar time com outro bot
* Utilizar má fé para adquirir vantagem

Manual Gameplay

O controle da nave é feito por meio dos thrusters. O Main Thruster é mais potente que faz o movemento pra frente e para traz. Os Side Thrusters servem para rotação quando em sentidos alternados e para movimento lateral quando no mesmo sentido. 

O canhão da nave somente atira para frente. Possui 3 niveis de charge, onde quanto mais potente mais rapido. 

    
Constantes Globais

Pode se considerar o movimento da nave como inercial, sem atrito e com colisões elasticas. Nesta tabela estão listados as constantes de gameplay:


Attribute | Value |
:-- | :--: | --:

Attribute |
Update Interval | 0.05 s |
Ship Mass | 1 kg |
Main Thruster Force | 30kg*m/s2 |
Side Thrusters Force (each) | 15 kg*m/s2 |
Side Thruster Offset | 2 m |
Laser charge time per Slot | 0.5 s |
Laser Speed Charge 1 | 25 m/s |
Laser Speed Charge 2 | 50 m/s |
Laser Speed Charge 3 | 75 m/s |
Laser Lifetime | 3 s |
Meteor Speed After Split | 8 m/s |
Meteor Masses | 9 kg, 3 kg, 1 kg |
Meteor Radius | 4 m, 2 m, 1 m |


