# PyTorch Play 🧠🔥

This project is a personal sandbox to **learn and experiment with [PyTorch](https://pytorch.org/)** — building up from basic tensor operations to training simple models.  
The goal is to document my learning journey and create small, reproducible examples.

---

## 🛠️ Setup

1. **Create a virtual environment** (if not already done):

   ```bash
   python -m venv venv
   source venv/bin/activate    # on macOS/Linux
   venv\Scripts\activate       # on Windows
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Verify PyTorch installation:**

   ```bash
   python -c "import torch; print(torch.__version__)"
   ```

If PyTorch isn’t installed yet, follow the official installation guide here:  
👉 [PyTorch Get Started](https://pytorch.org/get-started/locally/)

---

## 📚 Learning Resources

Here are some great beginner-friendly links:

- 🧩 **Official Tutorials:** [https://pytorch.org/tutorials/](https://pytorch.org/tutorials/)
- 🧠 **60-Minute Blitz:** [https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html)
- 📘 **PyTorch Docs:** [https://pytorch.org/docs/stable/index.html](https://pytorch.org/docs/stable/index.html)
- 🎥 **YouTube Course:** [FreeCodeCamp PyTorch for Deep Learning](https://www.youtube.com/watch?v=V_xro1bcAuA)
- 🧑‍💻 **Kaggle Learn:** [Intro to Deep Learning with PyTorch](https://www.kaggle.com/learn/intro-to-deep-learning)

---

## 🧪 Project Ideas

- Tensor operations and gradients  
- Linear regression from scratch  
- Simple feed-forward neural network  
- CNN for image classification  
- Saving and loading models

---

## ✍️ Notes

I’ll be committing small progress updates and short scripts as I go.  
Each file or notebook will represent one concept (e.g., tensors, autograd, optimizers, etc.).

---

### 🚀 Next Step
Start by checking that PyTorch is installed correctly, then play around with this snippet:

```python
import torch

x = torch.rand(5, 3)
print(x)
```

---

> _"Learning by doing — one tensor at a time."_
