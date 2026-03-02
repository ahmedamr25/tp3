# tp3
Contexte global
Il s'agit de la mise en place d'une interception de trafic HTTP/HTTPS avec Burp Suite pour analyser le trafic d'un appareil Android.
Configuration de Burp Suite avec :

Un listener actif sur le port 8080 (interface loopback probablement)

Option pour télécharger le certificat CA de Burp
<img width="1512" height="836" alt="1" src="https://github.com/user-attachments/assets/35a297fa-a4c8-47c5-87a6-9d7defaaaf2c" />
<img width="538" height="725" alt="5" src="https://github.com/user-attachments/assets/e290eafe-8d5f-4027-9601-52faaf28d902" />
Machine avec IP 192.168.93.137/24 (interface ens33)
<img width="767" height="590" alt="2" src="https://github.com/user-attachments/assets/7c180d92-beb1-48b8-8ac4-ba1bf962ae6a" />
Configuration manuelle d'un proxy sur l'appareil Android

Proxy configuré avec l'IP 192.168.93.137:8080

C'est l'adresse de la machine Burp
<img width="432" height="812" alt="3" src="https://github.com/user-attachments/assets/57bf7df4-f4da-40e5-bae1-a889d6c0ea91" />
Capture de trafic montrant des requêtes vers neverssl.com et un site avec nom tronqué

Code 301 (redirection) pour une requête vers /online

Trafic HTTP (port 80) visible
<img width="902" height="73" alt="4" src="https://github.com/user-attachments/assets/ca939905-9760-4249-abfd-74ab57ef6d19" />
Menu d'installation de certificat sur Android

Plusieurs options : certificat CA, VPN/app, Wi-Fi
<img width="537" height="821" alt="6" src="https://github.com/user-attachments/assets/937f0538-bc96-49d7-9a89-d61cb3eebc9a" />



