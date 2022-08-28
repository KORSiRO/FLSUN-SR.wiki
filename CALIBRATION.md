**La calibration est une chose très importante sur nos machines.**  
**Sans réaliser ces étapes vous n'aurez pas de bon résultat et vos impressions ne vous donnerons pas entières satisfactions.**

**Nous allons voir aujourd'hui quelles calibrations effectuer sur nos SR pour en tirer le meilleur !**
<p align="center">  
  <img src="https://user-images.githubusercontent.com/62854582/167669092-4a8a8bbb-ee5d-487c-b9f2-bc66dcab2f81.png" width="1666"/>  
</p> 
 
***Si vous souhaitez utiliser Pronterface, il vous suffit de connecter votre imprimante en USB à votre PC et de lancer "Pronterface".  
Établir la connexion entre les deux en choisissant le bon port COM et le Baudrate qui convient.***  
<img src="https://user-images.githubusercontent.com/62854582/187065631-1000f874-3574-4e21-bb34-aafe0d84e45d.png" width="400"/>   

***Si vous utilisez Octoprint il vous suffit de vous rendre dans le Terminal depuis la page web d'Octoprint et de suivre les mêmes procédures.***

# 1. PID buse

- Entrez la commande
   - `M106 E0 S255` *(mise en route du ventilateur de la buse)*
- Entrer la commande  
  - `M303 E0 S210 C8` *(8 cycles de chauffe à 210°)*
- Une fois le PID terminé, entrer la commande  
  - `M301 P... I... D...` *(remplacer `...` par les nouvelles valeurs)*
- Entrer la commande  
  - `M500` *(Sauvegarder)*
- Entrer la commande  
  - `M106 E0 S0` *(Couper le ventilateur de la buse)*

# 2. PID Bed 

- Entrer la commande  
  - `M303 E-1 S60 C8` *(8 cycles de chauffe à 60°)*
- Une fois le PID terminé, entrer la commande  
  - `M304 P... I... D...` *(remplacer `...` par les nouvelles valeurs P, I et D)*
- Entrer la commande  
  - `M500` *(Sauvegarder)*  

# 3. Extrudeur  

- Faire une marque à **120 mm**
- Chauffez votre buse à la température habituelle avec la commande
  - `M109 S...` *(remplacer ... par votre température)* 
- Extruder **100mm** grâce aux commandes suivantes :   
  - `M83` *(pour passer en mode relatif)*  
  - `G1 E100 F100` *(pour extruder 100mm)*
- Relever la longueur extrudée
- Récupérer les Steps actuel avec la commande  
  - `M503` et rendez vous à la ligne `M92` et relever la valeur `E...`
- On fait le calcul suivant :   
  - `Steps actuel x 100mm` = `Steps pour 100mm`
  - `Steps pour 100mm / Longueur extrudée` = `Nouvelle valeur Steps`  
- Entrer la commande :
  - `M92 E...` *(remplacer `...`par la nouvelle valeur trouvée, deux décimales maximum)*  
- Entrer la commande :
  - `M500` *(Sauvegarder)*  

# 4. Delta Calibration 

<img src="https://user-images.githubusercontent.com/62854582/164052174-66a85777-bf06-4e9e-a63b-a6fb0d2b1a4f.png" width="350">

- Connecter la sonde pour le leveling
- Chauffer le lit à votre température habituelle 
- Entrez la commande   
  - `G33 V3`  

`Après avoir réalisé la Delta Calibration, vous devriez avoir une valeur "std dev:"`  
`Si cette valeur est supérieur à 0.2 c'est qu'il y un problème de structure sur votre machine`  
`La valeur obtenue doit être d’environ 0.08 ou moins`  
- Attendre la fin de la calibration et enregistrer avec la commande  
  - `M500`
- Effectuez ensuite un Bed Leveling et sauvegardez

**Si besoin, se référer aux documents :**  
- [Delta Calibration Calculator](https://github.com/Guilouz/Marlin-SuperRacer-MKS-Nano-V3/files/8146727/Delta.Calibration.Calculator.zip) *(Guilouz)*  
- [Delta Calibration](https://github.com/Foxies-CSTL/Marlin_2.1.x/wiki/2.SETTINGS-THE-PRINTER#24-dimensions) *(Foxies)*

# 5. Z-Offset

- Ajustez votre Z-Offset directement depuis Octoprint ou depuis l'écran de la SR
- Réglez votre Z Offset :
- Désactiver les Endstops avec la commande 
  - `M211 S0`
- Chauffer la buse à votre température d'impression (sans filament pour éviter qu'il ne coule de la buse)
- Chauffer le lit à votre température d'impression
- Déplacer la buse à la hauteur Z=0
- Placer un papier et ajuster le Z-Offset
- Une fois la valeur Z-Offset trouvée entrer la commande
  - `M851 Z-…` *(remplacer … par votre valeur)*
- Sauvegarder avec la commande 
  - `M500`
- Réactiver les Endstops avec la commande  
  - `M211 S1`

# 6. Flow / débit

***Le flow ou débit est le volume de filament qui est extrudé.  
Le débit est fournis par votre slicer selon les paramètres que vous sélectionnez.  
Nous allons voir comment imprimer un modèle qui va vous permettre de calculer le débit de filament.***

**1.** Commencez par télécharger ce cube au format STL : [Cube flow](https://www.mediafire.com/file/7y6nyk1ujgik85w/cube+flow.stl/file)  
**2.** Ouvrez le STL sous Cura (ou autre slicer) et modifiez les paramètres d'impression afin de passer d'un cube plein à un cube creux avec une seul paroi par côté et une seule couche pour le dessous en suivant les indications ci-dessous.
<p align="center">  
  <img src="https://user-images.githubusercontent.com/62854582/187071357-f24b6167-ee26-4066-b9e4-61472c187431.png" width="1000"/>  
</p>  

**Sous Cura :**  

- Hauteur de couche `0.2`
- Largeur de ligne `100%`
- Épaisseur de la paroi `0.4`
- Nombre de lignes de la paroi `1`
- Épaisseur du dessus/dessous `0.4`
- Couches supérieures `0`
- Couches inférieures `1`
- Remplissage `0%`
- Débit `100%`  

**Se référer au document [Calibration du débit/flow avec Cura](https://github.com/KORSiRO/FLSUN-SR/blob/main/Calibration/Calibration%20du%20d%C3%A9bit%20avec%20Cura.pdf) pour le calcul de votre débit**


# Liens utiles

- [Delta Calibration](https://github.com/Foxies-CSTL/Marlin_2.0.x/wiki/2.SETTINGS-THE-PRINTER#21-delta-calibration) *(Foxies)*
- [Calibration et réglages](https://github.com/Foxies-CSTL/Marlin_2.0.x/wiki/2.SETTINGS-THE-PRINTER) (*Foxies*)
- [Vidéo Delta Calibration](https://www.youtube.com/watch?v=kgCOhYoABYo&ab_channel=IAMAMAKER) (*IAMAMAKER*)
