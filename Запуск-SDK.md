**Connext SDK** позволяет разработчикам взаимодействовать с протоколом Connext в стандартном Node.js или веб-среде. В этом кратком руководстве будет рассказано о том, как создавать поверх Connext, используя TypeScript SDK.

Эти примеры (и другие) можно найти в [гитхабе](https://github.com/connext/xapp-starter/) Connext - xApp Starter Kit в разделе src/sdk-interactions.


## Кросс-чейн перевод

В этом кратком руководстве мы продемонстрируем, как выполнить `xcall` перевод с кошелька на Rinkeby на адрес назначения на Goerli.

### 1. Проект настройки
* Создайте папку проекта и инициализируйте пакет.

`mkdir node-examples && cd node-examples`

`yarn init`

* Мы будем использовать _TypeScript / Node.js_ в этом примере.

`yarn add @types/node typescript `

`yarn add -D @types/chai`

`yarn tsc --init`

* Мы хотим использовать `top-level await`, поэтому мы соответствующим образом настроим параметры компилятора. 

> `tsconfig.json`

`{`

  `"compilerOptions": {`

    `"outDir": "./dist",`

    `"target": "es2017",`

    `"module": "esnext",`

    `"moduleResolution": "node"`

  `},`

  `"exclude": ["node_modules"]`

`}`

* И добавьте следующее в `package.json`:

`"type": "module",`

`"scripts": {`

  `"build": "tsc",`

  `"xtransfer": "node dist/xtransfer.js"`

`}`

* Создайте `xtransfer.ts` в каталоге проекта, куда мы запишем весь код в этом примере:

`mkdir src && touch src/xtransfer.ts`

### 2. Установка зависимостей
* Установите SDK.

`yarn add @connext/nxtp-sdk`

* Кроме того, установите `ethers`.

`yarn add ethers`

### 3. Извлечение импорта
* Нам нужно всего лишь несколько импортных файлов для этого примера.

> `src/xtransfer.ts`

`import { create, NxtpSdkConfig } from "@connext/nxtp-sdk";`

`import { ethers } from "ethers";`

* Остальная часть этого руководства будет работать с этим файлом.

### 4. Создание Signer (подписывающего) 
* Используйте кошелек (например, MetaMask) в качестве [Подписчика](https://docs.ethers.io/v5/api/signer/). 

`const privateKey = "<wallet_private_key>";`

`let signer = new ethers.Wallet(privateKey);`

* И подключите его к [поставщику](https://docs.ethers.io/v5/api/providers/) в цепочке отправки ([Infura](https://infura.io/), [Alchemy](https://www.alchemy.com/) и т.д.).

`const provider = new ethers.providers.JsonRpcProvider("<rinkeby_rpc_url>");`

`signer = signer.connect(provider);`

`const signerAddress = await signer.getAddress();`

### 5. Создание `NxtpSdkConfig`
* Заполните заполнители соответствующими URL-адресами провайдеров.

`const nxtpConfig: NxtpSdkConfig = {`
 
 `logLevel: "info",`

  `signerAddress: signerAddress,`

  `chains: {`

    `"1111": {`

      `providers: ["<rinkeby_rpc_url>"],`

      `assets: [`

        `{`

          `name: "TEST",`

          `address: "0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9",`

        `},`

      `],`

    `},`

    `"3331": {`

      `providers: ["<goerli_rpc_url>"],`

      `assets: [`

        `{`

          `name: "TEST",`

          `address: "0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9",`

        `},`

      `],`

    `},`

  `},`

`};`

> Не уверен, откуда взялись эти идентификаторы? Они относятся к идентификаторам [домена Nomad](https://docs.connext.network/developers/testing-against-testnet#nomad-domain-ids), которые представляют собой настраиваемое сопоставление идентификатора с конкретной средой выполнения (не всегда эквивалентно "цепочке", поэтому у нас есть идентификаторы доменов).

### 6. Создание SDK
* Просто вызовите `create()` конфигурацию сверху.

`const {nxtpSdkBase} = await create(nxtpConfig);`

### 7. Создание `xCallArgs`

* Теперь мы создаем аргументы, которые будут переданы в `xcall`.

`const callParams = {`

  `to: "<destination_address>", // the address that should receive the funds`

  `callData: "0x", // empty calldata for a simple transfer`

  `originDomain: "1111", // send from Rinkeby`

  `destinationDomain: "3331", // to Goerli`

  `recovery: "<destination_address>", // fallback address to send funds to if execution fails on destination side`

  `callback: ethers.constants.AddressZero, // zero address because we don't expect a callback for a simple transfer `

  `callbackFee: "0", // relayers on testnet don't take a fee`

  `forceSlow: false, // option that allows users to take the Nomad slow path (~30 mins) instead of paying routers a 0.05% fee on their transaction`

  `receiveLocal: false // option for users to receive the local Nomad-flavored asset instead of the adopted asset on the destination side`

`};`


`const xCallArgs = {`

  `params: callParams,`

  `transactingAssetId: "0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9", // the Rinkeby Test Token`

  `amount: "1000000000000000000", // amount to send (1 TEST)`

  `relayerFee: "0", // relayers on testnet don't take a fee`

`};`

* Подробную ссылку на все `xcall` аргументы можно найти [здесь](https://docs.connext.network/developers/xcall-params).

### 8. Подтверждение передачи активов
* Это необходимо, потому что средства сначала будут отправлены в контракт ConnextHandler перед соединением.
`approveIfNeeded()` это вспомогательная функция, которая находит правильный адрес контракта и выполняет стандартный поток "увеличение резерва" для актива.

`const approveTxReq = await nxtpSdkBase.approveIfNeeded(`

  `xCallArgs.params.originDomain,`

  `xCallArgs.transactingAssetId,`

  `xCallArgs.amount`

`)`

`const approveTxReceipt = await signer.sendTransaction(approveTxReq);`

`const approveResult = await approveTxReceipt.wait();`

### 9. Отправка!
* Отправьте `xcall`.

`const xcallTxReq = await nxtpSdkBase.xcall(xCallArgs);`

`xcallTxReq.gasLimit = ethers.BigNumber.from("30000000"); `

`const xcallTxReceipt = await signer.sendTransaction(xcallTxReq);`

`console.log(xcallTxReceipt); // so we can see the transaction hash`

`const xcallResult = await xcallTxReceipt.wait();`

* Наконец, выполните следующее, чтобы запустить передачу по цепочке!

`yarn build`

`yarn xtransfer`

### 10. Отслеживание `xcall`
* Мы можем использовать хэш транзакции из квитанции о транзакции, которую мы зарегистрировали выше, для отслеживания статуса `xcall`, следуя инструкциям здесь.

> Примечание: В ближайшем будущем мы будем создавать дополнительные утилиты, чтобы упростить отслеживание полного потока `xcall` вызовов.


***


**Запрос подграфов**

* На данный момент мы рекомендуем запрашивать размещенные подграфы в каждой цепочке, чтобы проверить статус транзакции.

Так, у цепочки Rinkeby подграф [v0-Rinkeby](https://thegraph.com/hosted-service/subgraph/connext/nxtp-amarok-runtime-v0-rinkeby), а у цепочки Goerli - [v0-Goerli](https://thegraph.com/hosted-service/subgraph/connext/nxtp-amarok-runtime-v0-goerli).

1. Обратите внимание на хэш транзакции, который взаимодействовал с контрактом Connext, и затем перейдите к размещенному подграфу для цепочки отправки

* Запрос по хэшу вашей транзакции

`{`

  `originTransfers(`

    `where: {`

      `transactionHash: "<your_transaction_hash>"`

    `}`

  `) {`

    `status`

    `transferId`

    `caller`

    `to`

    `originDomain`

    `destinationDomain`

    `transactingAsset`

    `transactingAmount`

    `bridgedAsset`

    `bridgedAmount`

    `callData`

    `# other fields if desired`

  `}`

`}`


2. Перейдите к размещенному подграфу для цепочки приема

* Запрос по идентификатору передачи, полученному из подграфа цепочки отправки

`{`

  `destinationTransfers(`

    `where: {`

      `transferId: "<your_transfer_id>"`

    `}`

  `) {`

    `status`

    `to`

    `originDomain`

    `destinationDomain`

    `transactingAsset`

    `transactingAmount`


    `localAsset`

    `localAmount`

    `executedCaller`

    `reconciledCaller`

    `callData`

    `# other fields if desired`

  `}`

`}`


> После того, как DestinationTransfer появится на стороне Goerli, недавно переведенные токены должны появиться в кошельке назначения.


***


## Кросс-чейн минт (неразрешенный)

* Для выполнения в домене назначения мы также можем отправлять произвольные `calldata` вместе с `xcall`.

* В этом примере мы собираемся создать некоторую `calldata` функцию, нацеленную на существующую контрактную функцию, чтобы избежать необходимости развертывания нового контракта. Мы будем стремиться к функции контракта на `mint` Test ERC20 Token (TEST), чтобы продемонстрировать [это].(https://goerli.etherscan.io/address/0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9#writeContract)

> Для чеканки обычно требуется разрешение, но тестовый токен имеет общедоступную `mint` функцию (которую может вызвать любой). Следовательно, это "неразрешенный" `xcall` с `calldata` - на стороне назначения не нужно делать ничего лишнего.

### 7. Шифрование `calldata`
* После создания SDK (шаги 1-6 выше), мы должны создать и закодировать `calldata`.

* Для этого мы просто возьмем ABI контракта тестового токена (здесь нас интересует только `mint` функция) и закодируем `calldata` с правильными аргументами.

`const contractABI = [`

  `"function mint(address account, uint256 amount)"`

`];`

`const iface = new ethers.utils.Interface(contractABI);`


`const calldata = iface.encodeFunctionData(`

  `"mint", `

  `[`

    `"0x6d2A06543D23Cc6523AE5046adD8bb60817E0a94", // address to mint tokens for`

    `ethers.BigNumber.from("100000000000000000000") // amount to mint (100 TEST)`

  `]`

`)`

### 8. Создание `xCallArgs`
* Теперь, когда `calldata` готово, мы отправляем его в `xCallArgs`.

`const callParams = {`

  `to: "0xB7b1d3cC52E658922b2aF00c5729001ceA98142C", // Rinkeby Test Token - this is the contract we are targeting`

  `callData: calldata, `

  `originDomain: "1111", // send from Rinkeby`

  `destinationDomain: "3331", // to Goerli`

  `recovery: "<destination_address>", // fallback address to send funds to if execution fails on destination side`

  `callback: ethers.constants.AddressZero, // zero address because we don't expect a callback `

  `callbackFee: "0", // relayers on testnet don't take a fee`

  `forceSlow: false, // option that allows users to take the Nomad slow path (~30 mins) instead of paying routers a 0.05% fee on their transaction`

  `receiveLocal: false // option for users to receive the local Nomad-flavored asset instead of the adopted asset on the destination side`

`};`


`const xCallArgs = {`

  `params: callParams,`

  `transactingAssetId: "0x3FFc03F05D1869f493c7dbf913E636C6280e0ff9", // the Rinkeby Test Token`

  `amount: "0", // not sending any funds`

  `relayerFee: "0", // relayers on testnet don't take a fee`

`};`

### 9. Отправка!
* Обратите внимание, что выше мы указали `amount: "0"`, поэтому мы не отправляем никаких средств с этим `xcall`. Так что мы можем пропустить этап утверждения и просто отправить транзакцию.

> *same code*

`const xcallTxReq = await nxtpSdkBase.xcall(xCallArgs);`

`xcallTxReq.gasLimit = ethers.BigNumber.from("30000000"); `

`const xcallTxReceipt = await signer.sendTransaction(xcallTxReq);`

`console.log(xcallTxReceipt); // so we can see the transaction hash`

`const xcallResult = await xcallTxReceipt.wait();`

* Добавьте новый скрипт в `package.json`:

> package.json

`"scripts": {`

  `"xmint": "node dist/xmint.js"`

`}`

* Наконец, выполните следующее, чтобы запустить кросс-цепочку `mint`!

`yarn build`

`yarn xmint`

### 10. Отслеживание `xcall`
* Опять же, мы используем хэш транзакции из квитанции о транзакции, чтобы отслеживать статус `xcall`, и мы можем проверить целевой кошелек, чтобы убедиться, что было отчеканено нужное количество средств.


