francais = float(input("Note de français : "))
eds1 = float(input("Note de l'EDS 1 : "))
eds2 = float(input("Note de l'EDS 2 : "))
philo = float(input("Note de Philosophie : "))
grand_oral = float(input("Note du Grand Oral : "))
controle = float(input("Note du Contrôle Continu : "))

moyenne = (
    francais * 10 +
    eds1 * 16 +
    eds2 * 16 +
    philo * 8 +
    grand_oral * 10 +
    controle * 40
) / (10 + 16 + 16 + 8 + 10 + 40)

print("Ta moyenne du bac est :", round(moyenne, 2))

if moyenne >= 17:
    print("ADMIS MENTION TRÈS BIEN AVEC LES FÉLICITATIONS DU JURY")

elif moyenne >= 16:
    print("ADMIS MENTION TRÈS BIEN")

elif moyenne >= 14:
    print("ADMIS MENTION BIEN")

elif moyenne >= 12:
    print("ADMIS MENTION ASSEZ BIEN")

elif moyenne >= 10:
    print("ADMIS")

else:
    print("REFUSE")
