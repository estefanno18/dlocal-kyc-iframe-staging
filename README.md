# dLocal KYC Iframe Mock

Mock del iframe de verificación KYC de dLocal para pruebas de integración con OlaClick.

Este proyecto simula el comportamiento del iframe real de dLocal (`https://kyc.dlocal.com/seller-form`) para que el equipo de frontend pueda desarrollar y probar la integración sin depender del servicio real.

## 🚀 Deploy en Netlify

1. Conectar este repositorio a Netlify
2. No requiere build step — es un static site puro
3. Publish directory: `.` (raíz)
4. Auto-deploy en cada push

**URL de ejemplo:** `https://dlocal-kyc-mock.netlify.app/`

## 📁 Estructura

```
├── netlify.toml        ← Config de Netlify (publish: ".")
├── index.html          ← El iframe mock (formulario KYC del seller)
├── host-demo.html      ← Página de prueba que simula el frontend de OlaClick
└── README.md
```

## 🔧 Uso desde el frontend de OlaClick

### Cargar el iframe

```html
<iframe
  id="dlocal-kyc-iframe"
  src="https://dlocal-kyc-mock.netlify.app/"
  style="width: 100%; min-height: 600px; border: none; border-radius: 12px;"
></iframe>
```

### Enviar inicialización via postMessage

```javascript
const iframe = document.getElementById('dlocal-kyc-iframe');

// Esperar a que cargue
iframe.onload = () => {
  iframe.contentWindow.postMessage({
    type: 'kyc-seller:init',
    payload: {
      accountId: 'AC-seller-12345',
      accessToken: 'your-oauth-token',
      forms: ['kyc', 'bank-account']
    }
  }, '*');
};
```

### Escuchar respuestas del iframe

```javascript
window.addEventListener('message', (event) => {
  if (event.data?.type?.startsWith('kyc-seller:')) {
    console.log('KYC Event:', event.data.type, event.data.payload);

    switch (event.data.type) {
      case 'kyc-seller:ready':
        // Iframe listo para interacción
        break;
      case 'kyc-seller:step-change':
        // El seller cambió de paso en el formulario
        break;
      case 'kyc-seller:submitted':
        // Formulario enviado — guardar status en backend
        break;
      case 'kyc-seller:status-update':
        // Status cambió (ej: APPROVED)
        break;
    }
  }
});
```

### Inicialización via URL param (alternativa)

```html
<iframe src="https://dlocal-kyc-mock.netlify.app/?account_id=AC-seller-12345"></iframe>
```

## 📡 Referencia de PostMessages

### Mensajes que ENVÍA el iframe (→ parent window)

| Type | Cuándo | Payload |
|------|--------|---------|
| `kyc-seller:ready` | Al inicializarse correctamente | `{ accountId, status: "ready" }` |
| `kyc-seller:step-change` | Al cambiar de paso en el stepper | `{ step: 1\|2\|3, accountId }` |
| `kyc-seller:submitted` | Al enviar el formulario completo | `{ accountId, status: "PENDING", status_detail: "compliance_review", forms_completed: ["kyc", "bank-account"] }` |
| `kyc-seller:status-update` | Al simular aprobación | `{ accountId, status: "APPROVED", status_detail: "approved" }` |

### Mensajes que ESCUCHA el iframe (← parent window)

| Type | Cuándo | Payload |
|------|--------|---------|
| `kyc-seller:init` | Para inicializar el formulario | `{ accountId, accessToken, forms: ["kyc", "bank-account"] }` |

## 🧪 Página de prueba (host-demo.html)

Abre `host-demo.html` para simular cómo el frontend de OlaClick embebe el iframe. Incluye:

- Controles para configurar Account ID, Token y Forms
- Botones para cargar iframe, enviar init, o ejecutar flujo completo
- Indicador visual de status (idle → pending → approved)
- Event log con todos los postMessages intercambiados

**URL:** `https://dlocal-kyc-mock.netlify.app/host-demo.html`

## ⚠️ Notas

- Este mock **NO hace llamadas HTTP** a ningún backend
- Los uploads de documentos son **simulados** (click → "✅ subido")
- El `accessToken` recibido en el postMessage **se ignora** — no hay validación
- Todos los inputs vienen **pre-llenados** para testing rápido
- Es vanilla HTML/CSS/JS puro, sin frameworks ni dependencias
