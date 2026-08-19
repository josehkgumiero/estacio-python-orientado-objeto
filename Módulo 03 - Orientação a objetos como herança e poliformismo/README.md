# Orientação a objetos com herança e polimorfismo

Ao final deste módulo, você será capaz de descrever os conceitos da orientação a objetos como herança e polimorfismo.

# Herança

Herança em Python permite que uma classe derive características e comportamentos de outra, promovendo reutilização e organização de código. Neste conteúdo, exploraremos como implementar herança, criando hierarquias de classes que facilitam a manutenção e a extensão de aplicações. Descubra como herança pode tornar seu código mais modular e eficiente.

# Implementando herança
É um dos princípios mais importantes da programação orientada a objetos, pois permite a reutilização de código com a possiblidade de extensão para se ajustar às regras de negócio dos sistemas.

Imagine que a área de produtos de um banco define quais clientes podem ter acesso a um produto chamado Conta especial, que visa atender quem possui conta na instituição há mais de um ano. Na visão de negócios, a conta especial possui a funcionalidade de permitir o saque até um certo limite, que é determinado na criação da conta. Nesse ponto, há um dos grandes ganhos da orientação a objetos.

```
from Conta import Conta
import datetime

class ContaEspecial(Conta):
    def __init__(self, clientes, numero, saldo, limite):
        super().__init__(clientes, numero, saldo)
        self.limite = limite

    def sacar(self, valor):
        if (self.saldo + self.limite) < valor:
            print(f"Não existe saldo suficiente conta numero {self.numero} cliente {self.clientes.cpf}")
            return False
        else:
            self.saldo -= valor
            if (self.saldo < 0):
                self.limite += self.saldo
            self.extrato.transacoes.append(["SAQUE", valor, datetime.datetime.today()])
            return True
```

Analisando o código ContaEspecial acima, observam-se as seguintes modificações.

Método construtor __init__

A classe tem de ser instanciada com a passagem do limite como um parâmetro da construção do objeto. O método __Init__ foi sobrescrito da superclasse Conta. Já o método super(), que foi utilizado para chamar um método da superclasse, pode ser usado em qualquer método da subclasse (Real Phyton, 2020). A orientação a objetos permite inclusive a reutilização do construtor da classe pai (linha 6).

Atributo limite

Adicionado apenas na subclasse ContaEspecial, em que ele será utilizado para implementar a regra de saques além do valor do saldo (linha 7).

Método sacar()

O método precisa verificar se o valor a ser sacado, passado como parâmetro, é menor que a soma do saldo atual mais o limite da conta especial. Nesse caso, a classe Conta Especial reescreveu o método sacar da superclasse Conta. Essa característica é conhecida como sobrescrita (override) dos métodos (linha 9).

```
from Cliente import Cliente
from Conta import Conta
from ContaEspecial import ContaEspecial

cliente1 = Cliente("123", "Joao", "Rua X")
cliente2 = Cliente("456", "Maria", "Rua W")
cliente3 = Cliente("789", "Joana", "Rua H")

#As três contas foram iniciadas, as contas comuns com saldo 2000 e a contaEspecial 1000
conta1 = Conta(cliente2, 1, 2000)
conta2 = Conta(cliente2, 2, 2000)
conta3 = ContaEspecial(cliente3, 3, 1000, 2000)

#impresso o saldo das três contas
print(f"Cliente: {cliente1.cpf} da conta comum {conta1.numero} possui saldo R$ {conta1.saldo}")
print(f"Cliente: {cliente2.cpf} da conta comum {conta2.numero} possui saldo R$ {conta2.saldo}")
print(f"Cliente: {cliente3.cpf} da conta especial {conta3.numero} possui saldo R$ {conta3.saldo} e limite R$ {conta3.limite}\n")

#depositou 500 e tentou sacar 3000 da conta comum que não terá saldo
conta2.depositar(500)
#mensagem indicando saldo após depósito
print(f"Cliente: {cliente2.cpf} da conta comum {conta2.numero} possui saldo R$ {conta2.saldo} \n")

conta2.sacar(3000)
#mensagem indicando que não foi possível sacar e o saldo atual
print(f"Cliente: {cliente2.cpf} da conta comum {conta2.numero} possui saldo R$ {conta2.saldo} \n")

#depositou 100 e tentou sacar 2000 da conta especial que tem limite
conta3.depositar(100)
#mensagem indicando saldo após depósito
print(f"Cliente: {cliente3.cpf} da conta especal {conta3.numero} possui saldo R$ {conta3.saldo} e limite {conta3.limite}\n")

conta3.sacar(2000)
#mensagem indicando que foi possível sacar e saldo negativo
print(f"Cliente: {cliente3.cpf} da conta especal {conta3.numero} possui saldo R$ {conta3.saldo} e limite {conta3.limite}\n")

#tentativa de saque acima do limite
conta3.sacar(2000)
print(f"Cliente: {cliente3.cpf} da conta comum {conta3.numero} possui saldo R$ {conta3.saldo} e limite R$ {conta3.limite}\n") 
```

# Exibição dos Saldos Iniciais
Antes de realizar qualquer transação, o programa imprime os saldos iniciais das três contas. Essa ação permite que o usuário visualize o estado inicial de cada conta. Em particular, a conta especial de Joana é destacada por seu limite de crédito, além do saldo inicial.

# Operações Bancárias
A primeira operação realizada no programa é um depósito de R$ 500 na conta de Maria. Este depósito é simples e direto, aumentando o saldo de Maria para R$ 2500. Logo após, o programa tenta realizar um saque de R$ 3000 da mesma conta.

No entanto, como o saldo de Maria não é suficiente para cobrir esse saque, a operação falha. O saldo permanece inalterado em R$ 2500, e o programa informa ao usuário que o saque não foi possível devido ao saldo insuficiente.

Na sequência, o programa foca na conta especial de Joana. Primeiro, R$ 100 são depositados, elevando o saldo de Joana para R$ 1100. Em seguida, o programa realiza um saque de R$ 2000. Como esse valor excede o saldo disponível, a conta entra no limite de crédito, resultando em um saldo negativo de R$ -900 e reduzindo o limite de crédito de Joana para R$ 1100. O sistema permite essa transação e atualiza os valores adequadamente, refletindo o uso do limite de crédito.

Finalmente, o programa tenta realizar um segundo saque de R$ 2000 na conta de Joana, que já está utilizando parte de seu limite. Desta vez, o saque falha, pois o valor solicitado ultrapassa o limite de crédito restante. O programa então exibe uma mensagem informando que a operação não pode ser concluída e mantém os valores do saldo e do limite inalterados.

Comentário: Uma análise comparativa com a programação procedural indica que, mesmo em casos com código parecido, o reuso era bastante baixo. O programador tinha de criar um programa Conta Corrente Especial repetindo todo o código já definido no programa Conta Corrente. Com a duplicação do código, era necessário realizar a manutenção de dois códigos parecidos em dois programas diferentes.

Herança múltipla

É um mecanismo que possibilita a uma classe herdar o código de duas ou mais superclasses.

A herança múltipla é implementada por poucas linguagens orientadas a objetos e insere uma complexidade adicional na arquitetura das linguagens.

Para nosso sistema, vamos considerar a necessidade de um novo produto, que consiste em uma conta corrente similar àquela definida anteriormente no sistema, com as seguintes características.

Deverá ter um rendimento diário com base no rendimento da conta-poupança.

Terá de ser cobrada uma taxa de manutenção mensal, mesmo se o rendimento for de apenas um dia.

A Classe Poupança também será criada para armazenar a taxa de renumeração e o cálculo do rendimento mensal da poupança.

A implementação da classe ContaPoupanca está detalhada a seguir.

```
import datetime


class Poupanca:
    def __init__(self, taxa_remuneracao):
        self.taxaremuneracaoMes = taxa_remuneracao
        self.data_abertura = datetime.datetime.today()

    def remuneraConta(self):
        self.saldo += self.saldo * self.taxaremuneracaoMes
```

Veja agora a implementação da classe ContaRemuneradaPoupanca.

```
from Conta import Conta
from Poupanca import Poupanca

class ContaRemuneradaPoupanca(Conta, Poupanca):
    def __init__(self, taxa_remuneracao, clientes, numero, saldo):
        Conta.__init__(self, clientes, numero, saldo)
        Poupanca.__init__(self, taxa_remuneracao)

    def remuneraConta(self):
        self.saldo += self.saldo * (self.taxaremuneracaoMes / 30)
```

Vamos analisar o programa abaixo.

```
from Cliente import Cliente
from Conta import Conta
from Poupanca import Poupanca
from ContaRemuneradaPoupanca import ContaRemuneradaPoupanca

cliente1 = Cliente("123", "Joao", "Rua X")
cliente2 = Cliente("456", "Maria", "Rua W")

conta1 = Conta([cliente1, cliente2], 1, 2000)
contapoupanca1 = Poupanca(0.1)
contaremunerada1 = ContaRemuneradaPoupanca(0.1, [cliente1], 5, 1000)

contaremunerada1.remuneraConta()
contaremunerada1.gerar_saldo()
```

# Polimorfismo
Polimorfismo em Python permite que objetos de diferentes classes sejam tratados através de uma interface comum, adaptando comportamentos conforme necessário. Este conteúdo explicará como implementar polimorfismo, utilizando métodos e interfaces para criar código flexível e dinâmico. Aprenda a aproveitar este poderoso conceito para escrever programas mais adaptáveis e elegantes.

# Implementando polimorfismo
Polimorfismo é o mecanismo que permite a um método com o mesmo nome ser executado de modo diferente a depender do objeto que está chamando o método. A linguagem define em tempo de execução (late binding) qual método deve ser chamado. Essa característica é bastante comum em herança de classes devido à redefinição da implementação dos métodos nas subclasses.

Vamos imaginar que agora tenhamos uma entidade Banco que controla todas as contas criadas no sistema de conta corrente. As contas podem ser do tipo conta, contacomum ou contarenumerada. O cálculo do rendimento da conta Cliente desconta IOF e IR; a conta Renumerada, apenas o IOF. Já a conta Cliente não tem desconto nenhum.

Todos os descontos são realizados em cima do valor bruto após o rendimento mensal. Uma vez por mês, o banco executa o cálculo do rendimento de todos os tipos de contas.

Vamos analisar agora a implementação da classe ContaCliente.

```
class ContaCliente:
    def __init__(self, numero, IOF, IR, valor_investido, taxa_rendimento):
        self.numero = numero
        self.IOF = IOF
        self.IR = IR
        self.valor_investido = valor_investido
        self.taxa_rendimento = taxa_rendimento

    def calculoRendimento(self):
        remuneracao = self.valor_investido * self.taxa_rendimento
        valorIOF = remuneracao * self.IOF
        ValorIR = remuneracao * self.IR
        self.valor_investido += remuneracao - valorIOF - ValorIR

    def extrato(self): #(1)
        print(f"O saldo atual da conta {self.numero} é {self.valor_investido:10.2f}") 
```

Agora, vamos analisar agora a implementação da classe ContaComum.

```
from ContaCliente import ContaCliente


class ContaComum(ContaCliente):
    def __init__(self, numero, IOF, IR, valor_investido, taxa_rendimento):
        super().__init__(numero, IOF, IR, valor_investido, taxa_rendimento)

    def calculoRendimento(self):  # (2)
        remuneracao = self.valor_investido * self.taxa_rendimento
        valorIOF = remuneracao * self.IOF
        self.valor_investido += remuneracao – valorIOF
```

E, por fim, veja agora a criação da classe ContaRemunerada.

```
from ContaCliente import ContaCliente


class ContaRemunerada(ContaCliente):
    def __init__(self, numero, IOF, IR, valor_investido, taxa_rendimento):
        super().__init__(numero, IOF, IR, valor_investido, taxa_rendimento)

    def calculoRendimento(self): #(3)
        self.valor_investido += self.valor_investido * self.taxa_rendimento
```

Vamos analisar a implementação da classe Banco e do programa que a utiliza.

```
class Banco:
    def __init__(self, codigo, nome):
        self.codigo = codigo
        self.nome = nome
        self.contas = []

    def adiciona_conta(self, conta_cliente):
        self.contas.append(conta_cliente)

    def calcular_rendimento_mensal(self):
        for c in self.contas:
            c.calculoRendimento()

    def imprime_saldo_contas(self):
        for c in self.contas:
            c.extrato()
```

# Classe abstrata e classe para tratamento de exceções
Classes abstratas em Python fornecem uma estrutura para outras classes, definindo métodos que devem ser implementados pelas subclasses. Já as classes para tratamento de exceções facilitam a criação de exceções personalizadas, melhorando o manejo de erros. Neste conteúdo, abordaremos como usar classes abstratas e criar classes de exceção, fortalecendo a robustez e a clareza do seu código.

Classes abstratas
Definir uma classe abstrata é uma característica bastante utilizada pela programação orientada a objetos. Falaremos sobre esse tipo de classe a seguir.

Uma classe abstrata não pode ser instanciado durante a execução do programa orientado a objetos, ou seja, não pode haver objetos dessa classe executados na memória.

O termo “abstrato” remete a um conceito do mundo real, considerando a necessidade apenas de objetos concretos no programa. A classe abstrata se encaixa perfeitamente no problema do sistema de conta corrente do banco. Nesse sistema, o banco não quer tratar de clientes do tipo ContaCliente, e sim apenas dos objetos do tipo ContaComum e Conta VIP.

Toda classe abstrata é uma subclasse da classe ABC (Caelum, 2020). Para tornar a classe Conta Cliente abstrata, muda-se sua definição. Observe no código a seguir.

```
from abc import ABC
class ContaCliente(ABC):
```

Para uma classe ser considerada abstrata, ela precisa ter pelo menos um método abstrato. Esse método pode ter implementação, embora isso não faça sentido, pois ele deverá obrigatoriamente ser implementado pelas subclasses. Em nosso exemplo, como não teremos o ContaCliente, tal conta não terá Calculo do rendimento.

O decorator @abstractmethod indica para a linguagem que o método é abstrato (Standard Library, 2020), o que ocorre no código a seguir.

```
from abc import ABC, abstractmethod

class ContaCliente(ABC):
    def __init__(self, numero, IOF, IR, valor_investido, taxa_rendimento):
        self.numero = numero
        self.IOF = IOF
        self.IR = IR
        self.valor_investido = valor_investido
        self.taxa_rendimento = taxa_rendimento

    @abstractmethod
    def calculo_rendimento(self):
        pass
```

Quando se tentar instanciar um objeto da classe, será obtido um erro indicando que essa classe não pode ser instanciada.

```
from abc import ABC, abstractmethod

class ContaCliente(ABC):
    def __init__(self, numero, IOF, IR, valor_investido, taxa_rendimento):
        self.numero = numero
        self.IOF = IOF
        self.IR = IR
        self.valor_investido = valor_investido
        self.taxa_rendimento = taxa_rendimento

    @abstractmethod
    def calculo_rendimento(self):
        pass
```

Ao tentar criar uma instância de ContaCliente com cc1 = ContaCliente(1, 0.1, 0.25, 1000, 0.1), o Python irá lançar um erro do tipo TypeError. Esse erro ocorre porque ContaCliente é uma classe abstrata e possui métodos abstratos que não foram implementados.

Para que o código funcione, você deve criar uma subclasse concreta de ContaCliente que implemente o método calculo_rendimento. Somente depois disso, você poderá instanciar essa subclasse.

Considerando a modelagem que estamos utilizando, apenas as subclasses ContaComum e ContaVIP podem ser instanciadas.

As classes mencionadas devem obrigatoriamente implementar os métodos. Caso contrário, elas serão classes abstratas e delegarão para as suas subclasses a implementação concreta do método abstrato.

Uma solução seria:

```
class ContaComum(ContaCliente):
    def calculo_rendimento(self):
        # Implementação fictícia para cálculo de rendimento
        return self.valor_investido * self.taxa_rendimento - (self.IOF + self.IR)

# Instanciando a subclasse concreta
cc1 = ContaComum(1, 0.1, 0.25, 1000, 0.1)
print(cc1.calculo_rendimento()) 
```

# Tratamento de Exceções em Python: Conceitos e Práticas
No desenvolvimento de software, lidar com situações imprevistas é uma necessidade constante. Em Python, essas situações são tratadas por meio de exceções, que representam eventos inesperados capazes de interromper o fluxo normal de um programa.

# O que São Exceções?
Exceções são eventos que ocorrem durante a execução de um programa, interrompendo seu fluxo normal. Em Python, quando uma exceção é lançada e não é tratada, o programa encerra sua execução abruptamente, exibindo uma mensagem de erro. Para evitar esse comportamento indesejado, é fundamental entender como capturar e tratar exceções, garantindo que o programa continue funcionando de forma controlada.

Além disso, Python permite a criação de exceções personalizadas, o que possibilita a diferenciação entre os erros inerentes à linguagem e aqueles específicos da lógica da aplicação. Isso contribui para um código mais claro e fácil de manter.

# Tratamento de Exceções: Divisão por Zero
Um exemplo clássico de exceção ocorre ao tentar realizar uma divisão por zero, o que em Python resulta na exceção ZeroDivisionError. Para ilustrar o tratamento desse tipo de erro, considere o seguinte exemplo:

```
def divide(a, b):
    return a / b

try:
    resultado = divide(10, 0)
except ZeroDivisionError as ex:
    print(f"Erro: {ex}") 
```

# Criando Exceções Personalizadas
Python também permite a criação de exceções personalizadas, que são úteis quando se deseja capturar e tratar erros específicos de um determinado contexto da aplicação. Para criar uma exceção personalizada, utilizamos a herança da classe Exception, conforme o exemplo a seguir:

```
class ExcecaoCustomizada(Exception):
    pass 
```

# Lançando Exceções
Uma vez que uma exceção personalizada tenha sido criada, ela pode ser lançada em situações específicas, usando a instrução raise. Considere o exemplo abaixo, onde um método lança a exceção ExcecaoCustomizada caso o valor passado seja negativo:

```
def checa_valor(valor):
    if valor < 0:
        raise ExcecaoCustomizada("Valor não pode ser negativo!")
```

# Tratando Exceções com try...except
Uma vez que uma exceção tenha sido lançada, é importante saber como tratá-la. O bloco try...except é a ferramenta adequada para esse propósito:

```
try:
    checa_valor(-10)
except ExcecaoCustomizada as ex:
    print(f"Exceção lançada: {ex}") 
```

Neste código, a função checa_valor é chamada com um valor negativo, o que resulta na exceção ExcecaoCustomizada sendo lançada. O bloco try...except captura essa exceção, e o programa trata o erro de forma controlada, exibindo a mensagem associada à exceção.

Vamos a um exemplo!

Neste exemplo, definimos uma exceção personalizada chamada ExcecaoCustomizada, criamos funções que podem lançar essa exceção e outras exceções comuns, e, em seguida, tratamos essas exceções usando blocos try...except.

Execute o código a seguir e veja o resultado!

```
class ExcecaoCustomizada(Exception):
    pass

def checa_valor(valor):
    if valor < 0:
        raise ExcecaoCustomizada("Valor não pode ser negativo!")

def divide(a, b):
    return a / b


try:
    resultado = divide(10, 0)
except ZeroDivisionError as ex:
    print(f"Erro de divisão por zero: {ex}")

try:
    checa_valor(-10)
except ExcecaoCustomizada as ex:
    print(f"Exceção personalizada lançada: {ex}")
```