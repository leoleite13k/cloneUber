# RocketUber - Clone Uber

Aplicativo mobile clone do Uber desenvolvido com **React Native**, que simula as principais funcionalidades de solicitacao de corridas, incluindo mapa interativo, busca de enderecos, rotas e estimativa de tempo.

## Indice

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Pre-requisitos](#pre-requisitos)
- [Instalacao](#instalacao)
- [Configuracao](#configuracao)
- [Executando o Projeto](#executando-o-projeto)
- [Componentes](#componentes)
- [Scripts Disponiveis](#scripts-disponiveis)

---

## Sobre o Projeto

O **RocketUber** e um clone simplificado do aplicativo Uber, criado para fins de estudo e pratica com React Native. O app utiliza a API do Google Maps para exibir mapas, calcular rotas, buscar enderecos via autocomplete e exibir a duracao estimada da viagem.

## Funcionalidades

- **Geolocalizacao em tempo real**: Obtencao da localizacao atual do usuario via GPS.
- **Geocodificacao reversa**: Converte coordenadas em endereco legivel.
- **Busca de enderecos**: Campo de busca com autocomplete utilizando Google Places API.
- **Tracado de rotas**: Exibicao da rota entre a origem (localizacao atual) e o destino selecionado no mapa.
- **Estimativa de tempo**: Calculo e exibicao do tempo estimado de viagem em minutos.
- **Marcadores customizados**: Marcadores personalizados no mapa para origem e destino.
- **Painel de detalhes**: Tela com informacoes da corrida (tipo de veiculo, preco e botao de solicitacao).
- **Botao de voltar**: Permite ao usuario cancelar o destino selecionado e retornar a busca.

## Tecnologias Utilizadas

| Tecnologia | Versao | Descricao |
|---|---|---|
| [React Native](https://reactnative.dev/) | 0.62.2 | Framework para desenvolvimento mobile multiplataforma |
| [React](https://reactjs.org/) | 16.11.0 | Biblioteca para construcao de interfaces |
| [react-native-maps](https://github.com/react-native-maps/react-native-maps) | 0.27.1 | Componente de mapa para React Native |
| [react-native-maps-directions](https://github.com/bramus/react-native-maps-directions) | ^1.8.0 | Tracado de rotas no mapa |
| [react-native-google-places-autocomplete](https://github.com/FaridSafi/react-native-google-places-autocomplete) | ^1.4.1 | Busca de enderecos com autocomplete do Google |
| [react-native-geocoding](https://github.com/marlove/react-native-geocoding) | ^0.4.0 | Geocodificacao e geocodificacao reversa |
| [@react-native-community/geolocation](https://github.com/react-native-geolocation/react-native-geolocation) | ^2.0.2 | API de geolocalizacao |
| [styled-components](https://styled-components.com/) | ^5.1.0 | Estilizacao com CSS-in-JS |
| [react-native-dotenv](https://github.com/goatandsheep/react-native-dotenv) | ^0.2.0 | Gerenciamento de variaveis de ambiente |

## Estrutura do Projeto

```
cloneUber/
├── __tests__/
│   └── App-test.js              # Teste basico do componente App
├── android/                     # Projeto nativo Android
├── ios/                         # Projeto nativo iOS
├── src/
│   ├── assets/                  # Imagens e recursos estaticos
│   │   ├── back.png             # Icone do botao voltar
│   │   ├── marker.png           # Marcador customizado do mapa
│   │   └── uberx.png            # Imagem do tipo de veiculo UberX
│   ├── components/
│   │   ├── Details/             # Painel de detalhes da corrida
│   │   │   ├── index.js         # Componente com info do veiculo e botao de solicitacao
│   │   │   └── styles.js        # Estilos do painel de detalhes
│   │   ├── Directions/          # Componente de rotas
│   │   │   └── index.js         # Wrapper do MapDirections com API key
│   │   ├── Map/                 # Componente principal do mapa
│   │   │   ├── index.js         # Logica do mapa, marcadores e integracao
│   │   │   └── styles.js        # Estilos do mapa e marcadores
│   │   └── Search/              # Componente de busca de enderecos
│   │       └── index.js         # Autocomplete com Google Places
│   ├── utils.js                 # Funcoes utilitarias (conversao de pixels)
│   └── index.js                 # Componente raiz da aplicacao
├── .env_example                 # Exemplo de variaveis de ambiente
├── .eslintrc.js                 # Configuracao do ESLint
├── .prettierrc.js               # Configuracao do Prettier
├── babel.config.js              # Configuracao do Babel (inclui react-native-dotenv)
├── metro.config.js              # Configuracao do Metro Bundler
├── app.json                     # Configuracao do app (nome: RocketUber)
├── index.js                     # Ponto de entrada da aplicacao
└── package.json                 # Dependencias e scripts do projeto
```

## Pre-requisitos

Antes de iniciar, certifique-se de ter as seguintes ferramentas instaladas:

- [Node.js](https://nodejs.org/) (recomendado v12+)
- [npm](https://www.npmjs.com/) ou [Yarn](https://yarnpkg.com/)
- [React Native CLI](https://reactnative.dev/docs/environment-setup)
- [Android Studio](https://developer.android.com/studio) (para emulador Android)
- [Xcode](https://developer.apple.com/xcode/) (para emulador iOS, apenas macOS)
- Uma **chave de API do Google Maps** com as seguintes APIs habilitadas:
  - Maps SDK for Android
  - Maps SDK for iOS
  - Places API
  - Directions API
  - Geocoding API

## Instalacao

1. **Clone o repositorio:**

   ```bash
   git clone https://github.com/leoleite13k/cloneUber.git
   cd cloneUber
   ```

2. **Instale as dependencias:**

   ```bash
   npm install
   ```

3. **Instale os pods do iOS (apenas macOS):**

   ```bash
   cd ios && pod install && cd ..
   ```

## Configuracao

1. **Crie o arquivo de variaveis de ambiente:**

   Copie o arquivo de exemplo e insira sua chave da API do Google:

   ```bash
   cp .env_example .env
   ```

2. **Edite o arquivo `.env`:**

   ```env
   KEY_GOOGLE_API = "SUA_CHAVE_AQUI"
   ```

   > **Importante:** A chave da API do Google e necessaria para o funcionamento do mapa, busca de enderecos, geocodificacao e tracado de rotas. Obtenha sua chave no [Google Cloud Console](https://console.cloud.google.com/).

## Executando o Projeto

### Android

```bash
npm run android
```

### iOS

```bash
npm run ios
```

### Iniciar o Metro Bundler separadamente

```bash
npm start
```

## Componentes

### `Map` (`src/components/Map/`)

Componente principal da aplicacao. Responsavel por:

- Renderizar o mapa interativo com `react-native-maps`
- Obter a localizacao atual do usuario via `Geolocation`
- Fazer geocodificacao reversa para exibir o endereco atual
- Gerenciar o estado de destino, duracao e regiao do mapa
- Exibir marcadores customizados com informacoes de origem e destino
- Ajustar automaticamente o zoom do mapa para mostrar a rota completa

### `Search` (`src/components/Search/`)

Componente de busca de enderecos que utiliza `GooglePlacesAutocomplete`. Caracteristicas:

- Campo de texto com autocomplete alimentado pela Google Places API
- Resultados de busca em portugues (`language: 'pt'`)
- Retorna os detalhes do local selecionado (coordenadas e nome)
- Estilizacao adaptada para iOS e Android

### `Directions` (`src/components/Directions/`)

Wrapper do `react-native-maps-directions` que traca a rota entre dois pontos no mapa:

- Recebe `origin`, `destination` e callback `onReady`
- Utiliza a Google Directions API para calcular a rota
- Exibe a rota como uma linha preta (`strokeColor: #222`) com largura de 3px

### `Details` (`src/components/Details/`)

Painel inferior que exibe os detalhes da corrida apos selecionar um destino:

- Mostra o tipo de corrida (UberX)
- Exibe a descricao ("Viagens baratas para o dia a dia")
- Mostra o preco estimado (R$6,00)
- Botao "Solicitar UberX" para confirmar a corrida

### Utilitarios (`src/utils.js`)

- **`getPixelSize(pixels)`**: Funcao utilitaria que converte pixels para o tamanho adequado de acordo com a plataforma (iOS retorna o valor direto, Android usa `PixelRatio` para converter).

## Scripts Disponiveis

| Script | Comando | Descricao |
|---|---|---|
| Android | `npm run android` | Compila e executa o app no emulador/dispositivo Android |
| iOS | `npm run ios` | Compila e executa o app no emulador/dispositivo iOS |
| Start | `npm start` | Inicia o Metro Bundler |
| Test | `npm test` | Executa os testes com Jest |
| Lint | `npm run lint` | Executa o ESLint para verificar o codigo |
