# Práctica 4 - Pruebas de Rendimiento con Apache JMeter

## Descripción

Proyecto de la materia **INF780 - Verificación y Validación de Software**, donde se evaluó el rendimiento de la **Movies API** mediante **Apache JMeter** utilizando pruebas de humo, carga, estrés y picos.

## Tecnologías

- Node.js
- NestJS
- PostgreSQL
- Apache JMeter 5.6.3
- Java 17
- Git y GitHub

## Requisitos

- Node.js
- PostgreSQL
- Java 17 o superior
- Apache JMeter 5.6.3

## Instalación

```bash
npm install
```

## Ejecutar la API

```bash
npm run start:dev
```

La API estará disponible en:

```
http://localhost:3000
```

## Planes de prueba

- `smoke.jmx` – Prueba de humo.
- `carga.jmx` – Prueba de carga.
- `estres.jmx` – Prueba de estrés.
- `picos.jmx` – Prueba de picos.

## Ejecución en modo No GUI

```bash
jmeter -n -t smoke.jmx -l smoke.jtl -e -o ReporteSmoke
jmeter -n -t carga.jmx -l carga.jtl -e -o ReporteCarga
jmeter -n -t estres.jmx -l estres.jtl -e -o ReporteEstres
jmeter -n -t picos.jmx -l picos.jtl -e -o ReportePicos
```

## Resultados

Las pruebas generan:

- Archivos `.jtl`
- Reportes HTML
- Métricas de rendimiento para cada escenario

## Autor

- Anahi Gutierrez Cardenas


**Universidad Autónoma Tomás Frías (UATF)**  
