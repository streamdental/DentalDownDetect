# Tandvårdsstatus

Tandvårdsstatus visar om tjänsterna som svensk tandvård är beroende av fungerar: 1177, Försäkringskassan, e-recept, journal- och bokningssystem, e-legitimation och betaltjänster.

**Statussida:** https://streamdental.github.io/DentalDownDetect

<!--start: status pages-->
<!--end: status pages-->

## Så fungerar det

Sidan körs helt på GitHub Actions, Issues och Pages. Ungefär var femte minut kontrolleras varje adress i [`.upptimerc.yml`](./.upptimerc.yml). Om en tjänst slutar svara skapas automatiskt ett ärende (issue), och det stängs när tjänsten fungerar igen.

Många tandvårdssystem ligger bakom inloggning. Då kontrollerar vi bara att den publika sidan svarar, inte att själva tjänsten fungerar för inloggade användare.

## Lägga till eller ta bort en tjänst

Redigera listan `sites` i [`.upptimerc.yml`](./.upptimerc.yml) och spara. Statussidan uppdateras automatiskt.

## Licens och ursprung

Byggd på [Upptime](https://github.com/upptime/upptime) av Anand Chowdhary, under [MIT-licensen](./LICENSE). Tandvårdsstatus har ingen koppling till de tjänster som övervakas.
