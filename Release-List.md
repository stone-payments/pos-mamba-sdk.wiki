# SDK Mamba - Release List
Aqui você encontra as principais novidades e mudanças da SDK Mamba

## 👨‍💻 **Versão Atual:** [![npm version](https://badge.fury.io/js/%40mamba%2Fapp.svg)](https://www.npmjs.com/package/@mamba/app)

# Features
### 📣 Pagamento em Pix
- Tanto v2 quanto v3 da SDK, já permitem o uso de pagamento Pix
- Chame o `Payment.pay()` e no objeto use `transactionType: 'credit' | 'debit' | 'voucher' | 'pix';`

# v3

### 📦 v3.0.3
- Método `invalidate()` incluído no componente Keyboard (`@mamba/input`)

### 📦 v3.0.1
- Correção de bugs nos componentes: `@mamba/sprite` e `@mamba/dialog`

### 📦 v3.0.0
- Atualização de cores, ícones e fontes de acordo com o Rebrand Stone
- Novas variáveis de cor disponíveis em CSS e JS ([README](https://github.com/stone-payments/pos-mamba-sdk/tree/master/packages/styles))
- App Template também atualizado com a v3 (https://github.com/stone-payments/pos-mamba-app-template)

# v2
### 📦 v2.4.0
- `[DEPRECATED]`
- Método `invalidate()` incluído no componente Keyboard (`@mamba/input`)

### 📦 v2.37.2
- `[DEPRECATED]`
- Última versão estável da SDK v2
- Caso não deseje ou tenha problemas em atualizar para v3, volte para esta versão.

