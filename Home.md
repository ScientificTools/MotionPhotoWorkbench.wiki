Welcome to the MotionPhotoWorkbench wiki!

**Que fait cet outil** ? 
Il a pour but de traiter une video courte, ou une photo animée (smartphone, appareil photo prenant en rafale entre 20 et 80 images qu'il restitue en petit video), afin de pouvoir écarter les photos de mauvaise qualité, stabiliser l'animation, appliquer à toutes une amélioration de colorimétrie, de sélectionner une vue rectangulaire d'export suivant des ratios choisis, et enfin de reconstituer la video, avec une vitesse de défilement choisie, dans un format d'export standard, léger, et adapté aux pages Web.

**Qu'est-ce qu'une photo animée** ?
Simple ! Depuis le smartphone (ou un appareil photo adapté), on prend une photo comme d'habitude. L'appareil a déjà mémorisé 1s de video avant que vous ne déclenchiez, puis il continue encore 1s après, ce qui réalise une petite video courte de 20 à 80 images (en fonction de sa capacité à digérer votre fréquence de déclenchements).

**A quoi ça sert ? Qu' est-ce que ça apporte ?**
On peut se le demander... Lorsque cette image video sort du smartphone, c'est un fichier .JPG, qui contient par une astuce d'encodage une des photos fixes, suivi en fin de fichier d'un MPEG contenant la video. 
Aucun logiciel (presque) ne sait lire ces photos animées autrement qu'en constatant que ça ressemble à un JPEG (photo fixe) et en n'exploitant que le JPEG comme photo simple, et en oubliant le MPEG d'animation. 
Donc à quoi ça sert : pas grand chose... On est condamné à consulter l'animation depuis son smartphone ou appareil photo. A la limite, ça peut servir à choisir la meilleure photo de la rafale, mais pas d'exploitation de la video, simplement, sur une page WEB.

Pourtant, ces animations courtes apportent de la vie et du relief à une photo. Elles n'ont pas non plus la lourdeur des videos de 10 min.
En ornithologie, les oiseaux étant constamment en mouvement, 1s d'animation, c'est déjà un régal, une tranche de vie, comparé à une photo fixe, plastique, graphique, mais figée, comme empaillée.

**Quelles sont les difficultés ?**
En parlant d'ornithologie, les photos sont prises avec une longue vue, et un smartphone peu onéreux (digiscopie), ou un appareil photo avec fort téléobjectif. Avec le grossissement important, le confort idéal est d'avoir un trépied, et/ou au moins une optique stabilisée. Mais même là, une video a du mal à garder le sujet centré sur le lapse de temps. Plutôt bien avec un trépied (attention à ne rien faire bouger au moment de déclencher), passablement avec une optique stabilisée, impossible à main levée sans stabilisation.

Possesseur d'une longue vue stabilisée (par flemme de me déplacer avec un trépied), et d'un smartphone pour faire de la digiscopie, j'ai essayé les photos animées, et confronté à l'absence d'outil pour les retravailler, à l'heure de l'aide technique de l'IA dans le développement, je me suis lancé dans l'aventure de créer cet outil manquant. Je l'utilise pour moi, et le met à disposition sans contrainte de license, ni de code source pour tous ceux qui voudraient tenter l'aventure. MotionPhotoWorkBench est né avec des moyens limités : je n'ai pas de MAC, je tourne sous Windows, donc il n'est ciblé que Windows. Si ce projet arrive à intéresser une communauté, il grandira, mais pour l'instant, il a cette limite.

**Quels sources d'images peut-il traiter ?**
plusieurs sources variées : 
- un répertoire avec des photos numérotées déjà extraites (par exemple des photos en rafale extraites d'un appareil photo)
- des vidéos d'un peu tous les formats standards - mais courtes s'il vous plait, avec 2s, vous aurez besoin d'à peu près 150Mo de disque pour le traitement, alors pour 1 min, ça fait... 4,5 Go ?
- des images animées sortant de smartphones tels que google Pixel, Samsung, iPhone, avec leurs formats propriétaires...

**attention**, en l'état, limité par mon budget smartphone, j'ai utilisé le google Pixel (9A qui a la bonne idée de ne posséder que 2 objectifs, ce qui est pratique en digiscopie). Ne disposant pas de Samsung ou iPhone (encore question de budget), je suis preneur de vos retours, et si vous m'envoyez des exemples de photos, je me ferai fort des les rendre compatibles - c'est un peu le but.

**Un exemple de ce que fait MotionPhotoWorkBench**

Voici une image extraite du smartphone (mais déjà exportée en format webm par MotionPhotoWorkBench) sans la stabilisation, pour se rendre compte
 
[rougeGorge_source.webm](https://github.com/user-attachments/assets/6a9e5c65-248a-49af-a273-41ece9fb6861) (image source 3,5 Mega. extraction en webm 0,54 Mega)

Après traitement de la stabilisation, colorimétrie, cropping avec proportion choisie, et effet yoyo (chacun étant à la décision de l'utilisateur), **entre  5min et 20min** de manipulations et traitements, on obtient une vidéo au format WEBM (ou MPEG, WEBP, GIF animé) légère de **0,3 Mega**, utilisable sur une page WEB, comme une image classique avec une simple balise HTML, ou un lecteur video pilotable standard multi-navigateur : 

[RougeGorge__stabilise_roundTrip_1ImageSur2_colorimetrie.webm](https://github.com/user-attachments/assets/bb597a6b-fac5-4b98-9630-c5bc78e0f8cc)

La taille de **0,3 Mo** est bien légère, écologique, presque étonnante comparée à une image simple. Après, il n'y a pas de magie, une photo fixe peu compressée apportera toujours plus de détail, mais pour une visualisation écran, la photo animée apporte ce plus de vie et de relief : son but n'est pas de pouvoir être imprimée. Les photos graphiques et les video documentaires ont leur intérêt propre. Les photos animées sont inclassables entre les deux, ni photo, ni video, mais les deux à la fois; leur plus, c'est la vie, le comportement du sujet et le relief, l'instant capturé et pétillant.
Pour le rapport taille/qualité, le format WEBM est bluffant, presque écologique. Mes résultats oscillent entre 300Ko et 1Mo, rarement plus, en moyenne 500Ko, donc pas de honte à avoir pour les présenter sur des sites WEB.

Attention, si le résultat fait **0,3 Mo**, l'espace de travail temporaire sur disque a nécessité **163Mo**, pour **45 images** : et oui, il faut stocker temporairement les images extraites, colorimétrées et alignées puis croppées avant de pouvoir reconstituer une video et les images sont extraites et traitées au format intermédiaire PNG pour ne pas ajouter de pertes à la compression. Cet espace est bien sûr libérable à la fin, et le travail effectué peut être sauvegardé sans les images dans un fichier projet.

PUB (mais sans intérêt personnel), vous pouvez voir plus d'exemples de résultats sur mon site de balade ornithologique et nature en ville : https://www.baladechampvert.fr


