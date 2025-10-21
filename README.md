numero_alunos = int(input("Digite a quantidade de alunos: "))
numero_monitores = int(input("Digite a quantidade de monitores: "))

resposta_positiva = "Pode ir"
resposta_negativa = "Não pode ir"

total_pessoas = numero_alunos + numero_monitores
monitores_suficientes = numero_monitores >= (numero_alunos // 10)

if total_pessoas <= 50 and monitores_suficientes:
    print(resposta_positiva)
else:
    print(resposta_negativa)
