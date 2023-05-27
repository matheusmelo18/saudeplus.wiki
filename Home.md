Bem-vindo à Wiki do Saúde+!

Aqui será relatado todos os processos e etapas do Projeto Saúde+, da 6a Hackatona da PUCRS.

## Objetivo
Este trabalho visa criar uma plataforma para direcionar pacientes a profissionais da área da saúde adequados para seus problemas, visando reduzir filas de espera e a perda de tempo, tanto dos doutores quanto dos pacientes.

Para fazer isso, decidiu-se utilizar uma Inteligencia Artificial (IA), baseada no modelo da OpenIa, para avaliar uma descrição de sintomas/preocupações relacionadas ao bem-estar relatada pelo usuário (paciente), comparar sintomas com um banco de dados e sugerir diversas opções de médicos especializados próximos.

~~A IA também oferececria uma opção para agendar consultas com clínicas parceiras.~~  (Descartado por motivos de proteção de dados)

A IA também disponibilizaria um código de acesso que o médico poderia utilizar para ler um pré-diagnóstico gerado pela IA, esse seria de acesso exclusivo do médico, a fim de evitar _auto-diagnósticos_ e a busca por tratamentos sem acompanhamento profissional.


## Metodologia


### Front-end
Para o Front-end, foram utilizadas as liguagens de _HTML_, _CSS_ e _JavaScript_. A partir de dicas da monitoria, foram utilizados layouts disponibilizados no site [W3Schools](https://www.w3schools.com/) para a composição de caixas de texto, quadros canvas e scrollbars.

No começo do projeto, com pouco conhecimento na área, tivemos dificuldades em obter progresso neste quesito, tendo forte ajuda de sites (como o mencionado anteriormente) e de monitores altamente capacitados. Nas primeiras 3 horas, aproximadamente, saímos de um site HTML que imprimia "Olá Mundo!" até um visual mais elegante que continha protótipos de botões e caixas de texto onde o diálogo se passava.

Após o ajustar a interface da página, havia finalmente chegado a hora de adicionar funcionalidades aos nossos botões! Para isso, era necessário um simples comando de linha. No entanto, a implementação deste trecho provou-se um obstáculo diante de desenvolvedores de JavaScript com _zero_ conhecimentos prévios. 

Contando com o auxílio dos incríveis monitores e com muita perseverança, conseguimos ultrapassar esta barreira, deixando o caminho mais "limpo" e aproximando-se cada vez mais de um website bem polido.


### Back-end
Para o Back-end, a ideia original era utilizar da linguagem Java a fim de integrar interface, código, banco de dados e a API do ChatGPT em uma solução mais "compacta". Após uma conversa com os monitores, foi optado por trocar a linguagem de programação para Python ao perceber que começar do 0 em Python seria mais rápido do que terminar o que estava sendo feito da outra forma. 
