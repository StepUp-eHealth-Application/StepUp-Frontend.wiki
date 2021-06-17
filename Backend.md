# Technologien
- Programmiersprache: Java 11
- Build Tool: Maven
- Framework: Spring Boot

# Getting Started
Der Code für das Backend befindet sich im Repository unter `stepupbackend`. Um für das Backend zu entwickelt, wird IntelliJ empfohlen. Folgende Schritte sind nötig, um eine Entwicklungsumgebung aufzusetzen. 

1. Öffne das Projekt in IntelliJ
![image](uploads/5b5248b8408513456fd5c27132c9975a/image.png)

2. Warte bis alle Abhängigkeiten durch die IDE aufgelöst wurden

3. Nun kannst du mit dem Code beginnen. Alternativ kannst du das Backend über den "Play" Button starten. Nach dem Start sollte der Server Standardmäßig auf Port 8000 laufen
![image](uploads/fc2310ef620603731bab8bff41ad99a2/image.png)

# Swagger UI und API Dokumentation
Du kannst zur Swagger UI navigieren, indem du die URL http://localhost:8000/swagger-ui.html in einem Webbrowser deiner Wahl öffnest.

![image](uploads/e0f6f76a4d5368ca28f74be908b89db0/image.png)

Die Swagger UI enthält auch die aktuellste API Dokumentation. Alternativ ist die OpenAPI Spezifikation Version 3.0 unter http://localhost:8000/api-docs erreichbar.

# API Endpoints

## Goal Endpoint

### PUT - /api/v1/goal/weight/{id}

**Beschreibung:**

**Request Body:**

```json
{
  "id": "string",
  "description": "string",
  "patientId": "string",
  "dueDate": "2021-06-17T15:14:13.599Z",
  "weightGoal": 0
}
```

**Response:**

```json
{
  "id": "string",
  "description": "string",
  "patientId": "string",
  "dueDate": "2021-06-17T15:14:13.602Z",
  "weightGoal": 0
}
```

### PUT - /api/v1/goal/steps/{id}

**Beschreibung:**

**Request Body:**

```json
{
  "id": "string",
  "description": "string",
  "patientId": "string",
  "dueDate": "2021-06-17T15:16:45.795Z",
  "stepsGoal": 0
}
```

**Response:**

```json
{
  "id": "string",
  "description": "string",
  "patientId": "string",
  "dueDate": "2021-06-17T15:16:45.797Z",
  "stepsGoal": 0
}
```

# Package Diagramm

![Package Diagram](uploads/72581a07b641e72adfeffa5dfb3e943f/Untitled_Workspace.png)