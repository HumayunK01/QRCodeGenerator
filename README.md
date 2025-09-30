# QR Code Generator

A modern, responsive web application for generating QR codes from text or URLs. Built with pure HTML, CSS, and JavaScript, this lightweight tool provides an intuitive interface for creating QR codes instantly.

## 🚀 Features

- **Instant QR Code Generation**: Convert text or URLs into QR codes in real-time
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Clean UI**: Modern, user-friendly interface with smooth animations
- **API Integration**: Uses QR Server API for reliable QR code generation
- **Input Validation**: Prevents empty submissions and duplicate generations
- **Visual Feedback**: Loading states and smooth transitions
- **No Dependencies**: Pure vanilla JavaScript implementation

## 👨‍💻 Author

**HumayunK01**
*Full Stack Developer*

- **CodePen**: [https://codepen.io/HumayunK01](https://codepen.io/HumayunK01)
- **Original Project**: [https://codepen.io/HumayunK01/pen/vELKZEy](https://codepen.io/HumayunK01/pen/vELKZEy)

## 🛠 Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Font**: Google Fonts (Poppins)
- **API**: QR Server API (`https://api.qrserver.com/v1/create-qr-code/`)
- **Design**: Mobile-first responsive design

## 📁 Project Structure

```
QRCodeGenerator/
├── LICENSE.txt
├── README.md
├── src/
│   ├── index.html      # Main HTML structure
│   ├── script.js       # QR generation logic & event handling
│   ├── style.css       # Responsive styling & animations
│   └── preview.png     # Project preview screenshot
```

## 🎯 How to Use

1. **Open the Application**: Open `src/index.html` in any modern web browser
2. **Enter Text or URL**: Type or paste your desired text or URL in the input field
3. **Generate QR Code**: Click the "Generate QR Code" button
4. **View Result**: The QR code will appear below the form
5. **Scan QR Code**: Use any QR code scanner to read the generated code

## 🔧 Technical Implementation

### QR Code Generation
The application integrates with the QR Server API to generate high-quality QR codes:
```javascript
qrImg.src = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${qrValue}`;
```

### Key Features:
- **Event-Driven Architecture**: Click and keyup event listeners for responsive interactions
- **State Management**: Tracks previous input to prevent unnecessary API calls
- **Dynamic UI**: Smooth height transitions when QR code is displayed
- **Input Sanitization**: Trims whitespace and validates input before processing

### Responsive Design:
- **Desktop**: 410px max-width with 265px/530px height states
- **Mobile (< 430px)**: Optimized layout with 255px/510px height states
- **Typography**: Poppins font family for modern, clean appearance

## 📱 Responsive Features

- **Adaptive Layout**: Automatically adjusts to screen size
- **Touch-Friendly**: Optimized button and input sizes for mobile devices
- **Smooth Animations**: CSS transitions for enhanced user experience
- **Cross-Browser**: Compatible with all modern browsers

## 🎨 Design Highlights

- **Color Scheme**: Blue (#3498db) primary with white background
- **Typography**: Clean, readable Poppins font family
- **Shadows**: Subtle box shadows for depth and modern appearance
- **Hover Effects**: Interactive button states for better UX

## 📸 Preview

![QR Code Generator Preview](src/preview.png)

## 🚀 Getting Started

1. Clone or download the project files
2. Open `src/index.html` in your preferred web browser
3. Start generating QR codes instantly!

## 📄 License

See [LICENSE.txt](LICENSE.txt) for details.

---

**Created with ❤️ by [HumayunK01](https://codepen.io/HumayunK01)**
