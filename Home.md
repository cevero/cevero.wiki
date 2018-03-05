# Projeto CEVERO (Chip multi procEssor for Very Energy efficient aeRospace missiOns) #


Aqui serão relatados os avanços do projeto enquanto a página oficial não fica pronta, até lá links importantes e novas fases do projeto serão relatadas e documentadas neste espaço. Além disso, essa página também servirá como uma introdução à pesquisa.

A ideia do CEVERO é criar um chip que possa ser usado no espaço, mas o projeto e desenvolvimento de um chip é algo extremamente demorado e custoso, e mesmo um chip feito sob encomenda pode ser muito caro também, portanto procuramos alguma arquitetura aberta para desenvolver o projeto. Após algumas tentativas com diversas ferramentas encontramos o RISC-V, que é uma Instruction Set Architecture (ISA), uma ISA é formada por um conjunto de comandos que compõe um processador, então a partir dele seremos capazes de projetar e simular um chip que atenda às necessidades desejadas (aplicações aeroespaciais). 

Para que o chip possa ser usado no espaço é necessário que ele seja energiticamente eficiente (pois a energia é bastante limitada nessas condições, e outros sistemas embarcados precisam ser alimentados também) e que seja tolerante à falhas (o sistema pode sofrer interferência da radiação solar, por exemplo, que pode transmissão ou recepção de informações). Na Universidade Federal do Rio Grande do Norte (UFRN) já existem diversos estudos na área de eficiência energética e iremos aplicar alguns no desenvolvimento do hardware, além disso, vamos desenvolver o hardware de tolerância à falha.

No momento existem diferentes times trabalhando no projeto, cada um responsável por uma área específica, no futuro cada time terá sua própria página para relatar os avanços do projeto. 