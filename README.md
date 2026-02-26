# ******Système de gestion de réservations (JPA + Hibernate)******

Application Java demontrent avec JPA et Hibernate la gestion des relations suivantes entre les entités :
- OneToMany / ManyToOne.
- ManyToMany avec table de jointure.
- Cascade d’opérations.
- Suppression orpheline (orphanRemoval).

### *OneToMany*
- Utilisateur.java
<img width="529" height="122" alt="Capture d’écran 2026-02-26 100002" src="https://github.com/user-attachments/assets/5273e806-51a9-44a7-ac29-355ca1ca9bef" />

- Salle.java
<img width="533" height="100" alt="Capture d’écran 2026-02-26 100616" src="https://github.com/user-attachments/assets/6bb0fa41-4dac-4d66-80de-c120efd745a1" />

### *ManyToOne*
- Reservation.java

(vers Utilisateur)

<img width="547" height="162" alt="Capture d’écran 2026-02-26 100137" src="https://github.com/user-attachments/assets/77b1ec0b-3043-41bd-befb-16b64ae56e91" />

(vers Salle)
  
<img width="577" height="101" alt="Capture d’écran 2026-02-26 101914" src="https://github.com/user-attachments/assets/adf2d0c2-2531-488d-9b84-ebc638cba7da" />

### *ManyToMany*
- Salle.java
<img width="556" height="151" alt="Capture d’écran 2026-02-26 100257" src="https://github.com/user-attachments/assets/73f789dc-aa16-4747-8001-02cb076653be" />

- Equipement.java
<img width="593" height="119" alt="Capture d’écran 2026-02-26 100356" src="https://github.com/user-attachments/assets/38a20ade-7327-4f9b-b454-6ac3c25c3076" />

## *Diagramme de classe* 
<img width="506" height="259" alt="Capture d’écran 2026-02-26 101612" src="https://github.com/user-attachments/assets/be74cb6b-2e69-4348-aee5-69cde82cf923" />
