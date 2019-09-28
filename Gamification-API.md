
* [Oyunlaştırma API'leri](#APIs)
* [LDAP Apileri](#ldap)  
* [Düello Apileri](#challenge)  
* [Turnuva Apileri](#tournament)  


## API URL adresi 
API platformu olarak imona.com servisleri kullanılacaksa, API servis URL'lerindeki {domain_name} parametresi için aiağıdaki URL kullanılacaktır;
https://www.imona.com/platform/rest/service/gamifyit
Kendi firmanızda bir kurulum yapılmışsa, kurulum adresini aşağıdaki URL adresi yerine koymalısınız
https://[URL]/platform/rest/service/gamifyit

Servisleri POSTMAN uygulaması üzerinden çalıştırabilirsiniz. Aşağıdaki Postman collection dosyasını Postman uygulamasına import ederseniz birçok servis için arayüzlere ulaşabilirsiniz;  
https://www.dropbox.com/s/uo4egx3cfrxobxy/Gamification%20APIs.postman_collection.json?dl=1

# APIs
## Aksiyon Gönderme API'si
* **CreateAction veya FeedAction (Secure Api)**, oyuncunun hangi aksiyonu nezaman yaptığı bilgisini ve varsa aksiyonla birlikte gelen ek parametreler/bilgiler içerebilir.  
* Platformda oyun tanımı ve konfigurasyonu yapıldıktan sonra CreateAction/FeedAction servisini kullanarak oyunu data ile beslemeye başlayabiliriz.  
* Oyuncuların yapacakları aksiyon tanımlamalarını platformdan yapıyoruz.  
* Platforma https://imona.com/store/dev adresinden elinizdeki kullanıcı adı ve şifre ile girebilirsiniz  
* Her aksiyon tanımının bir idsi oluyor, mesela urunSatis aksiyonu. CreateAction/FeedAction Servisinde oyuncu hangi aksiyonu yaptıysa actionId bilgisinde bu değeri göndermeniz gerekiyor.  
* Bir diğer konu ise aksiyonla birlikte gelecek olan ek parametreler gönderebilirsiniz. Platform tarafında bu parametreleri kullanabiliyoruz şöyle ki : aksiyon üzerinde ek kriterler tanımlayıp farklı puanlar verebiliyoruz. Bunun için platform tarafında bu parametreleri tanımlamak gerekecek. Örn. parametre: Segment, Tipi: String gibi.  
* Tümparametreleri tanımlamak zorunda değilsiniz, koşullarda, puanlarda kullanacaklarınızı tanımlamanız yeterlidir.  
* Dikkat edilmesi gereken konu platformda tanımlanan parametrenin ismi aynı şekilde API den gelmeli.  
* Yani parametre isimleri sizin sistemden nasıl gelecek ise platformda da aynı isimde tanımlamamız gerekiyor.  

### FeedAction API (Secure API)

**id**: Oyuncu Id  
**actionId**: Oyuncunun yaptığı aksiyon (Platformda tanımlanan aksiyon id)     
**parameters**: Aksiyonla birlikte gelen ek parametreler array içinde tanımlanmalıdır.    
Parametreler map içinde key / value şeklinde gelmelidir. Örn. 
```
parameters: [{ "key" : "tutar", "value" : "500"}]
```
Gelecek olan "key" parametreleri, dinamik puanlarda kullanılacaksa platform tarafında tipiyle birlikte tanımlanması gerekir. Tanımlanmazsa normal sisteme kaydetmeye devam eder. Yani puanda / görevde kullanmak istediğiniz parametreler varsa, aksiyonda gelecek olan "key" değerlerini platformda tanımlamak ve kullanmak gerekmektedir.  
"value" değerleri String içinde gelmelidir. "500", "Kitle" vs..  
"value" boolean bir alan ise, true, false şeklinde gelmelidir.  

**createdAt**: Aksiyon Tarihi (dd/MM/yyyy hh:mm.ss.SSS) formatında gelmelidir.  
**referenceId**: Yapılan Aksiyonun referans idsi. Her aksiyon unique referans id ile gelmelidir.  

**Service Url** :<br>
```javascript
{domain_name}/platform/rest/service/gamifyit/FeedAction
```

**Headers**:  
```javascript
**Content-Type**: application/json  
**Authorization**: Basic xyz...
```
Authorization value değeri olarak oyunlaştırma platform login bilgileri kullanarak Basic Authentication yapılması gerekmektedir. Asagidaki tum API'lerde ayni şekilde Basic Authentication bilgisinin Header parametresi olarak iletilmesi gerekmektedir.

![](https://user-images.githubusercontent.com/2510054/43640681-78189cb4-9729-11e8-9a29-f1dd20b33613.JPG)





**Service Type** : **POST**  
<br>  
**Input Sample** :   <br>

```javascript
{
    "id": "volkangurol",
    "actionId": "testAction",
    "parameters": [ 
         { "key" : "tutar", "value" : "500"},
         { "key" : "musteriId", "value" : "m123"},
         { "key" : "aktif", "value" : true},
    ],
    "createdAt": "31/05/2017 10:35:04.000",
    "referenceId": "123"
}
```  
<br>  
****Output Sample**** :   <br>  

```
{
    "success": "Successfully Saved Action"
}
```
<br>  

### CreateAction API 

**id**: Oyuncu Id  
**actionId**: Oyuncunun yaptığı aksiyon (Platformda tanımlanan aksiyon id)     
**parameters**: Aksiyonla birlikte gelen ek parametreler array içinde tanımlanmalıdır.    
Parametreler map içinde key / value şeklinde gelmelidir. Örn. 
```
parameters: [{ "key" : "tutar", "value" : "500"}]
```
Gelecek olan "key" parametreleri, dinamik puanlarda kullanılacaksa platform tarafında tipiyle birlikte tanımlanması gerekir. Tanımlanmazsa normal sisteme kaydetmeye devam eder. Yani puanda / görevde kullanmak istediğiniz parametreler varsa, aksiyonda gelecek olan "key" değerlerini platformda tanımlamak ve kullanmak gerekmektedir.  
"value" değerleri String içinde gelmelidir. "500", "Kitle" vs..  
"value" boolean bir alan ise, true, false şeklinde gelmelidir.  

**createdAt**: Aksiyon Tarihi (dd/MM/yyyy hh:mm.ss.SSS) formatında gelmelidir.  
**referenceId**: Yapılan Aksiyonun referans idsi. Her aksiyon unique referans id ile gelmelidir.  

**Service Url** :<br>
```javascript
{domain_name}/platform/rest/gamifyit/CreateAction
```
**Service Type** : **POST**  
<br>  
**Input Sample** :   <br>

```javascript
{
    "id": "volkangurol",
    "actionId": "testAction",
    "parameters": [ 
         { "key" : "tutar", "value" : "500"},
         { "key" : "musteriId", "value" : "m123"},
         { "key" : "aktif", "value" : true},
    ],
    "createdAt": "31/05/2017 10:35:04.000",
    "referenceId": "123"
}
```  
<br>  
****Output Sample**** :   <br>  

```
{
    "success": "Successfully Saved Action"
}
```
<br>

***
<br>  
**CreateGame API**  
 
**Service Url** :

{domain_name}/platform/rest/gamifyit/CreateGame

**Service Type** : POST  
 
**Input Sample** :
``` 
{  
"id":"testGame",  
"status":"open",  
"type":"individual",  
"displayNameTr": "Test Oyunu",  
"displayNameEn": "Test Game",  
"descriptionTr": "Bu bir test oyunudur.",  
"descriptionEn": "This is a test game.",  
"isNotificationEnabled": true,  
"createdAt": "21/09/2017 10:35:04.000",  
"endedAt": "31/12/2018 23:59:59.000"  
}  
```
**Output Sample** :  

```
{  
"success": "Game created successfully"  
}  
```


***


**UpdateGame API **
 
**Service Url** : 

{domain_name}/platform/rest/gamifyit/UpdateGame

**Service Type**: POST 
  
**Input Sample : **  
```
{  
"id":"testGame",  
"status":"open",  
"displayNameTr": "Hackathon Oyunu",  
"displayNameEn": "Hackathon Game",  
"descriptionTr": "Hackathon örnek oyunudur.",  
"descriptionEn": "Hackathon sample game.",  
"isNotificationEnabled": true,  
"createdAt": "21/09/2017 10:35:04.000",  
"endedAt": "31/12/2018 23:59:59.000"  
}  
```
**Output Sample** : 
```
{  
"success": "Game updated successfully"  
}  
```

***
 
ReadGame API 
 
**Service Url**: 
```
{domain_name}/platform/rest/gamifyit/ReadGame
```

**Service Type**: GET 

**Service Parameters**: 
id={{gameId}} 
status=open 
isLoadCollectibles=true 
isLoadMissions=true 
isLoadLevels=true 
isLoadPlayerPositions=true&rowPerPage=5&pageNo=1 
isLoadPlayerDailyPositions=true&day=11/09/2017&rowPerPage=5&pageNo=1 
isLoadActions=true 
isLoadPlayers=true 

 
**Output Sample** :  
```javascript
[ 
{ 
"id": "testGame", 
"name": "testGame", 
"createdDate": "21/09/2017 10:35:04.000", 
"endDate": "31/12/2018 23:59:59.000", 
"displayName": "Hackathon Oyunu", 
"description": "Hackathon örnek oyunudur.", 
"imageUrl": "{domain_name}/platform/rest/imageService/{org_name}/gamifyit/game/1/icon", 
"gamePage": null, 
"gameCss": null, 
"mainpageContent": null, 
"mainpageLeaderboard": null, 
"iconText": null, 
"firstThreeLabel": null, 
"lastThreeLabel": null, 
"losersThreshold": null, 
"rewardHtmlContent": null, 
"games": [ "testGame" ], 
"isNotificationEnabled": true, 
"isShareEnabled": true, 
"theme": null, 
"type": "Individual", 
"collectibles": [], 
"missions": [], 
"levels": [], 
"players": [], 
"playerPositions": [], 
"actionTypes": [], 
"status": "open" 
} 
] 
```


***

CreateLevel API  
 
**Service Url**:
```
{domain_name}/platform/rest/gamifyit/CreateLevel
```
**Service Type**: POST  
 
**Input Sample : **  
```javascript
{ 
"id":"level1", 
"displayNameTr": "Çaylak", 
"displayNameEn": "Noob", 
"threshold": 0.0, 
"createdAt": "31/05/2017 10:35:04.000", 
"games":["testGame"] 
} 
```
**Output Sample** :  
```
{  
"success": "Level created successfully"  
}  
```
 
*** 
AddGameToLevelGameList API  
 
**Service Url**: 
```
{domain_name}/platform/rest/gamifyit/AddGameToLevelGameList
```
**Service Type**: POST  
 
**Input Sample : **  
```
{ 
"id":"level1", 
"games":["testGame"] 
} 
```
**Output Sample** :
``` 
{ 
"success": "Game successfully added to level game list" 
}  
```



***

AddGameToActionGameList API  
 
**Service Url**: 
```
{domain_name}/platform/rest/gamifyit/AddGameToActionGameList
```
**Service Type**: POST  
 
**Input Sample : **  
```javascript
{ 
"id":"testAction", 
"games":["testGame"] 
} 
```
**Output Sample** :  
```
{ 
"success": "Game successfully added to action game list" 
}
``` 


***

AddGameToMissionGameList API  
 
**Service Url**: 
```
{domain_name}/platform/rest/gamifyit/AddGameToMissionGameList
```
**Service Type**: POST  
 
**Input Sample : **  
```javascript
{ 
"id":"10TestAction", 
"games":["testGame"] 
}
```
 
**Output Sample** : 
```
{ 
"success": "Game successfully added to mission game list" 
}  
```

***

CreatePlayer API  
 
**Service Url**: 
```
{domain_name}/platform/rest/gamifyit/CreatePlayer
```
**Service Type**: POST  
 
**Input Sample : ** 
```javascript
{ 
"id":"volkangurol", 
"title":"Prof", 
"firstName": "Volkan", 
"lastName": "Gürol", 
"type": "individual", 
"email": "volkan.gurol@imona.com", 
"phone": "901234567", 
"department": "IT", 
"imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg", 
"isNotificationEnabled": false, 
"createdAt": "31/05/2017 10:35:04.000", 
"games":["testGame"],
"premiumCalculationStartDate": "31/05/2017 10:35:04.000",
"workStartDate": "31/05/2017 10:35:04.000",
"isActiveWorker": true,
"partTimeFlag": true,    
"managerId": "manager1", 
"directorId": "director1",
"teamLeaderId": "teamLeader1",
"segment": "Kitle",
} 
```
**Output Sample** :  
```
{ 
"success": "Player created successfully" 
}  
```

***

ReadPlayer API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/Player?id=volkangurol

**Service Type**: GET 

**Service Parameters**: 
id={{playerId}} 
 
**Output Sample** :  
<code>
{ 
"id": "volkangurol", 
"name": "Volkan", 
"createdDate": "31/05/2017 10:35:04.000", 
"displayName": null, 
"description": null, 
"imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg", 
"title": "Prof", 
"firstName": "Volkan", 
"lastName": "Gürol", 
"email": "volkan.gurol@imona.com", 
"phone": "901234567", 
"department": "IT", 
"games": [ 
"testGame" 
], 
"preference": null 
} 
 </code>

***
AddGameToPlayerGameList API  
 
**Service Url**: 
<code>
{domain_name}/platform/rest/gamifyit/AddGameToPlayerGameList
</code>

**Service Type**: POST  
 
**Input Sample : **  
<code>
{ 
"id":"volkangurol", 
"games":["testGame"], 
"createdAt": "31/05/2017 10:35:04.000" 
} 
 </code>
**Output Sample** :  
{ 
"success": "Game successfully added to player game list" 
}  
 
 

***


ReadPlayerGameProfile API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/ReadPlayerGameProfile?id=volkangurol&gameId=testGame


**Service Type**: GET 

**Service Parameters**: 
id={{playerId}} 
gameId={{gameId}} 
 
**Output Sample** :
{
    "id": "volkangurol",
    "name": "Volkan",
    "createdDate": "31/05/2017 10:35:04.000",
    "displayName": null,
    "description": null,
    "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
    "games": [
        "testGame"
    ],
    "game": {
        "id": "testGame",
        "name": "testGame",
        "createdDate": "31/05/2017 10:35:04.000",
        "endDate": "31/12/2019 23:59:59.000",
        "displayName": "Hackathon Oyunu",
        "description": "Hackathon test oyunudur.",
        "imageUrl": null,
        "gamePage": null,
        "gameCss": null,
        "mainpageContent": null,
        "mainpageLeaderboard": null,
        "iconText": null,
        "firstThreeLabel": null,
        "lastThreeLabel": null,
        "losersThreshold": null,
        "rewardHtmlContent": null,
        "games": [
            "testGame"
        ],
        "isNotificationEnabled": true,
        "isShareEnabled": true,
        "theme": null,
        "type": "Individual",
        "collectibles": [],
        "missions": [],
        "levels": [],
        "players": [],
        "playerPositions": [],
        "actionTypes": [],
        "status": "open"
    },
    "player": {
        "id": "volkangurol",
        "name": "Volkan",
        "createdDate": "31/05/2017 10:35:04.000",
        "displayName": null,
        "description": null,
        "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
        "title": "Prof",
        "firstName": "Volkan",
        "lastName": "Gürol",
        "email": "volkan.gurol@imona.com",
        "phone": "901234567",
        "department": "IT",
        "games": [
            "testGame"
        ],
        "preference": null
    },
    "position": 1,
    "currentLevel": {
        "id": "level1",
        "name": "level1",
        "createdDate": "31/05/2017 10:35:04.000",
        "displayName": "Çaylak",
        "description": null,
        "imageUrl": null,
        "games": [
            "testGame"
        ],
        "threshold": 0
    },
    "nextLevel": {
        "id": "level2",
        "name": "level2",
        "createdDate": "31/05/2017 10:35:04.000",
        "displayName": "Oyuncu",
        "description": null,
        "imageUrl": null,
        "games": [
            "testGame"
        ],
        "threshold": 100
    },
    "totalPoint": 0,
    "remainingPoint": 100,
    "progress": 0,
    "activities": [],
    "missions": [],
    "collectibles": []
}



***


ReadPlayerPosition API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/ReadPlayerPosition?gameId=testGame


**Service Type**: GET

**Service Parameters**: 
id={{playerId}} 
gameId={{gameId}} 
isLoadPlayerDailyPositions=true&day=31/05/2017

**Output Sample** :  
[
    {
        "id": "volkangurol",
        "name": "Volkan",
        "createdDate": null,
        "displayName": null,
        "description": null,
        "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
        "games": [
            "testGame"
        ],
        "position": 1,
        "point": 7,
        "player": {
            "id": "volkangurol",
            "name": "Volkan",
            "createdDate": "31/05/2017 10:35:04.000",
            "displayName": null,
            "description": null,
            "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
            "title": "Prof",
            "firstName": "Volkan",
            "lastName": "Gürol",
            "email": "volkan.gurol@imona.com",
            "phone": "901234567",
            "department": "IT",
            "games": [
                "testGame"
            ],
            "preference": null
        }
    }
]





***


ReadPlayerActivities API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/ReadPlayerActivities?gameId=testGame


**Service Type**: GET

**Service Parameters**: 
playerId={{playerId}} 
gameId={{gameId}} 

 
**Output Sample** :  
[
    {
        "id": 1,
        "name": null,
        "createdDate": "31/05/2017 10:35:04.000",
        "epoch": "1496216104000",
        "displayName": " Bireysel Görev Tamamlandı ",
        "description": "HelloWorld",
        "imageUrl": "{domain_name}/platform/rest/imageService/{org_name}/gamifyit/player_activity_feed/1/icon",
        "title": " Bireysel Görev Tamamlandı ",
        "games": [
            "testGame"
        ],
        "player": {
            "id": "volkangurol",
            "name": "Volkan",
            "createdDate": "31/05/2017 10:35:04.000",
            "displayName": null,
            "description": null,
            "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
            "title": "Prof",
            "firstName": "Volkan",
            "lastName": "Gürol",
            "email": "volkan.gurol@imona.com",
            "phone": "901234567",
            "department": "IT",
            "games": [
                "testGame"
            ],
            "preference": null
        }
    }
]


***
ReadPlayerActionCount API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/ReadPlayerActionCount?gameId=testGame

**Service Type**: GET

**Service Parameters**: 
id={{playerId}} 
gameId={{gameId}} 

**Output Sample** :  

[
    {
        "count": 1,
        "action": {
            "id": "testAction",
            "name": "testAction",
            "createdDate": "20/09/2017 22:04:39.000",
            "displayName": null,
            "description": "Test Aksiyonu",
            "imageUrl": null,
            "games": [
                "testGame"
            ],
            "playerName": null,
            "actionName": "testAction",
            "parameters": [],
            "date": null
        },
        "player": {
            "id": "volkangurol",
            "name": "Volkan",
            "createdDate": "31/05/2017 10:35:04.000",
            "displayName": null,
            "description": null,
            "imageUrl": "https://lh3.googleusercontent.com/-DMafIPo5mQs/AAAAAAAAAAI/AAAAAAAAAC4/5BB4Jm68u3E/s640/photo.jpg",
            "title": "Prof",
            "firstName": "Volkan",
            "lastName": "Gürol",
            "email": "volkan.gurol@imona.com",
            "phone": "901234567",
            "department": "IT",
            "games": [
                "testGame"
            ],
            "preference": null
        }
    }
]


***
HealthCheck API  
 
**Service Url**: 

{domain_name}/platform/rest/gamifyit/HealthCheck

**Service Type**: GET

**Output Sample** :  
{
    "success": "Service is working"
}
***
<br>

CreateCompanyStats API 

 **Service Url**:  
 {url}/CreateCompanyStats
 **Service Type**: POST  
<br> 
**Input Sample : **  
<code>{
  "companyName":"Company"
}
 </code>
<br>
**Output Sample** :
{
    "success": "Logs successfully sent"
}
 
<br>

***
<br>

 **Service Url**:  
 {url}/CreateLevel
 **Service Type**: POST  
<br> 
**Input Sample : **  
<code>
{
  "id":"level22",
  "displayNameTr": "A",
  "threshold": 0.0,
  "games":["testGame"]
}
 </code>
<br>

**Output Sample** :
{
    "success": "Level created successfully"
}
   

***

 **Service Url**:  
 {url}/RemoveGameFromPlayerGameList
 **Service Type**: POST  
<br>{
  "id":"volkangurol",
  "games":["testGame"]
}
 
<br>

**Output Sample** :
{
    "success": "Game successfully removed from player game list"
}


***

 **Service Url**:  
 {url}/RemovePlayerFromTeam
 
<br>{
  "id":"volkangurol",
  "teams":["team1"]
}

**Output Sample** :
{
    "success": "Player successfully removed from team"
}
***
AddPlayerToTeam API 

 **Service Url**:  
<code>
 {url}/AddPlayerToTeam
 </code>
**Service Type**: POST  
 
**Input Sample : **  
<code>
<br>{
  "id":"volkangurol",
  "teams":["team1"]
}
 </code>
**Output Sample** :
<code>
{
    "success": "Player successfully added to team"
}
</code>
***
<br> 
**DeletePlayer API** <br> 
**Service Url**: <br> 
<code>
<br>{url}/DeletePlayer
 </code>
**Service Type**: POST  
 
**Input Sample : **  
<code>
<br>{
  "id":"bahadirodevci"
}
  </code>

<br>*** 
 **Service Url**:  
 {url}/DeletePlayerAllEvents
{
  "id":"volkangurol"
}
 
<br>
**Output Sample** :
{
    "success": "Successfully deleted player events"
}

***
**DeleteAllEvents API **

 **Service Url**: <code> 
 {url}/DeleteAllEvents
</code>

**Service Type**: POST 
**Input Sample : **  
<code>   
{
  
}
</code>
 
<br>

***

**UploadPlayerImage API**

**Service Url**: 
<br><code>{url}/uploadPlayerImage</code>
 
**Service Type**: POST  

**Input Sample : **  
<code>
<br>{
  "id": "bahadirodevci",
  "profileImage": "iVBORw0KGgoAAAANSUhEUgAAAoAAAAKACAYAAAAMzckjAABLH0lE"
}
 </code>
 
<br>


***

**Service Url** : 
<br>
<code>
{url}/ReadAction?rowPerPage=5&pageNo=1&gameId={{gameId}}
</code>
 
**Service Type** : GET
 <br>
**Service Parameters**: 
playerId={{playerId}} 
gameId={{gameId}} 
<br>

****Output Sample**** :  
<code>
 [
    {
        "id": "ad39556d-45f6-4f36-89a6-3653ca732464",
        "name": "demoAction",
        "createdDate": "01/08/2018 00:00:00.000",
        "date": "01/08/2018 00:00:00.000",
        "displayName": "Demo Aksiyonu",
        "description": "Demo Aksiyonu",
        "imageUrl": null,
        "games": [
            "demoIndvGame"
        ],
        "gameId": "demoIndvGame",
        "gameDisplayName": "Uzaya Çıkıyorum",
        "gameImageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/game/16/icon",
        "gameIconText": "demoIndvGameIcon",
        "playerId": "demoUser5",
        "playerName": "Hasan Sabitel",
        "playerDepartment": "Test",
        "playerImageUrl": null,
        "actionName": "demoAction",
        "parameters": [
            {
                "key": "demoBoolParameter",
                "value": "false"
            },
            {
                "key": "demoIntParameter",
                "value": "1"
            }
        ]
    }
]
</code>
  <br>
   
 <br>**Parameter Options**:  
 
 
<br>ReadAction (player)
 <br> {url}/ReadAction?rowPerPage=5&pageNo=1&playerId={{playerId}}
 
<br>ReadAction (playerName, game , player)
 <br>
 {url}/ReadAction?rowPerPage=2&pageNo=1&gameId={{gameId}}&playerId={{playerId}}&playerName=Volkan%20G%FCrol
 
<br>ReadAction (createdDate,gameDisplayName)
 <br>
 {url}/ReadAction?createdDate=02/06/2017&gameDisplayName=Test%20Oyunu
 
<br>ReadAction (actionName)
 <br>
 {url}/ReadAction?actionName=testAction
 
<br>{url}/ReadAction?rowPerPage=1&pageNo=1
 
<br> 

 
<br>
 
<br>

***
<br>
**ReadGame API**
  
 <br>**Service Url**:  
 {url}/ReadGame
 <br>ReadGame (all games) (default open and closed games are retrieved)

**Service Type**: GET 

**Output Sample** :
<br>
<code>
[
    {
        "id": "HarryPotter",
        "name": "HarryPotter",
        "createdDate": "18/10/2017 10:00:00.000",
        "endDate": null,
        "displayName": "Alohomora!",
        "description": "1 Kasım - 28 Şubat tarihleri arasında en çok satışı sen yap, sürpriz ödülleri kazan!",
        "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/game/1/icon",
        "gamePage": null,
        "gameCss": null,
        "mainpageContent": null,
        "mainpageLeaderboard": null,
        "gameBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/13",
        "profileBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/14",
        "leaderboardBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/15",
        "mobileBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/16",
        "iconText": null,
        "firstThreeLabel": null,
        "lastThreeLabel": null,
        "losersThreshold": 0,
        "rewardHtmlContent": "",
        "games": [
            "HarryPotter"
        ],
        "isNotificationEnabled": true,
        "isShareEnabled": true,
        "theme": null,
        "themeColor": "red",
        "type": "Individual",
        "collectibles": [],
        "missions": [],
        "levels": [],
        "players": [],
        "playerPositions": [],
        "actionTypes": [],
        "status": "open"
    }
] 
</code>
<br>
**Parameter Options** 
<br>
<br>ReadGame (all games) status (all,open,closed,archieved)<br>
 {url}/ReadGame?status=open
 
<br>ReadGame (game) default all lists are empty<br>
 {url}/ReadGame?id={{gameId}}
 
<br>ReadGame (game) and isLoadCollectibles<br>
 {url}/ReadGame?id={{gameId}}&isLoadCollectibles=true
 
<br>ReadGame (game) and isLoadMissions<br>
 {url}/ReadGame?id={{gameId}}&isLoadMissions=true
 
<br>ReadGame (game) and isLoadLevels<br>
 {url}/ReadGame?id={{gameId}}&isLoadLevels=true
 
<br>ReadGame (game) and isLoadPlayerPositions<br>
 {url}/ReadGame?id={{gameId}}&isLoadPlayerPositions=true&isLoadPlayerDailyPositions=true&day=31/05/2017&isLoadPlayerMonthlyPositions=true&month=11/2017&rowPerPage=5&pageNo=1
 
<br>ReadGame (game) and isLoadPlayerDailyPositions<br>
 {url}/ReadGame?id={{gameId}}&isLoadPlayerDailyPositions=true&day=17/12/2017&rowPerPage=5&pageNo=1
 
<br>ReadGame (game) and isLoadPlayerMonthlyPositions<br>
 {url}/ReadGame?id={{gameId}}&isLoadPlayerMonthlyPositions=true&month=05/2017&rowPerPage=5&pageNo=1
 
 <br>ReadGame (game) and isLoadActions <br>
 {url}/ReadGame?id={{gameId}}&isLoadActions=true
 
<br>ReadGame (game) and isLoadPlayers <br>
 {url}/ReadGame?id={{gameId}}&isLoadPlayers=true
  


***

AddGameToLevelGameList API  
 
**Service Url**: 
<code>
{{url}}/ReadPlayerActivities?gameId={{gameId}}&id={{playerId}}
</code>
**Service Type**: GET  
  
**Output Sample** :
<code>  
[
    {
        "id": 1187,
        "name": null,
        "createdDate": "15/01/2018 10:35:04.000",
        "epoch": "1516005304000",
        "displayName": "Yeni Rozet Kazandın!",
        "description": "50 XP rozetini kazandın.",
        "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/badge/2/icon",
        "title": "Yeni Rozet Kazandın!",
        "games": [
            "HarryPotter"
        ],
        "player": {
            "id": "bahadirodevci",
            "isAdmin": true,
            "name": "Bahadır",
            "createdDate": "29/05/2017 10:35:04.000",
            "displayName": null,
            "description": null,
            "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/player/3/profile_image",
            "title": "Prof",
            "firstName": "Bahadır",
            "lastName": "Ödevci",
            "email": "bahadir.odevci@imona.com",
            "phone": "901234567",
            "department": "IT",
            "games": [
                "HarryPotter",
                "StarWars",
                "GameOfThrones",
                "WorldCup",
                "anketGame",
                "testGame",
                "MOBILE_BANKING_GAME",
                "WEB_HELP",
                "LOTR"
            ],
            "preference": null,
            "workStartDate": null,
            "premiumCalculationStartDate": null,
            "isActiveWorker": false,
            "directorId": null,
            "managerId": null,
            "segment": null,
            "partTimeFlag": false
        }
    }
]  
</code>

**Paremeter Options :** 
ReadPlayerActivities (allplayers)
{{url}}/ReadPlayerActivities?gameId={{gameId}}

***

ReadPlayer API  
 
**Service Url**: 
<code>
{{url}}/ReadPlayer?id={{playerId}}
</code>
**Service Type**: GET  
  
**Output Sample** :
<code>  
{
    "id": "bahadirodevci",
    "isAdmin": true,
    "name": "Bahadır",
    "createdDate": "29/05/2017 10:35:04.000",
    "displayName": null,
    "description": null,
    "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/player/3/profile_image",
    "title": "Prof",
    "firstName": "Bahadır",
    "lastName": "Ödevci",
    "email": "bahadir.odevci@imona.com",
    "phone": "901234567",
    "department": "IT",
    "games": [
        "HarryPotter",
        "anketGame",
        "GameOfThrones",
        "WEB_HELP",
        "WorldCup",
        "StarWars",
        "testGame",
        "MOBILE_BANKING_GAME",
        "LOTR"
    ],
    "preference": null,
    "type": "Individual",
    "workStartDate": null,
    "premiumCalculationStartDate": null,
    "isActiveWorker": null,
    "directorId": null,
    "managerId": null,
    "segment": null,
    "partTimeFlag": null
}
</code>


***

ReadAnnouncement API  
 
**Service Url**: 
<code>
{{url}}/ReadAnnouncement?gameId={{gameId}}</code>
**Service Type**: GET  
  
**Output Sample** :
<code>  
[]
</code>


**Paremeter Options :** 
using id .
{{url}}/ReadAnnouncement?id=3caa70c4


***


CreateAnnouncement API  
 
**Service Url**: 
<code>
{{url}}/CreateAnnouncement
</code>
**Service Type**: POST  
 
**Input Sample : **  
<code>
{
  "displayName":"Duyuru",
  "description":"Kobi Oyunu başladı",
  "startedAt":"31/05/2017 10:35:04.000",
  "endedAt":"31/12/2020 10:35:04.000",
  "isActive":true,
  "isHidden":false,
  "owner":"volkan",
  "name":"volkan",
  "games":["KOBI_GAME"]
}
 </code>
**Output Sample** :
<code>  
{
    "success": "Successfully Saved Announcement"
}
</code>


***



ReadPlayerActionCount API 
 
**Service Url**: 
<code>
{{url}}/ReadPlayerActionCount?gameId={{gameId}}&id={{playerId}}
</code>

**Service Type**: GET  
 
**Output Sample** :  
<code>
 [
    {
        "count": 26,
        "action": {
            "id": "SATIS_YAP",
            "name": "SATIS_YAP",
            "createdDate": null,
            "displayName": null,
            "description": "Satış yapma aksiyonu",
            "imageUrl": null,
            "games": [
                "GameOfThrones",
                "WorldCup",
                "LOTR",
                "HarryPotter",
                "StarWars"
            ],
            "playerName": null,
            "actionName": "SATIS_YAP",
            "parameters": [
                {
                    "id": "tutar",
                    "name": "tutar",
                    "createdDate": null,
                    "displayName": null,
                    "description": null,
                    "imageUrl": null,
                    "games": null,
                    "type": {
                        "id": "tutar",
                        "name": "tutar",
                        "createdDate": null,
                        "displayName": null,
                        "description": null,
                        "imageUrl": null,
                        "games": null,
                        "isRequired": false,
                        "type": "Decimal"
                    },
                    "value": null
                }
            ],
            "date": null
        },
        "player": {
            "id": "bahadirodevci",
            "isAdmin": true,
            "name": "Bahadır",
            "createdDate": "29/05/2017 10:35:04.000",
            "displayName": null,
            "description": null,
            "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/player/3/profile_image",
            "title": "Prof",
            "firstName": "Bahadır",
            "lastName": "Ödevci",
            "email": "bahadir.odevci@imona.com",
            "phone": "901234567",
            "department": "IT",
            "games": [
                "testGame",
                "MOBILE_BANKING_GAME",
                "GameOfThrones",
                "WorldCup",
                "HarryPotter",
                "anketGame",
                "StarWars",
                "WEB_HELP",
                "LOTR"
            ],
            "preference": null,
            "type": "Individual",
            "workStartDate": null,
            "premiumCalculationStartDate": null,
            "isActiveWorker": null,
            "directorId": null,
            "managerId": null,
            "segment": null,
            "partTimeFlag": null
        }
    } 
]
</code>


***

ReadGameRewards API 
 
**Service Url**: 
<code>
{{url}}/ReadGameRewards?gameId={{gameId}}&pageNo=1&rowPerPage=100
</code>

**Service Type**: GET  
 
**Output Sample** :  
<code>
 [
    {
        "$type": "Gamification.Entity.PointPack, Gamification.Entity",
        "point": 10,
        "id": "10XP",
        "name": "10XP",
        "createdDate": null,
        "displayName": "10XP",
        "description": null,
        "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/reward/1/icon",
        "games": [
            "HarryPotter"
        ],
        "durationValue": null,
        "durationTimespan": null,
        "notifications": null
    }
]
</code>

***


ReadPlayerGames API 
 
**Service Url**: 
<code>
{{url}}/ReadPlayerGames?playerId={{playerId}}
</code>

**Service Type**: GET  
 
**Output Sample** :  
<code>
  [
    {
        "id": "HarryPotter",
        "name": "HarryPotter",
        "createdDate": "18/10/2017 10:00:00.000",
        "endDate": null,
        "displayName": "Alohomora!",
        "description": "1 Kasım - 28 Şubat tarihleri arasında en çok satışı sen yap, sürpriz ödülleri kazan!",
        "imageUrl": "https://www.imona.com/platform/rest/imageService/game/gamifyit/game/1/icon",
        "gamePage": null,
        "gameCss": null,
        "mainpageContent": null,
        "mainpageLeaderboard": null,
        "gameBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/13",
        "profileBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/14",
        "leaderboardBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/15",
        "mobileBgURL": "https://www.imona.com/platform/rest/fileDownloadService/game/gamifyit/game_assets/4/doc/16",
        "iconText": null,
        "firstThreeLabel": null,
        "lastThreeLabel": null,
        "losersThreshold": 0,
        "rewardHtmlContent": "<ul>\n\t<li>1. kişiye 1 haftalık Avrupa tatili!</li>\n\t<li>2. kişiye 1 haftalık Yurti&ccedil;i tatili!</li>\n\t<li>3. kişiye 1 hafta boyunca Caff&egrave; Nerodan &uuml;cretsiz kahve!</li>\n</ul>\n",
        "games": [
            "HarryPotter"
        ],
        "isNotificationEnabled": true,
        "isShareEnabled": true,
        "theme": null,
        "themeColor": "red",
        "type": "Individual",
        "collectibles": [],
        "missions": [],
        "levels": [],
        "players": [],
        "playerPositions": [],
        "actionTypes": [],
        "status": "open",
        "teamId": null
    } 
]
</code>


***

**CreateHoliday API **
 
**Service Url** : 
{{url}}/CreateHoliday

**Service Type**: POST 
  
**Input Sample : **  
<code>
{
  "displayNameTr":"Ulusal Egemenlik ve Çocuk Bayramı",
  "date": "23/04/2018"
}
 </code>
**Output Sample** : 
<code> 
{
    "success": "Holiday created successfully"
} 
</code>


***

# LDAP

**LDAPConnect**  

* Ldap bağlantısı için gereken bilgiler şu şekildedir:  
url:  Ldap url adresi,  
securityAuthentication: simple,  
securityPrinciple:  Principle Bilgisi,
securityCredentials: Credentials bilgisi,  
searchName: search yapılacak yer, 
searchFilter: Kullanıcıları araybilecek parametre bilgisi  orn (uid=volkangurol), 

* Apide/ uygulama ekranındaki ldap ayarında bu bilgileri kullanırken, size verilen imona cipher programı ile Credential bilginizi encrpyt yaparak kullanmanız gerekmektedir.

* Eğer **Ldaps** kullanılacaksa, imona-db.properties dosyasında aşağıdaki gibi sertifika bilgisinin dizini gösterilmesi gerekmektedir. Platformu tekrar restart ettikten sonra ayarlar aktif olacaktır.  
`ldap.keystore.path = /java1.8/jre/lib/security/cacerts.jks`  


* LdapConnect ve LdapAuthenticate Apilerini kullanarak Ldap bağlantısını test edebilirsiniz, daha sonrasında kullanıcıların Ldap ile login olabilmeleri için Uygulama tarafında ayarların kaydedilmesi gerekmektedir.  


* Platform Oyunlaştırma uygulamasına girin, Yönetici Paneli -> Ayarlar kısmına girin.  
![](https://user-images.githubusercontent.com/2510054/43955146-9847a3f8-9ca7-11e8-89db-46166e0b4e1a.JPG)
![](https://user-images.githubusercontent.com/2510054/43955155-9dca5140-9ca7-11e8-9452-31b1474c264c.JPG)

* 1- Doğrulama Ayarı - Ldap   Bağlantı Url Adresi  
* 2- Credentials bilgisi -> Sol kısımdan Credential bilgisini encrypt ederek veya imona cipher programı kullanarak çıkan değeri yazın 
* 3- Search Filter ekranında kullanıcıyı sorgulamak için {{username}} parametresini eklemeniz gerekmektedir.  
 



**Service Url** : 
{{url}}/LDAPConnect

**Service Type**: POST 
  
**Input Sample : **  
```javascript
{
   "url" : "ldap://urladdress:389",
   "securityAuthentication" : "simple",
   "securityPrinciple" : "Principle Bilgisi",
   "securityCredentials" : "Size verilen imona cipher programı ile Credential bilginizi encrpyt yaparak yazın"
}
```  
**Output Sample** : 
```
{
    "success": "..."
} 
```

***

**LDAPAuthenticate**  

 
**Service Url** : 
{{url}}/LDAPAuthenticate

**Service Type**: POST 
  
**Input Sample : **  
```javascript
{
   "url" : "ldap://urladdress:389",
   "securityAuthentication" : "simple",
   "securityPrinciple" : "Principle Bilgisi",
   "securityCredentials" : "Size verilen imona cipher programı ile Credential bilginizi encrpyt yaparak yazın",
   "searchName" : "DC=AD // search yapılacak bilgiler",
   "password" : "userpassword",
   "searchFilter" : "(uid=volkangurol) //Search Filter parametrenizi kendi ayarlarınıza göre yapmanız gerekmekte"
}
```  
**Output Sample** : 
```
{
    "success": "..."
} 
```

***

# Challenge

**ReadChallenge**

**Service Url** : 
{{url}}/ReadChallenge?playerId={{playerId}}

**Service Type**: GET
  
**Output Sample** : 
```
    {
        "id": "1",
        "game": "satısOyunu",
        "mission": "satisDuellosu",
        "missionTitle": "10 Satış Yap",
        "missionDescription": "Bir haftada 10 satış yap",
        "missionType": "target_action_count",
        "challenger": "Semsettin Kaya",
        "challengerId": "SK2151",
        "challengerImg": "https://www.imona.com/platform/rest/imageService/imona/gamifyit/player/13/profile_image",
        "challenged": "Ahmet Eskin",
        "challengedId": "AE2109",
        "challengedImg": "https://www.imona.com/platform/rest/imageService/imona/gamifyit/player/11/profile_image",
        "start_date": "01/01/2018 09:00:00.000",
        "end_date": "08/01/2018 09:00:00.000",
        "request": "accepted",
        "result": "won"
    },
```

***

**CreateChallenge**  

**Service Url** : 
{{url}}/CreateChallenge

**Service Type**: POST
  
**Input Sample** : 
```
{
  "id":"1",
  "game":"satisOyunu",
  "mission":"satisDuellosu",
  "challenger":"SK2151",
  "challenged":"AE2109",
  "start_date":"01/01/2018 09:00:00.000",
  "end_date":"08/01/2018 09:00:00.000"
}
```

**Output Sample** : 
```
{
    "success": "Düello başarıyla yaratıldı."
}
```

***

**ReadChallengeRequest**  

**Service Url** : 
{{url}}/ReadChallengeRequest?playerId={{playerId}}

**Service Type**: GET
  
**Output Sample** : 
```
[
    {
        "id": "1",
        "challenge": {---},
        "challenger": "Semsettin Kaya",
        "challengerId": "SK2151",
        "challengerImg": "https://www.imona.com/platform/rest/imageService/imona/gamifyit/player/13/profile_image",
        "challengerImgUrl": "https://randomuser.me/api/portraits/women/59.jpg",
        "challenged": "Ahmet Eskin",
        "challengedId": "AE2109",
        "challengedImg": "https://www.imona.com/platform/rest/imageService/imona/gamifyit/player/11/profile_image",
        "challengedImgUrl": null,
        "missionTitle": "10 Satış Yap",
        "missionDescription": "Bir haftada 10 Satış Yap"
    }
]
```

***

**UpdateChallengeRequest**  

**Service Url** : 
{{url}}/UpdateChallengeRequest

**Service Type**: POST
  
**Input Sample** : 
```
{
  "challengeId":"1",
  "answer":"accepted"
}
```

**Output Sample** : 
```
{
    "success": "Düello davetini kabul ettiniz."
}
```

***

**ReadChallengeResult**  

**Service Url** : 
{{url}}/ReadChallengeResult?challengeId=1

**Service Type**: GET
  
**Output Sample** : 
```
[
    {
        "challengeId": "1",
        "result": "won"
    }
]
```


***

**ReadChallengeMission**

**Service Url** : 
{{url}}/ReadChallengeMission

**Service Type**: GET
  
**Output Sample** : 
```
[
    {
        "id": "satisDuellosu",
        "title": "10 Satış Yap",
        "description": "Bir haftada 10 satış yap",
        "action": "SALE",
        "action_count": 10
    },
]
```

# Tournament

**ReadTournament**

**Service Url** : 
{{url}}/ReadTournament?tournamentId={{tournamentId}}

**Service Type**: GET
  
**Output Sample** : 
```
 {
        "id": "tournamentQuestionSet",
        "name": "Quiz Turnuvası",
        "description": "Bilgini yarıştır!",
        "game": "tournament",
        "mission": "quizMaster",
        "status": "Devam Ediyor",
        "round": 2,
        "numberOfPlayers": 8,
        "activePlayers": {...},
        "players": {...},
}
```

***

**ReadTournamentResults**

**Service Url** : 
{{url}}/ReadTournamentResults?gameId={{gameId}}

**Service Type**: GET
  
**Output Sample** : 
```
{
        "completionTime": 0,
        "challenger": {...},
        "completed": true,
        "point": 0
},
{
        "completionTime": 0,
        "challenged": {...},
        "completed": true,
        "point": 0
}
```

***