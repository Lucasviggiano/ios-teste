# Automação Mobile Android e iOS - EBAC Store

## Sobre o projeto
Este projeto implementa automação mobile com WebdriverIO + Appium para Android e iOS, utilizando JavaScript, Mocha e Screen Object Pattern.

A suíte iOS cobre o fluxo de checkout completo do app **EBAC Store**, incluindo:
1. Login
2. Acesso ao Browse
3. Seleção de produto
4. Adição ao carrinho
5. Tratamento de endereço (existente ou novo)
6. Pagamento
7. Finalização de compra
8. Validação da mensagem de sucesso

## Tecnologias utilizadas
- JavaScript
- WebdriverIO
- Appium
- Appium XCUITest Driver
- Mocha
- expect-webdriverio
- Allure Reporter
- iOS Simulator

## Estrutura de pastas
```text
automacao-mobile/
├── app/
│   ├── android/
│   │   └── wdio-native-demo.apk
│   └── ios/
│       └── LojaEBAC-sim.app
├── configs/
│   ├── android.conf.js
│   └── ios.conf.js
├── helpers/
│   └── testData.js
├── reports/
│   └── allure-results/
├── screens/
│   ├── IOSBaseScreen.js
│   ├── LoginScreen.js
│   ├── BrowseScreen.js
│   ├── ProductScreen.js
│   ├── CartScreen.js
│   ├── AddressScreen.js
│   └── PaymentScreen.js
├── tests/
│   ├── android/
│   └── ios/
│       └── checkout.ios.spec.js
├── package.json
└── README.md
```

## Pré-requisitos
- Node.js 18+ e npm
- Java JDK instalado
- Appium 3
- Xcode instalado
- iOS Simulator disponível (ex.: iPhone 15 / iOS 17.5)
- App EBAC Store para iOS disponível em `app/ios/LojaEBAC-sim.app`

## Como instalar dependências
```bash
npm install
```

## Como configurar Appium
Instale e valide os drivers necessários:

```bash
npx appium driver install xcuitest
```

Suba o servidor Appium:

```bash
appium
```

## Como instalar XCUITest Driver
```bash
npx appium driver install xcuitest
```

## Como executar testes iOS
```bash
npm run test:ios
```

Executar apenas o cenário de checkout iOS:

```bash
npm run test:ios:checkout
```

## Como executar testes Android
```bash
npm run test:android
```

## Como gerar relatório Allure
```bash
npm run allure:generate
npm run allure:open
```

## Fluxo automatizado no iOS
O teste `tests/ios/checkout.ios.spec.js` automatiza:
1. Login com credenciais válidas
2. Abertura da área Browse
3. Seleção do produto `Ingrid Running Jacket`
4. Adição do item ao carrinho
5. Inclusão de novo endereço quando necessário
6. Continuação para pagamento
7. Seleção da forma `Cash on Delivery`
8. Finalização do checkout
9. Validação de `Transaction successful`

## Evidências esperadas
- Execução dos testes no terminal com reporter `spec`
- Geração de resultados em `reports/allure-results`
- Relatório HTML Allure em `reports/allure-report`
- Mensagem de sucesso de transação validada no fluxo iOS

## Repositório e branch para entrega
Repositório:
`https://github.com/Lucasviggiano/automacao-mobile`

Branch sugerida:
`modulo-29-ios`

## Critérios de aceite
- O projeto deve executar testes iOS via `npm run test:ios`
- A configuração iOS deve estar separada da Android
- O teste deve usar Screen Object Pattern
- O fluxo de checkout deve estar automatizado
- O README deve explicar claramente como executar o projeto
- O repositório deve estar pronto para submissão na EBAC
