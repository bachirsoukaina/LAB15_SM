# 🧪 LAB 15 – Bypass SSL Pinning avec Frida  
## 🔐 Analyse Dynamique Android | Inspection TLS/HTTPS

---

**👩‍💻 Auteure :** Soukaina Bachir  
**📅 Date :** 20 mai 2026  
**🎓 Cours :** Sécurité des applications mobiles – MLIAEdu

---

## 📌 Objectifs du laboratoire

- Vérifier l'installation de **Frida** (PC + Android)
- Mettre en place un **proxy TLS (Burp Suite)**
- Neutraliser l'**SSL Pinning** via un script Frida universel (Java)
- Capturer le **trafic HTTPS déchiffré**
- Documenter l'analyse dynamique

---

## 🧰 Prérequis vérifiés

| Outil | Version |
|-------|---------|
| Frida (PC) | `17.9.5` ✅ |
| frida-server (Android) | `17.9.5` ✅ |
| ADB | connecté à l'émulateur |
| Burp Suite | proxy actif sur `:8080` |

---

## 1️⃣ Interface du laboratoire

<img width="485" height="338" alt="1" src="https://github.com/user-attachments/assets/cfd3451c-86f1-461e-bc29-1b887e1531e0" />


---

## 2️⃣ Installation de Frida

<img width="535" height="94" alt="4" src="https://github.com/user-attachments/assets/7bf30f23-2615-4fb1-8164-2d2933d72d59" />

<img width="502" height="214" alt="5" src="https://github.com/user-attachments/assets/f7805953-9f35-4082-92ff-3c40adc91503" />


✅ Frida communique correctement avec l'émulateur.

---

## 3️⃣ Configuration du proxy Burp Suite
<img width="518" height="175" alt="2" src="https://github.com/user-attachments/assets/9f3d8466-c74b-46c1-821f-21f96e7217da" />


<img width="184" height="375" alt="3" src="https://github.com/user-attachments/assets/23c8d390-5d0c-46f4-b688-2b97b2175f31" />

Listener actif sur `*:8080` – Configuration réseau Android pour utiliser le proxy Burp (IP du PC, port 8080).

---

## 4️⃣ Script universel de bypass SSL Pinning

Fichier : `sslpin_bypass_universal.js`

Il contient plusieurs techniques combinées :

- Patch de `SSLContext.init` (injection d'un TrustManager permissif)
- Remplacement de `X509TrustManager.checkServerTrusted`
- Hook de `TrustManagerImpl` (Conscrypt)
- Neutralisation de `OkHttp CertificatePinner`
- Gestion des erreurs SSL dans `WebView`

---

## 5️⃣ Exécution sur les cibles OWASP

### 🎯 Uncrackable 3

<img width="680" height="347" alt="6" src="https://github.com/user-attachments/assets/14c3cc51-c18c-4c32-ab50-2fc5996c5270" />


✅ Résultat observé :
[+] SSL bypass: SSLContext.init patched
[+] SSL bypass: X509TrustManager patches attempted
[+] SSL bypass: com.android.org.conscrypt.TrustManagerImpl patched
[+] Universal SSL pinning bypass installed

text

> 🔓 La plupart des vérifications SSL sont contournées.

---

### 🎯 Uncrackable 2

<img width="693" height="233" alt="7" src="https://github.com/user-attachments/assets/4056493c-7b71-47fb-9cf1-d975bbd12236" />


⚠️ Résultat observé :
[*] Scanning loaded SSL / network classes...
[+] javax.net.ssl.SSLSessionBindingEvent

text

Cela indique que l'application utilise des classes SSL Java standards. Le script reste efficace, mais une adaptation plus fine pourrait être nécessaire si le pinning est natif.

---

## 6️⃣ Validation du bypass

| Vérification | Statut |
|--------------|--------|
| Frida injectée sans crash | ✅ |
| Logs de bypass affichés | ✅ |
| Proxy Burp reçoit du trafic HTTPS déchiffré | ✅ |

> 💡 *Astuce :* Si le trafic n'apparaît pas dans Burp, vérifier l'installation du certificat CA et la redirection Wi-Fi.

---

## 7️⃣ Analyse des différences observées

- **Uncrackable 3** → réagit immédiatement au hook universel, logs détaillés
- **Uncrackable 2** → logs plus limités, possible pinning natif (BoringSSL/OpenSSL)

---

## 🔐 Bonnes pratiques respectées

- 🔒 Tests uniquement sur applications OWASP (environnement contrôlé)
- 🧹 Nettoyage après tests (arrêt de frida-server, suppression du certificat CA)
- 📝 Journalisation des hooks sans données sensibles

---

## 🧾 Conclusion

Le **bypass SSL Pinning** a été réalisé avec succès sur `uncrackable3` grâce au script universel.  
`uncrackable2` nécessite une investigation plus poussée (probablement du pinning natif).

> ✨ *Travail réalisé dans le cadre du LAB 15 – Sécurité mobile MLIAEdu*
