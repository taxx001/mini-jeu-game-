# mini_jeu
import random

# JEU DU PENDU NUL
# Fait par moi un soir où j'avais rien à faire.
# Il y a pas de dessin de pendu, c'est juste du texte.

def jouer_pendu():
    mots = ["python", "jeu", "prenom", "verbe", "biere", "faucon"]
    mot_a_deviner = random.choice(mots).upper()
    lettres_trouvees = []
    erreurs = 0
    lettres_ratees = []

    print("\n=== BIENVENUE AU PENDU (Version Moche) ===")
    print("Le mot a " + str(len(mot_a_deviner)) + " lettres.")
    
    while erreurs < 6:
        print("\n------------------------------")
        # On affiche le mot avec des tirets
        affichage_mot = ""
        for lettre in mot_a_deviner:
            if lettre in lettres_trouvees:
                affichage_mot += lettre + " "
            else:
                affichage_mot += "_ "
        print("Mot actuel : " + affichage_mot)
        print("Lettres ratées : " + str(lettres_ratees))
        print("Erreurs : " + str(erreurs) + "/6")

        if "_" not in affichage_mot:
            print("\n!!! GAGNÉ !!! T'es fort.")
            break

        propositon = input("Devine une lettre (en majuscule ou pas osef) : ").upper()


        if not propositon.isalpha() or len(propositon) != 1:
            print("Met juste UNE lettre, abruti...")
            continue
        
        if propositon in lettres_trouvees or propositon in lettres_ratees:
            print("T'as déjà essayé cette lettre !")
            continue

        if propositon in mot_a_deviner:
            print("Bien joué, y'a un " + propositon + " !")
            lettres_trouvees.append(propositon)
        else:
            print("Raté ! " + propositon + " n'est pas dedans.")
            lettres_ratees.append(propositon)
            erreurs += 1

    if erreurs == 6:
        print("\n!!! PERDU !!! Le mot était : " + mot_a_deviner)
        print("T'es vraiment pas bon.")

# Pour lancer le jeu
jouer_pendu()
