Bem-vindo à Wiki do Saúde+!

Aqui será relatado todos os processos e etapas do Projeto Saúde+, da 6a Hackatona da PUCRS.

## Objetivo
Este trabalho visa criar uma plataforma para direcionar pacientes a profissionais da área da saúde adequados para seus problemas, visando reduzir filas de espera e a perda de tempo, tanto dos doutores quanto dos pacientes.

Para fazer isso, decidiu-se utilizar uma Inteligencia Artificial (IA), baseada no modelo ChatBot, para avaliar uma descrição de sintomas/preocupações relacionadas ao bem-estar relatada pelo usuário (paciente), comparar sintomas com um banco de dados e sugerir diversas opções de médicos especializados próximos.

~~A IA também oferececria uma opção para agendar consultas com clínicas parceiras.~~ (Descartado por motivos de proteção de dados)

A IA também disponibilizaria um código de acesso que o médico poderia utilizar para ler um pré-diagnóstico gerado pela IA, esse seria de acesso exclusivo do médico, a fim de evitar _auto-diagnósticos_ e a busca por tratamentos sem acompanhamento profissional.


## Metodologia


### Front-end
Para o Front-end, foram utilizadas as liguagens de _HTML_, _CSS_ e _TypeScript_. A partir de dicas da monitoria, foram utilizados layouts disponibilizados no site [W3Schools](https://www.w3schools.com/) para a composição de caixas de texto, quadros canvas e scrollbars.

### Back-end
Para o Back-end, foi utilizada a linguagem Java, por motivos de familiaridade. A partir das dicas do blog 'Blah blah' foi adicionada a  API do OpenAI, para a utilização do ChatGPT como IA deste projeto.

A ideia original para a confecção do projeto era utilizar da linguagem Java a fim de integrar interface, código, banco de dados e a API do ChatGPT em uma solução mais "compacta". Após uma conversa com os monitores, foi optado por trocar parcialmente a linguagem de programação para Python ao perceber que começar do 0 em Python seria mais rápido do que terminar o que estava sendo feito da outra forma. 
