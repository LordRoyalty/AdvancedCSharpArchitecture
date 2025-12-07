# Advanced C# Architecture & Intelligent Web API

This repository contains a comprehensive implementation of advanced C# concepts and ASP.NET Core Web API architecture. It demonstrates the use of Reflection, Custom Attributes, Middleware pipelines, and Filters in a structured solution.

## 🚀 Project Overview

The solution is divided into two main parts:

### 1. Core.ReflectionLab (Console Application)
Focuses on C# fundamentals and meta-programming:
- **Structs vs Reference Types:** Demonstrating value type behavior.
- **Exception Handling:** Robust try-catch-finally blocks.
- **Reflection & Attributes:** A custom engine that analyzes code metadata (Attributes) at runtime to generate developer reports.

### 2. Web.IntelligentApi (ASP.NET Core API)
A backend service that "knows itself":
- **Middleware:** Custom request/response logging.
- **Action Filters:** Performance monitoring (execution time tracking).
- **Global Exception Handling:** Centralized error management.
- **Reflection Endpoint:** A special endpoint (`/api/system/attribute-map`) that scans the API's own controllers and routes to generate a dynamic architectural map.

## 🛠 Technologies
- .NET 6/7/8
- C# 10+
- ASP.NET Core Web API
- System.Reflection
- Swagger UI
