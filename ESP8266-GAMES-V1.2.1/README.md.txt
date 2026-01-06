# ESP8266-GAMES-V1.2.1 🎮

A dual-game console for ESP8266 + SSD1306 OLED featuring a **menu system**, **Star Wars shooter**, and **Snake game**.

---

## 🚀 Features

### 🧭 Menu System
- Game selection screen
- Button-based navigation
- Clean UI

### 🚀 Star Wars Game
- Player spaceship with shooting
- Boss enemy with hollow obstacles
- Coin system
- Progressive difficulty after 40 seconds
- Lives & Game Over screen
- Buzzer sound effects

### 🐍 Snake Game
- Screen wrapping snake
- Circular food
- Blinking special bonus food (+50 score)
- Increasing speed
- Self-collision detection
- Retro arcade feel

---

## 🧰 Hardware Required

- ESP8266 (NodeMCU / ESP-12)
- 0.96" SSD1306 OLED (I2C)
- 3 Push Buttons
- Active Buzzer
- Resistors (10K recommended)

---

## 🔌 Pin Configuration

| Function | ESP8266 Pin |
|--------|------------|
| OLED SDA | D2 |
| OLED SCL | D1 |
| Fire Button | D3 |
| Up Button | D6 |
| Down Button | D7 |
| Buzzer | D5 |

---

## 📦 Libraries Required

Install from Arduino Library Manager:

- Adafruit GFX Library
- Adafruit SSD1306

---

## ▶️ How to Upload

1. Open Arduino IDE
2. Install required libraries
3. Select **Board: NodeMCU 1.0 (ESP-12E)**
4. Select correct COM port
5. Upload the code

---

## 📸 Screenshots

| Menu | Star Wars | Snake |
|------|----------|-------|
| ![](images/menu.png) | ![](images/starwars.png) | ![](images/snake.png) |

---

## 🧠 Author

**Sayem**  
ESP Projects & Game Developer  

**Version:** `v1.2.1`

---

## 📜 License

MIT License – free to use, modify, and distribute.
