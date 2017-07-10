### Grupo
* Jean Carlos Penas

# SISTEX - Loja Virtual para compra de marmitex
<p align="justify">
SISTEX é um sistema web que reúne módulos de controle de produtos, funcionários e clientes dando ao cliente a praticidade de poder solicitar o serviço de entrega de marmitas onde estiver através de umas das interfaces WEB do sistema, apenas acessando o site e ao se cadastrar poderá clicar em um prato de sua preferência ou bebida em que deseja comprar e fazer o pedido. A ideia é que após este procedimento, usaremos um serviço para gerar um boleto bancário e o usuário poderá pagar esse boleto online, assim que o boleto for pago, tempo que dura em torno de 30 minutos, o sistema do banco nos notificará através de um de seus serviços, essa notificação será repassada para gestão do estabelecimento que por sua vez cria a ordem de serviço para iniciar a montagem do prato e em seguida fazer a entrega do mesmo.
</p>

## REQUISITOS FUNCIONAIS

1. Controle de pedidos
   * Monitoramento de pedidos.
   * Cadastro, Pesquisa e exclusão.
   * Enviar notificação de entrega. 
2. Controle de funcionários
   * Cadastro, Pesquisa e Exclusão.
3. Controle de clientes
   * Cadastro, Pesquisa e Exclusão.   
4. Controle de produtos
   * Cadastro, Pesquisa e Exclusão.   

## REQUISITOS NÃO-FUNCIONAIS
1. Usabilidade
   * Navegabilidade.   
2. Desempenho
3. Segurança
3. Manutenibilidade
     * O projeto conta com o uso da arquitetura MVC dividido em 5 camadas.
     * O projeto conta com padrões de projeto como dao, fábrica e outros para simplificar e dividir as
       responsabilidades na camada de persistência e tentar seguir a linha das boas práticas de programação.


## CASOS DE USO
<p align="justify">
As cores na figura abaixo contendo os casos de uso possuem significados, os casos de uso com a cor mais clara  
estão passíveis de serem implementados em tempo hábil, podendo a qualquer momento estarem prontos, se já não estiverem prontos. Os casos de uso na cor laranja poderão ser implementados mas tendo em vista o tempo de entrega , e por fim os que possuem a cor roxa serão implementados em algum momento no futuro mas não necessariamente no prazo da entrega.
</p>

![](https://3.bp.blogspot.com/-FGwOnZ_z65k/WTWjXiOjQkI/AAAAAAAAASk/3JrkYEzCU2I_KoEtsmzE9iIrKP-5yqb8ACLcB/s1600/casos%2Bde%2Buso.png)


### DIAGRAMA DE CLASSE

![](https://2.bp.blogspot.com/-bCh8iTZEQDw/WTYMAKhjuUI/AAAAAAAAATU/BY6egdIZWYMR7UpDrffe504RG1KARU1lQCLcB/s1600/diagrama%2Bde%2Bclasse%2Bbasico.png)

## ARQUITETURA DO PROJETO

<p align="justify">
A arquitetura do projeto é o MVC, nela o controle troca informações com o modelo que contém as classes do domínio do problema, a lógica de negócio e as classes responsáveis pela persistência dos dados do sistema. Neste projeto a arquitetura mvc foi divida em 5 camadas para facilitar a manutenção do projeto, a identificação de erros e aumentar a legibilidade do código.

![](https://3.bp.blogspot.com/-7OQVSvNEqe0/WTa3AqEYmVI/AAAAAAAAATo/yyIdrAOEo4AW9dutIkcKfFiq9FHqzLFaACLcB/s1600/arquitetura.png)

</p>

### A Divisão Em 5 Camadas:


![](https://3.bp.blogspot.com/-cAKpNRZ4dkc/WTc0PRBYHrI/AAAAAAAAAT4/zC3_7-gB2goRETyEyzj52nuUTggRAXtwwCLcB/s1600/arquitetura%2B5%2Bcamadas.png)


### DIAGRAMA DE CLASSE DETALHADO ADAPTADO NA DIVISÃO EM 5 CAMADAS

<p align="justify">
A arquitetura que usamos nesse projeto é o MVC, mas para garantir uma boa manutenibilidade resolvi dividir essa arquitetura em uma de 5 camadas e aqui estão elas: CCI (Componente de Controle De Iteração), CDP (Componente do Domínio do Problema), CGD (Componente de Gerência de dados), CIH (Componente de interação Humana) e por fim não menos importante o CGT (Componente de Gerência de tarefas).
</p>
<br>
CDP - Contém todas as classes que representam o domínio do problema.
<br>
CCI - Contém os controladores que vão redirecionar as requisições vindas do cliente.
<br>
CIH - Contém as classes que constroem as páginas web solicitadas pelos controladores.
<br>
CGT - Contém a lógica de negócio.
<br>
CGD - Responsável por persistir os dados do Sistema.
<br>

![](https://1.bp.blogspot.com/-9jJVqHZZZMg/WTW-CiysEdI/AAAAAAAAATA/46UrRWDXAa4tb-LSWe4RNTFmlQ9RP7dBACLcB/s1600/diagrama%2Bclasse.png)



## MODELO RELACIONAL

![](https://1.bp.blogspot.com/-sUaJp76CJzw/WT6nT2JHvnI/AAAAAAAAAWM/DZEXy2P6XYoHXehfmuFwCcz0rlR3NRJ7gCLcB/s1600/modelo%2Bde%2Bdados.png)