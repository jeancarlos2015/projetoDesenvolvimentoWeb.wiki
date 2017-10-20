## ARQUITETURA

A arquitetura do projeto é o MVC em 5 camadas:
CDP – Componente do Domínio do Problema: Contém as classes que representam o domínio do problema.
CGD – Componente de Gerência a Dados: Contém as classes de persistência do projeto.
CGT – Componente de Gerência de Tarefas: Contém as classes que representam a lógica de negócio.
CCI – Componente de Controle de Iteração: Contém as classes que controlam as requisições feita pelo usuário
	Com o restante dos componentes.

Nesta arquitetura o cliente/consumidor enviará requisições HTTP que vai interagir com o pacote CCI, fazendo troca de informações.


## Histórico
<p textalign="just">
O projeto está ficando muito complexo, pois além de ficar preocupado com a parte de análise, arquitetura do projeto, padrões de projeto, bancos de dados, controlador de versão, Tester do projeto, ambiente para deploy, tenho que ficar atento as métricas de qualidade, configurar ambiente para testar o projeto e fazer o deploy do mesmo. Só na configuração do ambiente demorei o Sprint 0, que por sinal foi bem curto, logo no início das aulas e as três primeiras semanas do Sprint 1 e ainda tenho dificuldade em fazer os teste do projeto com o banco de dados na nuvem e o deploy do mesmo usando as tecnologias que escolhi e os problemas estão relacionados ao apache na versão 7.0. Dada a minha reduzida experiência com configuração de ambiente de teste de integração e entrega contínua, já era de se esperar. O projeto monolítico estava 40% completo, no entanto ao converter a arquitetura do projeto para uma arquitetura orientado a serviços é necessário para cada serviço gerar uma documentação descrevendo a arquitetura do projeto, da persistência, requisitos e etc. Isto acaba tornando todo o processo de construção, teste, integração e entrega do sistema bem desgastante e demorado.
As dificuldades com relação ao deploy do sistema monolítico no HEROKU foram superadas, porém falta resolver a questão do bancos de dados POSTGRES fornecido pela própria plataforma do HEROKU. Ainda estou com dificuldade em fazer o deploy do serviço de controle de usuários no HEROKU, o problema com relação ao apache ainda persisti em relação a web service utilizada no processo de construção do serviço de controle e autenticação de usuários. Tentei fazer o deploy da aplicação chamando o servidor de aplicação Glassfish pelo Java, mas essa situação ainda está para ser resolvida. O meu projeto está no primeiro sprint porém na terceira semana e termina 17 de outubro. Prometir entregar 14 pontos no primeiro sprint. O back-End do serviço foi implementado e está funcionando porém estou gastando tempo tentando fazer o serviço funcionar na nuvem. Para resolver o problema do deploy do serviços do sistema SISTEX foi necessário mudar o ambiente de desenvolvimento, utilizando o Spring Boot Suit, ambiente similar ao eclipse porém integrada com uma framework Spring.
<p>


[Configura todo o documento aqui](https://drive.google.com/file/d/0BwxO0dgfZc8gQkI4Ymp6XzJTOFU/view?usp=sharing)

