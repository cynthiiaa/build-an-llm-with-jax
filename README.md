# Build an LLM Using JAX

Thank you, participants, for attending my workshop! My goal is to educate as many people as I can on how LLMs work under the hood. Over the past few years, I've noticed that there's some anxiety over the mass adoption of LLMs and agentic AI.

The main takeaway I want to impart is that **LLMs are probabilistic, next-token generators that are *really* good at pattern matching**. They're not some *super intelligence* on the verge of wiping out humanity. Working through these notebooks will demystify how they actually operate.You'll get a chance to build a small language model using the same building blocks that are used in modern LLMs, and also fine-tune that model using JAX.

# Why JAX?
### ~~Cause I'm a Google fan...😜~~
<br>

I chose JAX because its functional programming approach makes it hard to hide away the lower-level abstractions of neural networks. With other libraries like Keras 3 or PyTorch, you can call a function that does many things behind the scenes. With JAX, you're directly working with the model parameters, gradients, optimizer state, and random keys. This allows you to see how neural networks transition from initialization to training, fine-tuning, and inference. You build a mental model of neural networks as mathematical functions rather than relying on high-level abstractions.

JAX helps you understand not just what a neural network does, but how a neural network's state changes as it learns. This understanding transfers across many different machine learning frameworks and architectures, not just neural networks or, in our case, language models.

# Workshop Notebooks
Start with the primer to get comfortable with JAX's core mechanics, then jump into building the model:
1. **`JAX_Primer.ipynb`**
2. **`JAX_NN&FineTuning_Workshop.ipynb`** 

# Questions?
You can message me on LinkedIn or send me an email at cynthia@cynscode.com

