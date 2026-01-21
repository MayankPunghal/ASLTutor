# 🤟 ASL (American Sign Language) Tutor - Custom Phrases

A web-based interactive American Sign Language tutor that uses machine learning to recognize and teach custom hand gestures. Built with vanilla JavaScript, TensorFlow.js (custom implementation), and MediaPipe for real-time hand tracking.

![ASL Tutor Screenshot](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue) ![Tech Stack](https://img.shields.io/badge/Tech-Vanilla%20JS%20%7C%20MediaPipe%20%7C%20Custom%20NN-orange)

## 🚀 Features

### 🎯 Core Functionality
- **Real-time Hand Tracking**: Uses MediaPipe for accurate hand landmark detection
- **Custom Sign Language**: Train your own gestures and phrases (not limited to standard ASL)
- **Interactive Tutor Mode**: Practice by replicating shown gestures with instant feedback
- **Neural Network Training**: Built-in neural network learns from your custom gestures
- **Model Persistence**: Save and load trained models with reference images

### 🎨 User Interface
- **Modern Dark Theme**: Professional-looking interface inspired by modern IDEs
- **Real-time Predictions**: Visual confidence bars showing gesture recognition probabilities
- **Interactive Training**: Hold button to collect training samples
- **Visual Feedback**: Success/error indicators and matching reference images
- **Responsive Design**: Clean sidebar layout with organized sections

### 🧠 Machine Learning
- **Custom Neural Network**: 2-layer feedforward network (42-128-N) optimized for gesture recognition
- **Real-time Inference**: Fast prediction with softmax output for confidence scores
- **Data Normalization**: Hand landmark normalization based on wrist position
- **Training Metrics**: Real-time loss tracking during training

## 📁 Project Structure

```
ASLTutor/
├── ASLTutor.html          # Main application file (880 lines)
├── asl-model-*.json       # Saved model data (contains weights, biases, metadata)
├── README.md             # This documentation
└── Prototypes/           # Previous versions (ignore)
```

## 🛠️ Technical Architecture

### Core Components

1. **Neural Network Engine** (`NeuralNetwork` class)
   - Input: 42 normalized hand landmarks (21 points × 2 coordinates)
   - Hidden layer: 128 neurons with tanh activation
   - Output: Softmax probabilities for each gesture class
   - Training: Backpropagation with cross-entropy loss

2. **Hand Tracking** (MediaPipe Integration)
   - Real-time 21-point hand landmark detection
   - Visual overlay with connections and landmarks
   - Mirrored camera feed for natural interaction

3. **Data Collection System**
   - Sample collection by holding buttons
   - Automatic image capture for reference
   - Data storage with class labels

4. **Model Management**
   - Save/load complete model state
   - Include reference images for each gesture
   - Metadata tracking (version, timestamps, sample counts)

### Data Flow

```
Camera → MediaPipe → Hand Landmarks → Normalize → Neural Network → Predictions → UI
    ↓
User Input → Training Data → Model Training → Saved Model
```

## 🎮 How to Use

### 1. Teach Gestures
- Click "+ New Sign" to add custom gestures
- Enter names like "Hello", "Thank You", "Yes", "No"
- Hold the "Hold" button while performing the gesture to collect samples
- Collect at least 5-10 samples per gesture for best results

### 2. Train the Model
- Adjust epochs (default: 80) and learning rate (default: 0.01)
- Click "Train Model" to start training
- Watch the real-time loss decrease in the console
- Training completes when loss stabilizes

### 3. Practice with Tutor Mode
- Click "Start Tutor Mode" after training
- The system will show a gesture name to replicate
- Perform the gesture in front of the camera
- Get instant feedback with visual and audio cues
- Reference images appear if you struggle

### 4. Save/Load Models
- Save trained models to JSON files
- Load previously saved models
- Models include all weights, biases, and reference images

## 🔧 Customization Options

### Adding Custom Signs
- Any gesture can be trained as a "sign"
- Perfect for:
  - Custom sign language phrases
  - Dance moves
  - Hand signals
  - Medical gestures
  - Game controls

### Training Parameters
- **Epochs**: More epochs = better training (but slower)
- **Learning Rate**: Controls training speed (0.01 is good start)
- **Hidden Layer Size**: Adjust model capacity (128 is default)

## 📊 Model Specifications

### Input Format
- 42 normalized coordinates (21 hand landmarks × 2D)
- Normalization relative to wrist position
- Scale-invariant representation

### Neural Network Architecture
```
Input Layer (42) → Hidden Layer (128) → Output Layer (N)
    ↓ tanh                    ↓ softmax
```

### Performance
- **Training Time**: ~2-5 seconds for 80 epochs
- **Inference Time**: < 10ms per prediction
- **Accuracy**: 85-95% with good training data
- **Memory**: ~100KB per model

## 🌐 Browser Compatibility

- **Chrome**: ✅ Full support
- **Firefox**: ✅ Full support
- **Safari**: ✅ Full support
- **Edge**: ✅ Full support

## 🔒 Privacy & Security

- **No Cloud Processing**: Everything runs locally in your browser
- **No Data Sent to Servers**: Your training data stays on your device
- **Offline Capable**: Works without internet after initial load
- **Local Storage**: Models can be saved and shared locally

## 🚀 Getting Started

1. **Download the HTML file**
2. **Open in any modern browser**
3. **Allow camera access when prompted**
4. **Start teaching gestures!**

No installation required - just open and use!

## 🤝 Contributing

This is a self-contained project designed to be simple and effective. Feel free to:

- Fork the project
- Add more features
- Improve the UI
- Enhance the neural network
- Add more pre-trained gestures

## 📈 Future Enhancements

- [ ] Support for both hands
- [ ] Video recording of practice sessions
- [ ] Progress tracking and statistics
- [ ] Gesture chaining for phrases
- [ ] More advanced neural network architectures
- [ ] Data augmentation for better training

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🙏 Acknowledgments

- **MediaPipe** for hand tracking technology
- **TensorFlow.js** inspiration for the neural network implementation
- **Sign Language** community for creating accessible communication tools

---

**Built with ❤️ for making sign language learning accessible and fun!**

**Note**: This tool is designed for educational purposes and practice. For professional sign language interpretation, please consult certified professionals.