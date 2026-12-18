# Onbas · App

App nativa per a **Android** i **iOS** que reuneix tot el transport públic de l'Àrea Metropolitana de Barcelona: Metro, Bus (TMB i AMB), Rodalies, FGC i Tram, amb mapes d'[OpenStreetMap](https://www.openstreetmap.org).

> 🚧 **En desenvolupament.** Encara no hi ha cap versió publicada.

## Tecnologies

- [Expo](https://expo.dev) + React Native
- [Expo Router](https://docs.expo.dev/router/introduction/) per a la navegació
- Mapes amb [MapLibre](https://maplibre.org) i dades d'OpenStreetMap
- Dades en temps real del [servidor d'Onbas](https://github.com/OnbasOSM/server)

## Requisits

- [Bun](https://bun.sh) 1.1 o superior
- L'app **Expo Go** al mòbil, o un emulador d'Android / simulador d'iOS

## Posada en marxa

```bash
git clone https://github.com/OnbasOSM/app.git
cd app
bun install
cp .env.example .env   # i omple l'URL del servidor
bunx expo start
```

Escaneja el codi QR amb Expo Go (Android) o amb la càmera (iOS).

## Variables d'entorn

| Variable | Descripció |
| --- | --- |
| `EXPO_PUBLIC_API_URL` | URL del servidor d'Onbas (p. ex. `http://localhost:3000`) |

## Estructura

```
app/          Pantalles (Expo Router)
components/   Components reutilitzables
hooks/        Hooks de dades
lib/          Clients de l'API i utilitats
assets/       Icones i imatges
```

## Contribuir

Llegeix la [guia de contribució](https://github.com/OnbasOSM/.github/blob/main/CONTRIBUTING.md) i el [Codi de Conducta](https://github.com/OnbasOSM/.github/blob/main/CODE_OF_CONDUCT.md).

## Llicència

[GPL-3.0](LICENSE). Dades de mapes © OpenStreetMap contributors.
