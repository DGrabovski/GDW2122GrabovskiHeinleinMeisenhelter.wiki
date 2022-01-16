Nach dem aufstehen? (;
<br>.
<br>.
<br>.
<br>Schön wärs ... :/ 


# Deployment und Testing

Die Application wurde von uns mithilfe des Services _Heroku_ deployed. Die URL, unter welcher unsere API erreichbar ist, ist folgende: _https://gdw2122-mgh.herokuapp.com_. Zum testen der API haben wird das Programm _Postman_ genutzt. Die von uns erstellen Test-Request, und die dazugehörigen Environments, sind hier zu finden: 
* [Postman Tests](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW%2021-22.postman_collection.json)
* [DEV Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEV.postman_environment.json)
* [DEPLOYED Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEPLOYED.postman_environment.json)

# Anwendungsszenario

Paul, Peter und Lisa wohnen während des Studiums in einer Wohngemeinschaft. Um das einkaufen zu erleichtern registrieren sie sich bei unserem Dienst und legen so ihre Benutzerprofile mit ihren Allergien, Vorlieben und Abneigungen an. Paul gründet eine Gruppe im Dienst und fügt Peter und Lisa dazu. Jetzt kann Peter im Geschäft die UPC eines Produktes eingeben und kriegt angezeigt, ob dieses Produkt zu den Allergien, Vorlieben und Abneigungen der Gruppenmitgliedern passt. Wenn alles passt, kann er Rezepte über die eingebundene API beziehen. Die Zutaten für das Rezept, kann er dann einkaufen.
Nach dem Studium heiraten Paul und Lisa. Sie nimmt seinen Nachnamen an. Peter zieht aus und nutzt den Dienst nicht weiter, er tritt aus der Gruppe aus und löscht sein Benutzerkonto. Paul entdeckt eine neue Zutat, welche ab sofort in seinen Vorlieben zu finden ist.