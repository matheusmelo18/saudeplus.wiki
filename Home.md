Bem-vindo à Wiki do Saúde+!

Aqui será relatado todos os processos e etapas do Projeto Saúde+, da 6a Hackatona da PUCRS.

### Integrantes
Arthur Antunes de Souza Both - Terceiro semestre de Engenharia de Software
Guilherme da Rosa Bohm - Primeiro semestre de Engenharia de Software
Henrique Ferrsri Knack - Primeiro semestre de Engenharia de Software
Matheus Neto Melo - Primeiro semestre de Sistemas de Informação
Miguel de Oliveira Farias Warken - Terceiro semestre de Ciência da Computação
Stéfano de Paris Carraro - Primeiro semestre de Engenharia de Software

## Objetivo
Este trabalho visa criar uma plataforma para direcionar pacientes a profissionais da área da saúde adequados para seus problemas, visando reduzir filas de espera e a perda de tempo, tanto dos doutores quanto dos pacientes.

Para fazer isso, decidiu-se utilizar uma Inteligencia Artificial (IA), baseada no modelo da OpenIA, para avaliar uma descrição de sintomas/preocupações relacionadas ao bem-estar relatada pelo usuário (paciente), comparar sintomas com uma grande proporção de dados disponíveis na Internet e sugerir diversas opções de médicos especializados próximos.

Com essas ideias, nossa proposta era criar um ambiente virtual acessível, contando com uma inteligência artificial modelo GPT super 3.5 que poderia interpretar os sintomas inseridos e avaliar qual seria o profissional da saúde ideal para lidar com tais questões. Desta forma, hospitais não precisariam gastar leitos com pessoas que seriam redirecionadas, iriam ter menos filas, beneficiando aqueles que realmente precisassem de um atendimento médico mais urgente, e indiretamente, salvando vidas. 

## Metodologia


### Front-end
Para o Front-end, foram utilizadas as liguagens de _HTML_, _CSS_ e _JavaScript_. A partir de dicas da monitoria, foram utilizados layouts disponibilizados no site [W3Schools](https://www.w3schools.com/) para a composição de caixas de texto, quadros canvas e scrollbars.

Antes de mais nada, era necessário definir uma paleta de cores que combinasse com o objetivo de nossa plataforma: auxiliar usuários na orientação correta para uma consulta médica com o profissional especializado na área de acordo com os sintomas fornecidos. Ao final do nosso tempo de discussão, decidimos optar por colorações azuladas, claras e intuitivas, pois na nossa perspectiva este conjunto faz referência à vida, cuidados e medicina em geral.

No começo do projeto, com pouco conhecimento na área, tivemos dificuldades em obter progresso neste quesito, tendo forte ajuda de sites (como o mencionado anteriormente) e de monitores altamente capacitados. Nas primeiras 3 horas, aproximadamente, saímos de um site HTML que imprimia "Olá Mundo!" até um visual mais elegante que continha protótipos de botões e caixas de texto onde o diálogo iria se passar futuramente.

Após o ajustar a interface da página, havia finalmente chegado a hora de adicionar funcionalidades aos nossos botões! Para isso, era necessário um simples comando de linha. No entanto, a implementação deste trecho provou-se um obstáculo diante de desenvolvedores de JavaScript com _zero_ conhecimentos prévios. 

Contando com o auxílio dos incríveis monitores e com muita perseverança, conseguimos ultrapassar esta barreira, deixando o caminho mais "limpo" e aproximando-se cada vez mais de um website bem polido, definindo margens e tamanho de fontes que se adequassem à interface criada.

Por fim, no nosso tempo de sobra (aproximadamente 2 horas), focamos em aperfeiçoar nossa mais nova página de identificação de sintomas e orientação do paciente para se tornar um site elegante, limpo e atraente com suas cores mais leves.

### Back-end
Para o Back-end, a ideia original era utilizar da linguagem Java a fim de integrar interface, código, banco de dados e a API do ChatGPT em uma solução mais "personalizada". No decorrer do desenvolvimento da plataforma em Java, enfrentamos diversas complicações para implementar efetivamente o ChatGPT em nosso programa. 

Após uma conversa e análise da proposta com os monitores, foi optado por trocar a linguagem de programação para Python ao perceber que começar do zero em Python seria bem mais rápido do que terminar o que estava sendo feito da outra forma. Apesar de não tivermos conhecimento algum em Python quando a decisão foi tomada, acreditamos que foi a ideal, pois esta linguagem de programação nos proporcionou formas muito mais eficientes para lidarmos com dados e nos conectar ao ChatGPT, utilizando chaves de API pessoais. Isso significa, que caso esta chave seja detectada em um repositório público, o GitHub deletaria automaticamente esta chave vinculada ao usuário. 

Enquanto havia um grupo de Front-End desenvolvendo os botões e as funcionalidades de nossa interface, o grupo de Back-End enfrentou complicações envolvendo essas chaves de API. A solução que buscamos foi deixar a chave pessoal ativa apenas no repositório local, e uma outra qualquer de modelo no remoto. 

Continuando com a programação da proposta, houve algumas confusões na hora de utilizar os comandos de push, commit e clone, gerando, de alguma forma, duas branches completamente separadas que nunca tinham um ponto em comum. Para solucionarmos este engano, buscamos entender mais de git e também recorremos aos monitores sempre presentes.

O último obstáculo que enfrentamos foi a reta final para terminarmos de fato todo nosso código. Fomos surpreendidos com problemas de tipos de variáveis, que se conflitavam entre o código do Back-End (JSON) que receberia as informações do Front-End (String). Após várias tentativas de solucionar esta questão, buscamos auxílio dos monitores mais uma vez, e entendemos de onde este conflito se originava, concluindo então a confecção de nosso projeto.

