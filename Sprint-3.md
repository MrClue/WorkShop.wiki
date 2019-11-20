# Opdateret UML klassediagram:
![](blob:https://imgur.com/d1824fee-2da3-4e89-91d8-ea7dc18967c5)

Sammenligning:
En væsentlig forskel på vores klassediagram og klassediagrammet i introduktionsvideoen er, at vi i stedet for at lave en ny klasse for VentilationsAktuatoren, der arver fra Actuator, har vi brugt en Enum til at angive hvilken slags Aktuator der er tale om.
Dette er godt, da der så ikke er tale om forskellige klasser der er sammenkoblet, men derimod en enkelt klasse.