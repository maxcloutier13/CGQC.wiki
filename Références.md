
  

# CHVD View Distance

Ce mod vous permet de changer dynamiquement votre view distance selon si vous êtes à pied, en véhicule ou dans les airs.

**Contrôles**

Commencez par aller dans vos keybinds, assurez vous d'avoir au moins le menu d'accessible. Ça peut être utile d'inclure Increase/Decrease view distance si vous trouvez que vous êtes souvent en train d'ajuster ça.

  

![enter image description here](https://github.com/maxcloutier13/CGQC/wiki/img/chvd_controls.jpg)

  

**Menu**

Plutôt simple. Ajustez ça à votre goût. Généralement quand on est au sol on a besoin de moins de distance, mais c'est préférable d'avoir un terrain plus complexe. À l'inverse dans les airs c'est bon de voir loin mais les détails du terrain sont moins importants. Trouvez votre sweet spot.

![enter image description here](https://github.com/maxcloutier13/CGQC/wiki/img/chvd_menu.jpg)

  

***

# Radios dans les véhicules

**TLDR**: Quand vous entrez dans votre véhicule la première fois en début de mission utiliser votre *Ace interaction->Intercom->Crew->Open* et mettez le setting "WORK" sur l'option A. That's it. La radio 1 est connectée sur votre intercom, elle va rester quand vous êtes turned-out et ça va se reconnecter automatique quand vous allez rentrer dans le véhicules les prochaines fois.

  

  

## Intercom

  

L'intercom est connecté automatiquement quand vous entrez dans une des positions d'équipage: Driver/Gunner/Commander/Turret. Il permet de communiquer entres vous malgré le bruit ambiant, ainsi que de connecter les radios qui sont dans les racks du véhicule.

  

  

Vous pouvez confirmer visuellement que vous êtes connecté en regardant en haut à gauche de votre écran: La mention "Crew [R/T]" devrait être illuminée. Plus de détails sur cette section plus bas.

  

  

## Full Functional Crew Station (FFCS)

  

Console de contrôle de votre Intercom personnel.

  

**`Ace Interaction -> Intercom->Crew->Open`**

  

  

![Votre console de contrôle d'intercom personnel](https://github.com/maxcloutier13/CGQC/wiki/img/intercom.png)

  

  

1.  **WORK** - Radio Réception/Transmission
Permet de transmettre et de recevoir sur le rack correspondant. A = rack1, B = rack2 etc.

2.  **MONITOR** - Radio mode écoute
Permet de connecter un deuxième rack en mode écoute seulement. Notez l'option "ALL" à la fin.

3.  **Volume**
Votre contrôle personnel sur le volume de votre intercom. N'hésitez pas à l'ajuster.

4.  **INTERCOM** - Mode de transmission
*  *PTT* - requiert l'utilisation d'un push to talk spécifique pour l'intercom
*  *VOX/LIVE* - Permet de simplement parler directement.
*  *O/R* - Donne priorité à ce poste, quand vous transmettez ça va couper le micro des autres membres de l'équipage. Surtout utile pour le commandant.

  

  

**Autres fonctions**

  

Il y a aussi quelques fonctions avancées dans le menu du "master station"

  

  

**Start broadcast**

  

Mute les autres stations pendant que le master parle.

  

  

**Activate Accent**

  

Baisse automatiquement le volume des transmissions qui viennent de l'extérieur si quelqun est en train de parler sur l'intercom. Affecte toutes les stations. Peux être utile quand le chatter radio n'est pas essentiel et que vous vous concentrez sur le travail d'équipe. TE

  

  

## Indicateurs de connection

  

![enter image description here](https://github.com/maxcloutier13/CGQC/wiki/img/itercom_upper.png)

  

  

**Crew [R/T]**

  

*  *****Crew*****: signifie l'intercom d'équipage.

  

*  ***R***: Recevoir. Permet d'entendre les communication sur l'intercom

  

*  ***T***: Transmettre. Permet de parler sur l'intercom

  

  

**PAX**

  

Représente l'intercom des passager. Tu peux te connecter dessus si tu veux communiquer avec les gens derrière. Un des passager peux aussi se connecter sur l'intercom "Crew". Utile pour communiquer entre vous malgré le bruit ambiant.

  

  

**Rack1/Rack2**

  

Les 2 racks à radio du véhicule.

  

  

Donc si je veux utiliser la première radio pour recevoir/transmettre, je met le sélecteur "WORK" sur l'option A. On vois l'option Rack1 s'illuminer et me confirmer que j'ai accès à R/T.

  

  

![enter image description here](https://github.com/maxcloutier13/CGQC/wiki/img/intercom_chA.png)

  

  

Vous pouvez aussi aller changer les settings des radios comme d'habitude avec ace interaction, changer les channels ou mettre ça à gauche/droite question de clarifier un peu d'ou viennent les coms.

  

  

## Téléphone d'infanterie

  

Option visible dans Ace Interaction. Sur certains véhicules c'est dans l'intéraction principale dans le milieu du véhicule mais parfois c'est placé à un endroit spécifique... décrochez ça et vous pouvez parler au crew. À l'inverse le crew peux faire sonner le téléphone pour attirer l'attention de l'infanterie.