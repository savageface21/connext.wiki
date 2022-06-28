# Справочник Testnet

Тестовая сеть Connext содержит различные элементы инфраструктуры и смарт-контракты.

## Адреса развернутых контрактов

Полную ссылку на развернутые контракты можно найти в файле [deployments.json](https://github.com/connext/nxtp/blob/main/packages/deployments/contracts/deployments.json).

### Rinkeby (chainId: 4, domainId: 1111)

Test Token (TEST ERC20) - [`0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9`](https://rinkeby.etherscan.io/address/0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9)

ConnextHandler - [`0x2307Ed9f152FA9b3DcDfe2385d279D8C2A9DF2b0`](https://louper.dev/diamond/0x2307Ed9f152FA9b3DcDfe2385d279D8C2A9DF2b0?network=rinkeby)

PromiseRouter - [`0x6e4Eaa2A41f9c211C8511540BbB1D971B1483128`](https://rinkeby.etherscan.io/address/0x6e4Eaa2A41f9c211C8511540BbB1D971B1483128)

### Goerli (chainId: 5, domainId: 3331)

Test Token (TEST ERC20) - [`0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9`](https://goerli.etherscan.io/address/0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9)

ConnextHandler - [`0xEC3A723DE47a644b901DC269829bf8718F175EBF`](https://louper.dev/diamond/0xEC3A723DE47a644b901DC269829bf8718F175EBF?network=goerli)

PromiseRouter - [`0x84bbbAC6B8fD5FA8Ab03890e4e7484a5fAa5C9fA`](https://goerli.etherscan.io/address/0x84bbbAC6B8fD5FA8Ab03890e4e7484a5fAa5C9fA)

## Тестовый токен (TEST)

Тестовый токен ERC20 имеет функцию открытого майнинга с сигнатурой `mint(address account, uint256 amount)`. Эти тестовые ERC20-токены могут свободно майнить все желающие, и они обеспечены маршрутизаторами в тестовой сети, что позволяет осуществлять обмен между ними на разных цепочках.

Пожалуйста, напишите команде запрос на добавление новых активов тестовой сети и свопов!

## Идентификаторы домена Nomad

Идентификаторы доменов (Domain IDs) для тестнета можно найти в нашем [индексе цепочек](https://github.com/connext/chaindata/blob/main/crossChain.json#) под ключом `domainId` для поддерживаемых цепочек.

## Секвенсор

URL: `https://sequencer.testnet.connext.ninja`

## Тестнет мост

> Обратите внимание, что новый пользовательский интерфейс Bridge все еще находится в стадии разработки. Здесь вы можете майнить токены TEST через кран, а также отправлять эти токены.

URL: `https://amarok-testnet.coinhippo.io/`

## Testnet Connextscan

> Это сайт сканера testnet, где вы можете отслеживать статус переводов по `transferId`.

URL: `https://testnet.amarok.connextscan.io/`