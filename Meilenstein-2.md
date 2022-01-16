
# Deployment und Testing

Die Application wurde von uns mithilfe des Services _Heroku_ deployed. Die URL, unter welcher unsere API erreichbar ist, ist folgende: _https://gdw2122-mgh.herokuapp.com_. Zum testen der API haben wird das Programm _Postman_ genutzt. Die von uns erstellen Test-Request, und die dazugehörigen Environments, sind hier zu finden: 
* [Postman Tests](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW%2021-22.postman_collection.json)
* [DEV Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEV.postman_environment.json)
* [DEPLOYED Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEPLOYED.postman_environment.json)

# Anwendungsszenario

Paul, Peter und Lisa wohnen während des Studiums in einer Wohngemeinschaft. Um das einkaufen zu erleichtern registrieren sie sich bei unserem Dienst und legen so ihre Benutzerprofile (_POST /user_) mit ihren Allergien (_POST /user/{userID}/allergies_), Vorlieben (_POST /user/{userID}/preferences_) und Abneigungen (_POST /user/{userID}/dislikes_) an. Paul gründet eine Gruppe (_POST /group_) im Dienst und fügt Peter und Lisa dazu (_POST /group/{groupID}/{userID}_). Jetzt kann Peter im Geschäft die EAN eines Produktes in den Dienst eingeben (_POST /product/{eanCode}_
_/product?eanCode={eanCode}&groupID={groupID}_) und kriegt angezeigt, ob dieses Produkt zu den Allergien, Vorlieben und Abneigungen der Gruppenmitgliedern passt. Wenn alles passt, kann er Rezepte über die eingebundene API beziehen (_/recipe/{eanCode}_
_/recipe?eanCode={eanCode}&groupID={groupID}&page={pageNumber}&random={boolean}_). Die Zutaten für das Rezept, kann er dann einkaufen.
<br><br>
Nach dem Studium gründen Paul und Lisa eine Familie. Sie nimmt seinen Nachnamen an (_PATCH user/{userID}_). Peter zieht aus und nutzt den Dienst nicht weiter, er tritt aus der Gruppe aus (_DELETE /user/groups/{groupID}_) und löscht sein Benutzerkonto (_DELETE /user/{userID}_). Paul entdeckt eine neue Zutat, welche ab sofort in seinen Vorlieben zu finden ist (_PATCH /user/{userID}/preferences_).