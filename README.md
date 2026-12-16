# CEN444-DIP-Qwen-Financial-QA
Financial document image enhancement and question answering using DIP and Qwen2.5-VL.
# DIP-Enhanced Financial Document Question Answering

## Project Overview
This project combines Digital Image Processing (DIP) techniques with the Qwen2.5-VL vision-language model to answer questions about financial document images.

## Technologies Used
- Python
- OpenCV
- PyTorch
- Qwen2.5-VL-3B-Instruct
- Google Colab (Tesla T4 GPU)
- Gradio
- SQLite

## Digital Image Processing Techniques
- Non-Local Means Denoising
- Unsharp Masking
- CLAHE
- Otsu Thresholding
- Morphological Operations
- Edge Detection

## AI Model
Qwen2.5-VL-3B-Instruct is used to understand financial document images and answer user questions.

## Database Feature
SQLite is used to store question-answer history using:
- ACID Transactions
- Primary and Foreign Keys
- Indexing
- WAL Mode

## Dataset
A subset of 1,000 unique financial document images is used for experimentation.

## Course Information
Digital Image Processing (CEN 444)  
Department of Computer Science  
Bahria University Islamabad – H-11 Campus  
Semester: Fall 2026

## Project Members
- M. Asim Malik
- M. Kashif Raza

## Project Status
Academic semester project prototype.
