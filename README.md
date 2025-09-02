# SCT_SD_4
# Task4 – Simple Web Page Data Extractor

This Java program fetches HTML content from a specified URL and extracts product information (product names and prices) by scanning for specific tags in the page source.

---

## Features
- Connects to any website using `java.net.URL`.
- Reads the HTML source line by line with `BufferedReader`.
- Extracts product names from `<h2>` tags.
- Extracts prices from elements containing `"price"`.
- Prints the extracted information in a simple format.

---

## Requirements
- **Java Development Kit (JDK)** 8 or later
- Internet connection (since it fetches live HTML)

---

## How It Works
1. The program opens a stream to the target URL (`https://example.com` by default).
2. It reads HTML content line by line.
3. If a line contains `<h2>`, it extracts and prints the product name.
4. If a line contains `"price"`, it extracts and prints the price.

---

## How to Run
1. **Compile the program:**
   ```bash
   javac Task4.java
