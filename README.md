
# 🧩 RN Modular Commerce Platform

A **production-grade React Native commerce platform** built using a **modular, mini-app architecture** inspired by large-scale apps like Walmart.

This project demonstrates how to design a **scalable mobile application shell** where independent feature modules (Auth, Catalog, Cart, Payments) are developed, tested, and evolved in isolation, then composed into a single core app.

The focus is not just features — but **architecture, boundaries, and long-term maintainability**.

---

## ✨ Why this project exists

Most React Native samples show *what* to build.
This repo shows **how large teams build**.

Key goals:

* Clean separation between **app shell** and **feature modules**
* Ability to **reuse, extract, or publish mini apps** later
* Frontend-first development using **realistic API contracts**
* Backend-agnostic design (Django used as reference implementation)

This is the same mental model used in **enterprise-scale React Native apps**.

---

## 🏗 Architecture Overview

* **Core App (Shell)**

  * Owns navigation, theming, environment config
  * Composes feature modules
  * Acts as the runtime host

* **Feature Packages (Mini Apps)**

  * Auth, Catalog, Cart, Payments
  * Independent state, routes, and APIs
  * No coupling with the core app

* **Monorepo Setup**

  * Yarn workspaces
  * Clear public export contracts
  * Future-ready for package extraction

---

## 🧠 Tech Stack

**Frontend**

* React Native (CLI)
* TypeScript
* Yarn Workspaces
* Modular feature packages

**Backend**

* Python + Django (REST)
* Contract-driven APIs (plugged in later)

---

## 🎯 Who this is for

* Engineers building **large React Native apps**
* Teams exploring **modular or mini-app architectures**
* Developers preparing for **senior / staff mobile interviews**
* Anyone tired of tightly coupled “demo apps”

---

## 🚧 Project Status

Actively evolving.
The architecture is intentionally designed to **scale before features explode**.
