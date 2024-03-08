Uczestnicy hackathon-u, w czasie kiedy biorą udział w zmaganiach, mają zapewniony dostęp do SIP LEX, API SIP LEX oraz API IPG.

# SIP LEX
[SIP LEX](https://borg.wolterskluwer.pl/Auth/FormAuthPage.ashx?applicationId=SelfService&referer=https%3A%2F%2Fborg.wolterskluwer.pl)

Indywidulany kody dostępu można uzyskać u organizatorów. Jeden kod pozwala na jedną jednoczesną sesję. Dostęp do za pomocą kodów może nie działać w trybie "incognito". Żeby skorzystać z kodu trzeba:
![](https://github.com/glh-pl/wkp/blob/1315f5031c4b3e47f70a6b1ad95ba172692be4b6/instrukcja%20aktywacji%20kodu%20dost%C4%99pu%20do%20LEX.png)

# API SIP LEX
API pozwala na dostęp do wszystkich danych dostępnych w SIP LEX. Za pomocą API możną np. wyszukać dokumenty czy pobrać ich metadane oraz treść.

[Dokumentacja API](https://github.com/glh-pl/wkp/blob/master/Dokumentacja%20API_v4.7.pdf) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://api-preprod.lex.pl/swagger-ui/index.html) pozwala testować wywołania metod. Dostęp nie wymaga zalogowania.

URL API to [https://api-preprod.lex.pl/v4/](https://api-preprod.lex.pl/v4)

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **GLH_Q4srllJg8CaVCCjUxAW902zd03oC** pozwalającego na dostęp na czas Hackathonu.

## Swagger-codegen

JSON potrzebny do narzędzia swagger-codegen znajduje się pod adresem: https://[api-preprod.lex.pl/v3/api-docs](https://api-preprod.lex.pl/v3/api-docs)

## Przykłady 
Poniżej znajdują się przykładowe body dla zapytania POST do endpoint-a https://api-preprod.lex.pl/v4/documents. 

### Lista losowych dokumentów we wszystkich wersjach
```
{
}
```

### Lista losowych dokumentów w aktualnych wersjach
```
{
    "versionBasedOnPit": true
}
```

### Lista losowych dokumentów w aktualnych wersjach na dany dzień
```
{
    "versionBasedOnPit": true,
    "pit": "2015-02-23"
}
```

### Zdefiniowana lista pól odpowiedzi
```
{
   "query":{
      "fields":[
         "title",
         "authors",
         "publisher",
         "nro",
         "documentType"
      ]
   }
}
```

### Pobranie wszystkich wersji danego dokumentu
```
{
  "query": {
    "filters": [
      {
        "eq": "17086198",
        "field": "nro"
      }
    ]
  }
}
```

### Pobranie aktualnej wersji dokumentu
```
{
  "versionBasedOnPit": true,
  "query": {
    "filters": [
      {
        "eq": "17086198",
        "field": "nro"
      }
    ]
  }
}
```

### Wyszukanie wersji aktu o danym identyfikatorze na określony dzień
```
{
  "query": {
    "from": 0,
    "size": 1,
    "filters": [
      {
        "field": "signature",
        "eq": "Dz.U.1984.5.24"
      }
    ]
  },
  "versionBasedOnPit": true,
  "pit": "2015-02-23"
}
```

### Wyszukanie podanej frazy w Dz.U. oraz M.P. we wszystkich wersjach dokumentów
```
{
   "query":{
      "term":"vat",
      "fields":[
         "nro",
         "version",
         "title",
         "signature",
         "authors"
      ],
      "from":0,
      "size":20,
      "filters":[
         {
            "eq":"COMMON_ACT",
            "field":"documentType"
         }
      ]
   }
}
```

### Lista możliwych głównych typów dokumentów z licznościami:
```
{
  "query": {
    "from": 0,
    "size": 0
  },
  "facet": {
    "fields": [
      {
        "field": "documentMainType"
      }
    ]
  }
}
```
### Lista możliwych typów dokumentów dla głównego typu, których liczność jest większa od 1 (możliwe jest stosowanie w poniższym zapytaniu większej liczby filtrów oraz wyszukiwania po frazie "term")
```
{
   "query":{
      "from":0,
      "size":0,
      "filters":[
         {
            "field":"documentMainType",
            "eq":"ACT"
         }
      ]
   },
   "facet":{
      "fields":[
         {
            "field":"documentType",
            "minCount":1
         }
      ]
   }
}
```

# IPG
[LEX NIPG](https://borg.wolterskluwer.pl/Auth/FormAuthPage.ashx?applicationId=NIPG&referer=https%3A%2F%2Fborg.wolterskluwer.pl)

Kody dostępu można uzyskać u organizatorów. Jeden kod pozwala na jedną jednoczesną sesję. Dostęp do za pomocą kodów może nie działać w trybie "incognito".

# API IPG
API pozwala na dostęp do wszystkich danych dostępnych w Informatorze Prawno Gospodarczym WK. Za pomocą API możną np. wyszukać podmioty gospodarcze czy pobrać ich metadane czy treści sprawozdań finansowych.

[Dokumentacja API](https://github.com/glh-pl/wkp/blob/master/Dokumentacja%20IPGAPI_v31.pdf) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://nipg-api-preprod.lex.pl/swagger-ui/) pozwala testować wywołania metod.

URL API to [https://nipg-api-preprod.lex.pl/v1/](https://nipg-api-preprod.lex.pl/v1/)

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **AZBS54qyY3wPR85Qal8G8j8330w8** pozwalającego na dostęp na czas Hackathonu.


# Pomoc
**Na dodatkowe pytania związane z posługiwaniem się API chętnie odpowiedzą mentorzy z Wolters Kluwer Polska.**

