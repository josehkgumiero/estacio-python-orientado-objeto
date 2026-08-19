# Orientação a objetos

Ao final deste módulo, você será capaz de definir os conceitos gerais da orientação a objetos.

# Conceitos e pilares de programação orientada a objetos

A orientação a objetos (OO) é um paradigma essencial na programação moderna, centrado na organização de software em torno de objetos, que são instâncias de classes. Esse método oferece uma abordagem mais intuitiva e eficiente para resolver problemas complexos. Neste conteúdo, exploraremos os pilares fundamentais da orientação a objetos: objetos, atributos e operações.

#  Pilares da orientação a objetos

A POO foi considerada uma revolução na programação, pois mudou completamente a estruturação dos programas de computador. Essa mudança se estendeu inclusive para os modelos de análise do mundo real e, em seguida, para a implementação dos respectivos modelos nas linguagens de programação orientadas a objetos.

# Conforme apresentam Rumbaugh e demais autores (1994):

A tecnologia baseada em objetos é mais do que apenas uma forma de programar. Ela é mais importante como um modo de pensar em um problema de forma abstrata, utilizando conceitos do mundo real, e não ideias computacionais.

Muitas vezes, analisamos um problema do mundo real pensando no projeto, que, por sua vez, é influenciado por ideias sobre codificação. Tais ideias também são fortemente influenciadas pelas linguagens de programação disponíveis.

A abordagem baseada em objetos permite que os mesmos conceitos e a mesma notação sejam usados durante todo o processo de desenvolvimento de software, ou seja, não existem conceitos de análise de projetos diferentes daqueles relativos à implementação dos projetos.

A abordagem baseada em objetos procura refletir os problemas do mundo real por meio da interação de objetos modelados computacionalmente. Portanto, o desenvolvedor do software não necessita realizar traduções para outra notação em cada etapa do desenvolvimento de um projeto de software (Costa, 2015).

POO

O software é organizado como uma coleção de objetos separados que incorpora a estrutura e o comportamento dos dados.

Programação convencional

A estrutura e o comportamento dos dados têm pouca vinculação entre si.

# Objetos
Um objeto é a representação computacional de um elemento ou processo do mundo real. Cada objeto possui suas características (informações) e uma série de operações (comportamento) que altera as suas características (estado do objeto).

Todo o processamento das linguagens de programação orientadas a objetos se baseia no armazenamento e na manipulação das informações (estados). São exemplos de objetos do mundo real e computacional: aluno, professor, livro, empréstimo e locação (Costa, 2015).

Durante a etapa de levantamento dos objetos, deve-se analisar apenas os objetos relevantes (abstrair) com as respectivas características mais importantes para o problema a ser resolvido.

As características de uma pessoa para um sistema acadêmico podem ser a formação ou o nome do pai e o da mãe, enquanto as de um indivíduo, para o sistema de controle de uma academia, são a altura e o peso.

# Atributos

São propriedades do mundo real que descrevem um objeto. Cada objeto possui as respectivas propriedades desse mundo, as quais, por sua vez, possuem valores. A orientação a objetos define as propriedades como atributos. Já o conjunto de valores dos atributos de um objeto define o seu estado naquele momento (Rumbaugh, 1994).

# Operações
Uma operação é uma função ou transformação que pode ser aplicada a objetos ou dados pertencentes a um objeto.

Todo objeto possui um conjunto de operações, as quais, aliás, podem ser chamadas por outros objetos com o propósito de colaborarem entre si. Esse conjunto de operações é conhecido como interface.

A única forma de colaboração entre os objetos é por meio das suas respectivas interfaces (Farinelli, 2020). Utilizando o exemplo dos atributos das duas mulheres, podemos alterar o nome, a idade e o peso da pessoa graças a um conjunto de operações. Desse modo, essas operações normalmente alteram o estado do objeto.

# O desenvolvimento de um sistema orientado a objetos consiste em realizar um mapeamento da seguinte maneira.

Objeto no mundo real
• Características
• Comportamento

Objeto computacional
• Atributos
• Operações

Basicamente, deve-se analisar o mundo real e identificar quais objetos precisam fazer parte da solução do problema. Para cada objeto identificado, levantam-se os atributos, que descrevem as propriedades dos objetos, e as operações, que podem ser executadas sobre tais objetos.

# O conceito de classe
A classe é o alicerce da programação orientada a objetos, funcionando como um molde para criar objetos. Ela define atributos (dados) e métodos (comportamentos) que os objetos derivados dela possuirão. Compreender o conceito de classe é essencial para aproveitar todo o potencial da orientação a objetos em seus projetos de software.

A classe descreve as características e os comportamentos de um conjunto de objetos. De acordo com a estratégia de classificação, cada objeto pertence a uma única classe e possui os atributos e as operações definidos na classe.

Durante a execução de um programa orientado a objetos, são instanciados os objetos a partir da classe. Assim, um objeto é chamado de instância de sua classe.

A classe é o bloco básico para a construção de programas orientados a objetos (OO), aponta Costa (2015).

Comentário: Cada nome de atributo é único dentro de uma classe; no entanto, essa premissa não é verdadeira quando se consideram todas as classes. Por exemplo, as classes Pessoa e Empresa podem ter um atributo comum chamado de Endereço.

Com base nas informações da imagem Atributos de objetos da pessoa 1, uma classe Pessoa deve ser definida com os atributos Nome, Idade, Peso e Altura. A partir da classe Pessoa, pode-se instanciar uma quantidade ilimitada de objetos contendo os mesmos atributos. Os objetos de uma classe sempre compartilham o conjunto de operações que atuam sobre seus dados, alterando o estado do objeto. Observe na imagem a comunicação entre objetos diferentes.

Um programa orientado a objetos consiste basicamente em um conjunto de objetos que colaboram entre si por meio de uma troca de mensagens para a solução de um problema computacional. Cada troca significa a chamada de uma operação feita pelo objeto receptor da mensagem (Costa, 2015).

# O conceito de encapsulamento
O encapsulamento refere-se à ideia de ocultar a implementação interna de uma classe ou objeto e fornecer apenas uma interface externa para interagir com ele. Em Python, o encapsulamento é alcançado por meio do uso de modificadores de acesso, como public, protected e private. Compreender esse conceito é crucial para desenvolver sistemas robustos e escaláveis, além de facilitar a manutenção e a reutilização de código.

O conceito de encapsulamento consiste na separação dos aspectos externos (operações) de um objeto acessíveis a outros objetos, além de seus detalhes internos de implementação, que ficam ocultos dos demais objetos (Rumbaugh, 1994).

Algumas vezes, o encapsulamento é conhecido como o princípio do ocultamento de informação, pois permite que uma classe encapsule atributos e comportamentos, ocultando os detalhes da implementação. Partindo desse princípio, a interface de comunicação de um objeto deve ser definida a fim de revelar o menos possível sobre o seu funcionamento interno.

Observe o exemplo a seguir.

Imagine que foi desenvolvido um objeto ApresentaçãoMapa pertencente a um aplicativo de entrega móvel, que possui a responsabilidade de apresentar um mapa com o menor caminho entre dois pontos. Porém, o objeto não “sabe” como calcular essa distância. Para resolver o problema, ele precisa colaborar com um objeto Mapa que “saiba” calcular e, portanto, possua essa responsabilidade.

O objeto Mapa implementa essa responsabilidade por meio da operação CalculaMelhorCaminho, cujo resultado é a menor rota entre duas coordenadas geográficas. Utilizando o encapsulamento, o objeto Mapa calcula e retorna o melhor caminho para o objeto ApresentaçãoMapa de maneira transparente, escondendo a complexidade da execução dessa tarefa.

Uma característica importante do encapsulamento é que pode surgir um modo diferente de se calcular o melhor caminho entre dois pontos. Por conta disso, o objeto Mapa deverá mudar o seu comportamento interno para implementar esse novo cálculo. Contudo, essa mudança não afetará o objeto ApresentaçãoMapa, pois a implementação foi realizada isoladamente (encapsulamento) no objeto Mapa sem causar impacto em outros objetos no sistema.

# O conceito de herança e polimorfismo
Herança permite que classes derivadas adquiram atributos e métodos de uma classe base, promovendo reutilização e organização de código. Polimorfismo possibilita que objetos de diferentes classes sejam tratados de forma uniforme, adaptando comportamentos específicos. Juntos, esses conceitos fortalecem a flexibilidade e a extensibilidade na programação orientada a objetos.

# Herança
Na orientação a objetos, a herança é um mecanismo por meio do qual classes compartilham atributos e comportamentos, formando uma hierarquia. Uma classe herdeira recebe as características de outra classe para reimplementá-las ou especializá-las de uma maneira diferente da classe Pai.

Comentário: A herança permite capturar similaridades entre classes, dispondo-as em hierarquias. As similaridades incluem atributos e operações sobre as classes (Farinelli, 2020).

Comentário: A herança permite a reutilização de código em larga escala, pois possibilita que se herde todo o código já implementado na classe Pai e se adicione apenas o código específico para as novas funcionalidades implementadas pela classe Filha.

A evolução dos sistemas orientados a objetos também é facilitada, uma vez que, caso surja uma classe nova com atributos e/ou operações comuns a outra, basta inseri-la na hierarquia, acelerando a implementação.

# Herança simples
A herança é considerada simples quando uma classe herda as características existentes apenas de uma superclasse. A imagem a seguir apresenta uma superclasse Pessoa, que possui os atributos CPF, RG, Nome e Endereço. Em seguida, a classe Professor precisa herdar os atributos dessa superclasse, além de adicionar atributos específicos do contexto da classe Professor, como titularidade e salário.

Considerando um sistema acadêmico, a classe Aluno também se encaixaria na hierarquia acima, tornando-se uma subclasse de Pessoa. Entretanto, ela precisaria de outros atributos associados a seu contexto, como curso e Anoprevformatura.

# Herança múltipla
A herança é considerada múltipla quando uma classe herda características de duas ou mais superclasses. Por exemplo, no caso do sistema acadêmico, o docente também pode desejar realizar outro curso de graduação na mesma instituição em que trabalha.

Ele, portanto, possuirá os atributos da classe Professor e os da classe Aluno. Além disso, também haverá um atributo DescontoProfessor, que será obtido apenas quando houver a associação de professor e aluno com a universidade.

Para adaptar essa situação no mundo real, deve ser criada uma modelagem de classes. Uma nova subclasse ProfessorAluno precisa ser adicionada, herdando atributos e operações das classes Professor e Aluno. Isso configura uma herança múltipla. Essa nova subclasse deverá ter o atributo DescontoProfessor, que faz sentido apenas para essa classe.

# Polimorfismo
O polimorfismo é a capacidade de haver o mesmo comportamento diferente em classes diferentes. Uma mesma mensagem será executada de maneira diversa, dependendo do objeto receptor. O polimorfismo acontece quando reimplementamos um método nas subclasses de uma herança (Farinelli, 2020).

