# TP MultiBranch PipeLine

Rihabe Bouchaaboud - EMSI Tanger - Module DevOps (Pr. KOUISSI Mohamed)

Dépôt : https://github.com/rihabbchd/MultiBranchPipeLine-rihabebouchaaboud

## 1. Objectif

Créer un pipeline Jenkins Multibranch déclenché automatiquement par un push GitHub, grâce à un webhook et ngrok.

## 2. Outils

- Jenkins dans un conteneur Docker (port 8081)
- Plugins Docker Pipeline et GitHub Integration
- Image Docker my-maven-git:latest (agent Maven)
- Git, GitHub et ngrok

## 3. Dépôt et Jenkinsfile

Le Jenkinsfile est celui du cours (agent Docker et Maven), avec le nom du jar corrigé en maven-1.1.1-SNAPSHOT.jar. Il a deux stages : Checkout (clone de https://github.com/simoks/java-maven) et Build (mvn clean test package puis exécution du jar).

**Dépôt GitHub avec le Jenkinsfile**

![Dépôt GitHub avec le Jenkinsfile](captures/01-repo.png)

## 4. ngrok et webhook

ngrok expose le port 8081 de Jenkins. Dans GitHub, un webhook (application/json, événement push) pointe vers l'URL ngrok suivie de /github-webhook/.

**Tunnel ngrok vers localhost:8081**

![Tunnel ngrok vers localhost:8081](captures/02-ngrok.png)

**Webhook GitHub livré avec succès**

![Webhook GitHub livré avec succès](captures/03-webhook.png)

## 5. Job Multibranch

Nouveau job de type Multibranch Pipeline, source GitHub, mode by Jenkinsfile. Le scan du dépôt a détecté la branche main.

**Configuration de la source GitHub**

![Configuration de la source GitHub](captures/04-config-source.png)

**Build Configuration**

![Build Configuration](captures/04-config-build.png)

**Scan Repository Log**

![Scan Repository Log](captures/05-scan.png)

## 6. Difficulté : limite de l'API GitHub

Sans credentials, GitHub limite le nombre de requêtes et Jenkins mettait les premiers builds en attente ; ils n'ont pas abouti. J'ai réglé GitHub API usage sur « Throttle at/near rate limit », puis le build #3 a réussi.

**Build #1 en attente à cause de la limite API**

![Build #1 en attente à cause de la limite API](captures/06-attente-api.png)

## 7. Résultats

Build #3 (lancé manuellement) : succès. Le programme affiche « Hello DevOps, Today is Tuesday, 17 Avril 2026, V1 ». Le projet ne contient pas de tests (No tests to run).

**Build #3 : début de la Console Output**

![Build #3 : début de la Console Output](captures/07-console-debut.png)

**Build #3 : BUILD SUCCESS et Finished: SUCCESS**

![Build #3 : BUILD SUCCESS et Finished: SUCCESS](captures/07-console-fin.png)

**Build #3 réussi**

![Build #3 réussi](captures/07-build3.png)

## 8. Déclenchement automatique

Après un commit « Test webhook » (git commit --allow-empty) et un git push, le build #4 a démarré seul (Push event to branch main) et a réussi.

**Build #4 déclenché par le push**

![Build #4 déclenché par le push](captures/08-build4-auto.png)

**ngrok : POST /github-webhook/ 200 OK**

![ngrok : POST /github-webhook/ 200 OK](captures/09-ngrok-post.png)

**System Log : Received PushEvent**

![System Log : Received PushEvent](captures/10-systemlog.png)

**Branche main au vert**

![Branche main au vert](captures/11-branche-main.png)

## 9. Conclusion

Le Multibranch Pipeline détecte les branches contenant un Jenkinsfile, et le webhook permet de lancer le build à chaque push sans intervention manuelle.
