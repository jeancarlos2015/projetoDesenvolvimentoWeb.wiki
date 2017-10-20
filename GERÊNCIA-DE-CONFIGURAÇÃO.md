### No Sprint1 (17/09 ~ 17/10): 

<p align="justify">
Estou tendo dificuldade para configurar o ambiente de entrega e integração contínua que é o HEROKU e o TRAVIS-CI, respectivamente. O meu projeto conta com tecnologias como web service java e bancos de dados POSTGRE utilizando NETBEANS. 
A dificuldade com o ambiente de deploy foi superada, o problema com Travis é somente com as dependências dos testes unitários, que por acaso também é o mesmo do HEROKU, porém essas dependências não impendem o deploy e nem o teste do projeto, quando comentadas. O ambiente de desenvolvimento foi alterado, do NETBEANS para Spring Boot Suit, pois infelizmente o Apache 7.0 do heroku tem problemas para carregar a web service Java puro do Netbeans, já no Spring Boot existe uma framework pronta que permite criar aplicações rest e rodá-las no HEROKU sem problemas, porém ainda não descobrir como gerar o arquivo .wsdl utilizado para comunicação(SOAP), por enquanto a forma de comunicação está sendo feita através da url no navegador utilizando requests e parâmetros criados dentro do ambiente Spring.
Quanto ao barramento de serviços especificado para os projetos, utilizarei o KAFKA do Heroku, ainda não sei como implementar isto no projeto, pois estou na fase de implementação dos serviços, quando terminar vou implementar. O tempo de implementação pode demorar, pois a implementação do Kafka tem que ser estudada.
Terminou a Sprint 1 na data de 17/10, ainda estou construindo o primeiro serviço, mas não me desanimei com o atraso por que o serviço de controle de usuário possui a maior quantidade de código a ser escrito, pois ele contém todas as representações de praticamente todas as entidades que interagem com o sistema, como os fornecedores, clientes, funcionários e o controle de acesso de cada de um deles, ao entregar este serviço 40% do sistema será entregue porém ainda não estará funcional. Descobrir que o Kafka é pago, então não será possível usá-lo. O professor indicou o Spring Integration, tal tecnologia será estudada porém ficarei atento a construção do código do Sprint 1.
</p>

### No Sprint2 (18/10 ~ 18/11):


Estou  no Sprint 2, achei que terminaria o primeiro projeto no Sprint 1, infelizmente não foi possível, apareceu vários erros com relação as dependências dos teste unitários utilizando BDD que impedem que o projeto seja compilado.


## METODOLOGIA

<p align="justify">
A gerência de configuração deste projeto começa com uso de uma IDE integrada com um controlador de versão. Em seguida é feito a integração do controlador de versão com um sistema de teste contínuo, este por sua vez vai realizar um bateria de testes em cima de todo o projeto, caso o projeto passe é feito a avaliação da qualidade do código e em seguida é feito o deploy para nuvem.
</p>


## TECNOLOGIA
Integração e Entrega Contínua

<p align="justify">
O  ambiente de desenvolvimento será a IDE Spring Boot Suit / Netbeans, utilizando Java Web como linguagem de programação. O controlador de versão será o GITHUB que por sua vez será integrado com o TRAVIS-CI (Tester Contínuo) que vai fazer toda a parte do Teste contínuo e caso passe a qualidade do código do projeto será avaliada através do SonarQube. O processo de deploy do projeto será feito com o Heroku, mas dependendo da complexidade da sua configuração, a ferramenta pode ser mudada, já que até o presente momento apesar do deploy do projeto está sendo feito nessa plataforma, o comportamento após o deploy não está saindo como o esperado por motivos de configuração.

</p>

[Configura toda a documentação aqui](https://drive.google.com/file/d/0BwxO0dgfZc8gQkI4Ymp6XzJTOFU/view?usp=sharing)

