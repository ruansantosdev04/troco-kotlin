# Troco 💰

Caixa eletrônico simples que roda no terminal, feito em **Kotlin**. O usuário informa o nome e escolhe no menu se quer ver o saldo, fazer um depósito, fazer um saque ou sair.

![Capa](https://github.com/user-attachments/assets/5adb8eaf-a5a8-4dd1-9884-a2b6144049d8)

## ⚙️ Funcionalidades

| Opção | O que faz |
|-------|-----------|
| 1 - Ver saldo | Mostra o saldo atual (começa em 100,50) |
| 2 - Fazer depósito | Soma o valor digitado ao saldo |
| 3 - Fazer saque | Desconta o valor digitado do saldo |
| 4 - Sair | Pede confirmação (S/N) antes de encerrar |

- Se o valor digitado não for um número, o programa avisa e pede de novo.
- Se a opção do menu não estiver entre 1 e 4, aparece uma mensagem de erro e o menu volta.

![Fluxo do programa](https://github.com/user-attachments/assets/4ed53815-554d-483d-8a44-a9e491559351)

## ▶️ Como rodar

Abra o projeto no IntelliJ IDEA e execute a função `main` do arquivo `Main.kt`.

## 🛠️ Tecnologias

- Kotlin (JVM)

## 📸 Telas

<img width="400" alt="1-operacoes" src="https://github.com/user-attachments/assets/bbb979a5-a8c1-42e7-a26f-0d48f0527937" />
<img width="400" alt="2-validacao" src="https://github.com/user-attachments/assets/405bc594-e846-4dd4-96f2-86395b164369" />

## 💬 Sobre o projeto

Esse é um projetinho de estudo em Kotlin que simula um caixa eletrônico no terminal. Quando o programa abre, ele pergunta o seu nome, dá as boas-vindas e mostra um menu com quatro opções: ver o saldo, depositar, sacar ou sair. A conta já começa com R$ 100,50, então dá para testar tudo logo de cara.

O que eu queria praticar aqui era dividir o programa em funções. Cada operação tem a sua: uma mostra o saldo, outra faz o depósito, outra o saque e outra cuida da saída. Também quis que o programa não quebrasse se a pessoa digitasse algo errado. Se você escreve "abc" no lugar do valor, ele avisa que o número é inválido e pergunta de novo. Se escolhe uma opção que não existe no menu, ele avisa e volta para o início. E na hora de sair, ainda pede confirmação, para ninguém fechar sem querer.

É um código curto, mas foi um bom exercício para entender como uma função chama a outra e como lidar com a entrada do usuário.

### Tecnologias que usei

- **Kotlin:** a linguagem do projeto. Todo o código está no `Main.kt`, e o programa começa pela função `main()`, que chama `inicio()`.

- **Variáveis globais:** o saldo (`var saldo = 100.5`) e o nome do usuário (`var nome: String`) ficam fora das funções, para que todas consigam ler e alterar o mesmo valor.

- **Funções:** separei cada parte do programa numa função: `inicio()` mostra o menu, `verSaldo()`, `fazerDeposito()` e `fazerSaque()` fazem as operações, `erro()` trata a opção inválida e `sair()` cuida do encerramento. Depois de cada operação, o programa chama `inicio()` de novo, e é assim que ele volta ao menu.

- **when:** usei `when` em dois lugares: para chamar a função certa de acordo com a opção do menu (com um `else` para opção inválida) e para tratar a confirmação S/N na saída.

- **Entrada do usuário com segurança:** os dados são lidos com `readLine()` e convertidos com `toIntOrNull()` (menu) e `toFloatOrNull()` (valores). Junto com o operador de chamada segura `?.`, isso faz com que um texto inválido vire `null` em vez de um erro. Aí basta um `if (valor == null)` para avisar o usuário e perguntar de novo. Na confirmação de saída, uso `readln().uppercase()` para aceitar "s" ou "S".

- **String templates:** as mensagens usam `$nome` e `$saldo` dentro do texto, como em `"Olá, $nome, é um prazer tê-lo por aqui!"`.

- **exitProcess:** para encerrar o programa quando o usuário confirma a saída, usei `exitProcess(0)`, da biblioteca `kotlin.system`.
