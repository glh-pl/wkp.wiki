Uczestnicy hackathon-u, w czasie kiedy biorą udział w zmaganiach, mają zapewniony dostęp do SIP LEX, API SIP LEX oraz API IPG.

# SIP LEX
[SIP LEX](https://borg.wolterskluwer.pl/preproduction/Auth/FormAuthPage.ashx?applicationId=SelfService&referer=https%3A%2F%2Fborg.wolterskluwer.pl%2Fpreproduction&onlyCode=true)

Kody dostępu można uzyskać u organizatorów. Jeden kod pozwala na jedną jednoczesną sesję. Dostęp do za pomocą kodów może nie działać w trybie "incognito".

# API SIP LEX
API pozwala na dostęp do wszystkich danych dostępnych w SIP LEX. Za pomocą API możną np. wyszukać dokumenty czy pobrać ich metadane oraz treść.

[Dokumentacja API](http://legalhackathon.pl/API-4.2.pdf) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://api-preprod.lex.pl/swagger-ui.html) pozwala testować wywołania metod. Dostęp wymaga zalogowania, login: hackathon, hasło: hackathon.

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **Q4srllJg8CaVCCjUxAW902zd03oC** pozwalającego na dostęp na czas Hackathonu.

URL API to [https://api-preprod.lex.pl:443/v4/](https://api-preprod.lex.pl:443/v4/)

## Swagger-codegen

JSON potrzebny do narzędzia swagger-codegen znajduje się pod adresem: https://hackaton:hackaton@api-preprod.lex.pl/api-docs?group=API

## Lista losowych dokumentów we wszystkich wersjach
```
{
}
```

# API IPG
API pozwala na dostęp do wszystkich danych dostępnych w Informatorze Prawno Gospodarczym WK. Za pomocą API możną np. wyszukać podmioty gospodarcze czy pobrać ich metadane czy treści sprawozdań finansowych.

[Dokumentacja API](http://legalhackathon.pl/APIIPG.pdf) opisuje sposób korzystania i budowania zapytań.

[Dokumentacja w formacie Swagger](https://nipg-api-preprod.wolterskluwer.pl/swagger-ui.html ) pozwala testować wywołania metod.

Wywoływanie metod API wymaga podania w polu **Authorization** klucza **magicIdJustForHackathon** pozwalającego na dostęp na czas Hackathonu.

URL API to [https://nipg-api-preprod.wolterskluwer.pl/v1/](https://nipg-api-preprod.wolterskluwer.pl/v1/)

# Pomoc
**Na dodatkowe pytania związane z posługiwaniem się API chętnie odpowiedzą mentorzy z Wolters Kluwer Polska.**

