Uczestnicy hackathon-u, w czasie kiedy biorą udział w zmaganiach, mają zapewniony dostęp do SIP LEX, API SIP LEX oraz API IPG.

# SIP LEX
[SIP LEX](https://borg.wolterskluwer.pl/Auth/FormAuthPage.ashx?applicationId=SelfService&referer=https%3A%2F%2Fborg.wolterskluwer.pl&onlyCode=true)

Kody dostępu można uzyskać u organizatorów. Jeden kod pozwala na jedną jednoczesną sesję. Dostęp do za pomocą kodów może nie działać w trybie "incognito".

# API SIP LEX
API pozwala na dostęp do wszystkich danych dostępnych w SIP LEX. Za pomocą API możną np. wyszukać dokumenty czy pobrać ich metadane oraz treść.

[Dokumentacja API](https://drive.google.com/folderview?id=0B2juAexeWHXASDgzSzd2bHhLR2M&usp=sharing) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://api-preprod.lex.pl/swagger-ui.html) pozwala testować wywołania metod. Dostęp wymaga zalogowania, login: **hackathon**, hasło: **hackathon**.

URL API to [https://api-preprod.lex.pl:443/v4/](https://api-preprod.lex.pl:443/v4/)

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **Q4srllJg8CaVCCjUxAW902zd03oC** pozwalającego na dostęp na czas Hackathonu.

## Swagger-codegen

JSON potrzebny do narzędzia swagger-codegen znajduje się pod adresem: https://hackaton:hackaton@api-preprod.lex.pl/api-docs?group=API

## Przykłady 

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
[LEX NIPG](https://borg.wolterskluwer.pl/Auth/FormAuthPage.ashx?applicationId=NIPG&referer=https%3A%2F%2Fborg.wolterskluwer.pl&onlyCode=true)

Kody dostępu można uzyskać u organizatorów. Jeden kod pozwala na jedną jednoczesną sesję. Dostęp do za pomocą kodów może nie działać w trybie "incognito".

# API IPG
API pozwala na dostęp do wszystkich danych dostępnych w Informatorze Prawno Gospodarczym WK. Za pomocą API możną np. wyszukać podmioty gospodarcze czy pobrać ich metadane czy treści sprawozdań finansowych.

[Dokumentacja API](https://docs.google.com/document/d/1HXUDd_n6zU3_Dq1SzD1ZSHt0bUSva3Yy1grGLoPXyZc/edit#heading=h.gjdgxs) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://nipg-api-preprod.lex.pl/swagger-ui.html) pozwala testować wywołania metod.

URL API to [https://nipg-api-preprod.lex.pl/v1/](https://nipg-api-preprod.lex.pl/v1/)

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **sTnE9PQ375EVuRP79xUVK74NOsg7** pozwalającego na dostęp na czas Hackathonu.


# Pomoc
**Na dodatkowe pytania związane z posługiwaniem się API chętnie odpowiedzą mentorzy z Wolters Kluwer Polska.**

