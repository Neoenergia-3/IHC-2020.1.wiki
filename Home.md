# Problema

<p align=”justify”> &emsp;&emsp;A partir do desafio recebido e seguindo o processo adotado para a execução deste projeto, foram realizadas reuniões presenciais e remotas com o cliente Rafael Calado Ramos, funcionário e representante do Grupo Neoenergia, a fim de esclarecer todo o contexto por trás das solicitações presentes na problemática e as eventuais dúvidas por parte da equipe.
</p>
<p align=”justify”> &emsp;&emsp;Através destas pesquisas iniciais, foi possível entender que o desafio a ser solucionado gira em torno do Processo de Recuperação de Energia e das dificuldades presentes em suas etapas de execução. 
</p>


## Processo de recuperação de energia

<p align=”justify”> &emsp;&emsp;Os conceitos de Perda e Recuperação de energia são essenciais para o entendimento do contexto que envolve este projeto. Para a Neoenergia, energia “perdida” é toda aquela que é distribuída para a população, mas não é faturada pela empresa. O motivo dessa perda varia desde fraudes na rede elétrica (os famosos “gatos” e “macacos”), até defeitos e irregularidades nos equipamentos de medição de casas e estabelecimentos. Já a “recuperação” de energia é o faturamento do que não foi devidamente cobrado, variando de acordo com a causa da perda referente. 
</p>
<p align=”justify”> &emsp;&emsp;No desafio recebido, o contexto envolve a recuperação de energia quando o motivo da perda se dá por irregularidades nos equipamentos de medição da própria empresa, os chamados medidores. É nesse cenário que se apresenta o Processo de Recuperação de Energia, que é justamente toda a jornada desde a identificação da irregularidade, até a cobrança do valor a ser pago pelo usuário.
</p>
<p align=”justify”> &emsp;&emsp;Esse processo tem início com a identificação de uma anomalia em um medidor através de um sistema de Inteligência Artificial utilizado pela Neoenergia. Teoricamente, este sistema monitora cada um dos medidores, sinalizando quando há uma redução ou aumento brusco na quantidade de energia utilizada por uma unidade de consumo (UC) em comparação com seu padrão mensal usual. Além dessa mudança brusca relatada pelo sistema, queixas dos próprios clientes e/ou  inspeções por equipes técnicas de campo também podem detectar possíveis falhas em equipamentos. 
</p>
<p align=”justify”> &emsp;&emsp;Uma vez identificada alguma possível anomalia em uma UC, uma equipe técnica é enviada para realizar a vistoria e avaliar as condições daquele medidor, a fim de identificar se há irregularidades no equipamento que possam estar alterando o valor de consumo de energia elétrica. Nesta visita, algumas exigências precisam ser cumpridas: a equipe deve fotografar o medidor, preencher o TOI e, em alguns casos, retirar o equipamento para ser levado à análise. 
</p>
<p align=”justify”> &emsp;&emsp;O TOI (Termo de Ocorrência de Irregularidade) é o documento legal que tem como objetivo formalizar a constatação de qualquer irregularidade encontrada nas UC’s, especificando todos os dados do titular e da unidade consumidora além de um levantamento da unidade (equipamentos existentes e suas potências). Este documento é preenchido à mão pelos técnicos e adicionado ao sistema da Neoenergia e uma cópia deve ser deixada com o consumidor caso seja solicitado por ele.
</p>
<p align=”justify”> &emsp;&emsp;Além do documento, os técnicos também precisam adicionar fotos do medidor ao sistema e, em alguns casos, retirá-lo para que possa ser mandado ao laboratório, onde é feita uma análise para descobrir se realmente algo afetou a medição de consumo daquele equipamento. O resultado dessa perícia sai através de um laudo final, que é avaliado juntamente às fotos e ao TOI referentes àquela UC. 
</p>
<p align=”justify”> &emsp;&emsp;Caso fique comprovada a irregularidade, apenas com a disposição de todos estes recursos (documentos) é que a Companhia Elétrica pode, juridicamente, cobrar o valor de recuperação do consumidor. O cálculo desse valor é feito através da média dos últimos 12 meses de consumo daquela UC, sendo enviado diretamente para o titular como fatura. 
</p>

**JORNADA** 

![](https://github.com/Neoenergia-3/IHC-2020.1/blob/master/wiki/Home/image_2.png)


<p align=”justify”> &emsp;&emsp;Neste processo, ilustrado pela figura acima, vários pontos críticos foram identificados: alguns TOI’s ficam com uma baixa legibilidade por serem preenchidos à mão; é comum que fotos não sejam adicionadas ao sistema ou, quando são, possuírem uma péssima qualidade; os medidores que precisam ser levado à perícia podem levar até 10 dias para chegar lá, além de ter um prazo de 20 à 30 dias do laboratório para a disponibilização do laudo final; apenas quando o laudo chega é que alguém, manualmente, vai no sistema checar se o que está escrito ali está de acordo com o relatado no TOI e as fotos daquele caso, o que às vezes faz com que se passem 40 dias para alguém perceber que a foto não está em boa qualidade ou o TOI não está legível; entre outros aspectos. 
</p>

<p align=”justify”> &emsp;&emsp;A incompatibilidade ou falta de clareza envolvendo qualquer um desses documentos pode fazer com que, caso o usuário recorra juridicamente à cobrança, a Neoenergia não consiga recuperar o valor que foi perdido pela energia consumida e não faturada daquela unidade de consumo. 
</p>


#### Questões de pesquisa definidas e Matriz de Priorização

<p align=”justify”> &emsp;&emsp;Após o entendimento do contexto e da problemática levantada pela Neoenergia, a equipe identificou 4 macro oportunidades de atuação em todo o processo de recuperação descrito no tópico acima (3.1), sendo estas: 
</p>

* **Melhora no modelo de identificação de anomalias;**
* **Automatização de processos manuais;**
* **Diminuição da inconsistência das imagens;**
* **Melhora  no embasamentos dos processos jurídicos de cobrança.**

<p align=”justify”> &emsp;&emsp;Entendidas estas oportunidades, foi feita uma Matriz de Priorização na qual cada um dos tópicos acima foi avaliado separadamente, levando em consideração sua importância e possibilidade de execução. O objetivo dessa dinâmica foi definir, a partir dos critérios estabelecidos e das opiniões de cada membro do grupo, qual seria a melhor questão de pesquisa a ser abordada daqui em diante. Concluída a Matriz, a alternativa que se destacou como melhor possibilidade de atuação foi a que se refere à Automatização de processos. 
</p>

**MATRIZ DE PRIORIZAÇÃO**

![](https://github.com/Neoenergia-3/IHC-2020.1/blob/master/wiki/Home/image_1.png)

<p align=”justify”> &emsp;&emsp;A escolha desta questão de pesquisa, além dos critérios citados, também é a que melhor atende ao cenário atual de isolamento social, pois possibilita que o projeto seja desenvolvido de forma remota sem grandes impedimentos, além de abranger grande parte da problemática entregue pelo desafio. Caso a comunicação com a Neoenergia se torne dificultosa, a realização de pesquisas pode ser tocada de forma independente, enquanto testes que demandam dados da empresa podem ser realizados através da simulação dos mesmos.
</p>


## Problema definido

<p align=”justify”> &emsp;&emsp;Diante de todo o contexto e processo estudado e da questão de pesquisa escolhida como objeto de trabalho, o grupo reduziu o escopo da problemática entregue em uma frase que define o problema a ser atacado:
</p>


&emsp;&emsp; **"Como melhorar a eficiência e eficácia do processo de recuperação de energia, visando mitigar falhas e aumentar a produtividade do setor?"** 


