# 📱 Detector de Equilíbrio - Ionic React

Projeto desenvolvido como parte da **Aula 7 - Despertando o Hardware**, implementando acesso a sensores físicos do celular usando Ionic, React e TypeScript.

## 🎯 Sobre o Projeto

Este aplicativo demonstra o uso do **sensor de movimento (acelerômetro)** para detectar quando o usuário agita o celular (shake detection). A implementação segue os conceitos apresentados nos slides da aula sobre "Equilíbrio: A Volatilidade da Inércia Físico-Digital".

## 🚀 Funcionalidades

### Tab 1 - Shake Detector (Principal)
- ✅ Detecção de movimento em tempo real usando `devicemotion` API
- ✅ Visualização dos valores X, Y, Z do acelerômetro
- ✅ Indicador visual quando shake é detectado
- ✅ Contador de shakes realizados
- ✅ Filtro matemático com threshold (|X| > 15 ou |Y| > 15)
- ✅ Cooldown de 1 segundo entre detecções

### Tab 2 - Galeria de Fotos
- ✅ Implementação de câmera (já existente no projeto base)
- ✅ Hook `usePhotoGallery` para captura e armazenamento

## 🛠️ Tecnologias Utilizadas

- **Ionic Framework** - Framework mobile híbrido
- **React 19** - Biblioteca JavaScript para UI
- **TypeScript** - Superset do JavaScript com tipagem
- **Capacitor** - Bridge nativo para acessar hardware do dispositivo
- **Web Device Motion API** - API nativa para acelerômetro

## 📋 Conceitos Implementados (baseados na Aula 7)

### Sensor de Equilíbrio (Slide 5-6)
- **Desafio**: Sensores físicos frequentemente sofrem atrasos ou retornam dados ruidosos
- **Solução**: Uso do evento `devicemotion` combinado com limites matemáticos rígidos para filtrar micro-tremores e focar no impacto real

### Implementação Técnica
```typescript
// Hook customizado: useDeviceMotion.ts
const SHAKE_THRESHOLD = 15;
const SHAKE_COOLDOWN = 1000; // 1 segundo

window.addEventListener('devicemotion', (event) => {
  const { x, y, z } = event.acceleration;
  
  if (Math.abs(x) > 15 || Math.abs(y) > 15) {
    // Shake detectado!
  }
});
```

## 🏗️ Estrutura do Projeto

```
StartKit/
├── src/
│   ├── hooks/
│   │   ├── useDeviceMotion.ts    # Hook para acelerômetro
│   │   └── usePhotoGallery.ts    # Hook para câmera
│   ├── pages/
│   │   ├── Tab1.tsx              # Shake Detector
│   │   ├── Tab2.tsx              # Galeria de Fotos
│   │   └── Tab3.tsx              # Tab extra
│   ├── App.tsx                   # Configuração de rotas
│   └── main.tsx                  # Entry point
├── package.json
└── README.md
```

## 💻 Como Executar

### Pré-requisitos
- Node.js (v16 ou superior)
- npm ou yarn
- Ionic CLI: `npm install -g @ionic/cli`

### Instalação

1. Clone o repositório
```bash
git clone <seu-repositorio>
cd StartKit
```

2. Instale as dependências
```bash
npm install
```

3. Execute em modo desenvolvimento
```bash
npm run dev
# ou
ionic serve
```

4. Para testar no celular (recomendado para sensores)
```bash
# Adicionar plataforma Android
ionic capacitor add android

# Build e sincronização
ionic capacitor sync

# Executar no dispositivo
ionic capacitor run android
```

## 📱 Testando no Celular

**IMPORTANTE**: O sensor `devicemotion` só funciona corretamente em dispositivos físicos. No navegador desktop, os valores podem aparecer como `0`.

### Opções para testar:

1. **Dispositivo físico via USB** (recomendado)
   - Mais preciso
   - Teste real do sensor

2. **Navegador mobile**
   - Acesse via IP local (ex: `http://192.168.1.X:8100`)
   - Funciona se o site estiver em HTTPS ou localhost

3. **Emulador Android Studio**
   - Pode simular movimento via controles virtuais
   - Menos preciso que dispositivo real

## 🎓 Referências da Aula 7

- **Slide 2**: Os Cinco Sentidos da Aplicação
- **Slide 5**: Equilíbrio - A Volatilidade da Inércia Físico-Digital
- **Slide 6**: Implementação - Detecção de Impacto (Shake)
- **Slide 13**: Matriz de Integração de Hardware Nativo

### Matriz de Implementação

| Sentido | API Web/Nativa | Mecanismo de Disparo | Integração React |
|---------|----------------|----------------------|------------------|
| Equilíbrio | `devicemotion` | EventListener Direto | Matemática Condicional |

## 👨‍💻 Autor

**Nycolas Neves**

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais como parte do curso da UCDB.

---

## 🎯 Próximos Passos (Opcional)

Para expandir o projeto, você pode implementar outros sensores da aula:

- [ ] **Audição** - Web Audio API para captura de frequências
- [ ] **Visão** - BarcodeDetector para QR Code
- [ ] **Tato** - NDEFReader para NFC
- [ ] **Conexão** - Bluetooth API para dispositivos BLE

---

### 📸 Screenshots

![Shake Detector](docs/screenshot-shake.png)
_Tela principal mostrando detector de shake em ação_

---

**Desenvolvido com ❤️ usando Ionic + React + TypeScript**
