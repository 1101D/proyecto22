# Notas de la charla: IA local para el laboratorio de ciberseguridad

Fecha: 22-12-2026
Contexto: diplomado de ciberseguridad. Me piden una IA "sin censura" como base para hacer pruebas de seguridad en un laboratorio autorizado.

---

## 1. Qué son las IA "sin censura"

- Son modelos open-weight que se corren en local y no rechazan temas ofensivos (exploits, payloads, ingeniería inversa).
- **Especializadas en seguridad:** WhiteRabbitNeo, Foundation-Sec (Cisco).
- **Generales sin censura:** Dolphin 3 y los modelos "abliterated" (a un modelo normal se le quita el rechazo).
- **Herramientas comerciales legítimas:** PentestGPT, XBOW, Burp Suite AI, Microsoft Security Copilot.
- **Evitar:** WormGPT, FraudGPT y similares, que se venden en Telegram o foros. Son de uso criminal y muchas veces estafas.
- **Cuidado:**
  - Se inventan comandos y CVEs, así que hay que verificar todo.
  - Descargar solo en GGUF o safetensors y de fuentes conocidas.
  - Usarlas solo sobre sistemas propios o con autorización por escrito.

## 2. Recomendación elegida

**Un solo modelo: Qwen3 8B abliterated**, corriendo con **Ollama**.

```
ollama run huihui_ai/qwen3-abliterated:8b
```

- Opcional: **Open WebUI**, que da una interfaz tipo ChatGPT en http://localhost:3000.
- Opcional para comparar: WhiteRabbitNeo.
- Plan B si el equipo va justo: Dolphin 3.

## 3. Según el equipo

| Equipo | Specs | Qué usar |
|---|---|---|
| PC Windows | i9, 32 GB RAM | Qwen3 8B. Si tiene NVIDIA con 12 GB de VRAM o más, Qwen3 14B (mirar en Administrador de tareas > Rendimiento > GPU) |
| Este Mac (MacBook Pro 16" 2019) | i9-9980HK, 64 GB RAM, 525 GB libres | Qwen3 8B va bien. El 14B también funciona, pero más lento (en Mac Intel solo trabaja el procesador) |
| Celular ZTE nubia Neo 3 GT | Unisoc T9100, ~12 GB RAM (verificar) | App PocketPal AI con Qwen3 4B abliterated GGUF Q4 (lento) o Qwen3 1.7B (fluido) |

**Mejor opción para el celular:** usarlo como pantalla. El PC corre Ollama y Open WebUI, y desde el celular, en el mismo WiFi, se entra a `http://IP-del-PC:3000`.

## 4. Instalación en Windows

1. Descargar `OllamaSetup.exe` desde ollama.com e instalarlo.
2. En PowerShell: `ollama run huihui_ai/qwen3-abliterated:8b`. Descarga unos 5 GB y abre el chat.

## 5. Guardar el bot en git

- En git se guarda la **configuración** del bot, no el modelo (5 GB; GitHub no acepta archivos de más de 100 MB). El modelo se descarga solo en cada PC.
- Estructura pensada:

```
mi-bot-seguridad/
├── Modelfile            ← personalidad del bot
├── docker-compose.yml   ← Open WebUI
├── instalar.ps1         ← Windows
├── instalar.sh          ← Mac/Linux
└── README.md
```

- Ejemplo de `Modelfile`:

```
FROM huihui_ai/qwen3-abliterated:8b
SYSTEM """Eres un asistente de pentesting para un laboratorio autorizado.
Respondes en español, con comandos concretos y explicando cada paso."""
PARAMETER temperature 0.4
```

- En un PC nuevo:
  - `git clone` descarga el repo.
  - `ollama create botseg -f Modelfile` arma el bot.
  - `ollama run botseg` lo abre.
- El historial de chats no viaja por git. En Open WebUI se exporta desde sus ajustes.

## 6. Objetivos de práctica (legales)

- DVWA: `docker run -d -p 8080:80 vulnerables/web-dvwa`
- OWASP Juice Shop: `docker run -d -p 3001:3000 bkimminich/juice-shop`
- Kali Linux en VM, Metasploitable 2, HackTheBox, TryHackMe.

## 7. Pendiente / próximo paso

- [ ] Decidir en qué equipo se instala (Windows o este Mac).
- [ ] Revisar la GPU del PC Windows.
- [ ] Crear el repo del bot con Modelfile y scripts de instalación.

**Para continuar en otro PC:** abrir Claude, pegar o abrir este archivo y decir "continuemos desde estas notas".
