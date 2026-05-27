# API Spec (Initial)

## Assistant
- POST /assistant/chat
- POST /assistant/voice/session

## Tasks
- GET /tasks
- POST /tasks
- PATCH /tasks/:id
- DELETE /tasks/:id

## Reminders
- GET /reminders
- POST /reminders
- PATCH /reminders/:id

## Calendar
- GET /calendar/events
- POST /calendar/events
- PATCH /calendar/events/:id

## Integrations
- GET /integrations
- POST /integrations/:provider/connect
- POST /integrations/:provider/disconnect
