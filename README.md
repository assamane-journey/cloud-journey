# cloud-journey
# jour 1 Methode et premier pas sous linux
execution des commandes pwd, ls et cd et observation des resultats
# Etape 1
# pwd affiche le repertoire courant sur lequels on travail
exemple :
nawet-lab@nawetlab:~$ pwd
/home/nawet-lab
 A retenir : lorsque qu'on tape la commande pwd cela nous affiche le repertoire courant comme sur l'exemple ci-dessus dans la machine nawet-lab@nawetlab:~$ ; lorsqu'on tape la commande pwd cela nous montre que nous sommes dans le repertoire /home/nawet-lab qui represente notre repertoire de travail
# ls affiche l'ensemble des sous repertoires ou dossiers se trouvant dans notre repertoire de travail
exemple : 
nawet-lab@nawetlab:~$ ls
Bureau     Images   Musique  snap             Vidéos
Documents  Modèles  Public   Téléchargements
 A retenir : lorsque qu'on tape la commande ls cela nous les sosu repertoires suivant se trouvant dans le repertoire /home/nawet-lab
comme sur l'exemple ci-dessus dans la machine nawet-lab@nawetlab:~$ ; lorsqu'on tape la commande ls cela nous montre l'ensemble des sous repertoires dans le repertoire /home/nawet-lab qui sont : Bureau     Images   Musique  snap             Vidéos
Documents  Modèles  Public   Téléchargements
# cd permet de se deplacer dans les differentes repertoires
exemple :
nawet-lab@nawetlab:~$ cd labo
nawet-lab@nawetlab:~/labo$
A retenir : comme sur l'exemple ci dessus nous etions dans le repertoire nawet-lab@nawetlab:~$ lorsque nous nous deplacons pour aller vers le labo nous allons utiliser la commande cd labo et nous serons sur le repertoire suivant : nawet-lab@nawetlab:~/labo$.
# Etape 2
# cree le dossier labo :
nawet-lab@nawetlab:~$ mkdir labo
pour creer un dossier on utilise la commande mkdir suivie du nom du dossier a creer comme sur la commande ci dessus
# creer le dossier semaine1 dans labo
nawet-lab@nawetlab:~$ cd labo
nawet-lab@nawetlab:~/labo$ mkdir semaine1
pour creer le dossier semaine1 on se deplace d'abord dans labo avec la commande cd suivi de labo et ensuite on reutilise la methode de creation une fois dans 
labo
# creer le fichier notes.txt
nawet-lab@nawetlab:~/labo/semaine1$ touch notes.txt
pour creer un fichier on utilise la commande touch suivie du nom du fichier a creer comme sur la commande ci dessus
# copier notes.txt dans copie.txt
nawet-lab@nawetlab:~/labo/semaine1$ cp notes.txt copie.txt
pour creer un copier on utilise la commande cp suivie du nom du fichier a copier et du fichier sur lequel on copie comme sur la commande ci dessus
# renommer copie.txt par ancien.txt
nawet-lab@nawetlab:~/labo/semaine1$ mv copie.txt ancien.txt
pour renommer on utilise la commande mv suivie du nom du fichier a renommer et du nouveau nom fichier sur lequel on renomme comme sur la commande ci dessus
# suprimmer ancien.txt
nawet-lab@nawetlab:~/labo/semaine1$ rm ancien.txt
pour suprimmer onutilise la commande rm suivi du nom du fichier a suprimmer comme sur la commande ci-dessus
# Etape 3
nawet-lab@nawetlab:~/labo/semaine1$ ls -l notes.txt
-rw-rw-r-- 1 nawet-lab nawet-lab 0 des 12 13:49 notes.txt
nawet-lab@nawetlab:~/labo/semaine1$ chmod 600 notes.txt
nawet-lab@nawetlab:~/labo/semaine1$ ls -l
total 0
-rw------- 1 nawet-lab nawet-lab 0 des 12 13:49 notes.txt
nawet-lab@nawetlab:~/labo/semaine1$ chmod 644 notes.txt
nawet-lab@nawetlab:~/labo/semaine1$






