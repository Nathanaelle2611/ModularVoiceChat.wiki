Il est en effet possible, et très simple de développer des addons pour ModularVoiceChat!

# Développer un addon
Un addon ModularVoiceChat est avant-tout un mod Forge à part entière. En effet, vous intéragirez avec le mod, et le vocal via des events!
Il est donc nécessaire d'être un minimum expérimenté dans la création de mods, et familiarisé avec le système d'evènement de forge.


***


# Les events
Afin de modifier et ajouter des fonctionnalités au vocal, vous devez utiliser des events. A ce titre, il y en a des divers et variés pour chaque étape du transfert de voix, afin de vous laisser le plus libre dans la customisation!

Pour chaque event, la catégorie sera divisée en deux parties. Celle contenant les variables (que l'on peut get, et set via des getters et des setters), et les méthodes, que l'on peut utiliser pour différentes choses.

***

## HearDistanceEvent (Serveur)
Cet event vous permet ni plus ni moins de modifier la distance à laquelle un joueur peut être entendu. En effet, il est appelé lors du test de distance si le mode choisi est `distanced`.

### Variables
 - `EntityPlayer` **speaker**: Le joueur qui parle
 - `int` **distance**: simplement la distance à laquelle le joueur peut être entendu.

***

## StartVoiceRecordEvent (Client)
Cet event est appelé juste avant que le joueur ne commence à parler.

***

## StopVoiceRecordEvent (Client)
Cet event est appelé juste après que le joueur ai cessé de parler.

***

## VoiceRecordEvent (Client)
Cet event est appelé juste avant qu'un packet audio soit envoyé au serveur. Vous pouvez l'utiliser pour appliquer des modifications à l'audio. (Cela nécessite des connaissances en manipulation d'audio.)

### Variables
 - `byte[]` **recordedSamples**: Les données audio qui vont être envoyées au serveur sous forme d'un tableau de byte.

***

## VoicePlayEvent
Cet event est appelé juste avant que la voix d'un joueur soit lue. Vous pouvez l'utiliser pour appliquer des modifications à l'audio. (Cela nécessite des connaissances en manipulation d'audio.)
Vous pouvez aussi modifier le volume auquel l'audio sera joué.

### Variables
 - `byte[]` **recordedSamples**: Les données audio qui vont être envoyées au serveur sous forme d'un tableau de byte.
 - `int` **volume**: Le volume (sur 100) auquel sera joué l'audio reçu.