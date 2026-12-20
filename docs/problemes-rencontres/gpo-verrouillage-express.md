# GPO de verrouillage absente de gpresult

Sur `PC01`, `gpresult /scope computer /r` affichait uniquement **Default Domain Policy**. Le délai de 120 secondes était présent dans SYSVOL, mais les versions ordinateur de `verrouillage_express` étaient à `0 / 0`. Windows traitait donc la GPO comme vide. [Microsoft Learn — Filtrage des GPO](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/5ead679e-5ec1-4f43-b927-1a339da316c7)

![Rapport gpresult de PC01 avant la correction de la GPO de verrouillage](images/gpo-verrouillage-express/gpresult-avant-correction.png)

J’ai enregistré **121 secondes**, puis **120 secondes** dans l’éditeur. Les versions AD et SYSVOL sont passées à `2 / 2`.

![Versions ordinateur de verrouillage_express passées de 0 à 2 dans AD et SYSVOL](images/gpo-verrouillage-express/versions-ad-sysvol-avant-apres.png)

Après actualisation, `verrouillage_express` apparaît dans les GPO appliquées à `PC01`. [Rapport gpresult après correction](../windows/06-configuration-gpo.md#vérification-côté-ordinateur)
