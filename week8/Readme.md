Scaled Dot-Product Attention and Multi-Head Attention
1. About the Program
In this program, I learned how Attention Mechanism works in Deep Learning using Python and PyTorch.
The main purpose of this program is to understand how a model gives importance to different words or tokens in a sequence.
This program contains two main concepts:
Scaled Dot-Product Attention
Multi-Head Attention
I used PyTorch to create tensors and perform the attention calculations.

3. What is Present in the Program?
A. Importing Libraries
The program uses the following libraries:
math – Used for mathematical calculations like square root.
torch – Used to create tensors and perform calculations.
torch.nn – Used to create neural network layers.

B. Scaled Dot-Product Attention
This is the first part of the program.
It takes three inputs:
Query (Q)
Key (K)
Value (V)
The program calculates the similarity between Query and Key. Then it converts the scores into attention weights using Softmax.
Finally, it multiplies the attention weights with the Value to get the output.

C. Causal Masking
The program also contains an option called causal.
When causal masking is enabled, the model cannot look at future tokens. It can only consider the current token and previous tokens.
This is useful in language generation models.

D. Multi-Head Attention
This is the second main part of the program.
Multi-Head Attention uses multiple attention heads to understand different relationships between tokens.
In this program:
Embedding Dimension = 8
Number of Heads = 2
Dimension of Each Head = 4
The program divides the input into two heads, performs attention calculations, combines their outputs and applies the final linear layer.

3. Formulas Used in the Program
Formula 1: Scaled Dot-Product Attention
Attention(Q, K, V) = Softmax(QKᵀ / √dₖ)V
Where:
Q = Query
K = Key
V = Value
Kᵀ = Transpose of Key
dₖ = Dimension of Key
Softmax = Converts scores into attention weights

Formula 2: Attention Scores
Scores = QKᵀ
This calculates the similarity between Query and Key.
Formula 3: Scaling Factor
Scaling Factor = √dₖ
The attention scores are divided by the square root of the key dimension to keep the values stable.

Formula 4: Softmax
Softmax(xᵢ) = eˣⁱ / Σ eˣʲ
Softmax converts the attention scores into probabilities.
The sum of attention weights for each token is 1.

Formula 5: Attention Output
Output = Attention Weights × V
This produces the final attention output.

Formula 6: Dimension of Each Head
Head Dimension = Embedding Dimension / Number of Heads
In this program:
Head Dimension = 8 / 2 = 4

4. What I Have Learned from This Program
By doing this experiment, I learned:
How to create tensors using PyTorch.
What Query, Key and Value mean in Attention Mechanism.
How Scaled Dot-Product Attention works.
How to calculate attention scores using matrix multiplication.
Why we divide scores by the square root of the key dimension.
How Softmax converts scores into attention weights.
How causal masking works.
What Multi-Head Attention is and why it is used.
How to divide embedding dimensions into multiple heads.
How to combine the outputs of different attention heads.

I also understood that attention helps a model focus on important information in a sequence.

5. Output of the Program

The program displays two main outputs.

Output 1: Scaled Dot-Product Attention

It displays:

Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])
Attention Weights
Attention Output
Output Shape: torch.Size([1, 3, 4])

Output 2: Multi-Head Attention
It displays:
Input Shape: torch.Size([1, 3, 8])

Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])
Multi-Head Attention Output
Output Shape: torch.Size([1, 3, 8])
Note: The actual numerical values will change every time the program runs because the input tensors are generated randomly using torch.randn().

6. Requirements

To run this program, we need:
Python
PyTorch

Install PyTorch using:
pip install torch
7. How to Run the Program
Open the project folder in VS Code.
Open the terminal.
Install the required library.
Run the Python file.
python main.py

8. Conclusion

Through this experiment, I understood the basic working of Scaled Dot-Product Attention and Multi-Head Attention.
I learned how Query, Key and Value are used to calculate attention and how multiple attention heads help the model understand different relationships between tokens.
This experiment helped me understand one of the important concepts used in Transformer models and modern Deep Learning.
