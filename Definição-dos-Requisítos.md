# Definição dos Requisítos

<p align="justify"> &emsp;&emsp;
Devido à pandemia que vem assolando o mundo no momento da execução deste projeto, algumas barreiras não previstas inicialmente foram encontradas, afetando tanto a questão de validação das etapas realizadas pela equipe, quanto a execução de pesquisas e testes e obtenção dos dados necessários para isso. 
</p>

<p align="justify"> &emsp;&emsp;
Tendo isto em mente, a equipe traçou duas estratégias iniciais ao qual cumpriria os requisitos técnicos do projeto, como o uso de Machine Learning. A primeira estratégia seria com relação a criação de tags com os texto que eram retirados do TOI, facilitando assim, a hora de preencher o documento com sugestões. 
</p>

<p align="justify"> &emsp;&emsp;
Já a segunda, esta adotada pela equipe como a mais adequada, é responsável pela identificação de fotos de medidores de energia elétrica, as classificando em fotos com boa qualidade e fotos de baixa qualidade ou ruins.
</p>

<p align="justify"> &emsp;&emsp;
Após a decisão de seguir com a identificação de imagens, foi feito o levantamento de requisitos funcionais e não funcionais, para então dar continuidade no desenvolvimento da solução. Estes requisitos são:
</p>


## Requisitos funcionais:

* **RF001:** O app deve conter um formulário com os campos do TOI (Termo de ocorrência de irregularidade)
* **RF002:** Os campos  conter validação (de tipos, campos obrigatórios e opcionais)
* **RF003:** Deve ser possível tirar uma foto para comprovar a descrição da irregularidade
* **RF004:** No formulário é possível validar se a foto é compatível com a de um medidor 
* **RF005:** Os botões e campos da aplicação devem ser grandes a fim facilitar o uso em campo.


## Requisitos não funcionais: 
* **RNF001:** Utilizar algoritmos de machine learning para a verificação da foto e análise de um medidor de energia.
* **RNF002:** O aplicativo precisa funcionar de maneira offline, guardando os arquivos localmente.
* **RNF003:** O aplicativo deve fazer o  upload de todos os arquivos guardados offline assim que houver conectividade.
