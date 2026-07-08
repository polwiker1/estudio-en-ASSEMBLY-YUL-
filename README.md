# 🧠 Explorando el Bajo Nivel de Ethereum: Yul / Assembly

¡Bienvenido/a a mi bitácora de aprendizaje! Este repositorio está dedicado a documentar mi proceso de estudio, experimentos y código mientras me adentro en las profundidades de la **Máquina Virtual de Ethereum (EVM)** utilizando **Yul (Inline Assembly)**. 

El objetivo de este proyecto es entender qué pasa "bajo el capó" de Solidity, dominar la gestión de memoria y optimizar el consumo de gas al extremo.

---

## 🚀 ¿Por qué estudiar Yul?

A medida que avanzo en mi formación en desarrollo Blockchain, me di cuenta de que Solidity oculta muchas abstracciones. Escribir en Yul me permite:
1. **Optimización radical de Gas:** Evitar los checks automáticos de Solidity cuando sé exactamente qué está haciendo mi código.
2. **Control absoluto:** Manipular directamente el Storage, la Memoria y el Stack de la EVM.
3. **Comprensión profunda:** Entender cómo se estructuran los datos a nivel de bytes.

---

## 📑 Conceptos Fundamentales Aprendidos

### 1. El Bloque `assembly` y Tipos de Datos
En Yul, dejamos de lado los tipos complejos (`string`, `address`, `structs`). **Todo es un elemento de 32 bytes (u256)**.
* Se utiliza la palabra clave `let` para declarar variables temporales en el Stack.
* Se usa el operador `:=` para la asignación.

### 2. Gestión de Datos en la EVM
He estado explorando cómo interactuar con las tres áreas de datos clave:
* **Stack:** Almacenamiento rápido para variables locales.
* **Memory:** Espacio volátil que se limpia tras la ejecución (`mstore`, `mload`).
* **Storage:** Estado persistente en la blockchain, altamente costoso (`sstore`, `sload`).

---

## 🛠️ Ejemplos Prácticos Implementados

A continuación, algunos de los patrones y estructuras que he recreado utilizando ensamblaje:

### Operaciones Básicas y Control de Flujo
A diferencia de Solidity, en Yul no existe el `else` tradicional ni los bucles `while`. Se utilizan estructuras `switch` y bucles `for` con una sintaxis más estricta.

```solidity
// Ejemplo de suma y condicional switch en Yul
function operacionesBasicas(uint256 x) public pure returns (uint256 resultado) {
    assembly {
        let temporal := add(x, 10)
        
        switch temporal
        case 20 {
            resultado := 1
        }
        default {
            resultado := 0
        }
    }
}

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
