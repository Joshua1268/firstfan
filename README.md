# FirstFan

Tes futurs clients testent ton app.

FirstFan met en relation des développeurs qui ont une app web et zéro vrai utilisateur avec des professionnels vérifiés du métier visé : comptables, restauratrices, commerçants, livreurs... Ils testent l'app pour de vrai, laissent des preuves de leur passage et un avis honnête. Ceux qui l'adoptent deviennent ses premiers clients, et FirstFan mesure qui revient.

Un MVP qu'on montre à ses proches récolte des « c'est super », rarement des utilisateurs. FirstFan donne accès directement aux personnes pour qui l'app est faite.

## Ce que fait la plateforme

Le développeur dépose son app (lien, description, captures) et reçoit un certificat d'antériorité : une empreinte SHA-256 horodatée du projet. Il écrit un scénario de test en étapes pour un métier cible, et la plateforme lui propose en tête de liste les testeurs vérifiés les plus pertinents. Il suit les tests en direct (étapes validées, captures, réponses), valide et note chacun, puis voit qui utilise encore l'app à J1, J7 et J30 grâce à un script de suivi d'une ligne.

Le testeur a un profil métier vérifié après contrôle. Il reçoit les invitations qui correspondent à son métier, fait le test sur son téléphone étape par étape et laisse un avis structuré : utilité pour son métier, points bloquants, intention de payer. Sa rémunération est créditée après validation et il la retire sur son mobile money quand il veut.

L'équipe dispose d'un back-office pour vérifier les profils et suivre les campagnes, les paiements et les litiges.

## Stack

Django et Django REST framework, PostgreSQL, Next.js et React, Tailwind CSS, Motion. Tout tourne dans Docker.
