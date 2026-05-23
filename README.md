# Calculadora---Python-# ============================================
#         CALCULADORA EM PYTHON
# ============================================

# --- Funções para cada operação ---

def somar(a, b):
    return a + b

def subtrair(a, b):
    return a - b

def multiplicar(a, b):
    return a * b

def dividir(a, b):
    if b == 0:
        return "Erro: divisão por zero!"
    return a / b


# --- Função principal ---

def calculadora():
    print("=" * 40)
    print("        BEM-VINDO À CALCULADORA")
    print("=" * 40)

    while True:
        print("\nEscolha uma operação:")
        print("  1 - Soma       (+)")
        print("  2 - Subtração  (-)")
        print("  3 - Multiplicação (*)")
        print("  4 - Divisão    (/)")
        print("  5 - Sair")

        opcao = input("\nDigite o número da opção: ")

        if opcao == "5":
            print("\nAté logo! 👋")
            break

        if opcao not in ["1", "2", "3", "4"]:
            print("Opção inválida! Tente novamente.")
            continue

        try:
            num1 = float(input("Digite o primeiro número: "))
            num2 = float(input("Digite o segundo número: "))
        except ValueError:
            print("Erro: insira apenas números!")
            continue

        if opcao == "1":
            resultado = somar(num1, num2)
            simbolo = "+"
        elif opcao == "2":
            resultado = subtrair(num1, num2)
            simbolo = "-"
        elif opcao == "3":
            resultado = multiplicar(num1, num2)
            simbolo = "×"
        elif opcao == "4":
            resultado = dividir(num1, num2)
            simbolo = "÷"

        print(f"\n✅ Resultado: {num1} {simbolo} {num2} = {resultado}")


# --- Ponto de entrada do programa ---
if __name__ == "__main__":
    calculadora()