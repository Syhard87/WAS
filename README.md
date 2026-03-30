[# WAS](https://cloudcraft-lab.online/)
https://cours.static.ia86.cc/








La bonne façon d’aborder l’évaluation

Vous ne devez pas vous dire : “je vais faire une infra parfaite”.
Vous devez vous dire : “je vais faire une infra simple, finie, démontrable.”

La stratégie la plus sûre est :

créer le réseau,
créer la base,
créer l’EC2,
déployer l’application,
tester,
ajouter le monitoring minimal,
faire les captures de preuve.

C’est le meilleur ordre parce qu’il suit la dépendance technique naturelle entre les composants, et colle aux attentes de l’épreuve : intégration de services Cloud, automatisation, administration, optimisation simple et monitoring.

Ce que vous devez construire pendant l’épreuve

Je vous recommande cette cible :

1 VPC
1 subnet public pour l’EC2 web
2 subnets privés pour la base
1 EC2 pour l’application
1 RDS pour la base
1 rôle IAM attaché à l’EC2
1 secret pour les identifiants DB
1 peu de CloudWatch
OpenTofu ou Terraform pour le provisionnement

Pourquoi cette cible est bonne :

elle coche beaucoup de compétences ;
elle reste faisable ;
elle est simple à expliquer ;
elle produit une démo visible.

Pour RDS, AWS impose que le DB subnet group couvre au moins deux subnets dans deux Availability Zones de la région. Si vous oubliez ça, vous vous bloquez.

Votre plan d’exécution pendant les 3h30
1. Les 15 premières minutes : cadrage

Commencez par poser votre architecture sur papier ou dans un fichier texte :

VPC 10.0.0.0/16
public subnet 10.0.1.0/24
private subnet A 10.0.3.0/24
private subnet B 10.0.4.0/24
EC2 web dans le public
RDS dans les subnets privés
security group web : HTTP 80, SSH 22 si autorisé
security group DB : 3306 uniquement depuis l’EC2

Votre support de cours présente justement une architecture de ce type pour l’exercice EC2 + RDS + KMS + Secrets Manager + CloudWatch.

Ce que vous devez écrire tout de suite :

le nom du projet,
la région AWS,
les CIDR,
les noms des ressources,
le moteur DB choisi,
le runtime de l’application.

Le but est simple : éviter de renommer vos ressources en cours de route et perdre du temps.

2. Préparer l’environnement

Si vous êtes sur une machine où AWS CLI est déjà prête, vérifiez :

aws sts get-caller-identity

Si ça répond, vous êtes authentifié.
Votre support de formation rappelle aussi qu’AWS CLI sert justement à interroger l’infrastructure et automatiser les tâches, et qu’on peut s’épargner une partie de la config en utilisant CloudShell.

Pour OpenTofu, commencez avec la structure la plus simple possible. La documentation officielle indique que required_providers doit être placé dans le bloc racine terraform, et que vous devez y déclarer le provider AWS.

Exemple minimal :

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
3. Créer les fichiers OpenTofu / Terraform

Ne partez pas sur 15 fichiers.
Pendant l’épreuve, faites simple :

providers.tf
variables.tf
main.tf
outputs.tf

C’est largement suffisant pour une P1 propre.

variables.tf

Mettez au minimum :

variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "project_name" {
  type    = string
  default = "urbanhub-park"
}

variable "db_name" {
  type    = string
  default = "urbanhub"
}

variable "db_username" {
  type    = string
  default = "admin"
}
main.tf

Dans l’ordre :

VPC
Internet Gateway
Public subnet
Private subnet A
Private subnet B
Route table publique
Security groups
DB subnet group
RDS
IAM role / instance profile
EC2

Faites-le dans cet ordre parce que RDS dépend des subnets privés et de son subnet group, et l’EC2 dépend souvent du rôle IAM et du security group.

4. Le réseau : comment le faire sans erreur

Pour la partie réseau, votre objectif n’est pas d’être “expert réseau”.
Votre objectif est de rendre le flux compréhensible :

l’utilisateur arrive par Internet sur l’EC2 ;
l’EC2 parle à la DB ;
la DB n’est pas exposée publiquement.

Ça, c’est propre techniquement et facile à défendre.

Règles à respecter :

EC2 dans le public subnet
RDS dans les private subnets
RDS non public
Security group DB : 3306 uniquement depuis le SG de l’EC2

Le point clé officiel à retenir est que RDS dans un VPC utilise un DB subnet group couvrant au moins deux AZ, même si votre base n’est pas forcément Multi-AZ.

5. La base de données : ce que vous faites réellement

Choisissez MariaDB ou PostgreSQL selon ce que vous maîtrisez le mieux.
Ne choisissez pas un moteur “impressionnant” si vous êtes moins à l’aise.

Créez :

la DB instance RDS,
son DB subnet group,
son security group,
éventuellement son secret.

Dans votre support, le scénario d’exercice montre une logique où les identifiants DB sont gérés via Secrets Manager et accessibles à l’EC2 via rôle IAM.

Concrètement, en P1 :

soit vous laissez RDS générer / stocker le secret ;
soit vous créez un secret séparé.

AWS documente l’intégration entre RDS et Secrets Manager pour la gestion du mot de passe maître. C’est une excellente preuve de professionnalisme technique sans trop compliquer l’architecture.

6. L’EC2 : le point central de votre démo

L’EC2 doit :

héberger votre app,
récupérer les paramètres nécessaires,
se connecter à la DB,
éventuellement envoyer des logs à CloudWatch.

Le plus rentable est d’utiliser user data pour automatiser l’installation au boot. AWS précise que, sur Linux, les user data peuvent être soit des shell scripts, soit des directives cloud-init.

Exemple de logique de user_data :

#!/bin/bash
set -eux

apt-get update -y
apt-get install -y nginx python3 python3-pip mysql-client

mkdir -p /opt/urbanhub
cat > /opt/urbanhub/app.py <<'EOF'
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "UrbanHub Park OK"
EOF

pip3 install flask gunicorn

cat > /etc/systemd/system/urbanhub.service <<'EOF'
[Unit]
Description=UrbanHub Flask App
After=network.target

[Service]
User=root
WorkingDirectory=/opt/urbanhub
ExecStart=/usr/local/bin/gunicorn -b 0.0.0.0:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable urbanhub
systemctl start urbanhub

cat > /etc/nginx/sites-available/default <<'EOF'
server {
    listen 80 default_server;
    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}
EOF

systemctl restart nginx

Ça suffit déjà pour produire une app web visible. Ensuite, vous pouvez brancher la DB si vous avez le temps.

Pour déboguer, gardez cette commande en tête :

tail -f /var/log/cloud-init-output.log

Votre support le mentionne aussi explicitement pour déboguer le lancement du user data.

7. IAM : ce qu’il faut faire sans se noyer

Pendant la P1, le minimum intelligent est :

créer un IAM role pour l’EC2,
créer un instance profile,
attacher ce rôle à l’instance,
donner uniquement les permissions utiles.

Dans votre support, l’exemple d’exercice utilise un rôle EC2 avec :

AmazonSSMManagedInstanceCore
CloudWatchAgentServerPolicy
un accès Secrets Manager
une policy kms:Decrypt si KMS est impliqué.

Pour la P1, si vous utilisez Secrets Manager et CloudWatch Agent, c’est cohérent.
Ne mettez pas AdministratorAccess sur l’EC2. Là, vous vous tirez une balle dans le pied devant un évaluateur.

8. CloudWatch : ce que vous devez vraiment faire

Le sujet parle de monitoring minimal, donc vous n’avez pas besoin d’une plateforme d’observabilité complète. Votre mission est juste de montrer que vous savez remonter des métriques ou des logs.

Le plus simple :

métriques EC2 par défaut,
métriques RDS par défaut,
logs cloud-init ou logs applicatifs via CloudWatch Agent.

AWS indique que le CloudWatch Agent peut collecter métriques, logs et traces, et qu’il faut prévoir les permissions IAM et l’accès réseau nécessaires.

Donc, en pratique :

vous attachez le rôle IAM correct ;
vous installez l’agent ;
vous envoyez au moins un log utile.

Si vous êtes pressé, contentez-vous d’expliquer :

CPU EC2,
état EC2,
métriques RDS,
log de boot ou log app.

C’est largement suffisant pour la P1.

9. S3 : faut-il l’intégrer ou non ?

Oui, si vous avez le temps.
Mais ne laissez pas S3 vous faire perdre votre P1.

Utilisations simples :

stocker un export,
stocker des images,
stocker un fichier de config non sensible,
héberger une page statique annexe.

Si vous faites un site statique S3 public, attention : AWS précise que l’hébergement statique S3 public ne fonctionne pas de la même façon qu’un bucket privé, et qu’un bucket servi anonymement ne doit pas être géré n’importe comment si vous impliquez KMS et des accès publics.

Pour la P1, S3 est un plus.
Mais EC2 + RDS + CloudWatch + IAM + IaC doit passer avant.

10. Comment tester intelligemment pendant l’épreuve

À chaque étape, faites un mini test.

Après le réseau

Vérifiez dans la console ou via CLI que :

le VPC existe ;
les subnets existent ;
les security groups existent.
Après RDS

Vérifiez :

la DB est en available ;
elle est dans les private subnets ;
elle n’a pas d’accès public.
Après EC2

Vérifiez :

l’instance est running ;
elle a bien reçu son rôle IAM ;
son user data s’est exécuté.
Après déploiement de l’app

Testez :

l’IP publique ou le DNS EC2 dans le navigateur ;
un curl http://IP_PUBLIQUE.
Après CloudWatch

Vérifiez :

présence des métriques ;
présence du log group ou log stream.

L’idée, c’est d’éviter d’attendre la fin pour découvrir que l’app n’a jamais démarré.

11. Ce que vous devez dire si on vous interroge

Préparez des réponses simples.

“Pourquoi avoir choisi EC2 ?”

J’ai choisi EC2 pour garder la maîtrise du déploiement applicatif, montrer l’automatisation par user data, et rendre la démonstration visible rapidement.

C’est cohérent avec le fait qu’EC2 est le niveau IaaS où vous gérez OS, runtime et application. Votre support le rappelle très bien.

“Pourquoi RDS ?”

Pour externaliser la gestion de la base, montrer l’intégration d’un service managé, et séparer proprement la couche données de la couche application.

“Pourquoi OpenTofu / Terraform ?”

Pour rendre le déploiement reproductible, versionnable et rapide à rejouer.

La doc OpenTofu insiste justement sur le fait que les providers doivent être explicitement déclarés et configurés, ce qui correspond bien à une approche d’infrastructure reproductible.

“Pourquoi CloudWatch ?”

Pour répondre au besoin de monitoring minimal demandé par l’épreuve avec un service natif AWS.

12. La vraie gestion du temps

Je vous conseille ce découpage :

0h00 – 0h20

Architecture, noms, région, fichiers IaC.

0h20 – 1h10

VPC, subnets, route table, security groups.

1h10 – 1h50

RDS + DB subnet group + secret si utilisé.

1h50 – 2h35

EC2 + IAM role + user data + déploiement app.

2h35 – 2h55

Tests appli + connexion DB.

2h55 – 3h15

CloudWatch minimal.

3h15 – 3h30

Captures, outputs, mini documentation, nettoyage de la présentation.

Si vous prenez du retard, sacrifiez S3 avancé, pas le cœur :

réseau,
RDS,
EC2,
appli,
monitoring minimal.
13. Le plan de secours si quelque chose casse

Très important.

Si RDS vous bloque

Faites une app web fonctionnelle sans DB d’abord.
Ensuite, expliquez que l’intégration DB est en cours.

Si user data ne marche pas

Connectez-vous à l’instance et regardez :

tail -f /var/log/cloud-init-output.log

AWS documente précisément l’usage de user data / cloud-init sur EC2 Linux.

Si CloudWatch Agent vous bloque

Ne perdez pas 40 minutes.
Gardez :
