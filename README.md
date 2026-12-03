# Huffman_Coding

## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:

1. Input the data: Take a string or set of characters as input.

2. Calculate frequency: Count the frequency of occurrence of each character.

3. Create leaf nodes: Create a node for every unique character, storing its character and frequency.

4. Build a Min-Heap: Insert all the nodes into a Min-Heap based on their frequencies.

5. Select two minimum nodes: Extract the two nodes with the lowest frequencies.

6. Create a parent node: Combine the two nodes into a new parent node. Its frequency is the sum of their frequencies.

7. Insert the parent node: Insert the newly created parent node back into the Min-Heap.

8. Repeat the process: Continue steps 5–7 until only one node remains. This becomes the root of the Huffman Tree.

9. Generate binary codes: Traverse the tree:
- Assign 0 to every left edge.
- Assign 1 to every right edge.
- The path from root to leaf gives the character's Huffman code.
10. Encode the data: Replace each character in the original input with its corresponding Huffman code.

11. Decode the data: Traverse the Huffman Tree using the binary sequence to retrieve the original characters.

 
## Program:

``` Python
# Get the input String

input_string = "huffman coding" 

# Create tree nodes

frequency = {}
nodes = [[char, freq] for char, freq in frequency.items()]


# Main function to implement huffman coding

while len(nodes) > 1:

    nodes = sorted(nodes, key=lambda x: x[1])


    left = nodes.pop(0)
    right = nodes.pop(0)


    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)


huffman_tree = nodes[0]

# Calculate frequency of occurrence

frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1


# Print the characters and its huffmancode

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Output:

### Print the characters and its huffmancode (Input string: "Huffman Coding")

![alt text](output-01.png)


## Result
Thus the huffman coding was implemented to compress the data using python programming.

# Developed By

## Name: Rajathurai K
## Reg.no: 212225100036