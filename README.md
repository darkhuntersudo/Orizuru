<img src="https://github.com/user-attachments/assets/a78d69bf-267f-4a38-98ed-72cf44ef18b6" />

# Orizuru: Boring QR, Not Anymore
**Orizuru** is a browser-based, privacy-first web app that transforms links, phone numbers, and Wi-Fi logins into customizable, scannable art QR stamps and interactive, **Minecraft-style 3D pixel trees**. Everything runs strictly client-side—your links and uploaded images never leave your device

## ✨ Features
 ### Flat QR Stamp Studio
- **Multi-Format Payloads:** Generate QR codes for Website URLs/text, Phone numbers (`tel:`), and Wi-Fi credentials (`WPA/WPA2`, `WEP`, or open networks).
- **Art & Image Blending:** Choose from 5 built-in art presets (*Herzven*, *Nexus*, *Kabuto*, *Helmo*, *Static drift*) or upload/drag-and-drop/paste your own image with a local `localStorage` recent-uploads gallery.
- **Fine-Tuned Controls:** Adjust image zoom, pan, brightness, contrast, and saturation; pick dot shapes (*Dots*, *Squares*, *Diamonds*, *Sparkles*); and use a feathered center **Spotlight** so artwork shines through.
- **Stamp Framing:** Switch between **Stamp** (adjustable perforation), **Card**, or **Just the code**, with custom ink/paper/sandbox colors, caption, caption size, and price tag.
- **Live Scanability Meter:** Real-time contrast ratio, dot size, error correction, and spotlight scoring so you know your stamp will scan reliably. Uses **Level H (30%) error correction** by default across Chunky, Medium, and Fine grid densities.

### 3D Pixel Tree Mode
- **Procedural Voxel Generation:** Uses your QR matrix density and artwork luminance as a seed to sculpt 6 distinct tree species: *Oak*, *Jungle*, *Dark Oak*, *Azalea*, *Mangrove*, and *Cherry*.
- **Empty-Link State:** Leaving the link blank grows a bare black tree on burned soil.
- **Interactive WebGL Viewer:** Drag to orbit, zoom up to `175%`, toggle auto-rotate, and watch falling petal/leaf particles with per-voxel ambient occlusion and adaptive FPS scaling.


## 🛠️ How It Works
Orizuru uses a proprietary algorithm to map the data strings within a QR code to biological growth variables.
> **The Logic of the Bloom:**
> The complexity of your URL or data affects the branch density, while the color palette of your QR code influences the hue of the blossoms. No two trees are exactly alike.
> 
### Tech Stack
- **Core:** Vanilla HTML5, CSS3, and JavaScript (zero build step)
- **QR Engine:** `qrcode-generator`  (v1.4.4)
- **3D Rendering:** Three.js & HTML5 Canvas
- **PDF Export:**  `jsPDF` (v2.5.1)
- **Hosting:** Netlify

## 🚀 Getting Started
### Prerequisites
 * Node.js (v18 or higher)
 * npm or yarn
### Installation
 1. **Clone the repository**
   ```bash
   git clone https://github.com/darkhuntersudo/orizuru.git
   
   ```
 2. **Install dependencies**
   ```bash
   cd orizuru
   npm install
   
   ```
 3. **Run the development server**
   ```bash
   npm run dev
   
   ```
## 🎮 Live Demo 
Experience the growth algorithm in real-time. Customize your code and watch your blossom tree evolve.

* [Orizuru Website](https://orizuru.netlify.app/)


**Note:** For the best experience (smooth animations, accurate canvas rendering, and optimal 3D WebGL performance), please use a Chromium-based browser such as Google Chrome, Arc, Dia, Brave, or Microsoft Edge with hardware acceleration enabled.

## 🎨 Usage
 1. **Input Data:** Enter a URL/text, phone number, or Wi-Fi network in the Link tab.
 2. **Style It:** Blend a preset or uploaded image in Art, tweak module shapes and ink in Dots, and customize the frame/caption in Style.
 3. **Check Scanability:** Keep an eye on the live scalability meter to ensure strong contrast.
 4. **Explore in 3D:** Flip the bottom toggle to 3D Tree to inspect your procedural voxel tree and switch species..
 5. **Export:** Download as PNG, SVG, Print-ready PDF sheet, STL, OBJ, or a 360° GIF.
    
**Disclaimer:** Built with a little help from AI while coding and writing the docs. Everything in here has been tested, tweaked, and put together by me.
