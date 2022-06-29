# xapp-стартер

Стартовый набор для кросс-чейн приложений (xApps).

# Обзор

В обновленном протоколе Connext, как правило, существует три типа промежуточных транзакций, которые могут быть полностью выполнены с помощью интеграции смарт-контрактов.

* **Простые переводы**
* **Неразрешенные вызовы** (Unpermissioned)
* **Разрешенные вызовы** (Permissioned)

В этом стартовом наборе содержатся контракты, демонстрирующие использование каждого типа транзакций.

Поток высокого уровня выглядит следующим образом:

![](https://github.com/savageface21/connext.jpg/blob/main/xcall.png)

## Передача

Простая передача данных из цепочки отправителя в цепочку получателя. Не использует calldata.

Примеры использования:

* Отправка средств между цепочками

Контракты:

* Transfer.sol

## Неразрешенные вызовы

Перевод средств и/или вызов целевого контракта с произвольными данными calldata на цепочке получателя. Предполагая, что принимающая сторона является неразрешенным вызовом, этот поток по сути такой же, как и простой перевод, за исключением того, что закодированные calldata включены в `xcall`. Вызов может просто использовать `amount: 0`, если передача не требуется.

Примеры использования:

* Депонирование средств в пул ликвидности на цепочке получателя

* Выполнение свопа токенов на цепочке-получателе

* Соединение ликвидности DEX между цепочками в единую бесшовную транзакцию

* Создание кросс-чейн хранилищ и управление стратегией хранилищ

Контракты:

* Source.sol

* Target.sol

## Разрешенные вызовы

Как и неразрешенные вызовы, вызывает целевой контракт с произвольными calldata на цепочке получателя. За исключением того, что целевая функция является разрешенной, что означает, что владелец контракта должен убедиться в проверке происхождения, чтобы соблюсти требования разрешения.

Примеры использования:

* Проведение голосования по вопросам управления на цепочке отправителя и выполнение его результатов на цепочке получателя (и другие операции DAO)

* Lock-and-mint или burn-and-mint мостование токенов

* Критические протокольные операции, такие как репликация/синхронизация глобальных констант (например, PCV) между цепочками

* Введение UniV3 TWAPs в каждую цепочку без введения оракулов

* Управление veToken, не зависящее от цепочки

* Взаимодействие между метавселенными

Контракты:

* Source.sol

* Target.sol

# Строительство

## Начало работы

Этот проект использует Foundry для тестирования и развертывания контрактов. Задачи Hardhat используются для взаимодействия с развернутыми контрактами.

* Смотрите официальные [инструкции](https://github.com/foundry-rs/foundry/blob/master/README.md#installation) по установке Foundry.

* [Forge template](https://github.com/abigger87/femplate) от abigger87.

## Blueprint

```ml
src
├─ contract-to-contract-interactions
|  └─ transfer
│    └─ Transfer.sol
|  └─ with-calldata
│    └─ Source.sol
│    └─ Target.sol
|  └─ tests
│    └─ ...
├─ sdk-interactions
│    └─ node-examples
```

## Установка

```bash
make install
```

## Тестирование

### Модульный тест

```bash
make test-unit-all
make test-unit-transfer
make test-unit-source
make test-unit-target
```

### Интеграционное тестирование

Здесь используется режим forge `--forked`. Убедитесь, что в вашем файле `.env` определен `TESTNET_RPC_URL`. В настоящее время тестовые примеры направлены на развертывание тестовой сети Rinkeby компании Connext.

```bash
make test-forked-transfer
make test-forked-source
```

### Развертывание

Разверните контракты в этом хранилище с помощью выбранного вами провайдера RPC.

* Порядок развертывания для примера Простые переводы (Simple Transfer)


    ```bash
    forge create src/contract-to-contract-interactions/transfer/Transfer.sol:Transfer -i --rpc-url <origin_rpc_url> --constructor-args <address(origin_ConnextHandler)>
    ```

* Примеры порядка развертывания для Source + Target with-calldata

    ```bash
    forge create src/contract-to-contract-interactions/with-calldata/Source.sol:Source -i --rpc-url <origin_rpc_url> --constructor-args <address(origin_ConnextHandler)>
    ```
    

    ```bash
    forge create src/contract-to-contract-interactions/with-calldata/Target.sol:Target -i --rpc-url <destination_rpc_url> --constructor-args <address(Source)> <origin_domainID> <address(destination_ConnextHandler)> 
    ```

### Верификация

Используйте команду `forge verify-contract`.

* Версия компилятора должна быть указана в формате "v.X.Y.Z+commit.xxxxxxxx", список версий можно найти [здесь](https://etherscan.io/solcversions)

* Смотрите [Chainlist](https://chainlist.org/) для указания chain-id

* Аргументы конструктора должны быть в ABI-кодированном формате

  * Подсказка: могут быть найдены как последние 64*N символов "Входных данных", используемых в транзакции создания контракта, где N - количество аргументов конструктора.

Пример: используется 3 конструктора аргументов

`echo -n <input_data> | tail -c 192`

```bash
forge verify-contract --compiler-version <solc_version> <address(contract)> <path_to_contract_src> <etherscan_api_key> --chain-id <chain_id> --constructor-args <encoded_constructor_args>
```

### Live тестирование Testnet

Основной набор контрактов Connext + Nomad уже развернут в testnet. Для получения наиболее актуальных контрактов, пожалуйста, обратитесь к [развертываниям Connext](https://github.com/connext/nxtp/tree/main/packages/deployments/contracts/deployments).

Существует набор задач Hardhat, доступных для выполнения транзакций по развернутым контрактам.

* Выполнение простой передачи

```bash
  yarn hardhat transfer --origin-domain <domainID> --destination-domain <domainID> --contract-address <address(Transfer)> --token-address <address(origin_TestERC20)> --wallet-private-key <your_private_key> --amount <amount>
  ```

* Выполнение неразрешенного обновления

```bash
  yarn hardhat update --origin-domain <domainID> --destination-domain <domainID> --source-address <address(Source)> --target-address <address(Target)> --token-address <address(origin_TestERC20)> --wallet-private-key <your_private_key> --value <value> --permissioned false
  ```

* Выполнение разрешенного обновления

```bash
  yarn hardhat update --origin-domain <domainID> --destination-domain <domainID> --source-address <address(Source)> --target-address <address(Target)> --token-address <address(origin_TestERC20)>  --wallet-private-key <your_private_key> --value <value> --permissioned true
  ```

### Проверка результатов выполнения

Вы можете просто проверить баланс своего кошелька в случае простого перевода, чтобы узнать, поступили ли средства на адрес назначения. Для неразрешенных/разрешенных обновлений вы можете либо прочитать `value` из верифицированного целевого контракта на Etherscan, либо использовать следующую команду `cast`, чтобы прочитать его непосредственно из терминала.

```bash
cast call --chain <rinkeby|goerli|etc> <address(Target)> "value()" --rpc-url <destination_rpc_url>
```

