# Proyecto Rasa con Docker (macOS)

Este documento detalla los pasos realizados para crear y ejecutar un proyecto Rasa containerizado con Docker en macOS.

## 1) Prerrequisitos
- Docker Desktop instalado y corriendo en macOS
- `docker` y `docker-compose` disponibles en la terminal
- Puerto 5005 (Rasa) y 5055 (Action Server) libres

Verificar versiones:
```bash
docker --version
docker compose version || docker-compose version
```

## 2) Estructura del proyecto
Tras la inicialización, la estructura queda así:
```text 
mi-proyecto-rasa/
├── actions/
│   ├── __init__.py
│   └── actions.py
├── data/
│   ├── nlu.yml
│   ├── rules.yml
│   └── stories.yml
├── models/
├── tests/
├── config.yml
├── domain.yml
├── credentials.yml
├── endpoints.yml
└── docker-compose.yml
```

## 3) Docker Compose
Archivo `docker-compose.yml` utilizado:
```yaml
version: '3.8'
services:
  rasa:
    image: rasa/rasa:latest
    ports:
      - "5005:5005"
    volumes:
      - ./:/app
    command: run --enable-api --cors "*" --debug

  action-server:
    image: rasa/rasa-sdk:latest
    ports:
      - "5055:5055"
    volumes:
      - ./actions:/app/actions
```

## 4) Inicialización del proyecto
Dentro del directorio del proyecto, se ejecutó la inicialización de Rasa:
```bash
docker run -v $(pwd):/app rasa/rasa:latest init --no-prompt
```
Esto generó los archivos y datos de ejemplo.

## 5) Configuración de endpoints
Se configuró el endpoint del Action Server en `endpoints.yml`:
```yaml
action_endpoint:
  url: "http://action-server:5055/webhook"
```

## 6) Entrenamiento del modelo
Se entrenó el modelo con los datos iniciales:
```bash
docker run -v $(pwd):/app rasa/rasa:latest train
```
Salida esperada: creación de un archivo `.tar.gz` en `models/` (por ejemplo, `models/20250819-013403-strong-feist.tar.gz`).

## 7) Validación de datos
Validar la consistencia de historias, reglas e intents:docker-compose up -d
```bash
docker run -v $(pwd):/app rasa/rasa:latest data validate
```

## 8) Levantar servicios
Levantar el servidor de Rasa y el Action Server con Docker Compose:
```bash
docker-compose up -d
```
Verificar el estado:
```bash
docker-compose ps
```
Deberías ver ambos servicios `Up` con los puertos mapeados:
- Rasa: `0.0.0.0:5005->5005/tcp`
- Action Server: `0.0.0.0:5055->5055/tcp`

## 9) Verificaciones
- Logs del servidor Rasa:
```bash
docker-compose logs --tail=50 rasa
```
- Estado del servidor (cuando ya está listo):
```bash
curl -X GET http://localhost:5005/status
```

## 10) Prueba de la API REST
Enviar un mensaje por el canal REST para validar respuesta del bot:
```bash
curl -X POST http://localhost:5005/webhooks/rest/webhook \
  -H "Content-Type: application/json" \
  -d '{"sender": "test_user", "message": "hello"}'
```
Respuesta esperada (ejemplo):
```json
[{"recipient_id":"test_user","text":"Hey! How are you?"}]
```

## 11) Salud del Action Server
Comprobar que el Action Server está corriendo:
```bash
curl -X GET http://localhost:5055/health
```
Respuesta esperada:
```json
{"status":"ok"}
```

## 12) Comandos útiles
- Ver logs en tiempo real:
```bash
docker-compose logs -f rasa
docker-compose logs -f action-server
```
- Reiniciar servicios tras cambios:
```bash
docker-compose restart
```
- Detener y eliminar contenedores:
```bash
docker-compose down
```
- Reentrenar el modelo tras cambiar datos/config:
```bash
docker run -v $(pwd):/app rasa/rasa:latest train
```

## 13) Troubleshooting rápido
- Puerto ocupado (5005/5055):
  - Identificar proceso y liberar puerto o cambiar el mapeo
- Volúmenes no montados:
  - Verificar rutas en `docker-compose.yml` y permisos del sistema
- "Model not found":
  - Ejecutar entrenamiento antes de levantar el servidor
- Custom actions no responden:
  - Confirmar `endpoints.yml` y logs del `action-server`

## 14) Próximos pasos sugeridos
- Personalizar `nlu.yml`, `stories.yml` y `rules.yml`
- Definir intents, entities, slots y responses en `domain.yml`
- Implementar `actions.py` con acciones personalizadas y probarlas
- Añadir pruebas en `tests/`
- Considerar almacenamiento de conversaciones (Redis/Mongo) en `endpoints.yml` para producción

---
Documentación oficial:
- Rasa Open Source: https://rasa.com/docs/rasa/
- Rasa SDK (Actions): https://rasa.com/docs/rasa/custom-actions 

## 15) Configuración mínima para Español

Se realizaron los cambios mínimos para que el asistente funcione en español:
- `config.yml`: `language: es`
- `data/nlu.yml`: se añadieron ejemplos en español para intents existentes (`greet`, `goodbye`, `affirm`, `deny`, `mood_great`, `mood_unhappy`, `bot_challenge`).
- `domain.yml`: se tradujeron las respuestas (`utter_*`) al español.

Reentrenar el modelo y reiniciar el servicio:
```bash
docker run -v $(pwd):/app rasa/rasa:latest train
docker-compose restart rasa
```

Probar por REST en español:
```bash
curl -s -X POST http://localhost:5005/webhooks/rest/webhook \
  -H 'Content-Type: application/json' \
  -d '{"sender":"test_user","message":"hola"}'

curl -s -X POST http://localhost:5005/webhooks/rest/webhook \
  -H 'Content-Type: application/json' \
  -d '{"sender":"test_user","message":"adiós"}'

curl -s -X POST http://localhost:5005/webhooks/rest/webhook \
  -H 'Content-Type: application/json' \
  -d '{"sender":"test_user","message":"¿eres un bot?"}'
```

Respuestas esperadas (ejemplos):
```json
[{"recipient_id":"test_user","text":"¡Hola! ¿Cómo estás?"}]
[{"recipient_id":"test_user","text":"Adiós"}]
[{"recipient_id":"test_user","text":"Soy un bot, impulsado por Rasa."}]
``` 
