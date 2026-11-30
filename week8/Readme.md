Week 8: Scaled Dot-Product Attention & Multi-Head Attention

Built Scaled Dot-Product Attention and Multi-Head Attention from scratch in PyTorch to see how transformers actually weigh context across tokens under the hood. Walking through the tensor reshaping—splitting embeddings across multiple heads, applying optional causal masking, and stitching the heads back together—made the matrix dimensions click way better than just reading diagrams. Running the script prints the shapes, attention weights, and output tensors for both blocks, showing [1, 3, 4] for the single-head test, [1, 2, 3, 3] attention weights across the two heads in Multi-Head Attention, and [1, 3, 8] back for the final projected output.   FormulasScaled Dot-Product Attention$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$Here, $Q$, $K$, and $V$ are the Query, Key, and Value matrices, and $d_k$ is the key dimension. Dividing by $\sqrt{d_k}$ keeps the dot products from getting too big and pushing softmax into flat regions where gradients shrink.Multi-Head Attention$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)W^O$$$$\text{head}_i = \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)$$Here, $h$ is the number of heads, $W_i^Q$, $W_i^K$, and $W_i^V$ project the inputs into each head's subspace so different heads can focus on different token relationships at once, and $W^O$ projects the combined heads back to the model's embedding size.OutputRunning main.py prints the tensor shapes, softmax attention weights, and final output tensors for both parts (exact numbers vary each run because torch.randn generates fresh random values, while the shapes and structure stay the same):PlaintextScaled Dot-Product Attention
--------------------------------
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])

Attention Weights:
tensor([[[0.1860, 0.3957, 0.4182],
         [0.2848, 0.4347, 0.2805],
         [0.2137, 0.6600, 0.1263]]])

Attention Output:
tensor([[[ 0.1913,  0.7241,  0.7535, -1.1577],
         [ 0.2573,  0.5902,  0.5841, -0.9044],
         [ 0.5039,  0.7711,  0.6750, -0.9448]]])

Output Shape: torch.Size([1, 3, 4])


Multi-Head Attention
--------------------------------
Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])

Multi-Head Attention Output:
tensor([[[ 0.3109,  0.3484,  0.1141, -0.2939,  0.4713,  0.2167,  0.1019,
           0.0401],
         [ 0.6117,  0.0476,  0.1062, -0.3946,  0.4135,  0.4525,  0.2564,
           0.0585],
         [ 0.4259,  0.3065,  0.1106, -0.3072,  0.3776,  0.2006,  0.1292,
           0.0680]]], grad_fn=<UnsafeViewBackward0>)

Output Shape: torch.Size([1, 3, 8])
```[cite: 1, 2]




Think of Scaled Dot-Product Attention as a smart lookup system where every word (or token) asks a question (Query), checks how well it matches every other word's label (Key), and pulls in a weighted mix of their actual information (Value). Scaling those match scores down by $\sqrt{d_k}$ stops the numbers from blowing up so softmax produces clean probabilities instead of extreme ones, and turning on the causal mask simply blocks a word from peeking at future words. Multi-Head Attention takes that exact same idea and splits the embedding into parallel "heads" so the model can pay attention to multiple things at once—like nearby grammar in one head and long-range meaning in another—before stitching the pieces back together.
