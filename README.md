# ContractIQ – AI-Powered Contract Analysis Platform 📄🤖

## Overview

**ContractIQ** is an AI-powered contract analysis web application designed to simplify the process of reviewing and understanding legal documents.

The platform allows users to upload contracts, automatically extract document content, detect important clauses, analyze potential risks, ask questions about contracts, and manage contract-related communication.

ContractIQ reduces the time and effort required for manual contract review by providing automated insights and structured contract information.

---

# 🚀 Features

## 🔐 Secure User Authentication
- User registration and login system
- Secure password storage using hashing
- Session-based authentication
- Protected user access

## 📂 Contract Upload & Processing
- Upload PDF and Microsoft Word contracts
- Secure file handling
- Automatic document text extraction

Supported formats:
- `.pdf`
- `.docx`

## 📄 Automatic Text Extraction
- Extracts contract content from uploaded documents
- Processes documents for further analysis

Technologies:
- `pdfplumber` for PDF extraction
- `python-docx` for Word document processing

## ⚖️ Contract Clause Detection
Automatically identifies important contract sections such as:

- Payment Terms
- Termination Clauses
- Confidentiality Agreements
- Liability Clauses
- Obligations
- Missing Clauses

## ⚠️ Risk Analysis & Scoring
ContractIQ analyzes contracts to identify potential risks.

Features:
- Risk identification
- Missing clause detection
- Risk score calculation
- Contract safety assessment

## ❓ Contract Question Answering
Users can ask questions related to uploaded contracts and retrieve relevant information.

Examples:
- "What is the termination period?"
- "What are the payment conditions?"
- "Are there confidentiality requirements?"

## 👥 Contract Party Management
- Add and manage contract parties
- Maintain contract-related information

## 📧 Email Notifications
Users can send contract-related notifications through email.

Implemented using:
- SMTP
- MIME email formatting

## 📊 Interactive Dashboard
Provides an overview of:
- Uploaded contracts
- Contract details
- Parties
- Messages
- Analysis results

## 💬 Contract Message History
- Stores communication history
- Maintains previous contract discussions

---

# 🛠️ Tech Stack

## Backend

### Flask
Lightweight Python web framework used for:
- Application routing
- Request handling
- Session management
- Backend logic

---

## Database

### SQLite

Used for storing:

- User information
- Uploaded contracts
- Contract parties
- Messages
- Application data

SQLite provides a lightweight database solution without requiring a separate database server.

---

## Authentication & Security

### Flask Sessions
- Maintains secure login sessions
- Controls user access

### Werkzeug Security
Used for password protection:

```python
generate_password_hash()
check_password_hash()
