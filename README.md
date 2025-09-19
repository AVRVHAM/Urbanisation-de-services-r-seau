# 🖥️ Projet Réseaux – Urbanisation de services réseau

## 🎯 Objectif
Concevoir, configurer et tester une **infrastructure multi-sites** reliant deux sites d’entreprise et un fournisseur Cloud, en simulant l’architecture complète avec **GNS3**.

---

## 🏗️ Architecture mise en place
- **Deux sites d’entreprise** (Site 1 et Site 2) :
  - Segmentation avec **VLANs 10, 20, 31 et 32**  
  - Adressage IP hiérarchisé (plages privées + blocs publics dédiés)  
  - Services DHCP et NAT configurés sur les routeurs  

- **Un réseau opérateur** :
  - Routeurs de cœur (**RO1–RO4**) avec routage **OSPF dynamique**  
  - Routeurs de bordure (**RO11, RO21, RO31**) connectés aux clients et au Cloud  
  - Transport **MPLS/LDP** pour interconnexion des sites  

- **Un fournisseur Cloud** :
  - Connectivité assurée par **tunnels GRE** depuis les sites d’entreprise  
  - Routage statique pour contrôler le trafic entre VLANs internes et ressources Cloud  

---

## 🔧 Principales configurations
- **VLANs et ACL** sur les routeurs d’entreprise (RE1, RE2) pour isoler les flux applicatifs.  
- **DHCP** : attribution dynamique des adresses aux postes de chaque VLAN.  
- **NAT** : traduction des adresses privées → publiques pour l’accès Internet.  
- **OSPF** : routage dynamique dans le backbone opérateur pour assurer redondance et résilience.  
- **MPLS & LDP** : transport du trafic inter-sites via pseudowires.  
- **Tunnels GRE** : encapsulation IP entre sites et fournisseur Cloud.  
- **ACL inter-sites** : filtrage pour autoriser uniquement les flux nécessaires.  

---

## ✅ Résultats obtenus
- Connectivité validée par **ping, traceroute** entre VLANs, sites et Cloud.  
- **Wireshark** confirme la présence et le fonctionnement des labels MPLS.  
- Isolation des flux applicatifs réussie via ACL et segmentation VLAN.  
- Résilience assurée grâce à OSPF : recalcul automatique en cas de panne de lien opérateur.  

---

## 🚀 Améliorations envisagées
- Ajouter une liaison de secours sur chaque site avec un protocole de basculement (ex. **EIGRP**).  
- Sécuriser les tunnels GRE avec un chiffrement **VPN IPsec**.  
- Déployer une supervision réseau (**Zabbix, Syslog**) pour améliorer la détection des anomalies.  

---

## 📂 Outils et technologies utilisés
- **GNS3** (simulation réseau)  
- **Cisco IOS** (routeurs/switches virtuels)  
- **Wireshark** (analyse de paquets)  
- Protocoles : **VLAN, DHCP, NAT, ACL, OSPF, MPLS, LDP, GRE**  

---

✍️ **Auteur :** Djerabe Abraham Taoyal  
📚 **Projet académique :** RSX103 – Urbanisation de services réseau (CNAM)  
