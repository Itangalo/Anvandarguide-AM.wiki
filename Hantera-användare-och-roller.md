Åtkomst till material, samt rättigheter att genomföra olika typer av åtgärder, styrs i Assessment Master av en kombination två saker: mappstrukturen i As-sessment Master, och den eller de roller som användare ges för respektive mapp.
I vänsterspalten i Assessment Master syns en trädstruktur med mappar. (De an-vändare som enbart har åtkomst till en enda mapp ser dock enbart den, vilket blir en mycket liten trädstruktur.) Den som har behörighet att lägga till nya använ-dare (se avsnitt 8.3) kan ange vilken eller vilka roller dessa användare ska ha för olika mappar. Rollerna styr vad en användare ska kunna se och göra i respektive mapp – och alla dess undermappar.

#### Exempel
> En användare skulle kunna vara provkonstruktör i en mapp för ett visst prov (och dess undermappar), men endast upp-giftskonstruktör i mappar för två andra prov (och deras un-dermappar).
> En annan variant är att en användare är uppgiftskonstruktör provgruppens översta mapp – och alla dess undermappar – men dessutom är provkonstruktör i den undermapp som hör till ett visst prov.

Mapparnas funktioner, och hur de hanteras, beskrivs närmare i avsnitt 9.

## Att skapa och hantera användarkonton
För att skapa och hantera användarkonton behöver du ha en roll som tillåter detta (se avsnitt 8.3). Du skapar och hanterar användarkonton i AM Manager, under fliken användare.

## Att lägga upp användare och tilldela roller
Innan nya användarkonton skapas bör du ställa dig i den mapp som du vill ge användaren åtkomst till. (Hur du ger användare åtkomst till flera separata mappar beskrivs i avsnitt XX.)
Nya användare skapas genom knappen skapa användare. Detta öppnar en dialogruta med en rad inställningar.

![Sidan för att lägga till nya och hantera befintliga användare.](https://user-images.githubusercontent.com/262940/59353994-7dc65600-8d24-11e9-9bce-60a397d8f38f.png)


Några fält förtydligas nedan.
* Användarnamn: Detta är det namn som används för att logga in. Det kan eventuellt tas fram gemensamma rekommendationer för användarnamn i ett senare skede.
* Lösenord: Användaren kommer att behöva byta detta lösenord vid första inloggningen, och får inte välja samma lösenord igen.
* Förnamn, efternamn: Förnamn och efternamn visas för användaren och är synligt för andra användare, exempelvis i kommentarer till uppgifter och annat material.
* E-post: Används bland annat för notifieringar, om sådana aktiveras.
* Standardspråk: När buggar kopplade till den svenska översättningen är lösta är det lämpligt att välja svenska.

Nästa steg är att ange vilka roller användaren ska ha. Detta görs genom fliken roller i samma dialogruta, och markera de roller som användaren ska ha. (Se nedan för beskrivning av respektive roll.) Användaren kommer att ha dessa roller i den mapp som är markerad, och samtliga undermappar.

Därefter kan man spara och stänga dialogrutan.

#### Tips
> För att ändra inställningar för en användare, exempelvis vilka roller hen har, kan man använda uppdatera i åtgärdsmenyn för användaren. Det öppnar samma dialogruta som när an-vändare skapas.

## Att tilldela befintliga användare behörigheter i annan mapp
För att ge en användare åtkomst till flera olika mappar behöver man gå till re-spektive mapp. Under fliken användare och underfliken användare finns en knapp tilldela användare ovanför listan med de användare som redan har åt-komst till mappen. Knappen används för att hitta fler användare och ge dem åtkomst. När du klickar på den en dialogruta med val uppdelade i två flikar.

* Tilldela användare: Här syns en lista över alla användare som man kan ge behörigheter. Det går att välja flera i taget.
* Roller: Här syns alla roller man kan tilldela.

För att ge användare åtkomst till den valda mappen markerar du berörda använ-dare, de roller de ska ges (för denna mapp och dess undermappar) och klickar på knappen tilldela.

## Att ta bort användarkonton eller åtkomst till mappar
För att ta bort en användares åtkomst till en mapp behöver du först markera den mapp där användaren gavs en roll. (Det går alltså inte att ta bort åtkomst från specifika undermappar.) Vilken mapp detta är står i kolumnen group i användarlistan.

I åtgärdsmenyn i användarlistan finns alternativet ta bort, vilket tar bort alla roller som användaren givits i mappen. Detta betyder också att mappen inte längre kommer att synas för användaren, om inte hen har getts åtkomst till någon över-liggande mapp (exempelvis med någon mindre omfattande roll).

#### OBS
> Innan åtkomsten tas bort visas en varningsruta, som bland annat säger att användarnamnet inte kan återanvändas. Detta beror på att själva användarkontot fortfarande finns kvar – det är bara åtkomsten till den relevanta mappen som tas bort.

Om ett användarkonto inte har någon tilldelad roll i någon mapp går det inte längre att logga in med kontot – istället visas ett felmeddelande som säger att kontot har tagits bort. Själva kontot är emellertid kvar, och om det i framtiden skulle tilldelas en roll i någon mapp kan det användas för att logga in igen.

#### OBS
> I skrivande stund är det oklart om det går att ta bort användarkonton från Assessment Master utan ingrepp från platt-formsleverantören. Det är också oklart om detta är förenligt med GDPR.



# Taggning
#Användare