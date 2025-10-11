---
title: Fundamentos
tags:
  - c-sharp
  - fundamentos
---
### Operações Aritméticas

 - Multiplicação e divisão são executadas primeiro
- Aceita short, int, float, double e decimal
### Operações de Atribuição

- Utilizamos igual para atribuir um valor
- x += 5
### Operações de Comparação

- Podemos comparar qualquer tipo de dado
### Funções ou métodos

```c#
static void Main(string[] args)
{
	//invocação do método
	MeuMetodo ("Bem vindo!");
}

//Definição do método
static void MeuMetodo(string parametro)
{
	Console.WriteLine(parametro);
}
```

### Estrutura condicional: Switch

```c#
int valor = 1
switch (valor)
{
	case 1: Console.WriteLine("É esse"); break;
	case 2: Console.WriteLine("2"); break;
	case 3: Console.WriteLine("3"); break;
	default: Console.WriteLine("Nenhum valor"); break;
}
```
### Laços de repetição: For

```c#
for (var i = 0; i<= 5; i++)
	Console.WriteLine(i);
```
### Laços de repetição: While

```c#
var valor = 0;

while (valor <= 5)
{
	Console.WriteLine(valor);
	valor++;
}
```
### Values Types e Reference Types

#### Heap e Stack
- A memória é dividida em duas partes, Heap e Stack
- Heap armazena os dados
- Stack armazena as referências para os dados

#### Values Types - Tipo de Valor
- Quando armazenamos um valor, a memória é alocada
- Este espaço armazena o dado criado
- Nossa variável acessa este dado diretamente
- Built-in, Struct, Enums
- Garbage Collector não acessa Stack

#### Reference Types - Tipo de Referência
- Armazenam o endereço do objeto que contém os dados
- Não armazena os dados em si
- São armazenados em um local da memória chamado de **Heap**
- São armazenados na memória Heap
- Cria uma referência de uma variável assimilada
- Quando não mais utilizados são marcados para exclusão
- Garbage Collector passa removendo todos eles
- Classes, Objects, Arrays
### Structs

- Tipos de dado estruturado
- Armazenam outros tipos de dados
- Estruturam os dados em um esqueleto
-
```c#
struct Produt
{
	// Propriedades
	public int Id;
	public float Price;
	
	// Métodos
	public float PriceInDolar(float dolar)
	{
		return Price * dolar;
	}
}

var product = new Product();
product.Id = 1;
product.Tittle = "Mouse gamer";
product.Price = 197.23f;
```

- Método constructor é um método com mesmo nome da struct

```c#
struct Product
{
	public Product(int int, string title, float price)
	{
		Id = id;
		Title = title;
		Price = price;
	}
}
```

### Enumeradores

- Usado para fornecer uma melhor visualização do código

```c#
enum EEstadoCivil
{
	Solteiro = 1,
	Casado = 2,
	Divorciado = 3
}
```

```c#
enum EProductType {
	Product = 1,
	Service = 2
}
```
### Parse

Método presente em todo tipo primitivo.
Usado para converter um caractere ou string para um tipo qualquer.
```c#
// Converter string para int/float/numero
int number = int.Parse("100");
```
### Convert 

- Permite converter vários tipos de valor não apenas String
- Devemos informar o tipo na chamada da conversão

```c#
int number = Convert.ToInt32("100");
```
