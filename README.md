# 🔗 QR Code Generator (Python)

## 📌 Project Description

This project generates a QR code for a given URL using Python.
The generated QR code is saved as an image file (`url_qrcode.png`).

---

## ⚙️ Features

- Generate QR code from any URL
- Custom QR code color (Red)
- Save QR code as PNG image
- Adjustable size and error correction level

---

## 🛠 Technologies Used

- Python 3
- qrcode library
- Pillow (PIL) library

---

## 📦 Installation

First, install the required library:

```bash
pip install qrcode[pil]
```

---

## ▶️ How to Run

1. Save the script as `qr_generator.py`
2. Run the program:

```bash
python qr_generator.py
```

3. The QR code image will be saved as:

```
url_qrcode.png
```

---

## 🧠 How the Code Works

- `qrcode.QRCode()` → Creates a QR code object
- `add_data()` → Adds the URL to the QR code
- `make(fit=True)` → Generates the QR structure
- `make_image()` → Creates the QR image with custom colors
- `save()` → Saves the image as PNG file

---

## 📝 Example URL Used

```
https://www.google.com/
```

You can change the URL inside the script:

```python
input_URL = "https://your-link.com"
```

---

## 🎨 Customization Options

You can change:

- QR color → `fill_color="blue"`
- Background color → `back_color="yellow"`
- Size → Change `box_size`
- Error correction level

---

## 🚀 Future Improvements

- Take URL input from user
- Add logo inside QR code
- Create GUI version
- Generate multiple QR codes

---

## 👨‍💻 Author

Created as a Python learning project for practicing:
- Libraries
- Object creation
- Image generation
