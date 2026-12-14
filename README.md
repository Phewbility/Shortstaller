# Shortstaller

![Shortstaller](assets/banner.svg)

## Illustration, DA et schéma d'exécution

![Schéma d'exécution Shortstaller](assets/architecture.svg)

```mermaid
flowchart LR
  R{Root ?<br/>id -u = 0} -->|non| STOP[Message et arrêt]
  R -->|oui| N[apt install nala<br/>puis paquets via nala]
  N --> U[nala update + upgrade]
  U --> DL[Téléchargements<br/>Burp · PEASS · SecLists · rockyou · eza]
  DL --> CFG[Config locale<br/>peda/.gdbinit · impacket · aliases]
  CFG --> D[docker pull ubuntu + debian]
```

### État vérifié, divergences

- **Cahier Hexa : manquant.** Aucun cahier Shortstaller dans `Dashboard-Projets`, branche `hexa/cahiers-des-charges`, dossier `cahiers/` (vérifié le 14 décembre 2026) — aucune exigence inventée.
- **État du dépôt :** un seul fichier, `shortstaller.sh` (2 725 octets) ; **aucun README ni LICENSE avant ce document**. Description GitHub existante et 0 topic (à compléter côté navigateur) ; branche par défaut non confirmée ici.
- **Tests réellement exécutés : aucun.** Lecture statique du script uniquement — il n'a pas été exécuté (il exige root et modifie le système). Tout ce qui suit décrit ce que le code *tente* de faire, pas un résultat observé.
- **Hypothèses d'environnement :** distribution Debian/Ubuntu avec `apt`, `snap` disponible, architecture x86_64 (binaire `eza_x86_64-unknown-linux-gnu`), accès réseau, session root dont le `$HOME` est la cible des alias et dossiers créés.

---

Script Bash personnel de **bootstrap d'une machine de pentest Linux** : en une exécution en root, il installe les paquets de base, télécharge les outils offensifs courants, les wordlists, et pose les alias du quotidien. Pensé pour reconstruire vite un environnement de lab jetable — pas pour une machine de production.

> **⚠ À lire avant exécution.** Le script exige root, installe et télécharge beaucoup de choses sans confirmation, sans `set -e` (une étape en échec n'arrête rien), et n'est **pas idempotent** : le relancer duplique les alias, échoue sur les `mkdir` existants et ré-append dans `~/.gdbinit` / `~/.bashrc`. Relis-le en entier, lance-le dans une VM de lab, sur des systèmes que tu es autorisé à tester.

## Ce que le script installe (lecture du code)

| Étape | Contenu |
|---|---|
| Gestionnaire | `nala` via `apt`, puis `nala update` + `nala upgrade -y` |
| Paquets | `exa`, `gdb` (listé deux fois), `curl`, `wget`, `docker`, `docker-compose`, `terminator`, `bat`, `nano`, `iproute2`, `nmap`, `snap`, `cargo`, `ruby`, `python3` |
| Web pentest | Burp Suite Community 2024.1.1.6 (installeur Linux téléchargé puis exécuté) |
| Snap | `searchsploit`, `metasploit-framework` |
| PEASS | `linpeas.sh` dans `~/linpeas`, `winPEAS.ps1` + `winPEAS.bat` dans `~/winpeas` |
| Wordlists | SecLists (archive master) et rockyou dans `~/wordlists` |
| Shell | `eza` (dernier binaire GitHub) installé dans `/usr/local/bin/eza`, alias `ls`/`la` sur eza, `cat`/`bat` sur `batcat`, `upd`/`upg`/`maj`, `cl`, `cping` |
| Outils | `~/tools` : peda (cloné dans `~/peda`, sourcé dans `~/.gdbinit`), impacket (`pip install .`, exemples ajoutés au `PATH` via `~/.bashrc`) |
| Docker | `docker pull ubuntu` et `docker pull debian` |

## Usage

```bash
git clone https://github.com/Phewbility/Shortstaller.git
cd Shortstaller
# Relire le script d'abord. Puis, dans une VM de lab :
sudo bash shortstaller.sh
```

Sans root, le script affiche `Run this script has root.` et s'arrête.

## Bugs et limites connus (constatés à la lecture, non corrigés ici)

1. **URL Burp cassée** : `producta =community` contient un espace — le paramètre attendu est vraisemblablement `product=community` ; le téléchargement risque d'échouer ou de ne pas renvoyer l'installeur.
2. **rockyou incohérent** : le script télécharge `rockyou.txt` puis lance `gunzip rockyou.txt.gz` (fichier absent) et supprime le `.gz` — la décompression ne peut pas réussir telle quelle.
3. **Aucun `set -e`** : les échecs (réseau, snap, installeur Burp) passent silencieusement, l'état final est inconnu sans relire la sortie.
4. **Non idempotent** : `mkdir` sans `-p`, alias et lignes de config ajoutés en append à chaque exécution.
5. **Root vs utilisateur** : tout est installé/configuré pour root (`~`, `~/.bash_aliases`, `/root/tools/impacket/examples` dans le PATH) ; un usage quotidien en utilisateur non-root ne récupère ni les alias ni les dossiers.
6. **Doublons** : `gdb` deux fois dans la liste nala ; `exa` installé par paquet puis `eza` (son successeur) en binaire — seul eza est aliasé.
7. **Versions non épinglées** (sauf Burp) : `latest`/`master` partout, aucun checksum vérifié sur les téléchargements exécutés ensuite — à réserver à un lab.
8. `source ~/.bash_aliases` dans le script n'affecte pas le shell parent : les alias ne sont actifs qu'à la prochaine session.

## Structure du dépôt

```text
.
└── shortstaller.sh   # Script unique (Bash, root requis)
```

## Statut

Outil personnel de lab, non maintenu comme produit. Aucune licence n'est présente dans le dépôt à ce jour — à ajouter avant toute diffusion. Correctifs prioritaires si reprise : URL Burp, rockyou, `set -euo pipefail`, idempotence, cible utilisateur vs root.

## Licence

Aucune pour l'instant (pas de fichier `LICENSE` dans le dépôt).
