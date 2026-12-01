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
- print("===== CALCULADORA PYTHON =====")

num1 = float(input("Digite o primeiro número: "))
num2 = float(input("Digite o segundo número: "))

print("\nEscolha a operação:")
print("1 - Adição (+)")
print("2 - Subtração (-)")
print("3 - Multiplicação (*)")
print("4 - Divisão (/)")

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
