 relatório
- nome da ferramenta utilizada;
- ChatGpt
- data de uso;
- 01/12/2026
- versão gratuita ou paga;
- Gratuita
- O link para sua conversa. Para isso, use a ferramenta de compartilhar do seu assistente.
- https://chatgpt.com/c/6b0ec0bd-bb34-83e8-a4c5-b63266afa82a
- Comente em seu relatório: como as respostas diferem?
- difere pelo fato de o teste de turing nao ser utilizado ate hj
- parte 3
- prompit
- faça um programa em phyton que simula uma calculadora
- ## aparece na tela do usuario 
- print("===== CALCULADORA PYTHON =====")
## pede ao usuario que digite os numeros que ele quer calcular.
num1 = float(input("Digite o primeiro número: "))
num2 = float(input("Digite o segundo número: "))
## pede ao usuario a operaçao que ele quer fazer
print("\nEscolha a operação:")
print("1 - Adição (+)")
print("2 - Subtração (-)")
print("3 - Multiplicação (*)")
print("4 - Divisão (/)")
## e imprimido na tela do usuario o resultado da operaçao.
operacao = input("Digite a opção desejada: ")

if operacao == "1":
    resultado = num1 + num2
    print("Resultado:", resultado)

elif operacao == "2":
    resultado = num1 - num2
    print("Resultado:", resultado)

elif operacao == "3":
    resultado = num1 * num2
    print("Resultado:", resultado)

elif operacao == "4":
    if num2 != 0:
        resultado = num1 / num2
        print("Resultado:", resultado)
    else:
        print("Erro: não é possível dividir por zero!")

else:

    print("Opção inválida!")
    soluçao produzida e simples pois, envolve operaçoes basicas de artimetica.
    - Possíveis vulnerabilidades de segurança. 
    | Vulnerabilidade | Descrição | Possível solução |
|---|---|---|
| Entrada inválida | O usuário pode digitar letras em vez de números. | Utilizar `try` e `except`. |
| Divisão por zero | O usuário pode tentar dividir um número por zero. | Verificar se o divisor é diferente de zero. |
| Valores muito grandes | O usuário pode inserir números extremamente grandes. | Limitar o tamanho das entradas. |
| Falta de validação | O programa não verifica todos os dados digitados. | Implementar validações. |
| Interrupção inesperada | Entradas inválidas podem encerrar o programa com erro. | Tratar exceções. |

| Vulnerabilidade | Descrição | Possível solução |

Exemplos de entradas e saidas
Escolha uma operação: 1
Digite o primeiro número: 10
Digite o segundo número: 5


    
    
