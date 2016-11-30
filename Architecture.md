# Dossiers principaux
* `app/manifests` : Informations essentielles de l'application  

* `app/java/com.sxp/androidsxp` : Interfaces graphiques principales  

* `app/java/com.sxp/core` : Modules récupérés du projet SXP (voir plus bas)  

* `app/java/com.sxp.androidsxp` : Fichiers de tests  

* `app/java/correct/javax` : Classes écrites pour rendre '_javax_' muet

* `app/java/libraries` : Librairie [PeerDroid](https://code.google.com/archive/p/peerdroid/) indispensable au fonctionnement d'AndroidSXP  

* `app/assets/js` : Frontend (fichiers HTML, CSS et JavaScript)  

* `app/res` : Dossiers dédiés à la programmation Android

Plus :   
* `build.gradle` : Fichier de configuration pour Gradle

# Modules
Ils se situent tous dans `app/java/com.sxp/core/`.  

--- Extrait du Wiki de SXP ---  
* controller : the main, instantiates everything, processes requests
* crypt : signing, encrypting, hashing
* network : P2P
* rest : a server, listening to requests and passing them to the controller

# Décomposition des modules
Les modules "_network_" et "_rest_" contiennent 3 packages : _api_, _factory_ et _implt_  

--- Extrait du Wiki de SXP ---  
  
![](http://img11.hostingpics.net/pics/80738568747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f313969546c486c3950555f4f55593758693863597877344e3246367338386e537765616c42326a77495841412f7075623f773d39353826683d313936.png)  
  
La librairie PeerDroid est utilisé, entre autres, dans le module "_network_", dédié au P2P :   
 
![](http://img11.hostingpics.net/pics/221482Main.png)
  
Consulter les modules du Wiki pour plus de détails.