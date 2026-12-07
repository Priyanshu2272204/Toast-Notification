# 🔔 Toast Notification

A lightweight and customizable **Toast Notification** built with HTML, Tailwind CSS, and JavaScript. Display clean, temporary notifications at different positions on the screen without interrupting the user experience.

## 📸 Preview

![Toast Notification Screenshot](ScreenShot.png)

## ✨ Features

- 🔔 **Dynamic Notifications** – Create toast notifications dynamically using JavaScript.
- 📍 **Flexible Positioning** – Display notifications at different screen positions (top, bottom, left, or right).
- 🌙 **Theme Support** – Choose between light and dark notification themes.
- ⏱️ **Custom Duration** – Control how long notifications remain visible.
- ⚡ **Lightweight** – Simple implementation without unnecessary dependencies.
- ♻️ **Reusable Function** – Generate notifications using a reusable `createToaster()` function.

## 🛠️ Built With

- **HTML5** – Structure of the application.
- **Tailwind CSS** – Styling and layout.
- **JavaScript (ES6)** – Notification functionality and dynamic DOM manipulation.

## 📂 Project Structure

```text
Toast-Notification/
│
├── Source Code/
│   ├── index.html
│   └── script.js
│
├── ScreenShot.png
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Priyanshu2272204/Toast-Notification.git
```

### 2. Navigate to the Project Directory

```bash
cd Toast-Notification
```

### 3. Open the Project

Navigate to the `Source Code` folder and open `index.html` in your browser.

You can also use the **Live Server** extension in VS Code for a better development experience.

## ⚙️ How It Works

The project uses a reusable JavaScript function called `createToaster()` to generate toast notifications.

### Configuration

The notification settings can be customized through the configuration object:

```javascript
let toaster = createToaster({
    positionX: "right",
    positionY: "bottom",
    theme: "dark",
    duration: 3
});
```

### Displaying Notifications

Simply call the toaster function with your notification message:

```javascript
toaster("Download Started!!");
```

The notification automatically disappears after the configured duration.

## 🎯 What I Learned

While building this project, I practiced:

- JavaScript closures and higher-order functions.
- DOM manipulation using JavaScript.
- Dynamic element creation.
- JavaScript `setTimeout()`.
- Working with configuration objects.
- Applying Tailwind CSS utility classes.

## 🔮 Future Improvements

- [ ] Add success, error, warning, and information notification types.
- [ ] Add smooth entrance and exit animations.
- [ ] Add customizable notification colors.
- [ ] Support multiple simultaneous notifications.
- [ ] Add manual close buttons.
- [ ] Improve responsiveness and accessibility.

## 👨‍💻 Author

**Priyanshu**

- GitHub: [@Priyanshu2272204](https://github.com/Priyanshu2272204)

---

<p align="center">
  <b>⭐ If you like this project, consider giving it a star!</b>
</p>

<p align="center">
  Made with ❤️ using HTML, Tailwind CSS & JavaScript
</p>
