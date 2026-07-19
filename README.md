# Churn-Predictor

# 🔮 Telco Customer Churn Predictor & Operator Dashboard

Este proyecto implementa una solución integral de Inteligencia Artificial para la detección proactiva y mitigación del abandono de clientes (*Churn*) en una compañía de telecomunicaciones. El ecosistema combina un robusto pipeline de procesamiento de datos en **Python**, un modelo predictivo basado en **Machine Learning (Random Forest)** y una interfaz analítica-operativa interactiva desarrollada en **Power BI**.

---

## 🎯 El Problema de Negocio

En la industria de las telecomunicaciones, adquirir un cliente nuevo es hasta **5 veces más costoso** que retener a uno actual, lo que convierte al *Churn* en uno de los mayores destructores de EBITDA. 

El objetivo de este producto es transformar un proceso de retención tradicionalmente reactivo (actuar cuando el cliente ya ha llamado para rescindir el contrato) en una **estrategia de mitigación puramente proactiva e inteligente**.

---

## 🛠️ Estructura de la Solución

La solución cubre el ciclo completo del ciclo de vida del dato dividido en dos grandes bloques:

### 1. El Cerebro Predictivo (Python & Machine Learning)
* **Preprocesamiento y Calidad:** Limpieza exhaustiva de la base de datos (7.043 registros), estandarización de variables de consumo complejas y corrección de registros nulos lógicos en la facturación total (`TotalCharges`) para usuarios de nueva incorporación (`tenure = 0`).
* **Feature Engineering:** Simplificación de dimensiones categóricas redundantes y codificación *one-hot* para la preparación del set de entrenamiento.
* **Modelado:** Implementación del algoritmo **Random Forest Classifier**, balanceando el set de datos mediante pesos de clase (`class_weight='balanced'`) para corregir el desequilibrio de la muestra (73% No Churn / 27% Churn).
* **Fiabilidad:** El modelo alcanza un **AUC-ROC del 80%**, garantizando un alto grado de fiabilidad a la hora de clasificar y ordenar a la cartera de clientes según su nivel de riesgo.

### 2. El Módulo Operativo (Power BI)
La salida del modelo se inyecta directamente en un cuadro de mando estructurado en tres niveles tácticos:
* **Resumen Ejecutivo:** Panel macro que monitoriza el valor en riesgo (cargos mensuales) y volumen total de clientes en peligro.
* **Análisis de Causas:** Gráficos dinámicos que revelan los principales disparadores del abandono, identificando de manera automática que los contratos de renovación mensual (*Month-to-month*) y el servicio de fibra óptica son los focos de mayor vulnerabilidad.
* **Predicciones (Módulo de Acción):** Una herramienta interactiva en tiempo real diseñada para el agente comercial. Permite listar a los clientes con mayor probabilidad exacta de fuga, facilitando ofertas de salvaguarda hiper-personalizadas (ej. migración a contratos anuales con descuentos dirigidos) antes de que se consume la baja.

---

## 🚀 Tecnologías Utilizadas

* **Lenguaje principal:** Python 3.x
* **Librerías de Data Science:** Pandas, NumPy, Scikit-Learn
* **Visualización de Negocio:** Power BI Desktop
* **Control de versiones:** Git & GitHub

---

## 📈 Conclusiones e Impacto

<img width="1427" height="802" alt="WhatsApp Image 2026-07-19 at 13 28 10" src="https://github.com/user-attachments/assets/5ef0197b-2ce6-4df8-8d78-c5296623a84a" />
Este producto permite que el departamento de retención focalice el 100% de sus esfuerzos comerciales diarios en una bolsa de riesgo específica identificada por la IA, optimizando los presupuestos de marketing de fidelización y securizando los ingresos mensuales recurrentes de la compañía.
