[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- PROJECT LOGO -->
<p align="center">
  <h3 align="center">Flutter TDD Clean Architecture E-Commerce App - EShop</h3>
</p>

[![Product Name Screen Shot][product-screenshot]](https://mohamed-alswaify.com)

Welcome to the Flutter-TDD-Clean-Architecture-E-Commerce-App GitHub repository by **Mohamed Alswaify**!  
This project demonstrates modern mobile development practices using **Flutter**, **Test-Driven Development (TDD)**, **Clean Architecture**, and **BLoC (Business Logic Component)**.

Built using Flutter 3+, this E-Commerce application reflects professional-level architecture, modular code, and scalable design — perfect for real-world business apps.

---

## 🚀 Key Features

- ✅ **Test-Driven Development (TDD)** – All features are designed and validated via unit tests.
- ✅ **Clean Architecture** – Follows best practices: separation of concerns via `Presentation`, `Domain`, `Data`.
- ✅ **BLoC State Management** – Clean and reactive business logic.
- ✅ **Full E-Commerce Flow** – Products, cart, checkout, orders, and user management.
- ✅ **Mock & Real APIs** – Supports both mock JSON-server and live backend.

---

## 🧠 Use Case Matrix

| Feature       | Use Cases                                                                                                                                                                                                   |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Product       | Get Product UseCase                                                                                                                                                                                          |
| Category      | Get Cached Category, Remote Category, Filter Category                                                                                                                 |
| Cart          | Get/Add/Sync Cached & Remote Cart Items                                                                                                                               |
| User          | SignIn, SignUp, SignOut, Get Cached User                                                                                                                               |
| Delivery Info | Manage & Select Delivery Addresses                                                                                                                                    |
| Order         | Get Orders, Add New Order                                                                                                                                              |

---

## 📱 Demo Screens

<div align="center">
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695741758/RepoAssets/home-loading_r39lc6.gif" width="200"/>
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695743869/RepoAssets/home-navigation-min_q1cou5.gif" width="200"/>
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695744798/RepoAssets/product-details-order_j0lvw5.gif" width="200"/>
  <br/>
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695745493/RepoAssets/user-delivery-infomarion_zr1eyv.gif" width="200"/>
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695746530/RepoAssets/user-auth-screens_k3h6fw.gif" width="200"/>
  <img src="https://res.cloudinary.com/dhyttttax/image/upload/v1695747060/RepoAssets/user-sign-in-loading_qjqmt0.gif" width="200"/>
</div>

---

## 🔧 Backend Options

### 🔹 NodeJS (json-server - Mock API)
- Source Code: [GitHub Repo](https://github.com/mohamedalswaify/E-Commerce-Mock-API)


### 🔹 Spring Boot (Coming Soon)
- Source: Coming soon

---
--
## 🤝 Contributing

I welcome contributions from the Flutter and backend community!  
Feel free to fork, open issues, or submit PRs for new features, improvements, or bug fixes.

---

## ⚙️ Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/mohamedalswaify/flutter-clean-architecture-ecommerce.git

# 2. Get dependencies
flutter pub get

# 3. Run the app
flutter run lib/main.dart

# 4. Run tests
flutter test
