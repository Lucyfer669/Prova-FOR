# Você está desenvolvendo um programa em Python
# para calcular a soma dos números pares dentro de um intervalo determinado pelo usuário.
# O programa deve solicitar ao usuário que insira dois números inteiros,
# representando o início e o fim do intervalo (inclusive).
# Utilize um loop 'for' para iterar sobre todos os números no intervalo 
# e somar apenas os números pares. 
# Implemente a estrutura 'else' para exibir uma mensagem indicando que não há números pares no intervalo, caso seja o caso.
# Ao final, exiba a soma dos números pares encontrados.

# Solicitar dois números inteiros
numero1 = int(input("Vamos somar os números pares dentro de um intervalo? Digite o primeiro número: "))
numero2 = int(input("Agora digite o segundo número: "))

# Arruma
if numero1 > numero2:
    numero1, numero2 = numero2, numero1

# Variável para somar os pares
soma = 0
tem_par = False  # Marca se existe pelo menos um número par

# Loop for
for numero in range(numero1, numero2 + 1):
    if numero % 2 == 0:
        soma += numero
        tem_par = True
else:
    if tem_par:
        print(f"A soma dos números pares entre {numero1} e {numero2} é: {soma}")
    else:
        print("Não há números pares nesse intervalo.")