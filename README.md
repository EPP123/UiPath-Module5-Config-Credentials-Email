<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF4B1F,100:6A11CB&height=180&section=header&text=UiPath%20Module%205&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Config%20Management%20%7C%20Secure%20Credentials%20%7C%20Email%20Automation&descAlignY=62&descSize=16" width="100%"/>

<br/>

[![UiPath Studio](https://img.shields.io/badge/UiPath-Studio-FA4616?style=flat-square&logo=uipath&logoColor=white)](https://www.uipath.com/)
[![Language](https://img.shields.io/badge/VB.NET-Workflow-512BD4?style=flat-square&logo=dotnet&logoColor=white)](#)
[![Config](https://img.shields.io/badge/Excel-Config.xlsx-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](#)
[![Orchestrator](https://img.shields.io/badge/Orchestrator-Credentials-00A4EF?style=flat-square&logo=microsoftazure&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=flat-square)](#)

</div>

---

## 🎯 What This Bot Does

A production-style **modular UiPath automation** built to eliminate hardcoded values, safeguard credentials with fault-tolerant fallback logic, and dynamically generate status emails.

<table>
  <tr>
    <td width="50%">
      <h3>📊 Dynamic Config Engine</h3>
      Reads <code>data\Config.xlsx</code> into a <code>Dictionary(Of String, Object)</code> and validates mandatory keys before execution.
    </td>
    <td width="50%">
      <h3>🔐 Resilient Credentials</h3>
      Retrieves <code>UiPath_Demo_Credential</code> from Orchestrator inside a <code>Try Catch</code> block—gracefully handling <code>404 Not Found</code> with a safe fallback.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📧 Smart Email Templates</h3>
      Dynamically switches between <code>SUCCESS</code> and <code>EXCEPTION</code> templates and interpolates live runtime placeholders.
    </td>
    <td width="50%">
      <h3>🧩 Clean Architecture</h3>
      Decoupled, reusable XAML workflows orchestrated seamlessly via <code>Main.xaml</code>.
    </td>
  </tr>
</table>

---

## 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A[Main.xaml] --> B[LoadConfig.xaml]
    B -->|config Dictionary| C[GetSecureCredentials.xaml]
    C -->|Try: Orchestrator Asset| D{Asset Found?}
    D -->|Yes| E[Use Live Credentials]
    D -->|No - 404| F[Catch: Log Warning & Fallback]
    E --> G[BuildAndSendEmail.xaml]
    F --> G
    G --> H[Email Preview Popup]
