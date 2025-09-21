# Brute-force Private Keys and Brainwallet passphrases on the GPU(CUDA)
## (Version 1.0)
## Generating private keys for addresses and Brainwallet passphrases. Searching for addresses in the database.
![](image/Screenshot_1.png)


# Program for generating private keys and Brainwallet passphrases

A program for private keys of addresses and Brainwallet passphrases for various cryptocurrencies.

## Main Features

### 🔧 Coin Generation
- Enable/disable generation for various cryptocurrencies

### 🔐 Address Types
- Generation of compressed and uncompressed addresses
- Support for various output formats

### 🎲 Random Number Generators
- Selection from various 32-bit and 64-bit RNGs
- Generator Support:
  - **19937** (hacking TrustWallet and other wallets. Trust Wallet, a popular mobile cryptocurrency wallet, used the 19937 random number generator to create mnemonic phrases and private keys.)
  - **MRPT**
  - **SRAND**
  - **RAND_GNU**
  - **RAND_MSVC**
  - **RAND_CHROMIUM**
  - **CHROME_SRANDOM**
  - **AND OTHERS**

### ⚙️ Operating Modes
- Sequential change of RNG generators
- Iterating through RNG seed values from `start_seed_random` to `end_seed_random`
- Support for **BIG_ENDIAN** and **LITTLE_ENDIAN** modes

## 🚀 Key Features

### 1. GPU Optimization
- Address databases are loaded into GPU memory
- Match searching is performed on the GPU for maximum speed

### 2. Generation on GPU
- All RNG generators run on the GPU
- Entropy is generated directly on the graphics processor

### 3. Generator Flexibility
- Support for 32-bit and 64-bit generators
- Ability to customize the generator sequence

## 🎯 Practical Application

### Educational Purposes
```json
  "RANDOM_MODE": ["19937", "MRPT", "SRAND"],
  ...
  "start_seed_random": "0",
  "end_seed_random": "FFFFFFFF"
```
- Fast brute force of all private key combinations
- Analysis of vulnerabilities in hacked wallets (TrustWallet, etc.)

### Wallet Search
```json
  "RANDOM_MODE": ["19937_64BIT"],
  ...
  "start_seed_random": "0",
  "end_seed_random": "FFFFFFFFFFFFFFFF"
```
- Finding forgotten wallets using 64-bit generators

## 📚 Additional Information

More detailed information about known vulnerabilities and protection methods is available on our website.

---

**Note**: The program is intended for educational and research purposes. Use responsibly.

</br></br></br></br>
# Config.cfg File
</br></br>
***
***
***
***
***
***
```python
  //-------------------------------------------------------------------
  //-------------------------------------------------------------------
  //-------------------------------------------------------------------
  "BITCOIN": {
    "GENERATE": "yes",
    "folder_table": {
      "legacy": "E:\\tables_2025\\bitcoin_legacy",
      "segwit": "E:\\tables_2025\\bitcoin_segwit",
      "native_segwit": "E:\\tables_2025\\bitcoin_native_segwit"
    },
    "address": {
      "legacy": {
        "type": {
          "compressed_legacy": "yes",
          "uncompressed_legacy": "yes"
        }
      },
      "segwit": {
        "type": {
          "compressed_segwit": "yes"
        }
      },
      "native_segwit": {
        "type": {
          "compressed_native_segwit": "yes",
          "uncompressed_native_segwit": "yes"
        }
      }
    }
  },
```

* ***"BITCOIN": {*** - coin name ("ETHEREUM","BITCOIN","LITECOIN","BITCOINCASH","DASH","DOGECOIN","ZCASH","TRON","ZILLIQA","BITCOINGOLD","DIGIBYTE","KASPA","GROESTLCOIN")
* ***"GENERATE": "yes",*** - enable generation of this coin
* ***"folder_table": {***</br>
      ***""legacy": "E:\\tables_2025\\3_5_bin\\bitcoin_legacy",***</br>
      ***""segwit": "E:\\tables_2025\\3_5_bin\\bitcoin_segwit",***</br>
      ***""native_segwit": "E:\\tables_2025\\3_5_bin\\bitcoin_native_segwit"***</br>
    ***"},*** - path to folder with address tables. For legacy (Bitcoin addresses starting with 1), segwit (Bitcoin addresses starting with 3) and native segwit (Bitcoin addresses starting with bc1) addresses. Addresses in tables must be in hash160 format, byte representation, and sorted by the program https://github.com/Houzich/Convert-Addresses-To-Hash160-For-Brute-Force
* ***"type": {***</br>
          ***"compressed_legacy": "yes",***</br>
          ***"uncompressed_legacy": "yes"***</br>
        ***}*** - generate compressed and uncompressed addresses. If set to "no", this type of address will not be generated</br></br>
In this case: </br>
Generation of BITCOIN addresses is enabled (*"GENERATE": "yes"*). Legacy, segwit and native segwit addresses will be generated and searched in tables loaded from folders "E:\\tables_2025\\bitcoin_legacy", "segwit": "E:\\tables_2025\\bitcoin_segwit", "E:\\tables_2025\\bitcoin_native_segwit". Compressed (*"compressed_legacy": "yes"*) and uncompressed (*"uncompressed_legacy": "yes"*) addresses will be generated. Compressed (*"compressed_segwit": "yes"*) addresses will be generated. Compressed (*"compressed_native_segwit": "yes"*) and uncompressed (*"uncompressed_native_segwit": "yes"*) addresses will be generated.

</br></br>
***
***
***
***
***
***

```python
    "SECRET": [
      "PRIVATEKEY"
    ],
```

*"PRIVATEKEY"* - Generate private keys</br>
*"BRAINWALLET"* - Generate Brainwallet passphrases

</br></br>
***
***
***
***
***
***

```python
    "RANDOM_MODE": [
      "19937",
      "MRPT",
      "19937_MRPT_64",
    ],
```

 

Selection of random number generator for entropy generation of mnemonics. All known RNGs with vulnerabilities and others can be used. Multiple generators can be specified, then generation will proceed sequentially.</br>
Random number generators:</br>
* *"19937", "19937_64BIT", "MRPT", "MRPT_64BIT", "BX_19937", "BX_19937_64BIT", "BX_MRPT", "BX_MRPT_64BIT", "PCG_19937", "PCG_MRPT", "APPLE_SRANDOM_19937", "APPLE_SRANDOM_MRPT", "APPLE_INITSTATE_19937", "APPLE_INITSTATE_MRPT",*</br>
* *"RAND_GNU", "RAND_MSVC", "RAND_CHRONIUM", "CMWC_CHRONIUM", "CMWC_MSVC", "PNG_DART", "SRAND", "BX_SRAND", "CHROME_SRANDOM", "CHROME_INITSTATE", "BX_CHROME_SRANDOM", "BX_CHROME_INITSTATE",*</br>
* *"APPLE_SRAND_16BIT", "APPLE_SRAND_8BIT", "RAND_STORM", "BX_RAND_STORM", "JS_RANDSTORM",*</br>
* *"BX_64_19937", "BX_128_19937", "BX_192_19937", "BX_256_19937", "BX_320_19937", "BX_384_19937", "BX_448_19937", "BX_512_19937",*</br>
* *"BX_64_MRPT", "BX_128_MRPT", "BX_192_MRPT", "BX_256_MRPT", "BX_320_MRPT", "BX_384_MRPT", "BX_448_MRPT", "BX_512_MRPT",*</br>
* *"BX_64_GNU", "BX_128_GNU", "BX_192_GNU", "BX_256_GNU", "BX_320_GNU", "BX_384_GNU", "BX_448_GNU", "BX_512_GNU",*</br>
* *"PCG_GNU_1", "PCG_GNU_2"*

</br></br>
***
***
***
***
***
***

```python
    "RANDOM_ENDIAN": [
      "BIG_ENDIAN",
      "LITTLE_ENDIAN"
    ],
```
Selection of byte ordering (arrangement) of entropy for mnemonics. Big Endian (Most significant byte at lowest address, "from larger to smaller"), Little Endian (Least significant byte at lowest address, "from smaller to larger").

</br></br>
***
***
***
***
***
***

* ***"start_seed_random": "0"*** - initial seed number for RNG in HEX format
* ***"end_seed_random": "FFFFFFFF"*** - final seed number for RNG in HEX format. Generation will continue until this number. Total number of generated mnemonics equals end_seed_random - start_seed_random. Maximum value: FFFFFFFFFFFFFFFF (uint64 max)

* ***"cuda_grid": 1024*** - settings for video card
* ***"cuda_block": 256*** - settings for video card
Number of generated mnemonics per round equals cuda_grid*cuda_block



# Program Operation
Upon launching the program, settings are read from the config.cfg file.
The console displays the message
> *Detected 3 CUDA Capable device(s)*

where the number 3 represents the number of found NVIDIA graphics cards.
Next, characteristics of each card are displayed:
> *Device 0: "NVIDIA GeForce GTX 1050 Ti"*</br>
> *...*</br>
> Device 1: "NVIDIA GeForce GTX 1050 Ti"</br>
> *...*</br>
> *Device 2: "NVIDIA GeForce GTX 1050 Ti"*</br>
> *Enter the number of the used video card:*</br>

You need to enter the number of the used card.</br>

Reading and conversion of table files with addresses begins:</br>
![](image/Screenshot_2.png)

Next, information about memory usage, settings and generation mode is displayed:</br>
![](image/Screenshot_3.png)

And the generation process begins.
During operation, the console constantly updates the message

> *GENERATE: 6,450,158,094 PRIVATEKEY/SEC AND 12,900,316,188 ADDRESSES/SEC | SCAN: 297.230514 PETA ADDRESSES/SEC | ROUND: 18 | CURR SEED: 0000000000050000*

Number of private keys and number of addresses generated per second and total number of scanned addresses in tables. In this case, for each generated private key, both uncompressed and compressed addresses were generated.

# If a wallet is found
The console will display:
> *!!!FOUND!!!*</br>
> *"!!!FOUND ADDRESS BITCOIN: 025F338A6B1B0E7C365D18FB0138CE580D46B7F8F1600687B99B29367E0C8A8D, KwJKboRMRMXnZqdKyTD5FyUF2S4hZo6q2pnxugpqLngxvCGUNQ8o, 1PkUo9Zk3DydcySwQQH7iYKzxtVTDzioUH"*</br>
> *!!!FOUND!!* 

The mnemonic and address we found. Information will be added to the Found_Addresses.csv file.
In the file, lines are stored in the following format:</br>
> *BITCOIN, 025F338A6B1B0E7C365D18FB0138CE580D46B7F8F1600687B99B29367E0C8A8D, KwJKboRMRMXnZqdKyTD5FyUF2S4hZo6q2pnxugpqLngxvCGUNQ8o, hash160 F98BDB3285F02497D15274CAF070453F2A9F1240, 1PkUo9Zk3DydcySwQQH7iYKzxtVTDzioUH,round 3,Mon Aug  5 08:28:07 2024*
>
</br></br></br></br>
# Found_PrivKeys.csv File
File with found private keys, generated by various random number generators (RNGs) by the CUDA-GPU-Brute-Force-PrivateKeys program.
</br></br>
</br></br></br>
# Program for Windows. Package consists of an exe file, configuration file and instructions. Cost $400.
## For purchase questions contact Telegram: @Sturman_1
### CODE DISCUSSION: https://t.me/brute_force_gpu


## If you want to support the project don't hesitate to donate.
**BTC** - bc1qqldn5lyk54rcvf5ndruh525v0qz8lf9yu5t9a5</br>
**ETH** - 0x1193901D25604F55f5fA93Be09F5203b4B6F265f
</br></br></br></br>
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
</br></br></br></br>

# Brute-force Private Keys and Brainwallet passphrases on the GPU(CUDA)
## (Version 1.0)
## Генерация приватных ключей адресов и парольных фраз Brainwallet. Поиск адресов в базе.
![](image/Screenshot_1.png)


# Программа генерации приватных ключей и парольных фраз Brainwallet

Программа для приватных ключей адресов и парольных фраз Brainwallet различных криптовалют.

## Основные функции

### 🔧 Генерация монет
- Включение/отключение генерации для различных криптовалют

### 🔐 Типы адресов
- Генерация compressed и uncompressed адресов
- Поддержка различных форматов вывода

### 🎲 Генераторы случайных чисел
- Выбор из различных 32-битных и 64-битных ГСЧ
- Поддержка генераторов: 
  - **19937** (взлом TrustWallet и других кошельков. Trust Wallet, популярный мобильный кошелек для криптовалют, использовал генератор случайных чисел 19937 для создания мнемонических фраз и приватных ключей.)
  - **MRPT**
  - **SRAND**
  - **RAND_GNU**
  - **RAND_MSVC**
  - **RAND_CHROMIUM**
  - **CHROME_SRANDOM**
  - **И ДРУГИЕ**

### ⚙️ Режимы работы
- Последовательная смена генераторов ГСЧ
- Перебор seed значений ГСЧ от `start_seed_random` до `end_seed_random`
- Поддержка режимов **BIG_ENDIAN** и **LITTLE_ENDIAN**

## 🚀 Ключевые особенности

### 1. GPU-оптимизация
- Базы адресов загружаются в память GPU
- Поиск совпадений выполняется на GPU для максимальной скорости

### 2. Генерация на GPU
- Все генераторы ГСЧ работают на GPU
- Энтропия генерируется непосредственно на графическом процессоре

### 3. Гибкость генераторов
- Поддержка 32-битных и 64-битных генераторов
- Возможность кастомизации последовательности генераторов

## 🎯 Практическое применение

### Обучающие цели
```json
  "RANDOM_MODE": ["19937", "MRPT", "SRAND"],
  ...
  "start_seed_random": "0",
  "end_seed_random": "FFFFFFFF"
```
- Быстрый перебор всех комбинаций приватных ключей
- Анализ уязвимостей взломанных кошельков (TrustWallet и др.)

### Поиск кошельков
```json
  "RANDOM_MODE": ["19937_64BIT"],
  ...
  "start_seed_random": "0",
  "end_seed_random": "FFFFFFFFFFFFFFFF"
```
- Поиск забытых кошельков с помощью 64-битных генераторов

## 📚 Дополнительная информация

Более подробное описание известных уязвимостей и методов защиты доступно на нашем сайте.

---

**Примечание**: Программа предназначена для образовательных и исследовательских целей. Используйте ответственно.

</br></br></br></br>
# Файл config.cfg
</br></br>
***
***
***
***
***
***
```python
  //-------------------------------------------------------------------
  //-------------------------------------------------------------------
  //-------------------------------------------------------------------
  "BITCOIN": {
    "GENERATE": "yes",
    "folder_table": {
      "legacy": "E:\\tables_2025\\bitcoin_legacy",
      "segwit": "E:\\tables_2025\\bitcoin_segwit",
      "native_segwit": "E:\\tables_2025\\bitcoin_native_segwit"
    },
    "address": {
      "legacy": {
        "type": {
          "compressed_legacy": "yes",
          "uncompressed_legacy": "yes"
        }
      },
      "segwit": {
        "type": {
          "compressed_segwit": "yes"
        }
      },
      "native_segwit": {
        "type": {
          "compressed_native_segwit": "yes",
          "uncompressed_native_segwit": "yes"
        }
      }
    }
  },
```

* ***"BITCOIN": {*** - название монеты ("ETHEREUM","BITCOIN","LITECOIN","BITCOINCASH","DASH","DOGECOIN","ZCASH","TRON","ZILLIQA","BITCOINGOLD","DIGIBYTE","KASPA","GROESTLCOIN")
* ***"GENERATE": "yes",*** - включение генерации данной монеты
* ***"folder_table": {***</br>
      ***""legacy": "E:\\tables_2025\\3_5_bin\\bitcoin_legacy",***</br>
      ***""segwit": "E:\\tables_2025\\3_5_bin\\bitcoin_segwit",***</br>
      ***""native_segwit": "E:\\tables_2025\\3_5_bin\\bitcoin_native_segwit"***</br>
    ***"},*** - путь к папке с таблицами искомых адресов. Для legacy(для bitcoin начинаются на 1), segwit(для bitcoin начинаются на 3) и native segwit(для bitcoin начинаются на bc1) адресов. Адреса в таблицах должны быть в формате hash160, в байтовом представлении, и отсортированы программой https://github.com/Houzich/Convert-Addresses-To-Hash160-For-Brute-Force
* ***"type": {***
          ***"compressed_legacy": "yes",***
          ***"uncompressed_legacy": "yes"***
        ***}*** - генерировать адреса compressed и uncompressed. Если установить в "no", данный тип адресов не будет генерироваться</br></br>
В данном случае: </br>
Разрешина генерация адресов BITCOIN (*"GENERATE": "yes"*). Будут генерироваться адреса legacy, segwit и native segwit и производиться поиск в таблицах, которые будут загружаться из папок "E:\\tables_2025\\bitcoin_legacy", "segwit": "E:\\tables_2025\\bitcoin_segwit", "E:\\tables_2025\\bitcoin_native_segwit" соответственно. Будут генерироваться: Адреса compressed(*"compressed_legacy": "yes"*) и uncompressed(*"uncompressed_legacy": "yes"*). Адреса compressed(*"compressed_segwit": "yes"*). Адреса compressed(*"compressed_native_segwit": "yes"*) и uncompressed(*"uncompressed_native_segwit": "yes"*). 

</br></br>
***
***
***
***
***
***

```python
    "SECRET": [
      "PRIVATEKEY"
    ],
```

*"PRIVATEKEY"* - Генерация приватных ключей</br>
*"BRAINWALLET"* - Генерация парольных фраз Brainwallet

</br></br>
***
***
***
***
***
***


```python
    "RANDOM_MODE": [
      "19937",
      "MRPT",
      "19937_MRPT_64",
    ],
```

 

Выбор генератора случайных чисел для генерации энтропии мнемоники. Используются все известные ГСЧ с уязвимостями и д.р. Можно задавать несколько, тогда генерация будет просиходить последовательно.</br>
Генераторы случайных чисел:</br>
* *"19937", "19937_64BIT", "MRPT", "MRPT_64BIT", "BX_19937", "BX_19937_64BIT", "BX_MRPT", "BX_MRPT_64BIT", "PCG_19937", "PCG_MRPT", "APPLE_SRANDOM_19937", "APPLE_SRANDOM_MRPT", "APPLE_INITSTATE_19937", "APPLE_INITSTATE_MRPT",*</br>
* *"RAND_GNU", "RAND_MSVC", "RAND_CHRONIUM", "CMWC_CHRONIUM", "CMWC_MSVC", "PNG_DART", "SRAND", "BX_SRAND", "CHROME_SRANDOM", "CHROME_INITSTATE", "BX_CHROME_SRANDOM", "BX_CHROME_INITSTATE",*</br>
* *"APPLE_SRAND_16BIT", "APPLE_SRAND_8BIT", "RAND_STORM", "BX_RAND_STORM", "JS_RANDSTORM",*</br>
* *"BX_64_19937", "BX_128_19937", "BX_192_19937", "BX_256_19937", "BX_320_19937", "BX_384_19937", "BX_448_19937", "BX_512_19937",*</br>
* *"BX_64_MRPT", "BX_128_MRPT", "BX_192_MRPT", "BX_256_MRPT", "BX_320_MRPT", "BX_384_MRPT", "BX_448_MRPT", "BX_512_MRPT",*</br>
* *"BX_64_GNU", "BX_128_GNU", "BX_192_GNU", "BX_256_GNU", "BX_320_GNU", "BX_384_GNU", "BX_448_GNU", "BX_512_GNU",*</br>
* *"PCG_GNU_1", "PCG_GNU_2"*

</br></br>
***
***
***
***
***
***

```python
    "RANDOM_ENDIAN": [
      "BIG_ENDIAN",
      "LITTLE_ENDIAN"
    ],
```
Выбор способа представления (упорядочивания) байтов энтропии для мнемоники. Big Endian (Старший байт по младшему адресу, "от большего к меньшему"), Little Endian (Младший байт по младшему адресу, "от меньшего к большему").

</br></br>
***
***
***
***
***
***

* ***"start_seed_random": "0"*** - начальное seed число для ГСЧ в формате HEX
* ***"end_seed_random": "FFFFFFFF"*** - конечное seed число для ГСЧ в формате HEX. До этого числа будет продолжаться генерация. Общеее кол-во сгенерированных мнемник равно end_seed_random - start_seed_random. Максимальное значение: FFFFFFFFFFFFFFFF (uint64 max)

* ***"cuda_grid": 1024*** - настройка под видеокарту
* ***"cuda_block": 256*** - настройка под видеокарту
Кол-во генерируемых мнемоник за раунд равно cuda_grid*cuda_block



# Работа программы
При запуске программы, считываются настройки из файла config.cfg.
В консоли выводится надпись
> *Detected 3 CUDA Capable device(s)*

где число 3  - это количество найденных видеокарт NVIDIA.
Далее выводятся характеристики каждой карты:
> *Device 0: "NVIDIA GeForce GTX 1050 Ti"*</br>
> *...*</br>
> Device 1: "NVIDIA GeForce GTX 1050 Ti"</br>
> *...*</br>
> *Device 2: "NVIDIA GeForce GTX 1050 Ti"*</br>
> *Enter the number of the used video card:*</br>

Нужно ввести номер используемой карты.</br>

Начинается считывание и преобразование файлов таблиц с адресами:</br>
![](image/Screenshot_2.png)

Далее выводиться информация о объемах занимаемой памяти, настройках и режиме генерации:</br>
![](image/Screenshot_3.png)

И начинается процесс генерации.
В ходе работы программы, постоянно обновляется надпись

> *GENERATE: 6,450,158,094 PRIVATEKEY/SEC AND 12,900,316,188 ADDRESSES/SEC | SCAN: 297.230514 PETA ADDRESSES/SEC | ROUND: 18 | CURR SEED: 0000000000050000*

Кол-во приватных ключей и кол-во адресов генерируемых за секунду и общее кол-во отсканированных адресов в таблицах. В данном случае, для каждого сгенерированного приватного ключа генерировалось uncompressed и compressed адреса.

# Если нашли кошелек
В консоли появиться надписи:
> *!!!FOUND!!!*</br>
> *"!!!FOUND ADDRESS BITCOIN: 025F338A6B1B0E7C365D18FB0138CE580D46B7F8F1600687B99B29367E0C8A8D, KwJKboRMRMXnZqdKyTD5FyUF2S4hZo6q2pnxugpqLngxvCGUNQ8o, 1PkUo9Zk3DydcySwQQH7iYKzxtVTDzioUH"*</br>
> *!!!FOUND!!*

Мнемоника и адрес который мы нашли. И информация добавиться в файл Found_Addresses.csv.
В файле строки хранятся в виде:</br>
> *BITCOIN, 025F338A6B1B0E7C365D18FB0138CE580D46B7F8F1600687B99B29367E0C8A8D, KwJKboRMRMXnZqdKyTD5FyUF2S4hZo6q2pnxugpqLngxvCGUNQ8o, hash160 F98BDB3285F02497D15274CAF070453F2A9F1240, 1PkUo9Zk3DydcySwQQH7iYKzxtVTDzioUH,round 3,Mon Aug  5 08:28:07 2024*
>
</br></br></br></br>
# Файл Found_PrivKeys.csv
Файл с найденными приватными ключами, сгенерированными различными генераторами случайных чисел (ГСЧ) программой CUDA-GPU-Brute-Force-PrivateKeys.
</br></br>
</br></br></br>
# Программа под Windows. Пакет состоит из файла exe, файла конфигурации и инструкции. Стоимость 400$.
## По вопросам покупки обращаться в Telegram: @Sturman_1
### ОБСУЖДЕНИЕ КОДА: https://t.me/brute_force_gpu


## If you want to support the project don't hesitate to donate.
**BTC** - bc1qqldn5lyk54rcvf5ndruh525v0qz8lf9yu5t9a5</br>
**ETH** - 0x1193901D25604F55f5fA93Be09F5203b4B6F265f