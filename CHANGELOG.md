# Változásnapló

A csomag a [SemVer](https://semver.org/lang/hu/) szerint verziózódik. A `0.x`
sor azt jelenti, hogy a nyilvános API még mozog: egy `0.y.z` → `0.(y+1).0`
váltás törő változást is tartalmazhat, a javító kiadások (`0.y.z` → `0.y.(z+1)`)
viszont visszafelé kompatibilisek.

## [Nem kiadott]

## [0.1.0] – 2026-12-08

Az első kiadás. Sylius-plugin az OTP SimplePay v2 kártyás fizetéshez, a
[`codeconjure/simplepay-payum`](https://github.com/connorhu/simplepay-payum)
gateway és a
[`codeconjure/simplepay`](https://github.com/connorhu/simplepay-lib)
protokoll-kliens fölött; a háromrétegű SimplePay-integráció felső rétege.
Eddig tag nélküli `dev-main`-en élesben futott a
`praemonstratensis/egyhazzene-bolt` boltban.

### Hozzáadva

- Az admin fizetési mód beállítóűrlapja (`SimplePayGatewayConfigurationType`:
  merchant, titkos kulcs, környezet, pénznem) és a gateway-beállítás olvasója.
- `ConvertPaymentAction` — a Sylius fizetésből SimplePay `/start`-kérés (a
  rendelés tételei, számlázási adatai, nyelve és összege), csak a `simplepay`
  gatewayen; a forint/euró összeg-átváltás és a locale → SimplePay-nyelv
  leképezés.
- `ForceReconvertOnDeadTransactionExtension` — egy halott vagy lejárt
  tranzakció újrafizetése új `/start`-tal; újraindítás előtt `/query` fut,
  hogy egy közben kifizetett tranzakcióra ne legyen második terhelés, és
  folyamatban lévő vagy le nem kérdezhető tranzakcióra nem indul új.
- `PaymentAlreadySettledListener` — a lezárt vagy újra nem indítható fizetés
  capture-címéről a vevő a rendelés oldalára kerül, nem hibaoldalra.
- Az IPN végpont (`/payment/simplepay/ipn/{code}`) és a fizetőoldalról
  visszatérő cím (`/payment/simplepay/return`) controllere.
- `simplepay:refund` konzolparancs a jóváíráshoz, és egy kapcsolható
  HTTP-forgalomrögzítő (`RecordingHttpClient`) hibakereséshez.
- Twig-bővítmény az admin rendelés-oldalának SimplePay-adataihoz.
- A Payum-tagű szolgáltatások (a Convert action és a kiterjesztés)
  publikusak: a Payum a konténer `has()`-ával oldja fel őket, privátként a
  gateway nem épült fel (egyhazzene-bolt #392).
- Kapuk: PHPUnit, PHPStan, ECS — GitHub Actionsön, Sylius 2.2 / 2.3 és
  Symfony 7.4 / 8.2 mátrixon, PHP 8.4 és 8.6.

### Változott

- A két alsó réteg követelménye `dev-main` helyett `^0.1`; a
  `minimum-stability: dev` kikerült.
- A támogatott sor: Sylius `^2.2` (eddig `^2.1`), Symfony `^7.4 || ^8.0`
  (eddig `^7.2 || ^8.0`) — a Sylius és a Symfony aktívan támogatott sorai.
- A szolgáltatás-konfiguráció XML helyett PHP (Symfony 8-on nincs
  `XmlFileLoader`).

[Nem kiadott]: https://github.com/connorhu/simplepay-sylius-plugin/compare/0.1.0...main
[0.1.0]: https://github.com/connorhu/simplepay-sylius-plugin/releases/tag/0.1.0
