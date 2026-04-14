# 🛡️🍊 SAST Automation: Análisis de Seguridad sobre OWASP Juice Shop

Este repositorio contiene un laboratorio práctico de **Análisis Estático de Seguridad (SAST)** realizado para el canal **Decomputo**.  

Aquí encontrarás el procedimiento completo para auditar aplicaciones modernas y un script automatizado para procesar los hallazgos.

---

## 🚀 Guía de Instalación y Ejecución

### 1️⃣ Preparación del Entorno (Windows PowerShell)

Para evitar errores de codificación y preparar las herramientas necesarias:

    # Forzar el uso de UTF-8 en Python
    $env:PYTHONUTF8=1

    # Instalar el motor de análisis Semgrep
    pip install semgrep

---

### 2️⃣ Obtención del Código Vulnerable

Utilizaremos el proyecto de código abierto **OWASP Juice Shop**:

    # Clonar el repositorio oficial
    git clone https://github.com/juice-shop/juice-shop.git

    # Entrar al directorio del proyecto
    cd juice-shop

---

### 3️⃣ Ejecución del Escaneo SAST

Lanzamos el análisis y guardamos los resultados en formato JSON:

    semgrep scan --config auto --json -o resultados_sast.json

---

## 🐍 Script de Automatización

Crea un archivo llamado `parser_semgrep.py` en la misma carpeta y pega el siguiente código:

    import json
    import os

    # Configuración de archivos
    INPUT_FILE = "resultados_sast.json"
    OUTPUT_FILE = "vulnerabilidades_criticas.txt"

    def parse_semgrep_results():
        if not os.path.exists(INPUT_FILE):
            print(f"Error: No se encontró el archivo {INPUT_FILE}")
            return

        with open(INPUT_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)

        results = data.get("results", [])
        
        with open(OUTPUT_FILE, "w", encoding="utf-8") as out:
            out.write("=== REPORTE DE VULNERABILIDADES CRÍTICAS (SAST) ===\n")
            out.write(f"Total de hallazgos analizados: {len(results)}\n")
            out.write("-" * 50 + "\n\n")

            for i, res in enumerate(results, 1):
                cwe = res["extra"]["metadata"].get("cwe", ["N/A"])[0]
                message = res["extra"]["message"]
                file_path = res["path"]
                line = res["start"]["line"]

                out.write(f"Hallazgo #{i}\n")
                out.write(f"CWE: {cwe}\n")
                out.write(f"Archivo: {file_path} (Línea {line})\n")
                out.write(f"Descripción: {message}\n")
                out.write("-" * 30 + "\n")

        print(f"✅ Proceso completado. Se generó: {OUTPUT_FILE}")

    if __name__ == "__main__":
        parse_semgrep_results()

---

### 4️⃣ Generar el Reporte Final

Una vez creado el script, ejecútalo con:

    python parser_semgrep.py

---

## 📌 Resultado

El proceso generará un archivo:

    vulnerabilidades_criticas.txt

con el resumen de los hallazgos detectados por **Semgrep**.