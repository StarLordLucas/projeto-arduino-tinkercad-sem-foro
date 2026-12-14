# projeto-arduino-tinkercad-sem-foro
# semaforo-duplo-arduino

Projeto de simulação de um semáforo duplo sincronizado com Arduino no Tinkercad, desenvolvido como atividade do Curso da Unesp.

## Objetivo do projeto

Simular o funcionamento realista de um cruzamento com semáforo duplo (duas vias de passagem de veículos) utilizando Arduino no Tinkercad, por meio de 6 LEDs nas cores azul (representando o sinal verde/siga), amarelo e vermelho.

A atividade busca compreender o funcionamento de circuitos elétricos, lógica de programação condicional/sequencial e a sincronização de sistemas para segurança no trânsito.

## Funcionamento do semáforo duplo

O circuito utiliza um Arduino Uno, seis LEDs (dois vermelhos, dois amarelos e dois azuis), seis resistores e fios de conexão. 

Para evitar colisões e simular um cruzamento real, os dois lados operam de forma alternada e sincronizada:
* Enquanto a **Via 1** está aberta (LED azul aceso), a **Via 2** permanece fechada (LED vermelho aceso).
* Quando a **Via 1** entra em atenção (LED amarelo aceso), a **Via 2** continua fechada (LED vermelho aceso) até que o ciclo de transição termine.
* Somente após a **Via 1** fechar completamente (LED vermelho aceso) é que a **Via 2** abre (LED azul aceso), repetindo o ciclo inversamente.

## Link do projeto no Tinkercad

https://www.tinkercad.com/things/jksd2trHkqN-semaforo/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fall&sharecode=Ls3ilLtpwXnrWswLfu27MurRjjyNcKtCXmf47ohwC5w 

![Semáforo Duplo com Arduino](<img width="1366" height="544" alt="Semáforo" src="https://github.com/user-attachments/assets/cb5f6f08-7610-4135-b77b-12e1ddf41837" />
)

## Uso na escola

**Ano escolar:** Turma mista do Ensino Médio.

**Componente curricular:** Física / Tecnologia e Robótica.

**Tema:** Circuitos elétricos, lógica de programação, automação e engenharia de tráfego.

**Título da atividade:** Semáforo Duplo com Arduino: sincronização e segurança no cruzamento.

**Resolução de um problema do cotidiano:**

Como a lógica de programação e a automação podem sincronizar fluxos opostos de veículos para evitar acidentes e organizar o trânsito em um cruzamento real?

**Objetivo:**

Compreender a montagem de circuitos elétricos com múltiplos componentes e aplicar o pensamento computacional na programação de sistemas sincronizados, utilizando a simulação de um cruzamento no Tinkercad.

**Desenvolvimento da atividade:**

A atividade será iniciada com uma discussão sobre como funcionam os cruzamentos movimentados e por que um semáforo não pode abrir imediatamente no exato milissegundo em que o outro fica amarelo.

Em seguida, serão apresentados os componentes eletrônicos necessários para duplicar o sistema (placa Arduino, 6 LEDs, 6 resistores e jumpers) e a organização das portas digitais.

Por meio do Tinkercad, os estudantes analisarão e testarão a simulação do semáforo duplo, observando a alternância das cores (vermelho, amarelo e azul) e o tempo de segurança em que o sinal vermelho aguarda a transição completa da via oposta antes de liberar a passagem.

Durante a prática, serão discutidos o papel dos resistores na proteção dos LEDs, a estrutura do código em blocos ou C++ e como pequenos ajustes no tempo (`delay`) impactam a segurança viária.

**Recursos:**

Computador, acesso à internet e plataforma Tinkercad.

**Avaliação:**

A avaliação será contínua e formativa, considerando o engajamento nas discussões, a capacidade de identificar falhas na lógica de sincronização e a compreensão da relação entre o código programado e o comportamento físico dos LEDs.

**Resultados:**

Espera-se que os estudantes do Ensino Médio desenvolvam o raciocínio lógico aplicado à automação, compreendam o funcionamento de circuitos paralelos controlados por microcontroladores e percebam como a tecnologia resolve problemas reais de segurança e mobilidade urbana.
