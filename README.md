# Lossless File Compression using Huffman Coding

## Overview

This project implements a **lossless data compression technique using Huffman Coding in C++**.

Huffman Coding is a popular compression algorithm that reduces the size of data by assigning variable-length binary codes to characters based on their frequencies.

Characters that occur more frequently receive shorter binary codes, while less frequent characters receive longer codes.

Since the original data can be reconstructed using the Huffman tree, no information is lost during the compression and decompression process.

## Concepts Used

### 1. Lossless Compression

Lossless compression reduces the size of data without losing any information.

Unlike lossy compression, the original data can be recovered exactly after decompression.

### 2. Huffman Encoding

Huffman Coding is a greedy algorithm that generates an optimal prefix-free binary code based on character frequencies.

The algorithm works as follows:

1. Calculate the frequency of each character in the input.
2. Create a leaf node for every unique character.
3. Find the two nodes with the lowest frequencies.
4. Combine them into a new parent node whose frequency is their sum.
5. Repeat until only one node remains.
6. Traverse the resulting Huffman tree to generate binary codes:
   - Left branch represents `0`.
   - Right branch represents `1`.

### 3. Prefix-Free Codes

Huffman codes are prefix-free, meaning no character's code is the prefix of another character's code.

This property makes decoding possible without needing separators between individual character codes.

### 4. Greedy Algorithm

Huffman Coding follows a greedy approach because it repeatedly combines the two nodes with the smallest frequencies to construct the tree.

## Features Implemented

- **Character Frequency Calculation:** Counts the occurrences of each unique character in the input.
- **Huffman Tree Construction:** Builds a binary tree using the two minimum-frequency nodes.
- **Code Generation:** Generates binary codes by traversing the Huffman tree.
- **Text Input:** Allows users to enter text directly.
- **File Input:** Reads text from an existing file.
- **Binary Compression:** Converts encoded bits into bytes and stores them in `compressed.huff`.
- **File Metadata Storage:** Stores character frequencies and the total number of encoded bits for reconstruction.
- **Decompression:** Reconstructs the Huffman tree and decodes the compressed data.
- **Lossless Verification:** Checks whether the decompressed data contains the same characters with the same frequencies as the original input.
- **Compression Statistics:** Displays original data size, encoded data size, compressed file size, compression ratio, and space saved.

## Project Workflow

```text
          Input Text / File
                  |
                  v
        Calculate Frequencies
                  |
                  v
         Build Huffman Tree
                  |
                  v
          Generate Huffman Codes
                  |
                  v
           Encode Input Data
                  |
                  v
        Convert Bits into Bytes
                  |
                  v
          compressed.huff
                  |
                  v
          Read Compressed File
                  |
                  v
        Reconstruct Huffman Tree
                  |
                  v
          Decode Encoded Data
                  |
                  v
          Verify Decompressed Data
```

## Technologies Used

- **Programming Language:** C++
- **Concepts:** Data Structures, Greedy Algorithms, Binary Trees, Huffman Coding, File Handling
- **Libraries:** iostream, vector, string, fstream, cstdint, iomanip

## Project Structure

```text
Lossless_file_compression/
│
├── Lossless_compression.cpp
├── new.cpp
├── sample_file.txt
├── README.md
└── compressed.huff       (Generated after compression)
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/dharasavjani99/Lossless_file_compression.git
```

### 2. Navigate to the Project Directory

```bash
cd Lossless_file_compression
```

### 3. Compile the Program

```bash
g++ Lossless_compression.cpp -o compression
```

### 4. Run the Program

```bash
./compression
```

On Windows:

```bash
compression.exe
```

## Program Menu

The program provides the following options:

1. **Compress Text/File:** Enter text manually or provide a file to compress.
2. **Decompress:** Read `compressed.huff`, reconstruct the Huffman tree, and recover the encoded text.
3. **Exit:** Terminate the program.

## Learning Outcomes

Through this project, I explored:

- Implementation of a greedy algorithm.
- Construction and traversal of binary trees.
- Frequency-based encoding and decoding.
- Bit-level data representation.
- Binary file handling in C++.
- Data compression and decompression.
- Verification of decompressed data.
