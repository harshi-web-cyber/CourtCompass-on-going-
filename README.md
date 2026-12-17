# CourtCompass – Offline AI-Powered Judicial Analytics

## Overview
CourtCompass is a judicial analytics platform designed to help courts reduce avoidable case pendency through data-driven insights. It uses locally hosted Small Language Models (SLMs) to provide AI-powered analysis while keeping sensitive judicial data on-device.

## Core Modules
- **Capacity Intelligence:** Analyses pending cases, judicial capacity and disposal rates to identify workload imbalances.
- **Procedural Bottleneck Detection:** Identifies stages where cases experience prolonged delays and recurring procedural obstacles.
- **Case Prioritisation:** Highlights cases requiring attention based on pendency, legal urgency, vulnerability and prolonged inactivity.

## Local AI Architecture
- **Ollama:** Runs language models locally.
- **Gemma / Qwen / Llama:** Provides natural-language analysis and explanations.
- **ChromaDB:** Enables local document storage and retrieval.
- **Python & SQLite:** Handle data processing and structured case records.

## Key Features
- Fully offline AI inference.
- No third-party cloud API dependency.
- Local processing of sensitive judicial data.
- Explainable insights and priority flags.
- Reduced external API costs.

## Objective
To transform judicial administration from reactive backlog monitoring into proactive pendency management through better workload visibility, procedural insights and timely case prioritisation.

**Note:** CourtCompass supports judicial decision-making by providing evidence-based insights and recommendations. It does not replace judicial authority or independently make legal decisions.
