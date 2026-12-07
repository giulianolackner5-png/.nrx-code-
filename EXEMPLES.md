NRX — Exemples de programmation

1. Bonjour le monde

programme "Bonjour"
afficher("Bonjour le monde !")
fin

2. Variables

programme "Variables"
variable nom = "Nirrox"
variable age = 15
variable actif = vrai
afficher(nom)
afficher(age)
afficher(actif)
fin

3. Conditions

programme "Conditions"
variable age = 18
si age >= 18 {
    afficher("Majeur")
}
sinon {
    afficher("Mineur")
}
fin

4. Boucles

programme "Compteur"
variable nombre = 1
tantque nombre <= 10 {
    afficher(nombre)
    nombre = nombre + 1
}
fin

5. Calculatrice

programme "Calculatrice"
variable a = 20
variable b = 5
afficher(a + b)
afficher(a - b)
afficher(a * b)
afficher(a / b)
fin

6. Fonctions

programme "Fonctions"
fonction saluer(nom) {
    afficher("Bonjour " + nom)
}
saluer("Nirrox")
fin

7. Listes

programme "Listes"
variable joueurs = ["Nirrox", "Alex", "Lucas"]
afficher(joueurs[0])
afficher(joueurs[1])
afficher(joueurs[2])
fin

8. Interaction

programme "Interaction"
variable nom = demander("Quel est ton nom ?")
afficher("Bienvenue " + nom)
fin

9. Répétition

programme "Répétition"
repeter 5 fois {
    afficher("NRX fonctionne !")
}
fin

10. Jeu de devinettes

programme "Devine le nombre"
variable secret = 7
variable proposition = 0
tantque proposition != secret {
    proposition = demander_nombre("Devine le nombre")
}
afficher("Bravo !")
fin

⸻

NRX — Programmer autrement. Programmer en français.
