# Orientação a objetos na linguagem Python
Ao final deste módulo, você será capaz de descrever os conceitos básicos da programação orientada a objetos na linguagem Python.

# Classes e objetos 
Em Python, classes e objetos são fundamentais para a programação orientada a objetos. Classes definem a estrutura e o comportamento dos objetos, enquanto objetos são instâncias dessas classes. Este conteúdo abordará como criar e utilizar classes e objetos em Python, proporcionando uma base sólida para desenvolver aplicações robustas e eficientes. Prepare-se para explorar esses conceitos essenciais!

# Definição de classe
Uma classe é uma declaração de tipo que encapsula constantes, variáveis e métodos que realizam a manipulação dos valores dessas variáveis.

Como boa prática, cada classe deve fazer parte de um único arquivo.py para ajudar na estruturação do sistema orientado a objetos em Python. Outra boa prática consiste no nome da classe semelhante ao do arquivo, como, por exemplo, definir no ambiente de desenvolvimento Python a classe Conta. O nome final do arquivo tem de ser Conta.py.

```
class Conta:
    pass
```

Uma classe é definida mediante a utilização da instrução class e de : para indicar o início do bloco de declaração da classe. A palavra reservada pass, por sua vez, indica que a classe será definida posteriormente, servindo apenas para permitir que o interpretador a execute até o final sem erros.

# Construtores e self
A classe Conta foi criada, porém não foram definidos atributos e instanciados objetos para ela. Ambos são uma característica básica dos programas orientados a objetos.

Nas linguagens orientadas a objetos, para se instanciar objetos, é preciso criar os construtores da classe. Em Python, a palavra reservada __init__() serve para a inicialização de classes, como é possível verificar a seguir:

```
class Conta:
    def __init__(self, numero, cpf, nomeTitular, saldo):
        self.numero = numero
        self.cpf = cpf
        self.nomeTitular = nomeTitular
        self.saldo = saldo
```

Diferentemente de outras linguagens de programação orientadas a objetos, o Pyhton constrói os objetos em duas etapas. A primeira etapa é utilizada com a palavra reservada __new__, a qual, em seguida, executa o método __init__.

O __new__ cria a instância e é utilizado para alterar as classes dinamicamente nos casos de sistemas que envolvam metaclasses e frameworks. Após __new__ ser executado, esse método chama o __init__ para a inicialização da classe como seus valores iniciais (Menezes, 2019).

Comentário: Para efeitos de comparação com outras linguagens de programação (e por questões de simplificação), consideraremos o __init__ como o construtor da classe. Portanto, toda vez que instanciarmos objetos da classe conta, o método __init__ será chamado.

Analisando o exemplo, vimos a utilização da palavra self como parâmetro no construtor. Como o objeto já foi instanciado implicitamente pelo __new__, o método __init__ recebe uma referência do objeto instanciado como self.

Analisando o restante do construtor da figura Classe Conta, notamos que o código possui diversos comandos self, o que indica uma referência ao próprio objeto. Por exemplo, o comando self.numero é uma indicação de que o número é um atributo do objeto, ao qual, por sua vez, é atribuído um valor. O restante dos comandos self indica a criação dos atributos cpf, nomeTitular e saldo referentes à classe Conta.

```
class Conta:
    def __init__(self, numero, cpf, nomeTitular, saldo):
        self.numero = numero
        self.cpf = cpf
        self.nomeTitular = nomeTitular
        self.saldo = saldo

def main():
    c1 = Conta(1,1,"Joao",1000) # Objeto sendo instanciado
    print (f"Nome do titular da conta: {c1.nomeTitular}")
    print (f"Número da conta: {c1.numero}")
    print (f"CPF do titular da conta: {c1.cpf}")
    print (f"Saldo da conta: {c1.saldo}")
    

# Quando um script python é executado, a variável reservada
# NAME referente a ele tem valor igual a "__main__".
# Nesse caso, a condição do IF a seguir será TRUE.
# Então o que está no corpo do IF será executado. No caso,
# é um chamado ao método main do script

if __name__ == "__main__": 
    main()
```

É importante ressaltar que, em Python, não é obrigatório ter um método construtor na classe. Isso ocorrerá apenas se for necessária alguma ação na construção do objeto, como a inicialização e/ou a atribuição de valores.

```
class A():
    def f(self):
        print("foo")


def main():
    obj_A = A() # Objeto sendo instanciado
    obj_A.f()

if __name__ == "__main__": 
    main()
```

# Métodos
Toda classe precisa possuir um conjunto de métodos para manipular os atributos e, por consequência, o estado do objeto. Por exemplo, precisamos depositar dinheiro na conta para aumentar o valor da conta corrente.

```
def depositar (self, valor):
     self.saldo += valor
```

No código, foi definido um método depositar, que recebe a própria instância do objeto por meio do self e de um parâmetro valor. O número passado por intermédio do parâmetro será adicionado ao saldo da conta do cliente.

Vamos supor que o estado anterior do objeto representasse o saldo com o valor zero da conta. Após a chamada desse método, passando como parâmetro o valor 300, o estado da conta foi alterado com o novo saldo de 300 reais graças à referência self.

A seguir, observe o novo código.

```
class Conta:
   def __init__(self, numero, cpf, nomeTitular, saldo):
         self.numero = numero
         self.cpf = cpf
         self.nomeTitular = nomeTitular
         self.saldo = saldo

   def depositar(self, valor):
         self.saldo += valor

   def sacar(self, valor):
         self.saldo -= valor
```

No exemplo, adicionamos mais um método sacar(self, valor), do qual subtraímos o valor, passado como parâmetro, do saldo do cliente. Pode ser adicionado um método extrato para avaliar os valores atuais da conta corrente, ou seja, o estado atual do objeto.

A conta tinha, por exemplo, um saldo de 300 reais após o primeiro depósito. Após a chamada de sacar (100), o saldo da conta será de 200 reais. Desse modo, se o método gerar_extrato() for executado, o valor impresso será 200.

Clique em Executar no emulador e verifique este resultado.

```
class Conta:
    def __init__(self, numero, cpf, nomeTitular, saldo):
        self.numero = numero
        self.cpf = cpf
        self.nomeTitular = nomeTitular
        self.saldo = saldo
        
    def depositar(self, valor):
        self.saldo += valor
        
    def sacar(self, valor):
        self.saldo -= valor
        
    def gerar_extrato(self):
        print(f"numero: {self.numero} \n cpf: {self.cpf}\nsaldo: {self.saldo}")     

def main():
    c1 = Conta(1,1,"Joao",0)
    c1.depositar(300)
    c1.sacar(100)
    c1.gerar_extrato()

if __name__ == "__main__": 
    main()
```

Métodos com retorno
Em Python, não é obrigatório haver um comando para indicar quando o método deve ser finalizado. Porém, na orientação a objetos, é bastante comum, como é o caso da programação procedural, retornar um valor a partir da análise do estado do objeto.

Conforme exemplificaremos a seguir, o saque de um valor maior do que o saldo atual do cliente não é permitido; portanto, retorna a resposta “False” para o objeto que está executando o saque.

No código a seguir, apresentaremos como ficará o método e um exemplo de uso. Acompanhe!

```
class Conta():
    def __init__(self, numero, cpf, nomeTitular, saldo):
        self.numero = numero
        self.cpf = cpf
        self.nomeTitular = nomeTitular
        self.saldo = saldo
        
    def depositar(self, valor):
        self.saldo += valor
        
    def sacar(self,valor):
        if self.saldo < valor:
            return False
        else:
            self.saldo -= valor
            return True
            
    def gerar_extrato(self):
        print(f"numero: {self.numero}\n cpf: {self.cpf}\nsaldo: {self.saldo}")     
        
def main():
    c1 = Conta(1,1,"Joao",0)
    c1.depositar(300)
    saque = c1.sacar(400)
    c1.gerar_extrato()
    print(f"O saque foi realizado? {saque}")
    

if __name__ == "__main__": 
    main()
```

# Referências entre objetos na memória
Uma classe pode ter mais de uma ou várias instâncias de objetos na memória, como demonstra o código a seguir.

```
from Conta import Conta
conta1 = Conta(1, 123, “Joao”,0)
conta2 = Conta(3, 456, “Maria”,0)
```

# Tipos de associação entre objetos
A associação entre objetos em Python permite que instâncias de diferentes classes colaborem entre si. Esse conceito é essencial para modelar relações complexas no mundo real, como um aluno e suas disciplinas. Neste conteúdo, vamos explorar como implementar associações, tornando seu código mais modular e interconectado, refletindo de maneira precisa as interações entre diversos objetos.

# Agregação
Para atender a novas necessidades do sistema de conta corrente do banco, agora é necessário adicionar uma funcionalidade para o gerenciamento de conta conjunta, ou seja, uma conta corrente pode ter um conjunto de clientes associados.

Observe o código da classe Cliente.

```
class Cliente
    def __init__(self, cpf, nome, endereco):
        self.cpf = cpf
        self.nome = nome
        self.endereco = endereco
```

Observe o código da classe Conta.

```
class Conta:
   def __init__(self, clientes, numero, saldo):
      self.clientes = clientes
      self.numero = numero
      self.saldo = saldo
   def depositar(self, valor):
      self.saldo += valor
   def sacar(self, valor):
      if self.saldo < valor:
         return False
      else:
         self.saldo -= valor
         return True
   def transfereValor(self, contaDestino, valor):
      if self.saldo < valor:
         return ("Não existe saldo suficiente")
      else:
         contadestino.depositar(valor)
         self.saldo -= valor
         return("Transferencia Realizada")
   def gerarsaldo(self):
      print(f"numero:{self.numero}\n saldo: {self.saldo}")
```

Um programa testecontas.py deve ser criado para ser usado na instanciação dos objetos das duas classes e gerar as transações realizadas nas contas dos clientes.

```
from contas import Conta
from clientes import Cliente

cliente1 = Cliente(123, “Joao”, “Rua 1”)
cliente2 = Cliente(345, “Maria”,”Rua 2”)

conta1 = Conta([cliente1,cliente2], 1,0) 

conta1.gerarsaldo()
conta1.depositar(1500)
conta1.sacar(500)
conta1.gerarsaldo()
```

# Composição
A classe Conta ainda não está completa de acordo com as necessidades do sistema de conta corrente do banco. Isso ocorre porque o banco precisa gerar extratos contendo o histórico de todas as operações realizadas para conta corrente.

Para isso, o sistema precisa ser atualizado para adicionar uma composição de cada conta com o histórico de operações realizadas. O diagrama a seguir representa a composição entre as classes Conta e Extrato. Essa composição representa que uma conta pode ser composta por vários extratos.

A classe Extrato tem as responsabilidades de armazenar todas as transações realizadas na conta e de conseguir imprimir um extrato com a lista dessas transações.

```
class Extrato:
    def __init__(self):
        self.transacoes = []


    def extrato(self, numeroconta):
        print(f"Extrato: {numeroconta} \n")
        for p in self.transacoes:
            print(f"{p[0]:15s} {p[1]:10.2f} {p[2]:10s} {p[3].strftime('%d/%b/%y')}")
```

A classe Conta possui todas as transações, como sacar, depositar e transfereValor. Cada transação realizada deve adicionar uma linha ao extrato da conta.

A composição Conta->Extrato inclusive precisa ser inicializada no construtor da classe Conta, conforme exemplificou a imagem. No construtor de Extrato, foi adicionado um atributo transações, o qual foi inicializado para receber um array de valores – transações da conta.

A classe Conta alterada deve ficar da maneira apresentada a seguir.

```
import datetime
from Extrato import Extrato

class Conta:
   def __init__(self, clientes, numero, saldo):
      self.clientes = clientes
      self.numero = numero
      self.saldo = saldo
      self.dataabertura = datetime.datetime.today()
      self.extrato = Extrato()

   def depositar(self, valor):
      self.saldo += valor
      self.extrato.transacoes.append(["DEPOSITO", valor, "Data", datetime.datetime.today()])

   def sacar(self, valor):
      if self.saldo < valor:
         return False
      else:
         self.saldo -= valor
         self.extrato.transacoes.append(["SAQUE", valor, "Data", datetime.datetime.today()])
         return True

   def transfereValor(self, contaDestino, valor):
      if self.saldo < valor:
         return ("Não existe saldo suficiente")
      else:
         contaDestino.depositar(valor)
         self.saldo -= valor
         self.extrato.transacoes.append(["TRANSFERENCIA", valor, "Data", datetime.datetime.today()])
         return("Transferencia Realizada")

   def gerarsaldo(self):
      print(f"numero: {self.numero}\nsaldo: {self.saldo}")
```

# Integridade dos objetos: encapsulamento
Encapsulamento é uma prática fundamental na programação orientada a objetos, que visa proteger os dados internos de uma classe e expor apenas o necessário. Este conteúdo abordará como implementar encapsulamento usando modificadores de acesso, como públicos, protegidos e privados, ajudando a criar código mais seguro e modular. Explore as técnicas para manter seus dados seguros e bem organizados.

# Encapsulamento
Conforme aprendemos, o encapsulamento é fundamental para a manutenção da integridade dos objetos e a proibição de qualquer alteração indevida nos valores dos atributos (estado) do objeto (Caelum, 2020).

Esse ponto foi fundamental para a popularização da orientação aos objetos: reunir dados e funções em uma única entidade e proibir a alteração indevida dos atributos.

Seguindo em nosso exemplo, no caso da classe Conta, imagine que algum programa tente realizar a seguinte alteração direta no valor do saldo:

conta1.saldo = -200

Esse comando viola a regra de negócio do método sacar(), que indica a fim de não haver saque maior que o valor e de deixar a conta no negativo (estado inválido para o sistema).

# Atributos públicos e privados
Para seguir o encapsulamento e proibir alterações indevidas dos atributos, deve-se definir atributos privados para a classe.

Comentário: Por default, em Python, os atributos são definidos como público, ou seja, podem ser acessados diretamente sem respeitar o encapsulamento – acesso feito apenas por meio de métodos do objeto.

```
class Conta:
    def __init__(self, numero, saldo):
        self.__numero = numero #atributoprivado
        self.__saldo = saldo #atributoprivado

def main():
        conta = Conta(1, 1000)
        saldo = conta.saldo

if __name__ == "__main__":
    main()
```

# Decorator @property
As properties são uma estratégia importante disponibilizada pelo Python para acessar e modificar atributos de forma controlada. Ao usar o decorador @property em métodos, você mantém os atributos como protegidos, permitindo que sejam acessados apenas por meio desses métodos decorados. Isso garante que os atributos sejam manipulados de maneira segura e conforme as regras definidas na classe.

```
@property
def saldo(self):
   return self._saldo
```

Esse método permite acessar o valor do atributo saldo de forma controlada. Quando você deseja permitir que o atributo saldo seja modificado, pode utilizar o decorador @<nomedometodo>.setter.

Isso força que qualquer alteração no valor do atributo privado passe por esse método, onde é possível incluir validações ou outras regras de negócios.

```
@saldo.setter
def saldo(self, saldo):
    if (self.saldo < 0):
        print("saldo inválido")
    else:
        self._saldo = saldo
```

Os properties ajudam a garantir o encapsulamento no Python.

Uma boa prática implementada em todas as linguagens orientadas a objetos será a de definir esses métodos apenas se realmente houver regra de negócios diretamente associada ao atributo. Caso não haja, deve-se deixar o acesso aos atributos conforme definido na classe.

Nesse caso, ao tentar modificar o saldo, o método verifica se o valor é negativo e, se for, impede a alteração e exibe uma mensagem de erro. Caso contrário, o saldo é atualizado.

O uso de properties ajuda a garantir o encapsulamento em Python, permitindo que você controle como os atributos são acessados e modificados. No entanto, é uma boa prática definir esses métodos somente se houver uma regra de negócios específica associada ao atributo. Se não houver, o acesso aos atributos pode ser feito diretamente, conforme definido na classe.

No código a seguir, demonstraremos como acessar e modificar os atributos usando os métodos decorados com @property e @<nomedometodo>.setter. Clique em Executar para ver como funciona na prática.

```
class Conta:
    def __init__(self, numero):
        self.numero = numero
        self._saldo = 0
        
    @property
    def saldo(self):
        return self._saldo
    
    @saldo.setter
    def saldo(self, saldo):
        if saldo < 0:
            print ("saldo inválido")
        else:
            self._saldo = saldo
            
def main():
    conta = Conta(1)
    conta.saldo = 1000 # usando o @saldo.setter
    print(f'saldo da conta = {conta.saldo}') # usando o @property
    
if __name__ == "__main__":
    main()
```

# Atributos de classe
Existem algumas situações em que os sistemas precisam controlar valores associados à classe, e não aos objetos (instâncias) das classes. É o caso, por exemplo, ao se desenvolver um aplicativo de desenho, como o Paint, que precisa contar o número de círculos criados na tela.

```
class Circulo():
  def __init__(self, pontox, pontoy, raio):
    self.pontox = pontox
    self.pontoy = pontoy
    self.raio = raio
```

No entanto, conforme mencionamos, é necessário controlar a quantidade de círculos criados.

```
class Circulo():

    total_circulos = 0

    def __init__(self, pontox, pontoy, raio):
        self.pontox = pontox
        self.pontoy = pontoy
        self.raio = raio
        Circulo.total_circulos += 1
```

Na linha 2, indicamos para o interpretador que seja criada uma variável total_circulos. Como a declaração está localizada antes do init, o interpretador “entende” que se trata de uma variável de classe, ou seja, que terá um valor único para todos objetos da classe.

Na linha 8, o valor da variável de classe a cada instanciação de um objeto da classe Círculo é atualizado.

Veja o programa abaixo que irá criar dois círculos. Execute e analise o resultado.

```
class Circulo():

    total_circulos = 0  # Atributo de classe

    def __init__(self, pontox, pontoy, raio):
        self.pontox = pontox
        self.pontoy = pontoy
        self.raio = raio
        Circulo.total_circulos += 1  # Incrementando o atributo de classe

circ1 = Circulo(1, 1, 10)
print(circ1.total_circulos)  # Isso agora imprimirá 1

circ2 = Circulo(2, 2, 20)
print(circ1.total_circulos)  # Isso agora imprimirá 2
print(circ2.total_circulos)  # Isso também imprimirá 2

print(Circulo.total_circulos)  # Isso imprimirá 2, já que é o valor compartilhado por todas as instâncias
```

Cada vez que uma nova instância de Circulo é criada, o método __init__ é chamado. Dentro deste método, Circulo.total_circulos += 1 é utilizado para incrementar o valor de total_circulos diretamente na classe Circulo. Esse incremento é feito de forma que cada nova instância da classe contribui para aumentar o contador, refletindo o número total de círculos criados.

Quando acessamos circ1.total_circulos ou circ2.total_circulos, estamos na verdade acessando o valor de Circulo.total_circulos, porque total_circulos é um atributo de classe, e todas as instâncias compartilham o mesmo valor. Isso significa que, independentemente de qual instância é usada para acessar o atributo, o valor será o mesmo, representando o total acumulado de instâncias criadas.

No final do programa, ao acessar Circulo.total_circulos diretamente, o valor mostrado também será 2, confirmando que o atributo de classe é compartilhado e reflete o número total de instâncias criadas até o momento. O uso de total_circulos como um atributo de classe permite que o programa mantenha um registro centralizado e atualizado do número de objetos Circulo em qualquer ponto da execução.

No entanto, o acesso direto ao valor da variável de classe não é ideal em boas práticas de programação. Para seguir as convenções de encapsulamento, a variável de classe deveria ser marcada como privada, usando um underscore (_) antes do seu nome, tornando-se _total_circulos. Isso protege o atributo de acessos não intencionais ou modificações diretas, encorajando o uso de métodos controlados para acessar ou modificar seu valor.

```
class Circulo():

    _total_circulos = 0

    def __init__(self, pontox, pontoy, raio):
        self.pontox = pontox
        self.pontoy = pontoy
        self.raio = raio
        Circulo._total_circulos += 1

circ1 = Circulo(1, 1, 10)
print(circ1._total_circulos)

circ2 = Circulo(2, 2, 20)
print(circ2._total_circulos)

print(Circulo.total_circulos)
```

# Métodos de classe
Os métodos de classe são a maneira indicada para se acessar os atributos de classe. Eles têm acesso diretamente à área de memória que contém os atributos de classe.

```
class Circulo():

    _total_circulos = 0

    def __init__(self, pontox, pontoy, raio):
        self.pontox = pontox
        self.pontoy = pontoy
        self.raio = raio
        type(self)._total_circulos +=1


    @classmethod
    def get_total_circulos(cls):
        return cls._total_circulos

circ1 = Circulo(1, 1, 10)
circ2 = Circulo(2, 2, 20)

print(Circulo.get_total_circulos())
```

# Métodos públicos e privados
As mesmas regras definidas para atributos são válidas para os métodos das classes. Desse modo, o método pode ser declarado como privado, mesmo que ainda possa ser chamado diretamente como se fosse um método público.

```
class Circulo:

  def __init__(self,clientes,numero,saldo):
    self.clientes = clientes
    self.numero = numero
    self.saldo = saldo
      
  def __gerarsaldo(self):
    print(f"numero: {self.numero}\n saldo:{self.saldo}")
```

No código, foi definido o método __gerarsaldo como privado. Portanto, ele pode ser acessado apenas internamente pela classe Conta.

Um dos principais padrões da orientação a objetos consiste nos métodos públicos e nos atributos privados. Desse modo, respeita-se o encapsulamento.

# Métodos estáticos
São métodos que podem ser chamados sem haver uma referência para um objeto da classe, ou seja, não existe a obrigatoriedade da instanciação de um objeto da classe. O método pode ser chamado diretamente.

```
import math
class Math:

    @staticmethod
    def sqrt(x):
        return math.sqrt(x)
```