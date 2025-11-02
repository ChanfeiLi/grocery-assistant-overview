# Grocery Shopping Assistant (swtGrocery)

A collaborative university project developed by a 7-person team, designed to help users plan grocery shopping more efficiently through personalized suggestions, past-purchase analysis, and an intuitive JavaFX interface.



---

## 📌 Project Overview

The goal of this project was to build a functional grocery-shopping assistant that reduces planning effort, avoids forgotten items, and supports users through behavior-based product recommendations.

The software analyzes purchase history, manages grocery lists, and provides intelligent suggestions based on user behavior. The application follows a layered architecture and was developed using Agile (Scrum) across 5 sprints.

---

## ✅ Key Features

| Feature Area | Description |
|--------------|-------------|
| 🛒 **Smart Grocery List** | Manage products, categories, quantities, units, and past shopping history |
| 🤖 **Suggestion Engine** | Provides personalized item recommendations based on Apriori algorithm + heuristics |
| 🔄 **Purchase Analytics** | Learns from user history to auto-suggest recurring items |
| 🖥️ **JavaFX GUI** | Desktop interface for catalog, suggestions, and grocery list |
| 🔍 **Search & Filtering** | Product search, selection, and list updates in real time |
| 📦 **Modular MVC Architecture** | Clear separation of Model, View, and Controller layers |
| 👥 **Multi-user Collaboration** | Team-based development, iterative design, multi-role responsibility |

---

## 🏗️ System Architecture

The application adopts the **Model-View-Controller (MVC)** pattern, ensuring modularity, testability, and maintainability.

![Architecture Diagram](doc/Architecture-Diagram.png)

- **Model** – Data handling, purchase history, suggestion algorithm, database layer  
- **View** – JavaFX UI screens (catalog, grocery list, suggestion view, history)  
- **Controller** – Input handling, workflows, list operations, suggestion logic binding  

---

## 🧩 Use Case Realization

![Use Case Realization](doc/usecase-realization.png)

The system supports all core user actions:
- Create / update / delete grocery list items  
- Import past purchases  
- Generate and accept/reject suggestions  
- Search within product catalogs  
- Handle database persistence and recommendation updates  

---

## 🎨 Final Prototype (JavaFX UI)

The following screenshot shows the final high-fidelity prototype delivered at the end of Sprint 5:

![High-fidelity Prototype](doc/Hifiprototype.jpeg)

---

## 🔄 Development Process (Scrum)

- 5 total sprints  
- Weekly internal progress meetings  
- Bi-weekly stakeholder reviews with professor & customer  
- Dedicated roles (Scrum Master, Product Owner rotation, etc.)  
- Full documentation: Stakeholder analysis, functional & system requirements, risk analysis, cost estimation, prototyping, sprint reports  

---

## 👤 My Contributions

| Area | Contribution |
|-------|--------------|
| 🎯 **Role** | Scrum Master (Sprint 5) + Developer |
| 🧠 **Frontend (JavaFX UI)** | Catalogue / Past Purchase search field, Suggestion GUI |
| ⚙️ **Backend** | Grocery list marking logic, past purchase search endpoint |
| 🧮 **Algorithms** | Suggestion logic improvements, duplicate-prevention rules |
| 📄 **Documentation** | Final report — Section 4.6, Sprint 5 development report |
| 🤝 **Team Work** | Sprint planning, task breakdown, cross-team communication |

---

## 📚 What I Learned

This project significantly strengthened my understanding of:
- **Spring Boot** application flow and Java backend architecture.  
- Designing clean, modular software using **MVC** principles.  
- Real-world **team collaboration under Agile methodology**.  
- Integrating frontend and backend systems within a multi-developer environment.  
- The importance of requirement engineering, stakeholder feedback, and iterative design.


---

## 🧾 Project Context & Credits
This project was conducted as part of a **Software Engineering university course** under supervised academic guidance.  
It reflects collaborative work by a seven-member development team, combining technical implementation with analytical documentation and design.

---

## ⚠️ Copyright Notice
The source code for this project is **not publicly available** due to **university copyright and collaboration agreements**.  
This repository only contains images and a detailed README to document the project’s structure, design, and outcomes.  
All materials are shared for **educational and portfolio purposes only**.


