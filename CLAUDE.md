# Diagnocamara — Diagnóstico cámara MacBook Pro

## Contexto del equipo

- **Modelo:** MacBook Pro 15,2 (2018 13" con chip T2)
- **macOS:** Sequoia 15.7.5 (Build 24G624)
- **Problema:** Cámara FaceTime HD Camera (Built-in) no detectada

## Estado del diagnóstico

### Lo que ya se hizo
- `sudokillall` de procesos de cámara → no resolvió
- Reinicio del equipo → no resolvió
- Reset TCC camera permissions (`tccutil reset Camera`) → no cambió nada
- `sudo kill -9` a UVCAssistant, VDCAssistant, cameracaptured → protegidos por SIP, no se pueden matar

### Hallazgos técnicos

| Capa | Estado |
|------|--------|
| Hardware USB | ✅ Detectado (`FaceTime HD Camera` activo en IORegistry) |
| Driver UVC kext (`com.apple.UVCService`) | ✅ Cargado |
| Binding driver↔dispositivo | ❌ Interfaces `!matched` — sin enlace |
| AVFoundation (`AVCaptureDevice.devices`) | ❌ Array vacío `[]` |
| `system_profiler SPCameraDataType` | ❌ Sin resultado |

**Causa raíz:** El kext UVC está cargado pero no se enlaza al dispositivo. El chip T2 gestiona la cámara y la expone al CPU Intel vía USB (VendorID: 1452 / ProductID: 34068). El T2 parece estar en mal estado.

**Procesos corriendo (protegidos por SIP):**
- `UVCAssistant` (PID 271)
- `VDCAssistant` (PID 219)
- `cameracaptured` (PID 269)
- `avconferenced` (PID 575)

### Plugins CMIO de terceros
Ninguno instalado.

## Pasos pendientes (no ejecutados aún)

1. **Reset SMC** ← intentar primero, es lo más probable que funcione
   - Apagar completamente
   - Mantener: **Shift izq + Ctrl izq + Option izq + botón de encendido** durante 10 segundos
   - Soltar y encender normalmente

2. **Reset NVRAM**
   - Reiniciar y mantener inmediatamente: **Cmd + Option + P + R**
   - Soltar después de ~20 segundos

3. **Safe Mode** (reconstruye cachés de kernel)
   - Reiniciar manteniendo **Shift**
   - Esperar que cargue Safe Mode → reiniciar normal

4. Si ninguno funciona → **falla de hardware** (cámara o T2), requiere servicio técnico Apple
