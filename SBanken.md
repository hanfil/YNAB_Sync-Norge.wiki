For å kunne benytte seg SBanken sin API, må man inngå en utvikleravtale med SBanken.  Se https://secure.sbanken.no/Personal/ApiBeta/Info/. 

![Sbanken avtale](https://gitlab.com/ljantzen/moneyplan/raw/master/docs/images/sbanken-avtale.png)

Etter at avtalen er inngått, har man muligheten til å opprette autentiseringstoken.  Det gjør du i Utviklerportalen.

![Utviklerportalen](https://gitlab.com/ljantzen/moneyplan/raw/master/docs/images/utviklerportalen.png)

Her skal du først opprette en applikasjon, og så generere en token.
Applikasjonen trenger visse lese rettigheter for å hente ut transaksjoner.
_IKKE huk av på "Grants full access to the eFakturas service." og "Grants full access to the transfers service." Så slipper du at andre kan misbruke banken din._

![Sbanken_apitoken](https://gitlab.com/ljantzen/moneyplan/raw/master/docs/images/sbanken-apitoken.png)


Applikasjonsnøkkel i Sbanken skal inn i "SBank clientid" under settings.  Applikasjonspassordet henter du ved å trykke på 
_Bestill nytt passord._  Det må du skrive net et sted, for det blir ikke vist på nytt.
Applikasjonspassordet i Sbanken skal inn i "SBank secret"

![Sbanken_input](https://raw.githubusercontent.com/hanfil/YNAB_Sync-Norge/master/doc/app_settings.png)