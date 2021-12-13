# Projektidee

### Ausgangsszenario<br>
Die deutsche Esskultur hat sich in Folge der Industrialisierung der Lebensmittelproduktion des letzten Jahrhunderts stark verändert. Durch die Globalisierung haben exotischere Waren Einzug in deutsche Supermärkte gefunden und sind zur Normalität geworden. Gleichzeitig ist die Auswahl der möglichen Kochrezepte, die sich aus der gesteigerten Auswahl der Zutaten ergibt, deutlich angestiegen. Auch der Trend zu bewussterer Ernährung ist in den letzten Jahren immer deutlicher geworden. Inhaltsstoffe und Zusätze bei Lebensmitteln spielen für viele Verbraucher eine immer deutlichere Rolle im Einkaufsverhalten bei der Auswahl der richtigen Lebensmittel. Allergien gegen bestimmte Lebensmittel oder Zusätze sind heutzutage ebenfalls keine Seltenheit mehr und stellen die betroffenen Angesichts der häufigen Vermischung von verschiedensten Bestandteilen in Lebensmitteln vor große Herausforderungen.

### Erste Projektidee<br>
Zu Entwickeln ist eine Anwendung in Node.js. Die Anwendung bekommt als Input einen Barcode ( hier in EAN/UPC Dezimaldarstellung ), sowie Individuell angepasste Profile mit Vorlieben und Unverträglichkeiten von zum Beispiel im selben Haushalt lebenden Personen und sucht Anhand dieser Filteroptionen, die Inhaltstoffe oder bestimmte Lebensmittel ausschließen, passende Rezeptvorschläge. Einzelne Profile können zu festen Gruppen von mehreren Personen zusammengefasst werden, die in der Filteroption dauerhaft berücksichtigt werden. Die Liste von Inhaltstoffen, sowie die Rezeptauswahl, wird über eine REST-Schnittstelle in die Anwendung eingebunden.<br>

### Anwendungsfall Szenario<br>
In der folgenden Beschreibung handelt es sich um einen fiktiven, möglichen Anwendungsfall, für das von uns Entwickelte Tool. Alle Personen  sind fiktiv und stellen keine realen Persönlichkeiten dar, es dient allein der Projektbeschreibung.<br><br>
Melanie ist neu in Ihrer Wohngemeinschaft. Die Gemeinschaft hat als Teil ihrer Mitbewohnervereinbarung beschlossen, dass jedes Mitglied im Wechsel einmal die Woche einkaufen gehen muss und den wöchentlichen Kochplan für die gesamte Wohngemeinschaft erstellen soll. Diese Woche ist Melanie an der Reihe. Da Sie noch neu in Ihrer Wohngemeinschaft ist, hat sie noch wenig Kenntnisse über die Geschmäcker Ihrer Mitbewohner oder ob es unter Ihnen Allergiker gib. Um den Einkauf zu vereinfachen und um ständiges Nachfragen desjenigen, der mit einkaufen an der Reihe ist zu umgehen, hat sich die Wohngemeinschaft dazu entschlossen, die von uns entwickelte App zu nutzen. Die Mitglieder der Wohngemeinschaft haben alle einen Account erstellt, in dem Sie Ihre Allergien und Unverträglichkeiten, sowie Vorlieben und Abneigungen angegeben haben und sich als Gruppe registriert. Hierauf kann Melanie nun zurückgreifen. Indem sie beim Einkaufen den Barcode verschiedener Lebensmittel scannt, kann sie sofort sehen ob das von ihr gescannte Lebensmittel für alle Mitbewohner passend ist. Das gescannte Lebensmittel wird in der App angezeigt und farblich hinterlegt. Dabei sorgt eine farbliche Hinterlegung für den Unterscheidbarkeit: <br>
Grün ist ein Lebensmittel, das von ein oder mehreren Mitbewohnen als Vorliebe angegeben wurde und kein Mitbewohner als Allergie oder Abneigung angegeben hat.<br>
Weiß ist neutral, es gibt keine bekannten Vorlieben oder Abneigungen in der Gruppe.<br>
Gelb ist von einem oder mehreren Mitbewohnern als Abneigung angegeben, aber von keinem als allergisch angeben worden.<br>
Rot bedeutet, das ein oder mehrere Mitbewohner allergisch auf dieses Lebensmittel reagieren.<br>
Melanie scannt eine Packung Nudel und sieht, dass diese als grün angezeigt wird. Einer oder mehrere ihrer Mitbewohner haben Nudeln als Vorliebe angegeben. Sie kann nun auf Rezepte für Nudeln suchen klicken und bekommt im Anschluss eine Liste mit Nudelrezepten angezeigt. Die App filtert vor dem Anzeigen alle Rezepte, bei den Unverträglichkeiten oder Allergien bestehen. Ihr Mitbewohner Peter hat eine Allergie gegen Basilikum angegeben. Die App zeigt Melanie nun nur Rezepte ohne Basilikum. Melanie klickt nun ein Rezept an, das ihr gefällt und bekommt eine Zutatenliste angezeigt. Sie kann das Rezept nun speichern und diese Zutatenliste wird zu ihrer virtuellen Einkaufsliste hinzugefügt. Nachdem sie damit fertig ist, scannt sie eine Packung Milchreis. Leider ist einer ihrer Mitbewohner Lactose intolerant, daher wird ihr diesmal das Lebensmittel mit Rot angezeigt und sie muss sich nach etwas anderem umschauen. So kann Melina mit dem Scannen fortfahren, bis sie alles für den wöchentlichen Einkauf zusammen hat. Am Ende bekommt Melanie eine Einkaufliste für alle Zutaten, die sie über die Rezeptsuche gespeichert hat, angezeigt und kann diese Einkaufen. In der Wohngemeinschaft zurück kann diese nun die einzelnen gespeicherten Rezepte abrufen und so nach diesen täglich kochen.

# Domänenmodell

![Domänenmodell](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/documentation/images/Dom%C3%A4nenmodell%20V4.jpg)

# Anwendungslogik

Die Nutzer der Anwendung können ein Profil erstellen, in dem sie ihre Vorlieben, Abneigungen und Allergien angeben können. Außerdem können Sie Gruppen beitreten, wenn sie nicht nur für sich selbst einkaufen und kochen wollen, sondern z.B. in einer WG leben, in der sich die Leute mit dem Einkaufen und Kochen abwechseln.

Die Nutzer können den UPC/EAN Code eingeben und erhalten Angaben zu den Eigenschaften (z.B. die Nährwerte, Allergene, …) vom Produkt. Die Anwendung gleicht diese Eigenschaften mit den Vorlieben, Abneigungen und Allergien mit dem eigenen Profil bzw. mit denen der Gruppe, für die sie einkaufen wollen, ab und markiert diese entsprechend.

Auf Grundlage des „eingescannten“ Produktes kann man dann ein Rezept raussuchen lassen, das den Vorlieben, etc. entspricht. Die Nutzer können aber auch zufällige Rezepte raussuchen, die den Ansprüchen der Gruppe entsprechen, indem bestimmte Zutaten schon bei der Suche ausgeschlossen werden.

Die Zutaten der Rezepte könnten nun auch als Einkaufsliste exportiert werden oder an andere Apps, die diese Funktionalität übernehmen, weitergeleitet werden.

![](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/ef2b6930a3ebd16bd9f63706e164022de9e63ddc/documentation/images/Anwendungslogik.png)


# Konzeption der REST-Schnittstelle

[REST-Schnittstellen](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/documentation/images/REST-Tabelle.pdf)

Primärressource sind die einzelnen: user und group, authentification und product/recipe information.<br>
Subressource sind: allergies, preferences und dislikes.<br>
Listenressource sind alle: user, groups.<br>

## Allgemeine Statuscodes

Allgemeine Statuscodes: (Standard Statuscodes außer genauer in den Tabellen spezifiziert)<br>	
200 -> Bei erfolgreichem Request<br>
400 -> Falsche Syntax im Request<br>	
404 -> Ressource konnte nicht gefunden werden<br>
408 -> Timeout beim Request<br>
429 -> Der Client hat zu viele Request in einer bestimmten Zeit gesendet<br>	
500 -> Interner Server Error<br>
501 -> Methode nicht implementiert<br>	
503 -> Server gerade nicht erreichbar<br>


## Ressource User

<table>
   <tr>
      <th>Ressourcenname</th>
      <th>Verb</th>
      <th>Info</th>
      <th style="width:400px">Content-Type Request</th>
      <th style="width:400px">Content-Type Response</th>
      <th>Statuscode</th>
   </tr>
   <tr>
      <td>/user</td>
      <td>POST</td>
      <td>Erstellt einen Benutzer.</td>
      <td>{<br>
           "name":"string",<br>
           "surname": "string",<br>
           "email":"string",<br>
           "password":"string"<br>
          }</td>
      <td>{<br>
           "message":"string",<br>
           "code":"number"<br>
          }</td>
      <td>201 - Der Benutzer wurde erfolgreich angelegt.<br>
          409 - Der Benutzer existiert bereits.</td>
   </tr>
   <tr>
     <td>/user/{userID}</td>
     <td>PATCH</td>
     <td>Update einen Benutzer.</td>
     <td>{<br>
          "name":"string",<br>
          "surname":"string",<br>
          "email":"string",<br>
          "password":"string"<br>
         }</td>
     <td>{<br>
          "message":"string",<br>
          "code":"number"<br>
         }</td>
     <td>401 - Der Benutzer hat keine Berechtigung den Benutzer zu verändern.<br>
         403 - Der eingeloggte Benutzer hat keine Berechtigung den Benutzer zu verändern.<br></td>
   </tr>
   <tr>
     <td>/user/{userID}</td>
     <td>GET</td>
     <td>Gibt den Benutzer zurück.</td>
     <td>{<br>
          "userID":"number"<br>
         }</td>
     <td>{<br>
          "name":"string",<br>
          "surname":"string",<br>
          "email":"string",<br>
          "code":"number"<br>
         }</td>
     <td>401 - Der Benutzer hat keine Berechtigung auf die Benutzerdaten zuzugreifen.<br>
         403 - Der eingeloggte Benutzer hat keine Berechtigung die Daten dieses Benutzers einzusehen.<br></td>
   </tr>
   <tr>
     <td>/user/{userID}</td>
     <td>DELETE</td>
     <td>Löscht einen Benutzer.</td>
     <td>{<br>
          "userID":"number",<br>
          "password":"string"<br>
         }</td>
     <td>{<br>
          "message":"string",<br>
          "code":"number"<br>
         }</td>
     <td>401 - Der Benutzer hat keine Berechtigung den Benutzer zu löschen.<br>
         403 - Der eingeloggte Benutzer hat keine Berechtigung dazu, diesen Benutzer zu löschen.</td>
    </tr>
	<tr>
		<td>/user/groups/{groupID}</td>
		<td>POST</td>
		<td>Tritt einer Gruppe bei.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupID":"number",<br>
			 "groupPW":"string"<br>
			}</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Gruppe zu erstellen.<br>
			403 - Der eingeloggte Benutzer braucht eine Einladung um der Gruppe beitreten zu können.</td>
	</tr>		
</table>

## Subressource user/{userID}/allergies

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	<tr>
		<td>/user/{userID}/allergies</td>
		<td>POST</td>
		<td>Erstellt eine Liste an Allergien des Benutzers.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "allergies":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>201 - Die Liste wurde erfolgreich angelegt.<br>
			401 - Der Benutzer muss eingeloggt sein um eine Liste erstellen zu können.<br>
			403 - Der Benutzer muss als "richtiger" Benutzer eingeloggt sein, um die Liste für den entsprechenden Benutzer zu erstellen.<br>
			409 - Die Liste wurde bereits angelegt.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/allergies</td>
		<td>PATCH</td>
		<td>Updatet diese Liste.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "allergies":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu verändern.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu verändern.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/allergies</td>
		<td>DELETE</td>
		<td>Löscht die Liste der Allergien.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu verändern.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu löschen.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/allergies</td>
		<td>GET</td>
		<td>Gibt die Liste der Allergien zurück.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "allergies":"[string]",<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste einsehen zu können.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste einzusehen.
		</td>
	</tr>
</table>

## Subressource /user/{userID}/preferences

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	<tr>
		<td>/user/{userID}/preferences</td>
		<td>POST</td>
		<td>Erstellt eine Liste an Vorlieben des Benutzers.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "preferences":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>201 - Die Liste wurde erfolgreich angelegt.<br>
			401 - Der Benutzer muss eingeloggt sein um eine Liste erstellen zu können.<br>
			403 - Der Benutzer muss als "richtiger" Benutzer eingeloggt sein, um die Liste für den entsprechenden Benutzer zu erstellen.<br>
			409 - Die Liste wurde bereits angelegt.<br>
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/preferences</td>
		<td>PATCH</td>
		<td>Updatet diese Liste.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "preferences":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu verändern.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu verändern.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/preferences</td>
		<td>DELETE</td>
		<td>Löscht die Liste der Vorlieben.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu verändern.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu verändern.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/preferences</td>
		<td>GET</td>
		<td>Gibt die Liste der Vorlieben zurück.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "perferences":"[string]",<br>
			 "message":"string",<br>
			 "code":"number"<br>
			 }
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste einsehen zu können.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste einzusehen.
		</td>
	</tr>
</table>

## Subressource user/{userID}/dislikes

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	<tr>
		<td>/user/{userID}/dislikes</td>
		<td>POST</td>
		<td>Erstellt eine Liste an Abneigungen des Benutzers.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "dislikes":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>201 - Die Liste wurde erfolgreich angelegt.<br>
			401 - Der Benutzer muss eingeloggt sein um eine Liste erstellen zu können.<br>
			403 - Der Benutzer muss als "richtiger" Benutzer eingeloggt sein, um die Liste für den entsprechenden Benutzer zu erstellen.<br>
			409 - Die Liste wurde bereits angelegt.<br>
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/dislikes</td>
		<td>PATCH</td>
		<td>Updatet diese Liste.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "dislikes":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu verändern.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu verändern.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/dislikes</td>
		<td>DELETE</td>
		<td>Löscht die Liste der Abneigungen.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste zu löschen.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste zu löschen.
		</td>
	</tr>
	<tr>
		<td>/user/{userID}/dislikes</td>
		<td>GET</td>
		<td>Gibt die Liste der Abneigungen zurück.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "dislikes":"[string]",<br>
			 "message":"string",<br>
			 "code":"number"<br>
			 }
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Liste einsehen zu können.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Liste einzusehen.
		</td>
	</tr>
</table>

## Ressource /group

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	<tr>
		<td>/group</td>
		<td>POST</td>
		<td>Erstellt eine Gruppe.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupName":"string"<br>
			}
		</td>
		<td>{<br>
			 "groupID":"number"<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>201 - Die Gruppe wurde erfolgreich angelegt.<br>
			401 - Der Benutzer muss eingeloggt sein um eine Gruppe zu erstellen
		</td>
	</tr>
	<tr>
		<td>/group/{groupID}</td>
		<td>GET</td>
		<td>Gibt die Liste aller Gruppenmitglieder zurück.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupName":"string"<br>
			}
		</td>
		<td>{<br>
			 "groupmembers":"[string]",<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um die Mitglieder einer Gruppe einzusehen.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung, die Mitglieder dieser Gruppe einzusehen.
		</td>
	</tr>
	<tr>
		<td>/group/{groupID}</td>
		<td>DELETE</td>
		<td>Löscht eine Gruppe.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupName":"string"<br>
			 "groupID":"string"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um eine Gruppe zu löschen.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung diese Gruppe zu löschen.
		</td>
	</tr>
	<tr>
		<td>/group/{groupID}/{userID}</td>
		<td>POST</td>
		<td>Lädt Benutzer zu Gruppe ein.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupID":"number",<br>
			 "invUserID":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um Teilnehmer zu einer Gruppe einzuladen.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung Mitglieder zu dieser Gruppe einzuladen.
		</td>
	</tr>
		<tr>
		<td>/group/{groupID}/{userID}</td>
		<td>DELETE</td>
		<td>Löscht einen Benutzer aus einer Gruppe.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "groupID":"number",<br>
			 "DelUserID":"[string]"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um Mitglieder einer Gruppe zu löschen.<br>
			403 - Der eingeloggte Benutzer hat keine Berechtigung Mitglieder dieser Gruppe zu löschen.
		</td>
	</tr>
</table>

## Ressource authentification

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	</tr>
		<tr>
		<td>/login</td>
		<td>POST</td>
		<td>Loggt den Benutzer ein.</td>
		<td>{<br>
			 "userID":"number",<br>
			 "password":"string"<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>
		</td>
	</tr>
	</tr>
		<tr>
		<td>/logout/{userID}</td>
		<td>POST</td>
		<td>Loggt den Benutzer aus.</td>
		<td>{<br>
			 "userID":"number",<br>
			}
		</td>
		<td>{<br>
			 "message":"string",<br>
			 "code":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um sich ausloggen zu können.<br>
			403 - Der Benutzer muss als der "richtige" Benutzer eingeloggt sein um den entsprechenden Benutzer ausloggen zu können.
		</td>
	</tr>
</table>

## Ressource product/recipe

<table>
	<tr>
		<th>Ressourcenname</th>
		<th>Verb</th>
		<th>Info</th>
		<th>Content-Type Request</th>
		<th>Content-Type Response</th>
		<th>Statuscode</th>
	</tr>
	</tr>
		<tr>
		<td>/product/{eanCode}<br>
			/product?eanCode={eanCode}&groupID={groupID}
		</td>
		<td>GET</td>
		<td>Liefert die verarbeiteten Produktdaten zu einem Bestimmten Produkt zurück, und gleicht diese optional auch mit den Präferenzen einer bestimmten Gruppe ab.</td>
		<td>{<br>
			 "eanCode":"number"},<br>
			 "groupID":"string"}<br>
			}
		</td>
		<td>{<br>
			 "name":"string",<br>
			 "preferenceStatus":"number"<br>
			}
		</td>
		<td>401 - Der Benutzer muss eingeloggt sein um die Daten zu einem Produkt zu erfragen.<br>
			502 - Der Server hat eine ungültige Antwort von der genutzten Schnittstelle erhalten<br>
			504 - Vom Server genutzte Schnittstelle steht nicht zur Verfügung
		</td>
	</tr>
	</tr>
		<tr>
		<td>/recipe/{eanCode}<br>
			/recipe?eanCode={eanCode}&groupID={groupID}&page={pageNumber}&random={boolean}
		</td>
		<td>GET</td>
		<td>Gibt die verarbeitete Liste aller Rezepte zurück, welche das Produkt enthalten, und gleicht diese optional auch mit den Präferenzen einer Gruppe ab.</td>
		<td>{<br>
			 "eanCode":"number",<br>
			 "groupID":"string",<br>
			 "pageNumber":"number",<br>
			 "random":"boolean"<br>
			}
		</td>
		<td>// Kombinierte Liste von Rezepten.Siehe response von https://spoonacular.com/food-api/docs#Get-Recipe-Information angereichert mit dem "preferenceStatus" der Gruppe
		</td>
		<td>401 - Der Benutzer muss eingloggt sein um Rezepte zu erfragen.<br>
			502 - Der Server hat eine ungültige Antwort von der genutzten Schnittstelle erhalten<br>
			504 - Vom Server genutzte Schnittstelle steht nicht zur Verfügung
		</td>
	</tr>
</table>


# Externer Webservice

Zur Umsetzung des Projektes haben wir einen, oder mehrere Webservices gesucht, welche in der Lage sind, die Ansprüche aus der Anwendungslogik zu erfüllen. 

Genauer gesagt muss der Webservice Produkte nach EAN-Code identifizieren und informationen zu diesen zurückgeben können. Zu diesen Informationen müssen zwingendermaßen auch die in dem Produkt enthaltenen Stoffe gehören und im optimalen Fall auch bereits ob dieses Produkt bzw. die darin enthaltenen Stoffe für Allergiker gefährlich werden könnten. Außerdem benötigen wir einen Webservice, welcher in der Lage ist Rezepte, die bestimmte Produkte enthalten, rauszusuchen. Wie auch schon bei den Produkten ist es wichtig, ob Stoffe bzw. Produkte in dem Rezept enthalten sind, auf welche Allergiker reagieren könnten.

Bei der Suche haben wir mehrere APIs gefunden, wie z.B. Food Nutrition Information (https://rapidapi.com/hefesto-technologies-hefesto-technologies-default/api/food-nutrition-information/) oder auch Barcode Monster (https://rapidapi.com/jonata/api/barcode-monster/), welche in der Lage sind die Namen, Inhaltsstoffe, o.ä. zu Produkten zurückzugeben. Wir sind dann auf die Spoonacular API gestoßen (https://spoonacular.com/food-api). Diese API ist in der Lage die von uns geforderten Informationen über Produkte auf Grundlage des EAN-Codes herauszusuchen und auch Rezepte zurückzugeben, in welchen ein gewünschtes Produkt enthalten ist. Da diese API alle unsere Ansprüche erfüllt, haben wir uns dazu entschieden diese API in unserem Projekt zu nutzen. 

## Proof-of-Concept

Um sicherzugehen, dass wir die API wirklich nutzen können und eine reibungslose Verbindung möglich ist, haben wir einen POC durchgeführt. Das Ziel war eine Verbindung herzustellen und die Informationen zu einem bestimmten Produkt abzurufen.

### Beschreibung

Der Proof of Concept dient dazu, sicherzustellen dass eine Verbindung zu unserem Webservice hergestellt werden kann und der Webservice seinerseits in der Lage ist die Spoonacluar API zu erreichen, Requests abzusetzen und Responses zu erhalten. Dazu sind folgende Schritte umzusetzen:

1. Ein Webserver muss aufgesetzt werden
2. Der Webserver muss einen Endpunkt zur Verfügung stellen, an welchen eine UPC/EAN Nummer gesendet werden kann.
3. Der Webserver muss eine Verbindung zur Spoonacular API herstellen.
4. Wird der Endpunkt aufgerufen soll der Service die UPC/EAN Nummer nutzen um damit einen Request an die Spoonacular API zu senden.
5. Die Response der Spoonacular API soll als Response des ursprünglichen Requests zurückgegeben werden.

### Exit-Kriterien

Der PoC ist erfolgreich wenn folgende Kriterien realisiert worden sind:

1. Der Webserver ist über einen Endpunkt erreichbar.
2. Der Webserver hat erfolgreich einen Request an die Spoonacular API abgesetzt.

### Fail-Kriterien

Der PoC ist gescheitert wenn folgende Situationen eintreten:

1. Es kann kein Webserver aufgesetzt werden.
2. Der Webserver ist nicht über einen Endpunkt zu erreichen
3. Es kann keine Verbindung zur Spoonacular API hergestellt werden
4. Es kann kein erfolgreicher Request an die API abgesetzt werden.

### Fallback

Sollte der PoC scheitern, muss eine alternative API gesucht werden. Kann keine alternative API gefunden werden ist das Projekt damit gescheitert.

### Durchführung:

Der PoC konnte erfolgreich durchgeführt werden, der Code dazu ist in der [app.js](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/src/app.js) zu finden. Es sind alle Exit-Kriterien eingetroffen, bedeutet es konnte erfolgreich ein Request an unseren Webserver gesendet werden, welcher wiederum einen Request an die Spoonacular API absetzen konnte.


# Arbeitsmatrix

Im Grunde genommen haben wir immer zu dritt bei geteiltem Bildschirm die Aufgabenteile besprochen und oft auch ausgearbeitet. In einigen wenigen Fällen wurde angefangen ein Fragment zu erstellen, das dann von den einzelnen Teammitgliedern in Einzelarbeit zu Ende gebracht wurde.

Die allgemeine Aufgabenlast liegt bei rund 33% für jedes Teammitglied.
