## Overview

The NP-Tools API provides various auxiliary endpoints for processing procurement-related documents. These endpoints allow for text processing tasks such as embedding generation, topic prediction, lemmatization, CPV classification, metadata extraction, and PDF text extraction.

Below is a list of available endpoints and their expected input/output formats:


| Endpoint               | Description                                                                                                                | Format                             |
|------------------------|----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| /embedding/generate    | Generates embeddings for a given text using either a Word2Vec model trained on topic descriptions or a SentenceBERT model. | ```json { "responseHeader": { "status": status, "time": time }, "response": embedding } ``` |
| /inference/predict     | Predicts the topic proportions of a given document based on a specified topic model.                                       | ```json { "responseHeader": { "status": status, "time": time }, "response": {"id": id, "thetas": thetas}} } ``` |
| /lemmatization/extract | Lemmatizes a given text.                                                                                                   | ```json { "responseHeader": { "status": status, "time": time }, "response": {"id": id, "lemmas": thetas}} } ``` |
| /cpv/predict           | Predicts the Common Procurement Vocabulary (CPV) for a given tender objective.                                            | ```json { "status": status, "execution_time_seconds": seconds, "predictions": [{"text": text1, "cpv_code": cpv_code1}, {"text": text2, "cpv_code": cpv_code2}] } ``` |
| /pdf/extract_text      | Extracts the raw text from an uploaded PDF document (without OCR).                                                         | ```json { "responseHeader": { "status": status, "time": time }, "response": {"objective": objective, "in_text_score": in_text_score}} } ``` |
| /objective/extract     | Extracts the text related to the objective from the raw text of a *Pliego de Condiciones Técnicas*.                        | ```json { "responseHeader": { "status": status, "time": time }, "response": {"text": text}} } ``` |
| /metadata/extract      | Extracts procurement metadata, including *Award criteria* (Criterios de adjudicación), *Eligibility criteria* (Criterios de solvencia), and *Special contract execution conditions* (Condiciones especiales de ejecución del contrato). | ```json { "award_criteria": award_criteria, "eligibility_criteria": eligibility_criteria, "execution_conditions": execution_conditions } ``` |

---

## Example Use Case: Extracting and Classifying Procurement Objectives  

This workflow extracts objectives from a procurement document and classifies them with CPV codes.

### **Step 1: Extract raw text from a PDF document**  
Send a PDF file to extract raw text from it.

#### **Request:**
```bash
curl -X POST http://your_server/pdf/extract_text -F "file=@example.pdf"
```

#### **Response:**
```json
{
  "responseHeader": {
    "status": 200,
    "time": 43.7
  },
  "response": {
    "text": "SERVICIO DE MOVILIDAD URBANA 4 q Taragoza AYUNTAMIENTO N\" : 1.376.96712019 ASI]NTO: CONITAtACióN dE IA \"COORDTNACIÓN Y ASISTENCIE TÉCNTCA EN MATERIA DE SEGURTDAD Y SALUD EN LAS ACTUACIONES DEL SERVICIO DE MOVILIDAD URBANA\". pr,rnco DE pRnscRrpcroNEs rÉcxrcAs PARTTcULARES (PPTP) 1. AI\\ITECEDENTES En cumplimiento de la Ley 3111995, de 8 de noviembre, de Prevención de Riesgos Laborales, por la que se promueve la seguridad y la salud del personal laboral, incluyendo al personal de las Administraciones Públicas, así como con el R.D. 162711997, de 24 de octubre..."
  }
}
```

---

### **Step 2: Extract the procurement objective from the raw text**  
Extract the specific objective of the contract from the previously obtained text.

#### **Request:**
```bash
curl -X 'POST' \
  'http://kumo01:112/objective/extract/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "text": "SERVICIO DE MOVILIDAD URBANA 4 q Taragoza AYUNTAMIENTO N\" : 1.376.96712019 ASI]NTO: CONITAtACióN dE IA \"COORDTNACIÓN Y ASISTENCIE TÉCNTCA EN MATERIA DE SEGURTDAD Y SALUD EN LAS ACTUACIONES DEL SERVICIO DE MOVILIDAD URBANA\". pr,rnco DE pRnscRrpcroNEs rÉcxrcAs PARTTcULARES (PPTP) 1. AI\\ITECEDENTES En cumplimiento de la Ley 3111995, de 8 de noviembre, de Prevención de Riesgos Laborales, por la que se promueve la seguridad y la salud del personal laboral, incluyendo al personal de las Administraciones Públicas, así como con el R.D. 162711997..."
}'
}'
```

#### **Response:**
```json
{
  "responseHeader": {
    "status": 200,
    "time": 33.61654853820801
  },
  "response": {
    "objective": "El objeto del presente Contrato es la prestación de las funciones que la Ley 3ll1995, de g de noviembre, de Prevención de Riesgos Laborales y el Real Decreto 162711997, de 24 de octubre, por el que se establecen disposiciones mínimas de seguridad y salud en las obras de construcción, asignan a la promotora que realiza actuaciones con personal propio o contrata con terceros la tealización de obras o trabajos de construcción y redacción de proyectos u otros documentos, y en particular las de coordinación de la seguridad y salud laboral.",
    "in_text_score": 0.9888888888888889
  }
}
```

---

### **Step 3: Classify the extracted objective into CPV codes**  
Classify the objective using the CPV prediction endpoint.

#### **Request:**
```bash
curl -X POST http://your_server/cpv/predict -H "Content-Type: application/json" -d '{
  "text": "El objeto del presente Contrato es la prestación de las funciones que la Ley 3ll1995, de g de noviembre, de Prevención de Riesgos Laborales y el Real Decreto 162711997, de 24 de octubre, por el que se establecen disposiciones mínimas de seguridad y salud en las obras de construcción, asignan a la promotora que realiza actuaciones con personal propio o contrata con terceros la tealización de obras o trabajos de construcción y redacción de proyectos u otros documentos, y en particular las de coordinación de la seguridad y salud laboral."
}'
```

#### **Response:**
```json
{
  "status": 200,
  "execution_time_seconds": 3.92,
  "predictions": [
    {
      "text": "El objeto del presente Contrato es la prestación de las funciones que la Ley 3ll1995",
      "cpv_code": "84220"
    },
    {
      "text": " de g de noviembre",
      "cpv_code": "15100"
    },
    {
      "text": " de Prevención de Riesgos Laborales y el Real Decreto 162711997",
      "cpv_code": "78300"
    },
    {
      "text": " de 24 de octubre",
      "cpv_code": "77312"
    },
    {
      "text": " por el que se establecen disposiciones mínimas de seguridad y salud en las obras de construcción",
      "cpv_code": "45314"
    },
    {
      "text": " asignan a la promotora que realiza actuaciones con personal propio o contrata con terceros la tealización de obras o trabajos de construcción y redacción de proyectos u otros documentos",
      "cpv_code": "44100"
    },
    {
      "text": " y en particular las de coordinación de la seguridad y salud laboral",
      "cpv_code": "85312"
    }
  ]
}
```

---

A similar pipeline would be used for **metadata extraction**, but without the intermediate step of extracting the objective first. Instead, the raw text from the PDF would be sent directly to the `/metadata/extract` endpoint.

Additionally, the first three endpoints (`/embedding/generate`, `/inference/predict`, and `/lemmatization/extract`) are used internally by `np-solr-api` and are not typically called directly by users.