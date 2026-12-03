# StakingApp

Aplicación de **staking** en Solidity: los usuarios bloquean una cantidad fija de tokens y, cada vez que pasa un periodo, pueden reclamar una recompensa en ETH. Construida con [Foundry](https://getfoundry.sh) y [OpenZeppelin](https://openzeppelin.com/contracts).

## Cómo funciona

1. El usuario deposita la cantidad fija de `StakingToken` que exige el contrato (por ejemplo, 10 tokens).
2. Cada vez que pasa un `stakingPeriod`, puede llamar a `claimRewards` y recibe `rewardPerPeriod` en ETH.
3. Cuando quiera, retira sus tokens con `withdrawTokens`.

Las recompensas se pagan con el ETH que tenga el contrato, así que el propietario tiene que enviarle ETH (el contrato lo acepta gracias a `receive()`).

## Contratos

### `StakingToken.sol`

Token **ERC-20** de OpenZeppelin con una función `mint(amount)` abierta, para que cualquiera pueda acuñar tokens y probar la aplicación.

### `StakingApp.sol`

| Función | Qué hace |
|---|---|
| `depositTokens(amount)` | Deposita tokens. Tiene que ser exactamente `fixedStakingAmount` y no se puede volver a depositar hasta haber retirado. Guarda el momento del depósito. |
| `withdrawTokens()` | Devuelve al usuario todos sus tokens depositados. |
| `claimRewards()` | Si el usuario está haciendo staking y ha pasado al menos `stakingPeriod` desde el depósito o el último cobro, le envía `rewardPerPeriod` en ETH y reinicia el contador. |
| `changeStakingPeriod(nuevo)` | Cambia la duración del periodo. Solo para el propietario (`Ownable`). |
| `receive()` | Permite enviar ETH al contrato para financiar las recompensas. |

**Constructor:** `StakingApp(stakingToken, owner, stakingPeriod, fixedStakingAmount, rewardPerPeriod)`.

**Eventos:** `DepositTokens`, `WithdrawTokens`, `ChangeStakingPeriod` y `EtherSent`.

### Errores

| Mensaje | Cuándo |
|---|---|
| `"Incorrect amount"` | Se intenta depositar una cantidad distinta de `fixedStakingAmount`. |
| `"User already deposited"` | El usuario ya tiene tokens depositados. |
| `"Not staking"` | Se reclaman recompensas sin tener tokens depositados. |
| `"Need to wait"` | Todavía no ha pasado el periodo de staking. |

### Seguridad

- `withdrawTokens` pone el saldo a 0 **antes** de transferir los tokens, y `claimRewards` actualiza el contador **antes** de enviar el ETH (patrón *checks-effects-interactions*). Así se evita cobrar dos veces mediante reentrada.
- Solo el propietario puede cambiar el periodo de staking.

## Tests

12 tests repartidos en dos archivos:

- **`StakingTokenTest.t.sol`:** el `mint` acuña la cantidad correcta.
- **`StakingAppTest.t.sol`:**
  - Despliegue de ambos contratos.
  - Solo el propietario puede cambiar el periodo, y el cambio se aplica.
  - El contrato recibe ETH correctamente.
  - Depósito correcto; rechazo de una cantidad incorrecta y de un segundo depósito.
  - Retirada correcta, y retirada sin depósito (devuelve 0).
  - No se pueden reclamar recompensas sin estar haciendo staking.

## Uso

Requiere [Foundry](https://book.getfoundry.sh/getting-started/installation).

```bash
git clone --recursive https://github.com/Amaia98s/StakingApp.git
cd StakingApp
forge build
forge test -vvv
```

## Tecnologías

Solidity 0.8.30 · Foundry · OpenZeppelin Contracts (ERC20, Ownable)
