---
title: Cryptographie : ce que l'on sait des découvertes d'OpenAI et d'Anthropic
date: 2026-12-06
summary: Deux dossiers distincts ont été mélangés cette semaine : des papiers théoriques sur les lattices et des faiblesses non divulguées, à l'origine de l'alerte de la NSA.
tags: cryptographie, sécurité, post-quantique, ia
sources:
- Anthropic et OpenAI — déclaration commune sur les avancées récentes en cryptographie (5 déc. 2026) | https://www.anthropic.com/news/joint-statement-cryptography
- NSA — NSA Advises Immediate Transition to Post-Quantum Cryptography (2 déc. 2026) | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- ONCD, NSA et CISA — Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (2 déc. 2026) | https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- Anthropic — Four papers on lattices: a Lean 4 formalization (30 nov. 2026) | https://github.com/anthropics/formal-math/tree/main/lattices
- CIRG — Initial Assessment of Anthropic's Findings on Lattice Cryptography (30 nov. 2026) | https://cirg.org/statements/1/
- NIST — Statement on Implications of Recent Research on Cryptographic Security (3 déc. 2026) | https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
- Insurance Journal — NSA and Big Tech Sound Alarm Over AI Threat to Encryption (4 déc. 2026) | https://www.insurancejournal.com/news/national/2026/12/04/894569.htm
- Mozilla — Accelerating our post-quantum transition (3 déc. 2026) | https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- Filippo Valsorda — What to Make of the NSA Advisory (2 déc. 2026) | https://words.filippo.io/nsa-advisory/
- NSA — Immediate Actions to Push Toward Post-Quantum (déc. 2026) | https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
- The Hacker News — Google Chrome to Distrust P-256 CA Keys in March 2027 (4 déc. 2026) | https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
- OpenAI — Joint statement on transition to post-quantum cryptography (2 déc. 2026) | https://openai.com/index/joint-statement-post-quantum-cryptography/
- Cloudflare — Project Quantum Leap: Cloudflare will be fully post-quantum in 2027 (3 déc. 2026) | https://blog.cloudflare.com/project-quantum-leap/
- Le Monde Informatique — IA et cryptographie : l'ANSSI appelle à accélérer la transition post-quantique (4 déc. 2026) | https://www.lemondeinformatique.fr/cybersecurite-conformite/ia-et-cryptographie-l-anssi-maintient-le-cap-sur-2030
- Encryption Consulting — NIST IR 8547 Is Final: RSA and ECC Now Have an Expiry Date (5 nov. 2026) | https://www.encryptionconsulting.com/nist-ir-8547-final-pqc-transition/
---

OpenAI et Anthropic ont confirmé avoir trouvé des faiblesses dans des systèmes cryptographiques utilisés sur Internet. Les autorités américaines ont appelé à accélérer la transition post-quantique, sans nommer les algorithmes concernés.[1][2]

Le 2 décembre, la NSA, l'ONCD et la CISA ont publié des déclarations sur des découvertes affectant « certaines cryptographies actuellement utilisées ». Les agences ont estimé qu'elles ne présentaient pas de « menace immédiate et généralisée », tout en appelant à accélérer la transition vers la cryptographie post-quantique (PQC).[2][3]

Le 5 décembre, OpenAI et Anthropic ont confirmé être à l'origine de ces découvertes. Selon leur déclaration commune, des chercheurs des deux laboratoires ont trouvé séparément des faiblesses dans « une partie de la cryptographie qui protège Internet », lors de tests de modèles non publiés. Elles sont dans les mathématiques sous-jacentes et ont toujours existé, ne concernent pas les standards PQC du NIST et sont sans lien avec les travaux sur les lattices.[1]

<figure>
  <div class="fig-scroll"><img src="../img/crypto-chronologie.svg" alt="Frise chronologique du 30 novembre au 5 décembre 2026 : papiers d'Anthropic, déclarations de la NSA, du NIST et de l'ANSSI, puis confirmation d'OpenAI et d'Anthropic."></div>
  <figcaption><b>Figure 1</b> — Les annonces publiques qui ont encadré l'alerte du 2 décembre. Les documents ne nomment pas l'algorithme affecté.</figcaption>
</figure>

## Un premier dossier public : les lattices

Le 30 novembre, Anthropic a publié quatre articles sur les réseaux euclidiens, avec une formalisation en Lean 4. Ils décrivent une attaque quantique théorique en temps quasi-polynomial contre certaines versions de problèmes Module-LWE et Module-SIS, utilisés par ML-KEM (FIPS 203) et ML-DSA (FIPS 204).[4]

Les auteurs qualifient les algorithmes de « galactiques » : les bornes sont asymptotiques et ils ne sont pas pratiques pour les paramètres déployés.[4] Le CIRG a estimé que, même avec 2^1000 opérations quantiques, l'attaque resterait plus coûteuse que les meilleures attaques connues contre les plus petits paramètres. Il a recommandé de poursuivre la transition.[5]

Le NIST a réagi le 3 décembre : elle a dit rester « confiante dans la sécurité de ses standards post-quantiques » et prévoit un calendrier de dépréciation plus agressif.[6]

## Un second dossier, non détaillé

La déclaration du 2 décembre ne nommait ni les entreprises ni les algorithmes.[2][3] Le 5 décembre, OpenAI et Anthropic ont indiqué avoir signalé les faiblesses au gouvernement et collaborer avec lui sur le calendrier de divulgation. Elles ont avancé la migration de leurs systèmes à la PQC au premier semestre 2027, les systèmes critiques devant être migrés plus tôt, et restreint l'accès à leurs résultats.[1]

Selon le Financial Times, cité par l'Insurance Journal, les faiblesses n'affectaient pas RSA.[7]

<figure>
  <div class="fig-scroll"><img src="../img/crypto-deux-dossiers.svg" alt="Deux colonnes : à gauche les papiers publics sur les lattices et leur attaque quantique théorique, à droite les faiblesses non divulguées trouvées par OpenAI et Anthropic."></div>
  <figcaption><b>Figure 2</b> — Les deux dossiers ne portent pas sur les mêmes systèmes. La déclaration commune indique qu'ils sont sans lien.</figcaption>
</figure>

## Les indices disponibles

Ni les entreprises ni les agences n'ont nommé l'algorithme touché.[1][2] Plusieurs cryptographes ont formulé des interprétations à partir des documents publiés.[8][9]

Mozilla a déclaré que la nature des découvertes ne lui avait pas été communiquée, mais qu'elle comprenait qu'il y avait eu « une avancée substantielle en cryptanalyse classique d'au moins un cryptosystème à clé publique largement déployé ». Elle suppose qu'un tel système pourrait être à la portée d'acteurs étatiques, une « menace immédiate mais étroite » pour des cibles de grande valeur.[8]

Filippo Valsorda, ingénieur en cryptographie, a interprété l'avis de la NSA comme une invitation à quitter les courbes elliptiques de 256 bits. Il cite la recommandation de recenser les algorithmes autres que P-384 ou P-521 pour ECDH et ECDSA, ainsi que EdDSA, et de retenir RSA 3072 bits ou P-384 pour les racines de confiance.[10][9]

Google a annoncé que Chrome cesserait de faire confiance aux clés de CA en ECDSA P-256 à partir du 15 mars 2027. La mesure concerne les chaînes de certificats, pas la clé du site. Mozilla préférera P-384 à X25519 et P-256 quand l'hybride post-quantique n'est pas disponible.[11][8]

Aucune de ces annonces n'établit publiquement une attaque pratique contre P-256 ou une autre courbe.[11][7] La rumeur selon laquelle RSA-2048 aurait été cassé n'a pas été confirmée.[7]

## Les réactions de l'industrie et des autorités

Le 2 décembre, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI et Oracle ont soutenu l'appel à migrer vers les standards PQC du NIST.[12]

Cloudflare a avancé de 2029 à 2027 son objectif de passage complet à la PQC. 73 % des connexions de navigateurs à son réseau sont déjà chiffrées en post-quantique, mais les certificats d'authentification restent classiques.[13]

En France, l'ANSSI a publié un avis le 4 décembre : les résultats publics ne constituent pas, en l'état, une menace opérationnelle immédiate et ne remettent pas en cause ses recommandations. Elle maintient la migration des systèmes sensibles pour fin 2030, recommande l'hybridation et la crypto-agilité, et intégrera la menace quantique dans ses exigences de qualification dès 2027 pour les produits critiques, puis 2028 pour les autres.[14]

## Le calendrier réglementaire

Le NIST a publié la version finale de son rapport IR 8547 le 27 octobre 2026 : dépréciation de tous les algorithmes de signature et d'établissement de clés vulnérables au quantique après 2030, interdiction après 2035. RSA-3072, P-256 et Ed25519, qui avaient un délai jusqu'à 2035 dans le projet de 2024, sont concernés. ML-KEM-768 est recommandé par défaut, ML-DSA ou SLH-DSA pour les signatures.[15]

L'Executive Order 14412, signé le 22 juin 2026, fixe l'établissement de clés post-quantique au 31 décembre 2030 et les signatures au 31 décembre 2031 pour les systèmes fédéraux à fort impact.[15]

<figure>
  <div class="fig-scroll"><img src="../img/crypto-calendrier.svg" alt="Frise des échéances : NIST IR 8547 en 2026, Chrome et Cloudflare en 2027, dépréciation et key establishment en 2030, signatures en 2031, interdiction en 2035."></div>
  <figcaption><b>Figure 3</b> — Les échéances citées par le NIST, l'Executive Order 14412, l'ANSSI, Google et Cloudflare.</figcaption>
</figure>

## Ce qui reste inconnu

Les entreprises n'ont pas précisé les algorithmes affectés, si une exploitation nécessiterait un ordinateur quantique, ni le coût d'une attaque. Elles n'ont pas publié leurs méthodes ni le calendrier de leurs découvertes. Les agences n'ont pas nommé les algorithmes.[1][2][3]

À ce jour, aucune publication n'a établi d'attaque pratique contre les systèmes déployés sur Internet.[11][7]
